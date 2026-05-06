---
name: material-retrieval-skill
description: "Generic capability skill for intelligent material retrieval. Supports dual-channel retrieval: web search (active) + local material library (future). Performs query construction, web content extraction, completeness assessment, and result ranking. Called by document-generator in Phase 4 Step 3. Can also be used standalone for material discovery. Use when generating documents, searching project materials, or assessing material coverage."
---

# Material Retrieval Skill

通用能力 skill —— 智能素材检索。负责为文档生成检索相关素材，为正文生成提供输入材料。

支持**双通道**检索架构：网络搜索通道（当前启用）+ 本地素材库通道（未来接入），两个通道的结果合并排序后统一输出。

本 skill 是无状态的检索服务，不绑定任何文档类型，任何业务 skill 的生成流程都可以调用。

## Positioning

```
document-generator (Phase 4, Step 3)
  └─ calls material-retrieval-skill (this)
       ├─ 输入：章节名称 + 内容组件 + 需求列表 + 上下文
       ├─ Channel A: 网络搜索（行业案例 + 产品文档）  ← 当前启用
       ├─ Channel B: 本地素材库（项目文档）            ← 未来接入
       └─ 输出：合并素材列表 + 完整度评估 + 缺失清单
```

## Contract

### Input

```yaml
input:
  chapter_name: string          # 当前章节名称（如"采购应付及付款流程"）
  chapter_elements: string[]    # 该章节需要的内容组件列表（来自业务skill的document_elements）
                                # 示例: ["流程信息卡片", "流程图", "流程说明表", "关键控制点"]
  requirements: string[]        # 映射到该章节的需求描述列表（来自需求矩阵 Zone B）
                                # 示例: ["支持多币种应付入账", "需要与银企直联对接"]
  context:                      # 检索上下文
    product: string             # 产品名称（如"金蝶云星空"、"金蝶s-HR"），用于构建搜索查询
    industry: string            # 行业（如"制造业"、"零售业"），用于搜索行业案例
    project_keywords: string[]  # 项目关键词（如["财务共享", "多组织", "集团管控"]）
  source_mode: string           # 素材来源模式: web / local / dual（默认 dual）
  local_scope: string | null    # 本地素材库根路径（source_mode 含 local 时必填）
  filters:                      # 可选过滤条件
    web_time_range: string      # 网络搜索时间范围: "OneMonth" / "OneYear" / "NoLimit"
    file_types: string[]        # 本地素材文件类型过滤
    keywords: string[]          # 额外关键词（补充搜索）
```

### Output

```yaml
output:
  materials:                    # 检索到的素材列表，按 relevance_score 降序排列
    - source: string            # 素材来源（URL 或本地文件路径）
      source_channel: string    # 来源通道: "web" / "local"
      source_type: string       # 来源类型: "industry_case" / "product_doc" / "project_material"
      title: string             # 素材标题
      page_or_section: string   # 具体位置（URL锚点/页码/章节）
      content: string           # 提取的内容片段
      relevance_score: float    # 相关度评分 0~1
      matched_element: string   # 匹配到的内容组件名称（如"流程说明表"）
      matched_requirement: string | null  # 匹配到的需求描述（如有）

  completeness_assessment: string  # sufficient / partially_missing / severely_insufficient
  completeness_detail:
    total_elements: int         # 需要的内容组件总数
    covered_elements: int       # 有素材覆盖的组件数
    coverage_ratio: float       # 覆盖率 0~1
  missing_items: string[]       # 缺失的内容组件列表
  suggestions: string[]         # 对缺失项的建议
```

## Dual-Channel Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    material-retrieval-skill                       │
│                                                                   │
│  输入：chapter_name + chapter_elements + requirements + context   │
│         │                                                         │
│         ├─── Step 1: 构建检索查询 ───────────────────────────────│
│         │     根据输入生成多组搜索查询                              │
│         │                                                         │
│         ├──────────────┬──────────────────────┐                   │
│         ▼              ▼                      ▼                   │
│   ┌──────────┐  ┌──────────────┐  ┌────────────────┐            │
│   │ Channel A │  │ Channel A'   │  │   Channel B    │            │
│   │ 网络搜索  │  │ 产品文档搜索 │  │   本地素材库    │            │
│   │ (行业案例) │  │ (官方文档)   │  │   (项目文档)    │            │
│   │           │  │              │  │                │            │
│   │ WebSearch │  │ WebSearch    │  │ 文件扫描+解析  │            │
│   │ +WebFetch │  │ +WebFetch    │  │ +语义匹配      │            │
│   │           │  │              │  │                │            │
│   │ ★当前启用  │  │ ★当前启用    │  │ ○未来接入      │            │
│   └─────┬────┘  └──────┬───────┘  └───────┬────────┘            │
│         │              │                   │                      │
│         └──────────────┴───────────────────┘                      │
│                        │                                          │
│         ├─── Step 3: 结果合并 & 去重 & 排序 ────────────────────│
│         │                                                         │
│         ├─── Step 4: 完整度评估 ────────────────────────────────│
│         │                                                         │
│         ▼                                                         │
│  输出：materials + completeness_assessment + suggestions          │
└─────────────────────────────────────────────────────────────────┘
```

## Retrieval Pipeline

### Step 1: Query Construction（查询构建）

根据输入参数构建多组搜索查询，分别用于不同的搜索目标：

```yaml
query_construction:
  # 行业案例查询：搜索同行业/同类型企业的蓝图案例、流程设计参考
  industry_queries:
    template: "{industry} {chapter_name} 业务蓝图 最佳实践"
    variants:
      - "{industry} {chapter_name} 流程设计 案例"
      - "{product} {chapter_name} 实施方案"
      - "{chapter_name} ERP 蓝图设计 {project_keywords}"
    per_requirement:
      - "{requirement} 解决方案 {industry}"
    max_queries: 5

  # 产品文档查询：搜索产品官方帮助文档、操作手册、最佳实践
  product_doc_queries:
    template: "{product} {chapter_name} 操作指南"
    variants:
      - "{product} {chapter_name} 功能说明"
      - "{product} {chapter_name} 配置方案 最佳实践"
      - "site:help.kingdee.com {chapter_name}"
      - "site:wiki.kingdee.com {chapter_name}"
    per_element:
      - "{product} {element_name} 配置说明"
    max_queries: 5

  # 通用查询：兜底
  general_queries:
    - "{chapter_name} 业务流程 标准化"
    - "{chapter_name} 关键控制点 内控"
```

### Step 2: Channel Execution（通道执行）

#### Channel A: Web Search（网络搜索）— 当前启用

```yaml
channel_web:
  enabled: true
  tool: "WebSearch"                # QoderWork 内置搜索工具
  content_fetch_tool: "WebFetch"   # 获取搜索结果页面内容

  execution_flow:
    # 2a. 执行搜索
    - action: "对每组查询调用 WebSearch"
      params:
        query: "{constructed_query}"
        time_range: "{filters.web_time_range || 'OneYear'}"
      output: "搜索结果列表（标题+URL+摘要）"

    # 2b. 结果筛选
    - action: "根据标题和摘要初筛"
      rules:
        - "排除明显无关结果（如招聘信息、广告页）"
        - "排除付费墙内容（如需登录才能查看的）"
        - "优先保留：官方文档、技术博客、行业报告、实施案例"
      output: "筛选后的 URL 列表"

    # 2c. 内容提取
    - action: "对筛选后的 URL 调用 WebFetch 提取内容"
      params:
        url: "{result_url}"
        prompt: "提取与「{chapter_name}」相关的内容，特别是：{chapter_elements}。忽略导航栏、侧边栏、广告等无关内容。"
      output: "结构化内容片段"

    # 2d. 相关度评分
    - action: "对每个内容片段评分"
      scoring:
        chapter_name_match: 0.3     # 内容是否包含章节名称关键词
        element_match: 0.3          # 内容是否包含所需内容组件的信息
        requirement_match: 0.2      # 内容是否涉及映射的需求
        source_quality: 0.2         # 来源质量（官方文档 > 技术博客 > 一般网页）

  source_quality_ranking:
    - { pattern: "help.kingdee.com", quality: 0.95, type: "product_doc" }
    - { pattern: "wiki.kingdee.com", quality: 0.90, type: "product_doc" }
    - { pattern: "kingdee.com", quality: 0.85, type: "product_doc" }
    - { pattern: "zhihu.com", quality: 0.60, type: "industry_case" }
    - { pattern: "csdn.net", quality: 0.50, type: "industry_case" }
    - { pattern: "default", quality: 0.40, type: "industry_case" }

  limits:
    max_search_calls: 10          # 单次检索最多调用 WebSearch 次数
    max_fetch_calls: 15           # 单次检索最多调用 WebFetch 次数
    max_content_per_url: 3000     # 每个 URL 提取的最大字符数
    fetch_timeout: 15000          # 单个 WebFetch 超时(ms)
```

#### Channel B: Local Material Library（本地素材库）— 未来接入

```yaml
channel_local:
  enabled: false                   # ← 当前未启用，待本地素材库打通后开启
  description: "扫描项目本地素材库，解析文档，语义匹配"

  # 以下为未来接入时的规格定义，当前不执行
  future_spec:
    execution_flow:
      - action: "扫描 local_scope 目录，建立文件清单"
      - action: "按 filters.file_types 过滤"
      - action: "对每个文件执行结构化解析"
        parsing_strategies:
          pdf: "MinerU / marker / PyMuPDF → 结构化提取；扫描件 fallback OCR"
          docx: "python-docx → 段落/表格/标题层级解析"
          xlsx: "openpyxl → 表头识别 + 数据区域提取"
          pptx: "python-pptx → 逐页文本 + 图片描述"
          md_txt: "直接读取，按标题分块"
          image: "OCR + 多模态模型描述"
      - action: "语义匹配（向量嵌入 + BM25 hybrid）"
      - action: "评分和排序"

    source_types:
      - "project_material"         # 所有本地素材标记为项目素材

  # 启用条件
  activation:
    - "local_scope 路径存在且可访问"
    - "source_mode 配置为 local 或 dual"
```

### Step 3: Result Merge & Ranking（结果合并与排序）

```yaml
merge_and_ranking:
  # 合并规则：两个通道的结果统一排序
  merge:
    - "Channel A (web) 和 Channel B (local) 的结果合入同一个列表"
    - "每条结果标记 source_channel 和 source_type"

  # 去重规则
  dedup:
    - "同一 URL 的多次匹配只保留最高分的"
    - "内容相似度 > 0.9 的不同来源结果，保留分数最高的一条"
    - "本地素材优先：当 local 和 web 结果内容相似时，优先保留 local"

  # 排序规则
  sorting:
    primary: "matched_element"          # 先按匹配到的内容组件分组
    secondary: "relevance_score DESC"   # 组内按相关度降序
    tie_breaker: "source_channel"       # 同分时 local > web

  # 来源类型优先级（同分时）
  source_type_priority:
    1: "project_material"    # 本地项目素材最优先
    2: "product_doc"         # 产品官方文档次优先
    3: "industry_case"       # 行业案例兜底

  # 数量限制
  max_results_per_element: 5   # 每个内容组件最多返回5条素材
  max_total_results: 30        # 单次调用最多返回30条素材
```

### Step 4: Completeness Assessment（完整度评估）

```yaml
assessment_logic:
  # Step 4a: 按 chapter_elements 逐项检查
  for_each_element:
    - "检查是否有 relevance_score ≥ element_match_threshold 的匹配结果"
    - "如有 → covered_elements += 1"
    - "如无 → 加入 missing_items"

  # Step 4b: 计算覆盖率
  coverage_ratio: "covered_elements / total_elements"

  # Step 4c: 判定等级
  thresholds:
    sufficient: "coverage_ratio >= 0.8"
    partially_missing: "0.4 <= coverage_ratio < 0.8"
    severely_insufficient: "coverage_ratio < 0.4"

  # Step 4d: 生成建议
  suggestion_templates:
    web_only_mode:
      missing_element: "「{element_name}」未找到高相关度的网络素材，建议用户提供项目本地文档作为补充"
      low_score_element: "找到了与「{element_name}」相关的参考内容，但为网络通用案例（相关度{score}），建议结合项目实际情况调整"
      missing_requirement: "需求「{requirement}」未找到匹配的参考素材，建议用户提供该需求相关的调研纪要或需求说明"
    dual_mode:
      missing_element: "建议补充与「{element_name}」相关的项目文档"
      low_score_element: "找到了与「{element_name}」相关的素材（相关度{score}），建议提供更直接的参考文档"
      missing_requirement: "需求「{requirement}」未找到相关素材，建议补充对应的调研纪要"

  # 完整度评估的特殊规则（仅 web 模式时）
  web_mode_notes:
    - "网络素材作为参考而非直接引用，完整度评估标准适当放宽"
    - "网络素材的 element_match_threshold 降为 0.5（本地素材保持 0.6）"
    - "suggestions 中须提醒用户网络素材需结合项目实际情况使用"
```

## Configuration

```yaml
config:
  # 通道配置
  source_mode: "web"              # web / local / dual（当前默认 web，本地素材库打通后改为 dual）
  channel_web_enabled: true
  channel_local_enabled: false    # ← 未来改为 true

  # 网络搜索参数
  web_time_range: "OneYear"       # WebSearch 时间范围
  max_search_calls: 10            # 最大搜索次数
  max_fetch_calls: 15             # 最大页面抓取次数
  max_content_per_url: 3000       # 每个URL最大提取字符数
  fetch_timeout: 15000            # WebFetch 超时(ms)

  # 评估参数
  element_match_threshold: 0.5    # web 模式下的匹配阈值（本地模式为 0.6）
  min_threshold: 0.3              # 最低相关度（低于此丢弃）

  # 结果参数
  max_results_per_element: 5
  max_total_results: 30
```

## Usage Examples

### Example 1: document-generator Phase 4 调用（web 模式）

```yaml
input:
  chapter_name: "采购应付及付款流程"
  chapter_elements: ["流程信息卡片", "流程图", "流程说明表", "关键控制点", "管理提升点"]
  requirements: ["支持多币种应付入账", "需要与银企直联对接付款"]
  context:
    product: "金蝶云星空"
    industry: "制造业"
    project_keywords: ["多组织", "财务共享"]
  source_mode: "web"
  local_scope: null

# Step 1 构建的搜索查询示例：
# 行业案例: "制造业 采购应付及付款流程 业务蓝图 最佳实践"
# 产品文档: "金蝶云星空 采购应付及付款流程 操作指南"
# 需求驱动: "多币种应付入账 解决方案 制造业"
# 产品配置: "金蝶云星空 关键控制点 配置说明"

output:
  materials:
    - source: "https://help.kingdee.com/wiki/ap-payment-process.html"
      source_channel: "web"
      source_type: "product_doc"
      title: "金蝶云星空-应付管理-付款流程操作指南"
      page_or_section: "第3节 付款流程配置"
      content: "应付付款流程支持多种付款方式：银企直联、银行票据..."
      relevance_score: 0.88
      matched_element: "流程说明表"
      matched_requirement: "需要与银企直联对接付款"

    - source: "https://www.example.com/erp-blueprint-case-study"
      source_channel: "web"
      source_type: "industry_case"
      title: "某制造企业ERP应付管理蓝图设计案例"
      page_or_section: "应付流程设计"
      content: "采购入库后，系统自动匹配采购订单生成应付暂估..."
      relevance_score: 0.75
      matched_element: "流程图"
      matched_requirement: null

  completeness_assessment: "partially_missing"
  completeness_detail:
    total_elements: 5
    covered_elements: 3
    coverage_ratio: 0.6
  missing_items: ["关键控制点", "管理提升点"]
  suggestions:
    - "「关键控制点」未找到高相关度的网络素材，建议用户提供项目本地文档作为补充，如内控制度文件或审计报告"
    - "「管理提升点」未找到高相关度的网络素材，建议用户提供现状痛点分析报告"
    - "注意：当前素材全部来自网络搜索，生成内容时请结合项目实际情况调整"
```

### Example 2: 未来 dual 模式调用

```yaml
# 本地素材库打通后，source_mode 改为 dual
input:
  chapter_name: "采购应付及付款流程"
  chapter_elements: ["流程信息卡片", "流程图", "流程说明表", "关键控制点", "管理提升点"]
  requirements: ["支持多币种应付入账"]
  context:
    product: "金蝶云星空"
    industry: "制造业"
    project_keywords: ["多组织"]
  source_mode: "dual"                                          # ← 双通道
  local_scope: "/projects/kingdee-v10/materials"               # ← 本地素材库

# 结果会同时包含 web 和 local 素材，local 优先级更高
# 本地调研纪要 > 产品官方文档 > 行业网络案例
```

### Example 3: 独立调用（素材盘点）

```yaml
# 生成前先做一次素材覆盖度盘点
input:
  chapter_name: "全部章节"
  chapter_elements: ["项目背景", "组织范围", "应用架构图", "流程清单", "流程图", "流程说明表"]
  requirements: []
  context:
    product: "金蝶云星空"
    industry: "制造业"
    project_keywords: ["集团管控", "多组织"]
  source_mode: "web"
  local_scope: null

# 返回整体覆盖情况，帮助用户评估当前素材充足度
```

## Error Handling

```yaml
error_handling:
  web_search_error:
    action: "记录警告，降级为减少查询数重试"
    output: "在 suggestions 中提示网络搜索异常"

  web_fetch_error:
    action: "跳过该 URL，继续处理其他结果"
    output: "记录跳过的 URL 数量"

  web_fetch_timeout:
    action: "跳过超时的 URL"
    output: "在 suggestions 中提示部分页面无法访问"

  no_results:
    action: "返回 severely_insufficient"
    output: "missing_items 列出全部 chapter_elements，suggestions 提示用户提供本地素材"

  all_channels_failed:
    action: "返回空 materials 列表 + severely_insufficient"
    output: "suggestions 提示检索失败原因和用户可采取的操作"

  # 本地素材库相关（未来启用）
  local_scope_not_found:
    action: "Channel B 跳过，仅使用 Channel A"
    output: "在 suggestions 中提示本地素材库路径不存在"

  local_parse_error:
    action: "跳过该文件，尝试 fallback 解析"
    output: "在 suggestions 中提示该文件解析失败"
```

## Migration Plan: Web → Dual

本地素材库打通后的迁移步骤：

```yaml
migration:
  step_1: "将 config.channel_local_enabled 改为 true"
  step_2: "将 config.source_mode 默认值改为 dual"
  step_3: "实现 Channel B 的文件扫描、解析、语义匹配逻辑"
  step_4: "调整 element_match_threshold：local 0.6 / web 0.5"
  step_5: "验证合并排序逻辑（local 优先）"
  note: "Contract 的 input/output 结构无需变更，document-generator 调用方式不变"
```
