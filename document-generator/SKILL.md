---
name: document-generator
description: "Orchestrates enterprise document generation using a 6-phase workflow: initialize → outline confirmation → requirements matrix → content generation & review → assembly → archive. Consumes declarative business skills (WHAT) + capability skills (HOW) to produce structured documents. Use when user asks to generate, write, or create a business document, or says '生成文档', '写文档', '出方案', '写蓝图', '写报告'."
---

# Document Generator

Enterprise document generation orchestrator. This skill defines the universal "how to write a document" protocol; business skills define "what to write"; capability skills provide reusable abilities (retrieval, flowchart, review).

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│               document-generator (编排层 = HOW)                  │
│  Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → Phase 6    │
│  初始化   目录确认   需求矩阵  正文生成&审查  装配     归档       │
└──────┬────────┬────────┬──────────┬──────────┬──────────┬───────┘
       │        │        │          │          │          │
       ▼        ▼        ▼          ▼          ▼          ▼
   business   business  business  capability  format    archive
   skill      skill     skill     skills      skill     index
   (WHAT)     (WHAT)    (WHAT)    (HOW)       (FORMAT)
```

**Four layers**:
- **Orchestration** (this skill): workflow, phases, rules
- **Business skills** (doc-level + chapter-level): outline, elements, review criteria
- **Capability skills** (generic abilities): material-retrieval, flowchart-generation, document-review
- **Format skills** (docx / pdf / pptx): final file assembly

## Prerequisites

Before starting, verify:
1. A **business skill** exists for the requested document type (e.g. `solution-blueprint-skill`)
2. The business skill declares: `workflow`, `outline_template`, `document_elements`, `generation_strategy`, `review_rules_static`, `requirements_matrix` config, and optionally `chapter_skill_refs`
3. **Capability skills** are available: `material-retrieval-skill`, `flowchart-generation-skill`, `document-review-skill`
4. **Format skills** (`docx`, `pdf`, or `pptx`) are available for final assembly

If no business skill exists, inform the user and offer to help create one. See [references/business-skill-spec.md](references/business-skill-spec.md) for the spec.

## Workflow

The full workflow has **6 phases**. Track progress using this checklist:

```
Document Generation Progress:
- [ ] Phase 1: 初始化（加载业务 skill + 获取系统配置）
- [ ] Phase 2: 目录生成 → ★用户确认★
- [ ] Phase 3: 需求跟踪矩阵生成 → ★用户确认★ → 输出独立文档
- [ ] Phase 4: 正文生成 & 审查（基于确认后的目录 + 确认后的需求矩阵，逐章生成）
- [ ] Phase 5: 装配（JSON 中间层 → 格式 skill → 最终文件）
- [ ] Phase 6: 归档（元信息写入文档索引）
```

---

## Phase 1: Initialize

1. Identify the document type from user request
2. Load the matching **document-level business skill**
3. Business skill fetches dynamic configs from system APIs:
   - Document template (cover, headers/footers, styles)
   - Document type config (parsing rules, standard outline format)
   - Dynamic review rules
4. Read `workflow` field from business skill
5. Merge static declarations + dynamic configs into a unified config bundle

**Output**: Unified config bundle ready for Phase 2.

---

## Phase 2: Outline Generation & User Confirmation

**Input**: Unified config bundle + user goal + available materials + project ID/version

**Steps**:
1. Read `outline_template` from business skill → generate document outline (chapters, hierarchy, required/optional)
2. Read `document_elements` → map content components to each chapter
3. Merge static `review_rules_static` (from business skill) + `review_rules_dynamic` (from system) → per-chapter review criteria
4. Read `generation_strategy` presets → default strategy per chapter (AI-generate / direct-copy / AI-decides)
5. Assess available materials against required chapters → produce missing info list

**Output** (persist to `notes/document-plan.md`):
- Document outline with chapter hierarchy and required/optional flags
- Document elements mapping (chapter → required content components)
- Per-chapter review rules (static + dynamic merged)
- Per-chapter generation strategy presets
- Missing info list

**★ User Confirmation Gate ★** (MUST pass before entering Phase 3):
- Confirm or adjust the outline (add/remove/reorder chapters, toggle required↔optional)
- Confirm or override generation strategies per chapter
- Supply missing information

---

## Phase 3: Requirements Tracking Matrix & User Confirmation

**Input**: Confirmed outline + user requirements list (or existing matrix Excel) + available materials

**Requirements Sources** (one of):
- User provides requirements matrix Excel (filled with standard template)
- AI extracts requirements from survey notes, RFP documents, etc.
- User verbally describes requirements, AI structures into list

**Steps**:
1. Parse or receive user's requirements list (input-side fields defined in business skill's `requirements_matrix.input_zone`)
2. Map each requirement to corresponding blueprint chapter and process in the confirmed outline
3. Evaluate coverage status per requirement: 已覆盖 / 部分覆盖 / 未覆盖
4. For uncovered requirements: suggest actions (add chapter / supplement materials / mark out-of-scope)
5. Output as independent requirements tracking matrix document

**Output** (persist as independent document `output/需求跟踪矩阵-v[version].xlsx`):
- Requirements matrix with 3 zones:
  - **Zone A (需求定义区)**: User input fields (requirements description, status, priority, etc.)
  - **Zone B (蓝图映射区)**: AI-generated mapping (blueprint chapter, process ID, coverage status, notes)
  - **Zone C (交付追踪区)**: Project lifecycle tracking (optional, back-filled after assembly)
- Also persist structured data to `notes/requirements-matrix.json` for Phase 4 consumption

**★ User Confirmation Gate ★** (MUST pass before entering Phase 4):
- Confirm mapping relationships in Zone B are correct
- Handle "uncovered" requirements:
  - Supplement materials → map to existing chapter
  - Adjust outline to add new chapter → **loop back to Phase 2** for re-confirmation
  - Mark as "out of scope" → exclude from this blueprint
- Confirm handling of "partially covered" requirements

**Post-confirmation constraints**:
- Phase 4 MUST ensure each chapter covers ALL "confirmed" requirements mapped to it
- Review adds "requirements coverage check" dimension — verifies content addresses mapped requirements
- After assembly (Phase 5), back-fill Zone C delivery tracking columns (design doc version + date)

---

## Phase 4: Content Generation & Review

**Input**: Confirmed outline + confirmed requirements matrix + per-chapter config

Two modes: **full generation** (all chapters sequentially) or **single chapter adjustment**.

### Full Generation Mode

For each chapter in outline order:

```
┌─ Chapter N ─────────────────────────────────────────────────────┐
│  1. Read generation strategy preset                              │
│  2. Read requirements matrix: get requirements mapped to this    │
│     chapter (from notes/requirements-matrix.json)                │
│  3. Call material-retrieval-skill → retrieve materials            │
│  4. Apply degradation strategy if materials insufficient         │
│  5. Generate chapter content (JSON intermediate layer)           │
│     - If process chapter: call flowchart-generation-skill        │
│       for swimlane diagram                                       │
│  6. Call document-review-skill (embedded mode):                  │
│     ├─ Rule check (review rules + terminology + chapter rules)   │
│     ├─ Format check (render → screenshot → layout verify)        │
│     └─ Requirements coverage check (verify all mapped            │
│        requirements are addressed)                               │
│  7. If review fails → feed issues back → targeted rewrite →      │
│     re-review (max 3 retries, then pause for user)               │
│  8. If review passes → persist → next chapter                    │
└─────────────────────────────────────────────────────────────────┘
```

### Single Chapter Adjustment

User requests: "Rewrite chapter X"
→ Run steps 1-8 for chapter X only → update in full document → update archive

### Step Details

#### Step 1: Read Generation Strategy

| Strategy | Behavior |
|----------|----------|
| **AI-generate** | Full retrieval → generation pipeline |
| **Direct-copy** | Retrieve materials → use as-is |
| **AI-decides** | Retrieve materials → AI judges completeness → copy or generate |

#### Step 2: Read Mapped Requirements

Read `notes/requirements-matrix.json` → filter requirements where `mapped_chapter` matches current chapter → use as generation constraints. Each requirement becomes a mandatory content point that MUST be addressed in the generated text.

#### Step 3: Retrieve Materials (via material-retrieval-skill)

Call `material-retrieval-skill` with:
```yaml
input:
  chapter_name: "当前章节名称"
  chapter_elements: ["该章节需要的内容组件列表"]
  requirements: ["映射到该章节的需求列表"]
  search_scope: "项目素材库路径"
output:
  materials: [{ source, content, relevance_score, extraction_type }]
  completeness_assessment: { sufficient / partially_missing / severely_insufficient }
  missing_items: ["缺失的内容组件列表"]
```

If the chapter has a **chapter-level business skill** (via `chapter_skill_refs`), load it for: sub-structure, table specs, writing constraints, validation rules, error warnings.

#### Step 4: Degradation Strategy

| Material Status | Action |
|----------------|--------|
| **Sufficient** | Proceed normally |
| **Partially missing** | Generate available parts normally; mark missing with `[PLACEHOLDER: description]`; add to pending list |
| **Severely insufficient** | Pause this chapter; request user to supply materials; resume after |

#### Step 5: Generate Content (+ flowchart-generation-skill)

- Output as **JSON intermediate layer** (content and format decoupled)
- Read `document_elements` for this chapter → ensure ALL required content components are present
- Read `common_error_warnings` from business skill (doc-level + chapter-level) → actively avoid known mistakes
- Include source tracing: mark each content segment as `direct-quote` / `rewritten` / `ai-generated`
- **For process chapters**: Call `flowchart-generation-skill` to generate swimlane diagram:

```yaml
# flowchart-generation-skill contract
input:
  process_activity_table: "流程说明表 JSON"
  diagram_type: "swimlane"          # swimlane / bpmn / simple-flow
  output_format: "mermaid"          # mermaid / svg / visio-xml
  role_list: ["角色列表"]
output:
  diagram_code: "Mermaid/SVG/Visio 代码"
  diagram_image: "渲染后的图片路径(可选)"
  validation: { roles_match: bool, activities_match: bool, branches_covered: bool }
```

- For long chapters exceeding token limits, see [references/long-content.md](references/long-content.md)

#### Step 6: Review (via document-review-skill, embedded mode)

Call `document-review-skill` in **embedded mode** with three dimensions running **in parallel**:

```yaml
# document-review-skill contract (embedded mode)
input:
  mode: "embedded"
  chapter_content: "章节 JSON 内容"
  review_rules: "该章节审查规则(静态+动态+章节级合并)"
  terminology_constraints: "术语约束"
  mapped_requirements: "映射到该章节的需求列表"
  format_template: "系统模板(用于格式验证)"
output:
  verdict: "pass / needs_revision"
  issues:
    - { dimension: "content/format/requirements", severity: "critical/warning/info", description: "...", suggestion: "..." }
  coverage_report:
    - { requirement_id: "R001", status: "covered/partial/missing", evidence: "..." }
```

**Three review dimensions**:
1. **Rule check**: Apply per-chapter review rules + chapter-level validation rules + global terminology constraints
2. **Format check**: Render content with template → convert to image → verify layout (table alignment, page breaks, headers/footers, chart references)
3. **Requirements coverage check**: Verify each mapped requirement is addressed in the content; report coverage percentage

**On failure**: Feed issue list back to generate step → targeted rewrite of failed parts only → re-review.
**Max retries**: 3 per chapter. After 3 failures → pause and ask user to intervene.

#### Step 7-8: Persist & Continue

Save each completed chapter to `notes/chapters/chapter-N.json`. This enables checkpoint recovery — if generation is interrupted, resume from last completed chapter.

---

## Phase 5: Assemble

After ALL chapters pass review:

1. Collect all chapter JSON files from `notes/chapters/`
2. Merge into complete document structure
3. Determine output format (default: .docx; user can specify .pdf or .pptx)
4. Call the appropriate **format skill**:
   - `.docx` → invoke `docx` skill with system template
   - `.pdf` → invoke `pdf` skill
   - `.pptx` → invoke `pptx` skill
5. **Do NOT implement format logic yourself** — always delegate to format skills
6. **Back-fill requirements matrix**: Update Zone C (交付追踪区) with design document version and date → overwrite `output/需求跟踪矩阵-v[version].xlsx`

**Output**: Final document file (e.g. `output/业务蓝图-v1.0.docx`) + updated requirements matrix

---

## Phase 6: Archive

After successful assembly:

1. Write document metadata to enterprise document index:
   - Title, version, project ID
   - Generation timestamp
   - Chapter count
   - Review verdict summary (how many chapters passed first time vs. needed revisions)
   - Requirements coverage summary (total requirements, covered count, uncovered count)
2. Save archive record to `notes/archive-log.md`

---

## Capability Skill Contracts

### material-retrieval-skill

```yaml
# Called in Phase 4, Step 3
input:
  chapter_name: string        # 当前章节名称
  chapter_elements: string[]  # 该章节需要的内容组件列表
  requirements: string[]      # 映射到该章节的需求列表
  search_scope: string        # 项目素材库路径
  search_strategy: "semantic" # semantic(向量匹配) / keyword / hybrid
output:
  materials:
    - source: string          # 素材来源文件路径
      content: string         # 提取的内容
      relevance_score: float  # 相关度评分 0~1
      extraction_type: string # structured / unstructured / ocr
  completeness_assessment: "sufficient" | "partially_missing" | "severely_insufficient"
  missing_items: string[]     # 缺失的内容组件列表
```

### flowchart-generation-skill

```yaml
# Called in Phase 4, Step 5 (for process chapters only)
input:
  process_activity_table: object  # 流程说明表 JSON
  diagram_type: "swimlane" | "bpmn" | "simple-flow"
  output_format: "mermaid" | "svg" | "visio-xml"
  role_list: string[]             # 角色列表(泳道)
  style_config:                   # 可选样式配置
    theme: string
    direction: "TB" | "LR"
output:
  diagram_code: string            # 渲染代码(Mermaid/SVG等)
  diagram_image: string | null    # 渲染后图片路径(可选)
  validation:
    roles_match: bool             # 角色与流程说明表一致
    activities_match: bool        # 活动节点与流程说明表一致
    branches_covered: bool        # 判断分支完整覆盖
```

### document-review-skill

```yaml
# Two modes:
# 1. Embedded mode — called in Phase 4, Step 6 (per chapter, auto-trigger)
# 2. Standalone mode — user provides existing document for review

# === Embedded Mode ===
input:
  mode: "embedded"
  chapter_content: object         # 章节 JSON 内容
  review_rules: object[]          # 该章节审查规则(合并后)
  terminology_constraints: object[]
  mapped_requirements: object[]   # 映射到该章节的需求列表
  format_template: object         # 系统模板(格式验证用)
output:
  verdict: "pass" | "needs_revision"
  issues:
    - dimension: "content" | "format" | "requirements"
      severity: "critical" | "warning" | "info"
      description: string
      suggestion: string
  coverage_report:
    - requirement_id: string
      status: "covered" | "partial" | "missing"
      evidence: string

# === Standalone Mode ===
input:
  mode: "standalone"
  document_path: string           # 已有文档路径
  business_skill: string          # 业务 skill 名称(用于加载审查规则)
  requirements_matrix_path: string | null  # 需求矩阵路径(可选)
output:
  overall_score: float            # 总评分 0~100
  chapter_results:
    - chapter_name: string
      verdict: "pass" | "needs_revision"
      issues: [...]               # 同 embedded mode
  requirements_coverage:
    total: int
    covered: int
    partial: int
    missing: int
    details: [...]
  summary: string                 # 审查总结
  recommendations: string[]       # 修改建议列表
```

---

## File Organization

```
notes/
├── document-plan.md              # Phase 2 output (outline, elements, rules, strategies)
├── requirements-matrix.json      # Phase 3 output (structured data for Phase 4)
├── chapters/
│   ├── chapter-1.json            # Each chapter's JSON intermediate content
│   ├── chapter-2.json
│   └── ...
├── archive-log.md                # Archive metadata
output/
├── 需求跟踪矩阵-v[version].xlsx  # Phase 3 independent deliverable
└── [document-title]-v[version].[ext]  # Final assembled document
```

---

## Quick Decision Guide

```
User says "generate document" / "写蓝图"
  → Do I have a business skill for this type?
     YES → Load it → Start Phase 1
     NO  → Tell user, offer to create one

User says "adjust chapter X"
  → Is there an existing document?
     YES → Single chapter adjustment mode (Phase 4 only)
     NO  → Start full generation first

User says "change output to PDF"
  → Re-run Phase 5 only (assemble with pdf skill)

User says "add a new chapter"
  → Re-run Phase 2 (re-plan with updated outline)
  → Then generate only the new chapter (single chapter mode in Phase 4)

User says "review this document" / "审查这份文档"
  → Call document-review-skill in standalone mode
  → Load business skill for review rules
  → Output review report

User says "update requirements matrix"
  → Re-run Phase 3 → if outline changes needed → loop back to Phase 2
```

---

## Additional References

- [references/business-skill-spec.md](references/business-skill-spec.md) — How to write a business skill (doc-level and chapter-level)
- [references/long-content.md](references/long-content.md) — Chunked generation for long chapters (summary-for-next, checkpoints)
- [references/review-rules.md](references/review-rules.md) — Detailed review rule format and merge logic (used by document-review-skill)
