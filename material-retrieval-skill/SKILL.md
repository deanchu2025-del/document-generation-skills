---
name: material-retrieval-skill
description: "Generic capability skill for intelligent material retrieval. Performs semantic search, unstructured document parsing, completeness assessment, and result ranking. Called by document-generator in Phase 4 Step 3. Can also be used standalone for material discovery. Use when generating documents, searching project materials, or assessing material coverage."
---

# Material Retrieval Skill

通用能力 skill —— 智能素材检索。负责从项目素材库中检索、解析、评估与当前章节相关的素材，为正文生成提供输入材料。

本 skill 是无状态的检索服务，不绑定任何文档类型，任何业务 skill 的生成流程都可以调用。

## Positioning

```
document-generator (Phase 4, Step 3)
  └─ calls material-retrieval-skill (this)
       ├─ 输入：章节名称 + 内容组件 + 需求列表 + 素材库路径
       └─ 输出：素材列表 + 完整度评估 + 缺失清单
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
  search_scope: string          # 项目素材库根路径
  search_strategy: string       # 检索策略: semantic / keyword / hybrid（默认 hybrid）
  filters:                      # 可选过滤条件
    file_types: string[]        # 限定文件类型，如 ["pdf", "docx", "xlsx", "pptx", "md"]
    date_range:                 # 限定时间范围
      from: string              # ISO 日期
      to: string
    keywords: string[]          # 额外关键词（补充语义检索）
```

### Output

```yaml
output:
  materials:                    # 检索到的素材列表，按 relevance_score 降序排列
    - source: string            # 素材来源文件路径
      page_or_section: string   # 具体页码或章节位置（如 "p.12" 或 "第3章第2节"）
      content: string           # 提取的内容片段
      relevance_score: float    # 相关度评分 0~1
      extraction_type: string   # structured / unstructured / ocr / table / image
      matched_element: string   # 匹配到的内容组件名称（如"流程说明表"）
      matched_requirement: string | null  # 匹配到的需求描述（如有）

  completeness_assessment: string  # sufficient / partially_missing / severely_insufficient
  completeness_detail:
    total_elements: int         # 需要的内容组件总数
    covered_elements: int       # 有素材覆盖的组件数
    coverage_ratio: float       # 覆盖率 0~1
  missing_items: string[]       # 缺失的内容组件列表（如 ["关键控制点", "管理提升点"]）
  suggestions: string[]         # 对缺失项的建议（如"建议补充采购审批相关的调研纪要"）
```

## Retrieval Pipeline

素材检索分4步执行：

```
┌─ Step 1: 素材发现 ──────────────────────────────────────────────┐
│  扫描 search_scope 目录，建立文件清单                              │
│  按 filters 过滤（文件类型、时间范围）                              │
│  输出：候选文件列表                                               │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Step 2: 文档解析 ──────────────────────────────────────────────┐
│  对每个候选文件执行结构化解析：                                     │
│  ├─ PDF/扫描件 → OCR + 结构化提取（MinerU / marker 等）           │
│  ├─ DOCX → 段落/表格/标题层级解析                                 │
│  ├─ XLSX → 表头识别 + 数据区域提取                                │
│  ├─ PPTX → 逐页文本 + 图片描述提取                                │
│  └─ MD/TXT → 直接读取                                           │
│  输出：结构化内容块列表（每块带来源定位信息）                        │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Step 3: 语义匹配 ──────────────────────────────────────────────┐
│  构建检索查询：                                                    │
│  ├─ 主查询：chapter_name + chapter_elements 拼接                  │
│  ├─ 需求查询：requirements 列表逐条作为子查询                      │
│  ├─ 关键词查询：filters.keywords（如有）                           │
│                                                                   │
│  检索策略：                                                        │
│  ├─ semantic：向量嵌入 → 余弦相似度匹配                           │
│  ├─ keyword：BM25 关键词匹配                                      │
│  └─ hybrid（默认）：semantic + keyword 加权融合                    │
│       权重：semantic 0.7 + keyword 0.3                            │
│                                                                   │
│  对每个内容块计算 relevance_score                                  │
│  输出：带评分的匹配结果列表                                        │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─ Step 4: 完整度评估 ────────────────────────────────────────────┐
│  将匹配结果按 chapter_elements 分组：                              │
│  ├─ 每个 element 是否有 relevance_score ≥ 阈值的匹配结果          │
│  ├─ 阈值：0.6（可配置）                                           │
│                                                                   │
│  评估逻辑：                                                        │
│  ├─ coverage_ratio ≥ 0.8 → sufficient                             │
│  ├─ 0.4 ≤ coverage_ratio < 0.8 → partially_missing               │
│  └─ coverage_ratio < 0.4 → severely_insufficient                  │
│                                                                   │
│  生成 missing_items 列表和 suggestions                            │
│  输出：completeness_assessment + missing_items + suggestions      │
└─────────────────────────────────────────────────────────────────┘
```

## Document Parsing Strategies

不同文件类型的解析策略：

```yaml
parsing_strategies:
  pdf:
    - method: "structured_extraction"
      tool: "MinerU / marker / PyMuPDF"
      description: "提取文本、表格、图片，保留布局信息"
    - fallback: "ocr"
      tool: "PaddleOCR / Tesseract"
      condition: "当 PDF 为扫描件（文本层为空）时启用"

  docx:
    - method: "paragraph_table_parse"
      tool: "python-docx"
      description: "按段落和表格提取，保留标题层级和样式信息"

  xlsx:
    - method: "sheet_parse"
      tool: "openpyxl"
      description: "识别表头行，按数据区域提取，保留合并单元格信息"

  pptx:
    - method: "slide_parse"
      tool: "python-pptx"
      description: "逐页提取文本框内容和备注，图片生成描述"

  md_txt:
    - method: "direct_read"
      description: "按标题分块，直接读取"

  image:
    - method: "ocr_plus_description"
      tool: "OCR + 多模态模型"
      description: "OCR提取文字 + 多模态模型生成图片内容描述"
```

## Relevance Scoring

```yaml
scoring:
  # 主评分：语义相似度
  semantic_score:
    method: "cosine_similarity"
    embedding_model: "项目配置的嵌入模型"
    weight: 0.7

  # 辅助评分：关键词匹配
  keyword_score:
    method: "BM25"
    weight: 0.3

  # 加分项
  bonus:
    - condition: "素材标题包含章节名称关键词"
      bonus: 0.1
    - condition: "素材来源为调研纪要且包含需求关键词"
      bonus: 0.05
    - condition: "素材为同项目历史版本蓝图"
      bonus: 0.1

  # 最终得分
  final_score: "min(1.0, semantic_score * 0.7 + keyword_score * 0.3 + bonus)"

  # 过滤阈值
  min_threshold: 0.3           # 低于此分数的结果直接丢弃
  element_match_threshold: 0.6 # 用于完整度评估的匹配阈值
```

## Result Ranking & Dedup

```yaml
ranking:
  # 排序规则：先按 matched_element 分组，组内按 relevance_score 降序
  primary_sort: "matched_element"
  secondary_sort: "relevance_score DESC"

  # 去重规则
  dedup:
    - "同一文件的同一段落只保留最高分的匹配"
    - "内容相似度 > 0.95 的不同来源素材，保留分数最高的一条，其余标记为 duplicate"

  # 数量限制
  max_results_per_element: 5   # 每个内容组件最多返回5条素材
  max_total_results: 30        # 单次调用最多返回30条素材
```

## Completeness Assessment Logic

```yaml
assessment_logic:
  # Step 1: 按 chapter_elements 逐项检查
  for_each_element:
    - "检查是否有 relevance_score ≥ element_match_threshold 的匹配结果"
    - "如有 → covered_elements += 1"
    - "如无 → 加入 missing_items"

  # Step 2: 计算覆盖率
  coverage_ratio: "covered_elements / total_elements"

  # Step 3: 判定等级
  thresholds:
    sufficient: "coverage_ratio >= 0.8"
    partially_missing: "0.4 <= coverage_ratio < 0.8"
    severely_insufficient: "coverage_ratio < 0.4"

  # Step 4: 生成建议
  suggestion_templates:
    missing_element: "建议补充与「{element_name}」相关的素材文档"
    low_score_element: "找到了与「{element_name}」相关的素材，但匹配度较低（{score}），建议提供更直接的参考文档"
    missing_requirement: "需求「{requirement}」未找到相关素材，建议补充对应的调研纪要或需求说明"
```

## Configuration

可由 document-generator 或用户在调用时覆盖的配置项：

```yaml
config:
  # 检索参数
  search_strategy: "hybrid"         # semantic / keyword / hybrid
  semantic_weight: 0.7              # hybrid 模式下语义检索权重
  keyword_weight: 0.3               # hybrid 模式下关键词检索权重
  min_threshold: 0.3                # 最低相关度阈值
  element_match_threshold: 0.6      # 完整度评估阈值

  # 解析参数
  ocr_enabled: true                 # 是否启用 OCR（扫描件）
  image_description_enabled: true   # 是否为图片生成描述
  max_content_length: 2000          # 单条素材内容最大字符数（超出截断并标注）

  # 结果参数
  max_results_per_element: 5
  max_total_results: 30

  # 缓存
  cache_enabled: true               # 是否缓存解析结果（同一文件多次检索时复用）
  cache_ttl: 3600                   # 缓存有效期（秒）
```

## Usage Examples

### Example 1: document-generator Phase 4 调用

```yaml
# document-generator 为"采购应付及付款流程"章节检索素材
input:
  chapter_name: "采购应付及付款流程"
  chapter_elements: ["流程信息卡片", "流程图", "流程说明表", "关键控制点", "管理提升点"]
  requirements: ["支持多币种应付入账", "需要与银企直联对接付款"]
  search_scope: "/projects/kingdee-v10/materials"
  search_strategy: "hybrid"

output:
  materials:
    - source: "/projects/kingdee-v10/materials/调研纪要-财务模块-0415.docx"
      page_or_section: "第3节 应付管理"
      content: "采购入库后，系统自动生成应付单..."
      relevance_score: 0.92
      extraction_type: "structured"
      matched_element: "流程说明表"
      matched_requirement: "支持多币种应付入账"
    - source: "/projects/kingdee-v10/materials/现有流程图-AP.pdf"
      page_or_section: "p.5"
      content: "[流程图：采购到付款全流程泳道图]"
      relevance_score: 0.88
      extraction_type: "ocr"
      matched_element: "流程图"
      matched_requirement: null
    # ... more results

  completeness_assessment: "partially_missing"
  completeness_detail:
    total_elements: 5
    covered_elements: 3
    coverage_ratio: 0.6
  missing_items: ["关键控制点", "管理提升点"]
  suggestions:
    - "建议补充与「关键控制点」相关的素材文档，如内控制度文件或审计报告"
    - "建议补充与「管理提升点」相关的素材文档，如现状痛点分析报告"
```

### Example 2: 独立调用（素材盘点）

```yaml
# 用户想在开始生成前先了解素材覆盖情况
input:
  chapter_name: "全部章节"
  chapter_elements: ["项目背景", "组织范围", "应用架构图", "流程清单", "流程图", "流程说明表"]
  requirements: []
  search_scope: "/projects/kingdee-v10/materials"
  search_strategy: "semantic"

# 返回整体素材覆盖情况，帮助用户决定是否需要补充素材后再开始生成
```

## Error Handling

```yaml
error_handling:
  file_access_error:
    action: "跳过该文件，记录警告日志"
    output: "在 suggestions 中提示用户检查文件权限"

  parse_error:
    action: "尝试 fallback 解析方法；如全部失败则跳过"
    output: "在 suggestions 中提示该文件解析失败"

  empty_scope:
    action: "返回 severely_insufficient"
    output: "missing_items 列出全部 chapter_elements，suggestions 提示用户提供素材"

  timeout:
    action: "返回已完成的部分结果"
    output: "标注为 partial_result，suggestions 中说明超时原因"
```
