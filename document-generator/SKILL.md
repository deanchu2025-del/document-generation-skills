---
name: document-generator
description: "Orchestrates enterprise document generation using a plan-generate-review workflow. Consumes declarative business skills to produce structured documents (blueprints, PRDs, proposals, etc.). Use when user asks to generate, write, or create a business document, or says '生成文档', '写文档', '出方案', '写蓝图', '写报告'."
---

# Document Generator

Enterprise document generation orchestrator. This skill defines the universal "how to write a document" protocol; business skills define "what to write".

## Architecture Overview

```
document-generator (this skill)    = HOW (workflow, phases, rules)
business skill (e.g. blueprint)    = WHAT (outline, elements, review criteria)
format skill (docx / pdf / pptx)   = FORMAT (final file assembly)
```

## Prerequisites

Before starting, verify:
1. A **business skill** exists for the requested document type (e.g. `solution_blueprint_skill`)
2. The business skill declares: `workflow`, `outline_template`, `document_elements`, `generation_strategy`, `review_rules_static` (and fetches `review_rules_dynamic` at runtime), and optionally `chapter_skill_refs`
3. Format skills (`docx`, `pdf`, or `pptx`) are available for final assembly

If no business skill exists, inform the user and offer to help create one. See [references/business-skill-spec.md](references/business-skill-spec.md) for the spec.

## Workflow

The full workflow has 5 phases. Track progress using this checklist:

```
Document Generation Progress:
- [ ] Phase 1: Initialize (load business skill + fetch system configs)
- [ ] Phase 2: Plan (produce outline, elements, review rules, strategies)
- [ ] Phase 3: Generate & Review loop (chapter by chapter)
- [ ] Phase 4: Assemble (JSON intermediate → final file via format skill)
- [ ] Phase 5: Archive (write metadata to document index)
```

---

## Phase 1: Initialize

1. Identify the document type from user request
2. Load the matching **document-level business skill**
3. Business skill fetches dynamic configs from system APIs:
   - Document template (cover, headers/footers, styles)
   - Document type config (parsing rules, standard outline format)
   - Dynamic review rules
4. Read `workflow` field from business skill (typically: plan → generate → review)
5. Merge static declarations + dynamic configs into a unified config bundle

**Output**: Unified config bundle ready for Phase 2.

---

## Phase 2: Plan (plan_document)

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

**User confirmation required before proceeding**:
- Confirm or adjust the outline (add/remove/reorder chapters)
- Confirm or override generation strategies per chapter
- Supply missing information

---

## Phase 3: Generate & Review Loop (generate_sections ↔ review_document)

Two modes: **full generation** (all chapters sequentially) or **single chapter adjustment**.

### Full Generation Mode

For each chapter in outline order:

```
┌─ Chapter N ──────────────────────────────────────┐
│  1. Read generation strategy preset               │
│  2. Retrieve materials (semantic search)           │
│  3. Apply degradation strategy if materials lack   │
│  4. Generate chapter content (JSON intermediate)   │
│  5. Auto-trigger review                           │
│  6. If review fails → rewrite → re-review         │
│  7. If review passes → persist → next chapter      │
└──────────────────────────────────────────────────┘
```

### Single Chapter Adjustment

User requests: "Rewrite chapter X"
→ Run steps 1-7 for chapter X only → update in full document → update archive

### Step Details

#### Step 1: Read Generation Strategy

| Strategy | Behavior |
|----------|----------|
| **AI-generate** | Full retrieval → generation pipeline |
| **Direct-copy** | Retrieve materials → use as-is |
| **AI-decides** | Retrieve materials → AI judges completeness → copy or generate |

#### Step 2: Retrieve Materials

- Use **semantic search** (vector matching) as primary retrieval method
- For unstructured sources (PDF/DOC/scanned), run structured extraction first (e.g. MinerU), then search
- If the chapter has a **chapter-level business skill** (via `chapter_skill_refs`), load it for: sub-structure, table specs, writing constraints, validation rules, error warnings

#### Step 3: Degradation Strategy

| Material Status | Action |
|----------------|--------|
| **Sufficient** | Proceed normally |
| **Partially missing** | Generate available parts normally; mark missing parts with `[PLACEHOLDER: description]`; add to pending confirmation list |
| **Severely insufficient** | Pause this chapter; request user to supply materials; resume after user provides them |

#### Step 4: Generate Content

- Output as **JSON intermediate layer** (content and format decoupled)
- Read `document_elements` for this chapter → ensure ALL required content components are present
- Read `common_error_warnings` from business skill (doc-level + chapter-level) → actively avoid known mistakes
- Include source tracing: mark each content segment as `direct-quote` / `rewritten` / `ai-generated`
- For long chapters exceeding token limits, see [references/long-content.md](references/long-content.md)

#### Step 5-6: Review

Review runs **two dimensions in parallel**:

**Rule check**: Apply per-chapter review rules + chapter-level validation rules (if any) + global terminology constraints
- Check content completeness, accuracy, compliance

**Format check**: Render content with template → convert to image → verify layout
- Check: table alignment, page breaks, headers/footers, chart references

Both dimensions produce independent results. If **either** fails → overall verdict = "needs revision".

**Review output**:
- Verdict: pass / needs revision
- Issue list: each issue has type (content / format), severity, description
- Auto-fix suggestions

**On failure**: Feed issue list back to generate step → targeted rewrite of failed parts only → re-review.

**Max retries**: 3 per chapter. After 3 failures → pause and ask user to intervene.

#### Step 7: Persist

Save each completed chapter to `notes/chapters/chapter-N.json`. This enables checkpoint recovery — if generation is interrupted, resume from last completed chapter.

---

## Phase 4: Assemble

After ALL chapters pass review:

1. Collect all chapter JSON files from `notes/chapters/`
2. Merge into complete document structure
3. Determine output format (default: .docx; user can specify .pdf or .pptx)
4. Call the appropriate **format skill**:
   - `.docx` → invoke `docx` skill with system template
   - `.pdf` → invoke `pdf` skill
   - `.pptx` → invoke `pptx` skill
5. **Do NOT implement format logic yourself** — always delegate to format skills

**Output**: Final document file (e.g. `output/业务蓝图-v1.0.docx`)

---

## Phase 5: Archive

After successful assembly:

1. Write document metadata to enterprise document index:
   - Title, version, project ID
   - Generation timestamp
   - Chapter count
   - Review verdict summary (how many chapters passed first time vs. needed revisions)
2. Save archive record to `notes/archive-log.md`

---

## File Organization

```
notes/
├── document-plan.md              # Phase 2 output (outline, elements, rules, strategies)
├── chapters/
│   ├── chapter-1.json            # Each chapter's JSON intermediate content
│   ├── chapter-2.json
│   └── ...
├── archive-log.md                # Archive metadata
output/
└── [document-title]-v[version].[ext]  # Final assembled document
```

---

## Quick Decision Guide

```
User says "generate document"
  → Do I have a business skill for this type?
     YES → Load it → Start Phase 1
     NO  → Tell user, offer to create one

User says "adjust chapter X"
  → Is there an existing document?
     YES → Single chapter adjustment mode
     NO  → Start full generation first

User says "change output to PDF"
  → Re-run Phase 4 only (assemble with pdf skill)

User says "add a new chapter"
  → Re-run Phase 2 (re-plan with updated outline)
  → Then generate only the new chapter (single chapter mode)
```

---

## Additional References

- [references/business-skill-spec.md](references/business-skill-spec.md) — How to write a business skill (doc-level and chapter-level)
- [references/long-content.md](references/long-content.md) — Chunked generation for long chapters (summary-for-next, checkpoints)
- [references/review-rules.md](references/review-rules.md) — Detailed review rule format and merge logic
