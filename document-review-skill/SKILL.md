---
name: document-review-skill
description: "Generic capability skill for automated document review. Supports two modes: embedded (per-chapter auto-review in Phase 4) and standalone (review existing documents). Runs three review dimensions in parallel: content rule check, format check, and requirements coverage check. Returns verdict + issues + coverage report. Called by document-generator or invoked directly. Use when reviewing, auditing, or quality-checking documents, or when '审查文档', '检查文档质量', '文档评审'."
---

# Document Review Skill

通用能力 skill —— 文档审查。对生成或已有文档进行多维度质量审查，返回结构化的审查报告。

本 skill 支持两种工作模式：
- **Embedded 模式**：被 document-generator 在 Phase 4 Step 6 自动调用，逐章审查
- **Standalone 模式**：用户直接提交已有文档，进行全文审查

## Positioning

```
document-generator (Phase 4, Step 6)
  └─ calls document-review-skill (this)
       ├─ 输入：章节内容 + 审查规则 + 需求列表 + 模板
       ├─ 三维度并行审查：规则 / 格式 / 需求覆盖
       └─ 输出：verdict + issues[] + coverage_report[]

standalone（用户直接调用）
  └─ document-review-skill
       ├─ 输入：文档路径 + 业务 skill 名称 + 需求矩阵(可选)
       ├─ 自动加载审查规则 → 逐章审查 → 汇总
       └─ 输出：总评分 + 各章结果 + 需求覆盖率 + 修改建议
```

## Contract

### Embedded Mode

```yaml
# 被 document-generator Phase 4 Step 6 调用（逐章、自动触发）
input:
  mode: "embedded"

  chapter_content: object           # 章节 JSON 内容（来自 Phase 4 Step 5 生成）
    # 结构：
    # chapter_name: string          # 章节名称
    # chapter_id: string            # 章节编号（如 "3.1"）
    # sections:                     # 子段落列表
    #   - title: string
    #     content: string           # Markdown 或纯文本
    #     source_type: string       # direct-quote / rewritten / ai-generated
    #     tables: object[]          # 嵌入的表格（可选）
    #     diagrams: object[]        # 嵌入的图表引用（可选）

  review_rules: object[]            # 该章节审查规则（静态+动态+章节级合并后）
    # 结构：
    # - chapter: string             # 章节名称（或 "*" 表示全局）
    #   dimension: string           # content / format / requirements
    #   rule: string                # 自然语言描述的检查标准
    #   severity: string            # critical / warning / info
    #   source: string              # static / dynamic / chapter-skill

  terminology_constraints: object[] # 术语约束列表
    # 结构：
    # - term: string                # 标准术语
    #   forbidden: string[]         # 禁止使用的同义词
    #   context: string             # 使用语境说明

  mapped_requirements: object[]     # 映射到该章节的需求列表
    # 结构：
    # - requirement_id: string      # 需求编号（如 "R001"）
    #   description: string         # 需求描述
    #   priority: string            # 高 / 中 / 低
    #   status: string              # 已确认 / 待确认
    #   expected_coverage: string   # 期望在哪个子段落覆盖

  format_template: object | null    # 系统模板（格式验证用，可选）
    # 结构：
    # template_id: string
    # header_footer: object         # 页眉页脚规范
    # table_style: object           # 表格样式规范
    # font_spec: object             # 字体字号规范
    # page_layout: object           # 页面布局规范

output:
  verdict: "pass" | "needs_revision"

  issues:                           # 问题列表（按 severity 降序排列）
    - dimension: "content" | "format" | "requirements"
      severity: "critical" | "warning" | "info"
      location: string              # 问题位置（章节 > 子段落 > 具体行/表/图）
      description: string           # 问题描述
      suggestion: string            # 修复建议
      rule_ref: string | null       # 触发该问题的规则标识（可追溯）

  coverage_report:                  # 需求覆盖报告
    - requirement_id: string
      status: "covered" | "partial" | "missing"
      evidence: string              # 覆盖证据（引用具体段落/表格）
      gap_description: string | null  # partial/missing 时，说明缺失的部分

  stats:                            # 审查统计
    total_rules_checked: int        # 检查的规则总数
    passed: int                     # 通过的规则数
    critical_issues: int            # 严重问题数
    warning_issues: int             # 警告数
    info_issues: int                # 建议数
    requirements_total: int         # 需求总数
    requirements_covered: int       # 完全覆盖的需求数
    coverage_rate: float            # 覆盖率 0~1
```

### Standalone Mode

```yaml
# 用户直接调用，审查已有文档
input:
  mode: "standalone"

  document_path: string             # 已有文档路径（.docx / .pdf / .md）
  business_skill: string            # 业务 skill 名称（加载审查规则用）
                                    # 如 "solution-blueprint-skill" / "domain-blueprint-skill"
  requirements_matrix_path: string | null  # 需求矩阵路径（可选，用于需求覆盖审查）
  review_scope: string              # "full"（全文）/ "chapters:3,4,5"（指定章节）

output:
  overall_score: float              # 总评分 0~100

  chapter_results:                  # 逐章审查结果
    - chapter_name: string
      chapter_id: string
      verdict: "pass" | "needs_revision"
      issues: [...]                 # 同 embedded mode 的 issues 结构
      dimension_scores:             # 各维度评分
        content: float              # 0~100
        format: float               # 0~100
        requirements: float | null  # 0~100（无需求矩阵时为 null）

  requirements_coverage:            # 需求覆盖汇总（仅当提供 requirements_matrix_path）
    total: int
    covered: int
    partial: int
    missing: int
    coverage_rate: float            # 0~1
    details: [...]                  # 同 embedded mode 的 coverage_report

  summary: string                   # 审查总结（自然语言，2~4句）
  recommendations: string[]         # Top-N 修改建议（按优先级排序）
```

## Review Pipeline

### Embedded Mode Pipeline

```
┌─ Input ─────────────────────────────────────────────────────────┐
│  chapter_content + review_rules + terminology + requirements     │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
                   ┌── 并行分发 ──┐
                   │              │
        ┌──────────┼──────────────┼──────────┐
        ▼          ▼              ▼          │
┌─ Dim 1 ──┐ ┌─ Dim 2 ──┐ ┌─ Dim 3 ────┐  │
│ 规则审查  │ │ 格式审查  │ │ 需求覆盖审查│  │
│ (Content) │ │ (Format)  │ │ (Coverage)  │  │
└────┬──────┘ └────┬──────┘ └────┬────────┘  │
     │             │             │            │
     └─────────────┼─────────────┘            │
                   ▼                          │
          ┌─ 结果汇总 ──┐                     │
          │ 合并 issues  │                     │
          │ 判定 verdict │                     │
          └──────┬───────┘                    │
                 ▼                            │
          ┌─ Output ──┐                       │
          │ verdict    │                       │
          │ issues[]   │                       │
          │ coverage[] │                       │
          │ stats      │                       │
          └────────────┘                       │
```

### Standalone Mode Pipeline

```
┌─ Input ────────────────────────────────────────────────────────┐
│  document_path + business_skill + requirements_matrix_path      │
└──────────────────────────┬─────────────────────────────────────┘
                           │
                           ▼
┌─ Step 1: 文档解析 ────────────────────────────────────────────┐
│  ├─ 解析文档（docx→JSON / pdf→JSON / md→JSON）                │
│  ├─ 识别章节结构（标题层级 → 章节列表）                          │
│  └─ 提取每章内容（文本 + 表格 + 图片引用）                       │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌─ Step 2: 加载审查规则 ───────────────────────────────────────┐
│  ├─ 读取 business_skill 的 review_rules_static                │
│  ├─ 获取 review_rules_dynamic（系统 API）                     │
│  ├─ 如有 chapter_skill_refs → 加载章节级 validation_rules     │
│  └─ 合并为 per-chapter 审查规则集                              │
│  参考：document-generator/references/review-rules.md           │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌─ Step 3: 加载需求矩阵 ──────────────────────────────────────┐
│  ├─ 如提供 requirements_matrix_path → 解析 xlsx/json          │
│  ├─ 提取需求列表和映射关系                                      │
│  └─ 如未提供 → 跳过需求覆盖维度                                │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌─ Step 4: 逐章审查 ──────────────────────────────────────────┐
│  FOR each chapter (按 review_scope 过滤):                     │
│    ├─ 调用 embedded mode pipeline（三维度并行）                │
│    ├─ 收集 verdict + issues + coverage                        │
│    └─ 计算 dimension_scores                                   │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
┌─ Step 5: 汇总评分 ──────────────────────────────────────────┐
│  ├─ overall_score = 加权平均各章评分                           │
│  │   权重：critical 章节 1.5x / 其他 1.0x                     │
│  ├─ 汇总 requirements_coverage                                │
│  ├─ 生成 summary（自然语言总结）                               │
│  └─ 排序 recommendations（按 severity + 出现频次）             │
└──────────────────────────┬────────────────────────────────────┘
                           │
                           ▼
                    ┌─ Output ──┐
                    │ 完整审查报告│
                    └───────────┘
```

## Dimension 1: Content Review (规则审查)

对章节内容进行规则层面的质量检查。

```yaml
content_review:
  description: "基于合并后的审查规则，检查章节内容的完整性、准确性和合规性"

  check_sequence:
    # 1. 应用章节专属规则
    - name: "apply_chapter_rules"
      input: "review_rules where dimension == 'content' AND chapter matches"
      action: "逐条检查规则，判断内容是否满足"
      output: "rule_results: [{rule, passed, issue_desc, suggestion}]"

    # 2. 应用全局规则
    - name: "apply_global_rules"
      checks:
        terminology:
          action: "扫描全文，检查是否使用了 forbidden 术语"
          severity: "warning"
          fix: "替换为 term（标准术语）"

        element_completeness:
          action: "对照 document_elements 列表，检查所有必要内容组件是否存在"
          severity: "critical"
          fix: "标注缺失的组件及其位置"

        source_tracing:
          action: "检查每个内容段是否有来源标注（direct-quote / rewritten / ai-generated）"
          severity: "info"
          fix: "补充来源标注"

    # 3. 应用章节级 skill 的 validation_rules（如有）
    - name: "apply_chapter_skill_rules"
      condition: "当前章节有 chapter-level skill"
      action: "加载 chapter_skill 的 validation_rules，逐条验证"
      output: "追加到 rule_results"

  scoring:
    formula: "100 - (critical_count * 20 + warning_count * 5 + info_count * 1)"
    minimum: 0
    pass_threshold: 60              # content 维度 60 分以上视为通过
```

## Dimension 2: Format Review (格式审查)

检查文档内容在渲染后的视觉排版质量。

```yaml
format_review:
  description: "将内容与模板渲染后，检查排版、对齐、分页等格式问题"

  check_items:
    table_check:
      description: "表格对齐和单元格溢出检查"
      checks:
        - "表格列宽合理，内容不溢出"
        - "表头与数据行对齐"
        - "跨页表格有续表标识"
        - "表格编号和标题完整（如 '表 3-1 XXX'）"
      severity: "warning"

    page_break_check:
      description: "分页位置检查"
      checks:
        - "章节标题不出现在页面底部（孤立标题）"
        - "表格/图表不被分页切割"
        - "页脚/页眉在每页正确显示"
      severity: "warning"

    heading_check:
      description: "标题层级和编号检查"
      checks:
        - "标题层级连续（不跳级，如 H1 直接到 H3）"
        - "标题编号递增且连续"
        - "标题格式符合模板规范（字体、字号、加粗）"
      severity: "critical"

    image_chart_check:
      description: "图表引用和显示检查"
      checks:
        - "所有图表引用能正确渲染（无 broken reference）"
        - "图表有编号和标题（如 '图 3-1 XXX'）"
        - "图表清晰度足够（不模糊）"
        - "图表与上下文描述一致"
      severity: "warning"

    style_consistency:
      description: "样式一致性检查"
      checks:
        - "正文字体和字号一致"
        - "缩进和行间距一致"
        - "列表和编号样式一致"
      severity: "info"

  execution:
    method: "content_analysis"       # 当前：基于内容结构分析
    # 未来可升级：render → screenshot → visual analysis
    note: "当前通过分析 JSON 内容的结构标记进行格式检查，暂不做实际渲染"

  scoring:
    formula: "100 - (critical_count * 15 + warning_count * 5 + info_count * 1)"
    minimum: 0
    pass_threshold: 70              # format 维度 70 分以上视为通过
```

## Dimension 3: Requirements Coverage Review (需求覆盖审查)

验证章节内容是否覆盖了所有映射到该章节的需求。

```yaml
requirements_review:
  description: "检查每条映射需求是否在章节内容中被实质性覆盖"

  check_sequence:
    # 1. 过滤有效需求
    - name: "filter_requirements"
      action: "从 mapped_requirements 中筛选 status == '已确认' 的需求"
      output: "active_requirements[]"

    # 2. 逐条匹配
    - name: "match_each_requirement"
      for_each: "active_requirements"
      action: |
        对每条需求：
        1. 在章节内容中搜索与需求描述语义相关的段落
        2. 判断覆盖程度：
           - covered：需求的核心诉求在内容中有明确的解决方案描述
           - partial：需求部分被提及但不完整（如只提了现状没提方案）
           - missing：内容中找不到与该需求相关的描述
        3. 记录 evidence（引用具体段落标题或内容片段）
        4. 对 partial/missing 的需求给出 gap_description
      output: "coverage_item: {requirement_id, status, evidence, gap_description}"

    # 3. 汇总
    - name: "aggregate"
      action: |
        统计覆盖率 = covered / total
        生成覆盖清单

  coverage_thresholds:
    pass: 0.9                       # 90% 以上覆盖率视为通过
    warning: 0.7                    # 70%~90% 为警告
    fail: 0.7                       # 70% 以下为不通过

  severity_mapping:
    missing_high_priority: "critical"     # 高优先级需求缺失 → 严重
    missing_medium_priority: "warning"    # 中优先级需求缺失 → 警告
    missing_low_priority: "info"          # 低优先级需求缺失 → 建议
    partial_any: "warning"                # 部分覆盖 → 警告

  scoring:
    formula: "coverage_rate * 100"
    pass_threshold: 70              # requirements 维度 70 分以上视为通过
```

## Verdict Logic

三维度结果汇总后，按以下逻辑判定 verdict：

```yaml
verdict_logic:
  # 有任一 critical issue → needs_revision
  rule_1:
    condition: "ANY issue.severity == 'critical'"
    verdict: "needs_revision"
    action: "将 critical issues 反馈给 document-generator 进行定向重写"

  # 无 critical，但有 warning → 仍判 needs_revision（低优先级）
  rule_2:
    condition: "NO critical AND ANY issue.severity == 'warning'"
    verdict: "needs_revision"
    action: "将 warning issues 反馈，标注为低优先级修改"

  # 全部通过
  rule_3:
    condition: "NO critical AND NO warning"
    verdict: "pass"
    action: "章节通过审查，可进入下一章或装配阶段"

  # 需求覆盖率特殊处理
  coverage_override:
    condition: "requirements_coverage_rate < 0.7"
    verdict: "needs_revision"
    severity: "critical"
    action: "即使规则审查和格式审查通过，需求覆盖不足仍判定为需要修改"
```

## Retry Policy

Embedded 模式下，审查不通过时的重试策略：

```yaml
retry_policy:
  max_retries: 3

  retry_1:
    strategy: "targeted_rewrite"
    description: "仅针对 critical issues 对应的具体段落进行重写"
    scope: "定向修改（只改有问题的段落，不动其他内容）"

  retry_2:
    strategy: "broader_rewrite"
    description: "放宽约束，对整个章节的问题段落进行更大范围的重写"
    scope: "扩大修改范围，允许调整段落顺序和内容组织"

  retry_3:
    strategy: "relaxed_rewrite"
    description: "进一步放宽约束，降低非关键规则的严格度"
    scope: "降级部分 warning → info，重新审查"

  after_max_retries:
    action: "pause_and_escalate"
    description: |
      暂停自动流程，向用户呈现：
      1. 当前章节内容
      2. 仍未解决的 issues 列表
      3. 三个选项：
         a. 接受当前版本（accept as-is）
         b. 用户手动编辑后继续
         c. 跳过该章节（skip chapter）

  note: "retry 的 issues 列表随每次审查更新，已修复的问题不再出现"
```

## Scoring System

Standalone 模式下的评分体系：

```yaml
scoring:
  overall_formula: |
    overall_score = weighted_average(chapter_scores)
    其中：
    - chapter_score = 0.4 * content_score + 0.3 * format_score + 0.3 * requirements_score
    - 如无需求矩阵：chapter_score = 0.6 * content_score + 0.4 * format_score
    - 权重因子：章节标记为 required 的 1.5x，optional 的 1.0x

  grade_mapping:
    excellent: { range: "90~100", description: "文档质量优秀，可直接交付" }
    good: { range: "75~89", description: "文档质量良好，建议优化部分细节" }
    acceptable: { range: "60~74", description: "文档质量合格，有多处需改进" }
    poor: { range: "0~59", description: "文档质量不达标，需大幅修改" }
```

## Error Handling

```yaml
error_handling:
  document_parse_error:
    condition: "standalone 模式下文档无法解析"
    action: "返回错误信息，建议用户检查文档格式"
    fallback: "尝试转换格式后重新解析（如 pdf → text）"

  business_skill_not_found:
    condition: "指定的 business_skill 不存在"
    action: "返回错误，列出可用的 business skills"
    fallback: "使用通用审查规则（仅基础检查）"

  requirements_matrix_invalid:
    condition: "需求矩阵格式不符合预期"
    action: "跳过需求覆盖维度，在 output 中标注 coverage = null"
    note: "不阻塞其他两个维度的审查"

  chapter_content_empty:
    condition: "某章节内容为空"
    action: "标记为 critical issue，跳过该章节的详细审查"
    suggestion: "请先生成或填充该章节内容"

  template_unavailable:
    condition: "format_template 为 null 或加载失败"
    action: "跳过格式审查维度，在 output 中标注 format_score = null"
    note: "不阻塞规则审查和需求覆盖审查"
```

## Configuration

```yaml
config:
  # 审查参数
  content_pass_threshold: 60        # 规则审查通过分
  format_pass_threshold: 70         # 格式审查通过分
  requirements_pass_threshold: 70   # 需求覆盖通过分
  coverage_minimum: 0.7             # 需求覆盖率最低要求

  # 评分权重（standalone 模式）
  score_weights:
    content: 0.4
    format: 0.3
    requirements: 0.3
  score_weights_no_requirements:    # 无需求矩阵时
    content: 0.6
    format: 0.4

  # 输出配置
  max_issues_per_dimension: 50      # 每维度最多报告 50 个问题
  issue_sort_order: "severity_desc" # 按严重程度降序
  include_info_issues: true         # 是否包含 info 级别问题

  # 重试配置
  max_retries: 3
  retry_cooldown_seconds: 0         # 重试间隔（0 = 立即重试）
```

## Usage Example

### Embedded Mode

```yaml
# document-generator Phase 4 审查"应付管理业务架构"章节
input:
  mode: "embedded"
  chapter_content:
    chapter_name: "应付管理业务架构"
    chapter_id: "3.1"
    sections:
      - title: "业务域总览"
        content: "应付管理涉及供应商管理、采购到付款、费用报销三大子域..."
        source_type: "ai-generated"
      - title: "核心流程清单"
        content: "..."
        source_type: "rewritten"
        tables: [{ type: "process_list", rows: 8 }]
  review_rules:
    - { chapter: "业务架构", dimension: "content", rule: "业务域不少于3个", severity: "critical", source: "static" }
    - { chapter: "*", dimension: "content", rule: "所有术语使用标准名称", severity: "warning", source: "static" }
  terminology_constraints:
    - { term: "应付账款", forbidden: ["应付款", "AP"], context: "正文中统一使用'应付账款'" }
  mapped_requirements:
    - { requirement_id: "R012", description: "支持多币种应付", priority: "高", status: "已确认" }
    - { requirement_id: "R015", description: "应付账龄分析", priority: "中", status: "已确认" }
  format_template: null

output:
  verdict: "needs_revision"
  issues:
    - { dimension: "requirements", severity: "critical", location: "3.1 > 业务域总览",
        description: "需求R012(支持多币种应付)在章节中未被提及",
        suggestion: "在业务域总览或核心流程中增加多币种应付的描述", rule_ref: null }
    - { dimension: "content", severity: "warning", location: "3.1 > 业务域总览",
        description: "使用了非标准术语'AP'",
        suggestion: "替换为'应付账款'", rule_ref: "terminology_check" }
  coverage_report:
    - { requirement_id: "R012", status: "missing", evidence: "", gap_description: "章节中未涉及多币种相关内容" }
    - { requirement_id: "R015", status: "covered", evidence: "核心流程清单中包含'应付账龄分析流程'", gap_description: null }
  stats:
    total_rules_checked: 5
    passed: 3
    critical_issues: 1
    warning_issues: 1
    info_issues: 0
    requirements_total: 2
    requirements_covered: 1
    coverage_rate: 0.5
```

### Standalone Mode

```yaml
# 用户直接审查一份已有蓝图文档
input:
  mode: "standalone"
  document_path: "output/金蝶云星空业务蓝图-v1.0.docx"
  business_skill: "solution-blueprint-skill"
  requirements_matrix_path: "output/需求跟踪矩阵-v1.0.xlsx"
  review_scope: "full"

output:
  overall_score: 78.5
  chapter_results:
    - { chapter_name: "项目概述", chapter_id: "1", verdict: "pass",
        issues: [], dimension_scores: { content: 92, format: 88, requirements: null } }
    - { chapter_name: "业务架构", chapter_id: "3", verdict: "needs_revision",
        issues: [...], dimension_scores: { content: 72, format: 80, requirements: 65 } }
    # ... 其他章节
  requirements_coverage:
    total: 45
    covered: 38
    partial: 4
    missing: 3
    coverage_rate: 0.844
    details: [...]
  summary: "文档整体质量良好，'业务架构'章节存在3条高优先级需求未覆盖，'功能架构'章节的表格格式需要调整。建议优先处理需求覆盖缺口。"
  recommendations:
    - "补充业务架构章节中R012(多币种应付)、R018(自动对账)、R023(供应商评估)的覆盖"
    - "调整功能架构章节中功能清单表格的列宽，避免内容溢出"
    - "统一全文术语，将3处'AP'替换为'应付账款'"
```
