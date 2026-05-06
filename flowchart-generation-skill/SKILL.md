---
name: flowchart-generation-skill
description: "Generic capability skill for automated flowchart generation. Converts process activity tables into cross-functional swimlane diagrams via ProcessOn API (current) with future replacement planned. Called by document-generator in Phase 4 Step 5 for process chapters. Supports swimlane/BPMN/simple-flow types, outputs PNG + SVG. Use when generating process diagrams, swimlane charts, or flow visualizations."
---

# Flowchart Generation Skill

通用能力 skill —— 流程图自动生成。基于流程说明表自动生成跨职能泳道图，当前通过 ProcessOn API 实现，后续将替换为自研引擎。

本 skill 是无状态的图表生成服务，不绑定任何文档类型，任何需要流程图的生成流程都可以调用。

## Positioning

```
document-generator (Phase 4, Step 5)
  └─ calls flowchart-generation-skill (this)
       ├─ 输入：流程说明表 + 图表类型 + 角色列表
       ├─ Engine: ProcessOn API（当前）→ 自研引擎（未来）
       └─ 输出：流程图图片(PNG+SVG) + 校验报告
```

## Contract

### Input

```yaml
input:
  process_activity_table: object    # 流程说明表 JSON（来自 process-chapter-skill）
    # 结构：
    # activities:
    #   - id: "10"                  # 活动编号
    #     name: "提交采购申请"       # 活动名称
    #     description: "填写采购申请单，选择供应商和物料"  # 活动描述
    #     role: "采购专员"           # 负责角色
    #     input: "采购需求单"        # 输入
    #     output: "采购申请单"       # 输出
    #     decision: null | { condition: "审批通过?", yes_target: "30", no_target: "10" }

  diagram_type: string              # swimlane / bpmn / simple-flow（默认 swimlane）
  output_format: string[]           # ["png", "svg"]（默认两者都要）
  role_list: string[]               # 角色列表（泳道划分依据）
                                    # 示例: ["采购专员", "采购经理", "财务会计", "供应商"]
  style_config:                     # 可选样式配置
    direction: string               # TB（上到下）/ LR（左到右），默认 TB
    theme: string                   # default / kingdee / minimal
    swimlane_width: int             # 泳道宽度（像素），默认 200
    node_style:                     # 节点样式
      start_end: string             # 开始/结束节点形状：rounded_rect / oval
      activity: string              # 活动节点形状：rect / rounded_rect
      decision: string              # 判断节点形状：diamond
      color_scheme: string          # 配色方案：blue / gray / kingdee_blue
  process_info:                     # 流程基本信息（可选，用于图表标题）
    process_id: string              # 流程编号（如 FIN-AP-01-01）
    process_name: string            # 流程名称
```

### Output

```yaml
output:
  diagram_files:
    png: string                     # PNG 图片文件路径
    svg: string                     # SVG 文件路径
  diagram_url: string | null        # ProcessOn 在线编辑链接（可选，便于用户手动微调）

  validation:                       # 流程图与流程说明表的一致性校验
    roles_match: bool               # 泳道角色与 role_list 完全一致
    activities_match: bool          # 活动节点数量与流程说明表一致
    branches_covered: bool          # 判断分支（Yes/No）完整覆盖
    connectivity: bool              # 所有节点都有入边和出边（起止节点除外）
    issues: string[]                # 校验问题列表（如有）

  metadata:
    engine: string                  # 当前使用的引擎："processon"
    node_count: int                 # 节点总数
    edge_count: int                 # 连线总数
    swimlane_count: int             # 泳道数量
```

## Generation Pipeline

```
┌─ Step 1: 数据解析 ──────────────────────────────────────────────┐
│  解析 process_activity_table：                                    │
│  ├─ 提取活动列表（编号、名称、角色、输入/输出）                     │
│  ├─ 识别判断节点（含 decision 字段的活动）                         │
│  ├─ 构建流程图拓扑（节点 + 边 + 分支）                            │
│  └─ 按 role_list 分配泳道                                        │
│  输出：流程图数据模型（nodes + edges + swimlanes）                 │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Step 2: 预校验 ────────────────────────────────────────────────┐
│  在生成前检查数据完整性：                                          │
│  ├─ 每个活动都有角色且角色在 role_list 中                          │
│  ├─ 判断节点的 yes_target 和 no_target 都指向有效活动              │
│  ├─ 没有孤立节点（除起止节点外都有前驱和后继）                      │
│  ├─ 活动编号无重复                                                │
│  └─ 如有问题 → 记录 issues，尝试自动修复（如补充缺失的起止节点）   │
│  输出：校验通过的数据模型 / 带 issues 的数据模型                   │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Step 3: 调用 ProcessOn API 生成 ───────────────────────────────┐
│  ├─ 3a. 创建画布（设置尺寸、方向、主题）                           │
│  ├─ 3b. 创建泳道（按 role_list 顺序）                             │
│  ├─ 3c. 放置节点（按拓扑排序，自动布局）                           │
│  │   ├─ 开始节点 → 第一个泳道顶部                                 │
│  │   ├─ 活动节点 → 对应角色的泳道内                               │
│  │   ├─ 判断节点 → 菱形，标注判断条件                              │
│  │   └─ 结束节点 → 最后一个活动所在泳道底部                        │
│  ├─ 3d. 连接边（按拓扑关系，判断节点标注 Yes/No）                  │
│  └─ 3e. 应用样式（配色、字体、线型）                               │
│  输出：ProcessOn 图表 ID                                          │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Step 4: 导出 & 校验 ──────────────────────────────────────────┐
│  ├─ 导出 PNG（高分辨率，适合嵌入文档）                             │
│  ├─ 导出 SVG（矢量，适合二次编辑）                                │
│  ├─ 获取在线编辑链接（可选）                                       │
│  └─ 后校验：                                                      │
│      ├─ 节点数量 = 活动数 + 判断数 + 起止节点数                    │
│      ├─ 泳道数量 = role_list.length                               │
│      └─ 每个判断节点有 2 条出边（Yes/No）                          │
│  输出：diagram_files + validation + metadata                      │
└─────────────────────────────────────────────────────────────────┘
```

## ProcessOn API Integration

当前引擎实现，通过 ProcessOn 开放 API 完成图表创建和导出。

```yaml
processon_api:
  base_url: "https://www.processon.com/api"
  auth: "API Key（从 config 读取）"

  # 核心 API 调用序列
  api_calls:
    # 1. 创建图表
    create_diagram:
      endpoint: "/diagrams"
      method: "POST"
      params:
        title: "{process_info.process_id} - {process_info.process_name}"
        type: "flowchart"           # ProcessOn 图表类型

    # 2. 添加泳道
    add_swimlanes:
      description: "按 role_list 顺序创建泳道"
      per_role: true

    # 3. 添加节点
    add_nodes:
      description: "按拓扑排序逐个添加节点到对应泳道"
      node_types:
        start: { shape: "start_end", label: "开始" }
        end: { shape: "start_end", label: "结束" }
        activity: { shape: "rect", label: "{activity.name}" }
        decision: { shape: "diamond", label: "{activity.decision.condition}" }

    # 4. 添加连线
    add_edges:
      description: "按流程拓扑连接节点"
      labels:
        decision_yes: "是"
        decision_no: "否"

    # 5. 导出
    export:
      endpoint: "/diagrams/{id}/export"
      formats: ["png", "svg"]
      png_config:
        dpi: 300                    # 高分辨率
        background: "white"
      svg_config:
        embed_fonts: true

  # API 限制
  rate_limits:
    max_calls_per_minute: 30
    max_nodes_per_diagram: 100
    max_export_size_mb: 10

  # 认证配置
  auth_config:
    type: "api_key"
    key_source: "processon.config.yaml → processon.api_key"
    config_file: "flowchart-generation-skill/processon.config.yaml"
    note: "API Key 存储在本地 config 文件中（已 .gitignore 排除），不提交到版本库"
```

## Node Layout Algorithm

自动布局算法，确保流程图美观、不重叠：

```yaml
layout:
  algorithm: "topological_sort_based"
  description: "基于拓扑排序的分层布局"

  rules:
    # 垂直方向（TB 模式）
    vertical:
      - "开始节点在最上方"
      - "按拓扑排序从上到下排列各层"
      - "同一层的节点水平均匀分布在各自的泳道内"
      - "结束节点在最下方"
      - "层间距：80px"
      - "同层节点间距：40px"

    # 泳道内
    swimlane:
      - "每个泳道宽度相等（默认 200px，可配置）"
      - "泳道标题在顶部，显示角色名称"
      - "节点在泳道内居中"

    # 连线
    edges:
      - "直线优先，必要时折线避让"
      - "判断节点的 Yes 分支向下，No 分支向右（TB 模式）"
      - "回退连线（如审批不通过退回）使用虚线"
      - "连线不交叉（尽量）"

    # 特殊处理
    special:
      - "跨泳道连线：用直线穿过中间泳道，不在中间泳道停留"
      - "并行分支：使用并行网关符号"
      - "循环/退回：使用曲线标注退回目标"
```

## Diagram Type Specifications

```yaml
diagram_types:
  swimlane:
    description: "跨职能泳道图（推荐，蓝图标准）"
    features:
      - "按角色划分泳道"
      - "活动节点在对应角色的泳道内"
      - "跨角色交互通过连线穿越泳道表示"
    use_when: "流程涉及多个角色协作（蓝图的标准选择）"

  bpmn:
    description: "BPMN 2.0 标准流程图"
    features:
      - "使用 BPMN 标准符号（事件、活动、网关、泳道）"
      - "区分用户任务、系统任务、手动任务"
      - "支持中间事件、边界事件"
    use_when: "需要与 BPM 系统对接，或客户要求 BPMN 标准"

  simple-flow:
    description: "简单流程图（无泳道）"
    features:
      - "不区分角色，纯流程逻辑"
      - "适合简单的线性流程"
    use_when: "流程角色单一，或仅需展示逻辑走向"
```

## Style Themes

```yaml
themes:
  default:
    swimlane_header_bg: "#4A90D9"
    swimlane_header_text: "#FFFFFF"
    activity_bg: "#E8F0FE"
    activity_border: "#4A90D9"
    activity_text: "#333333"
    decision_bg: "#FFF3CD"
    decision_border: "#FFC107"
    start_end_bg: "#333333"
    start_end_text: "#FFFFFF"
    edge_color: "#666666"
    font: "Microsoft YaHei"

  kingdee:
    swimlane_header_bg: "#1F5EAB"
    swimlane_header_text: "#FFFFFF"
    activity_bg: "#EDF4FF"
    activity_border: "#1F5EAB"
    activity_text: "#1A1A1A"
    decision_bg: "#FFF8E1"
    decision_border: "#F5A623"
    start_end_bg: "#1F5EAB"
    start_end_text: "#FFFFFF"
    edge_color: "#666666"
    font: "Microsoft YaHei"

  minimal:
    swimlane_header_bg: "#F5F5F5"
    swimlane_header_text: "#333333"
    activity_bg: "#FFFFFF"
    activity_border: "#CCCCCC"
    activity_text: "#333333"
    decision_bg: "#FFFFFF"
    decision_border: "#999999"
    start_end_bg: "#666666"
    start_end_text: "#FFFFFF"
    edge_color: "#999999"
    font: "Microsoft YaHei"
```

## Validation Rules

生成后的校验规则，确保流程图与流程说明表一致：

```yaml
validation_rules:
  roles_match:
    check: "流程图泳道数量和名称与 role_list 完全一致"
    severity: "critical"
    auto_fix: "如角色缺失则补充空泳道"

  activities_match:
    check: "流程图中的活动节点数量 = 流程说明表中的活动数量"
    severity: "critical"
    auto_fix: false

  branches_covered:
    check: "每个判断节点都有 Yes 和 No 两条出边"
    severity: "critical"
    auto_fix: "如缺少分支则标记为 issue"

  connectivity:
    check: "所有节点（起止节点除外）都有至少一条入边和一条出边"
    severity: "warning"
    auto_fix: "孤立节点标记为 issue，建议用户检查流程说明表"

  label_consistency:
    check: "节点标签与流程说明表中的活动名称一致"
    severity: "warning"
    auto_fix: false

  swimlane_assignment:
    check: "每个活动节点都在正确的泳道内（与流程说明表的角色列一致）"
    severity: "critical"
    auto_fix: false
```

## Configuration

```yaml
config:
  # 引擎配置
  engine: "processon"               # processon（当前）→ 自研引擎（未来）
  processon_api_key: "FROM_CONFIG"  # 实际值在 processon.config.yaml 中（.gitignore 排除）

  # 默认生成参数
  default_diagram_type: "swimlane"
  default_output_format: ["png", "svg"]
  default_direction: "TB"
  default_theme: "kingdee"

  # 图表尺寸
  swimlane_width: 200               # 泳道宽度(px)
  layer_gap: 80                     # 层间距(px)
  node_gap: 40                      # 节点间距(px)
  png_dpi: 300                      # PNG 导出分辨率

  # 导出路径
  output_dir: "notes/diagrams/"     # 图表输出目录
  filename_pattern: "{process_id}-flowchart"  # 文件名模式
```

## Usage Example

```yaml
# document-generator Phase 4 为"采购应付及付款流程"生成泳道图
input:
  process_activity_table:
    activities:
      - { id: "10", name: "提交采购申请", role: "采购专员", input: "采购需求", output: "采购申请单", decision: null }
      - { id: "20", name: "审批采购申请", role: "采购经理", input: "采购申请单", output: "审批结果",
          decision: { condition: "审批通过?", yes_target: "30", no_target: "10" } }
      - { id: "30", name: "生成采购订单", role: "采购专员", input: "已审批申请", output: "采购订单", decision: null }
      - { id: "40", name: "供应商发货确认", role: "供应商", input: "采购订单", output: "发货通知", decision: null }
      - { id: "50", name: "入库验收", role: "仓库管理员", input: "发货通知+实物", output: "入库单", decision: null }
      - { id: "60", name: "生成应付单", role: "财务会计", input: "入库单+发票", output: "应付单", decision: null }
      - { id: "70", name: "付款审批", role: "财务经理", input: "应付单", output: "付款审批结果",
          decision: { condition: "金额超限?", yes_target: "80", no_target: "90" } }
      - { id: "80", name: "总经理审批", role: "总经理", input: "大额付款申请", output: "审批结果", decision: null }
      - { id: "90", name: "执行付款", role: "出纳", input: "已审批付款", output: "付款凭证", decision: null }

  diagram_type: "swimlane"
  output_format: ["png", "svg"]
  role_list: ["采购专员", "采购经理", "供应商", "仓库管理员", "财务会计", "财务经理", "总经理", "出纳"]
  style_config:
    direction: "TB"
    theme: "kingdee"
  process_info:
    process_id: "FIN-AP-01-01"
    process_name: "采购应付及付款流程"

output:
  diagram_files:
    png: "notes/diagrams/FIN-AP-01-01-flowchart.png"
    svg: "notes/diagrams/FIN-AP-01-01-flowchart.svg"
  diagram_url: "https://www.processon.com/view/xxxxx"

  validation:
    roles_match: true
    activities_match: true
    branches_covered: true
    connectivity: true
    issues: []

  metadata:
    engine: "processon"
    node_count: 11                  # 9个活动 + 开始 + 结束
    edge_count: 12                  # 包含判断分支
    swimlane_count: 8
```

## Error Handling

```yaml
error_handling:
  api_auth_error:
    action: "检查 API Key 配置，提示用户更新"
    output: "生成失败，返回空 diagram_files"

  api_rate_limit:
    action: "等待后重试（最多3次）"
    output: "如仍失败则返回 null，在 issues 中说明"

  api_timeout:
    action: "重试1次；如仍超时则降级为返回 Mermaid 代码（文本形式）"
    fallback: "生成 Mermaid 语法的文本描述，供用户手动渲染"

  node_limit_exceeded:
    action: "拆分为多个子图分别生成"
    output: "返回多个 diagram_files，在 metadata 中标注为 multi-part"

  invalid_activity_table:
    action: "返回预校验 issues，不生成图表"
    output: "issues 中列出具体的数据问题"

  export_failed:
    action: "重试导出；如失败则返回在线编辑链接供用户手动导出"
    output: "diagram_url 有值，diagram_files 为 null"
```

## Migration Plan: ProcessOn → Custom Engine

未来替换为自研引擎时的迁移步骤：

```yaml
migration:
  step_1: "将 config.engine 改为新引擎标识"
  step_2: "实现 Step 3 的新引擎适配（替换 ProcessOn API 调用）"
  step_3: "保持 Step 1(数据解析)、Step 2(预校验)、Step 4(导出&校验) 不变"
  step_4: "验证输出格式兼容（PNG + SVG）"
  step_5: "移除 ProcessOn API 依赖"
  note: "Contract 的 input/output 结构无需变更，document-generator 调用方式不变"
```
