# Review Rules Format and Merge Logic

> This reference is consumed by `document-review-skill` (capability skill). The document-generator delegates review logic to document-review-skill; this file defines the rule format and merge algorithm that document-review-skill implements.

## Rule Sources

Review rules come from three sources, merged in order of precedence:

```
1. Business skill static rules (baseline, rarely change)
   ↓ merge
2. System dynamic rules (admin-configured, project-specific)
   ↓ merge
3. Chapter-level skill validation rules (if chapter has a chapter-level skill)
   ↓
Final merged ruleset per chapter
```

## Rule Format

Each rule is a structured object:

```json
{
  "chapter": "业务架构",
  "dimension": "content",
  "rule": "业务域不少于3个，且每域有核心流程描述",
  "severity": "critical",
  "source": "static"
}
```

**Fields**:
- `chapter`: Which chapter this rule applies to (or `"*"` for all chapters)
- `dimension`: `"content"` (rule check) or `"format"` (visual check) or `"requirements"` (requirements coverage check)
- `rule`: The actual check criterion in natural language
- `severity`: `"critical"` (must pass) / `"warning"` (should pass) / `"info"` (nice to have)
- `source`: `"static"` / `"dynamic"` / `"chapter-skill"` — for traceability

## Merge Logic

Performed by `plan_document` during Phase 2:

1. Start with static rules from business skill (`review_rules_static`)
2. Fetch dynamic rules from system API (`review_rules_dynamic`)
3. For each chapter:
   - Collect rules where `chapter` matches or `chapter == "*"`
   - If same rule exists in both static and dynamic (same chapter + same dimension + similar content), **dynamic wins** (more recent)
   - If chapter has a chapter-level skill, append its `validation_rules`
4. Output: per-chapter merged ruleset

## Global Rules

These apply to ALL chapters regardless of specific rules:

- **Terminology check**: Verify all terms match `terminology_constraints` from business skill
- **Element completeness**: Verify all `document_elements` for this chapter are present in output
- **Source tracing**: Verify every content segment has a source annotation

## Review Execution

Three dimensions run **in parallel** (not sequential):

### Content Review (Rule Check)
- Apply all `dimension: "content"` rules for this chapter
- Apply global rules (terminology, element completeness, source tracing)
- Output: list of issues with severity

### Format Review (Format Check)
- Render chapter content with system template
- Convert rendered output to image
- Check for:
  - Table alignment and cell overflow
  - Page break positioning (no orphaned headers)
  - Header/footer completeness
  - Chart/image reference rendering
  - Font and style consistency
- Output: list of format issues

### Requirements Coverage Review (Requirements Check)
- Read mapped requirements from `notes/requirements-matrix.json` for this chapter
- For each mapped requirement with status "已确认":
  - Check if the requirement is addressed in the chapter content
  - Classify as: covered / partial / missing
  - Record evidence (which section/paragraph addresses the requirement)
- Output: coverage report with per-requirement status

### Verdict Logic

```
IF any critical issue in content OR format OR requirements:
  verdict = "needs revision"
  feed issue list to generate_sections for targeted rewrite

ELIF any warning issue:
  verdict = "needs revision" (but lower priority)

ELSE:
  verdict = "pass"
  proceed to next chapter (or assembly if last chapter)
```

### Retry Policy

- Max **3 retries** per chapter
- After retry 1: targeted rewrite of specific sections
- After retry 2: broader rewrite with relaxed constraints
- After retry 3: **pause and escalate to user** — present the issues and ask for guidance (accept as-is / manual edit / skip chapter)
