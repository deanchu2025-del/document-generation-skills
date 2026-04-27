# Business Skill Specification

Business skills are **purely declarative** — they contain no generation logic, no prompts, no model calls. They define WHAT to write; the `document-generator` skill handles HOW.

## Two Levels

### Document-Level Business Skill

One per document type. Contains the full blueprint for that document type.

**Required fields**:

| Field | Description | Source |
|-------|-------------|--------|
| `document_type` | Type identifier (e.g. "业务蓝图") | Static |
| `workflow` | Orchestration sequence (e.g. ["plan", "generate", "review"]) | Static |
| `outline_template` | Standard chapter outline with hierarchy, order, required/optional flags | Static |
| `document_elements` | Per-chapter content component requirements (e.g. "功能架构" → ["产品需求矩阵表", "功能清单表"]) | Static |
| `generation_strategy` | Per-chapter preset: "ai-generate" / "direct-copy" / "ai-decides" | Static |
| `review_rules_static` | Per-chapter baseline review criteria (structural, rarely changing) | Static |
| `review_rules_dynamic` | Fetched at runtime from system API (project-specific, admin-configured) | Runtime |
| `system_template` | Document template (cover, headers, styles) fetched from system template center | Runtime |
| `doc_type_config` | Parsing rules and standard outline format fetched from system | Runtime |

**Optional fields**:

| Field | Description |
|-------|-------------|
| `chapter_skill_refs` | Mapping of chapters to chapter-level skills (e.g. {"业务架构": "business_arch_chapter_skill"}) |
| `terminology_constraints` | Global terminology rules (e.g. use "业务域" not "业务模块") |
| `common_error_warnings` | Known mistakes to avoid (global, cross-chapter level) |
| `reference_examples` | Exemplary document snippets for style reference |

### Chapter-Level Business Skill

Only created when a chapter's rules are too complex for the document-level skill, or when the chapter structure is reused across multiple document types.

**Fields**:

| Field | Description |
|-------|-------------|
| `chapter_type` | Chapter type identifier |
| `sub_structure` | Internal sub-sections this chapter should contain |
| `table_specs` | Required tables with column definitions |
| `writing_constraints` | Chapter-specific writing rules |
| `validation_rules` | Chapter-specific review criteria (supplements doc-level rules) |
| `common_error_warnings` | Chapter-specific known mistakes (should NOT duplicate doc-level warnings) |
| `reference_examples` | Exemplary chapter snippets |

## Design Principles

1. **Static vs Dynamic**: Rarely-changing rules go in the skill file (static). Project-specific or admin-configurable rules are fetched at runtime (dynamic). The `document-generator` merges both transparently.

2. **No duplication between levels**: Document-level `common_error_warnings` contain only cross-chapter concerns. Chapter-level contains only that chapter's specific concerns.

3. **Default only document-level**: Only create chapter-level skills when complexity or reuse justifies it. Most documents only need a document-level skill.

4. **Extending**: To support a new document type, create a new document-level business skill. The `document-generator` and format skills require zero changes.

## Example: Solution Blueprint

```yaml
document_type: "业务蓝图"
workflow: ["plan", "generate", "review"]

outline_template:
  - { name: "项目概述", level: 1, required: true }
  - { name: "现状分析", level: 1, required: true }
  - { name: "业务架构", level: 1, required: true }
  - { name: "功能架构", level: 1, required: true }
  - { name: "系统集成方案", level: 1, required: false }
  - { name: "数据迁移方案", level: 1, required: false }
  - { name: "实施路径", level: 1, required: true }
  - { name: "风险与对策", level: 1, required: true }

document_elements:
  项目概述: ["项目背景表"]
  现状分析: ["现状痛点表", "现有系统清单"]
  业务架构: ["业务域说明表", "核心业务流程图"]
  功能架构: ["产品需求矩阵表", "功能清单表"]
  系统集成方案: ["接口清单表"]
  数据迁移方案: ["数据迁移对照表"]
  实施路径: ["里程碑计划表"]
  风险与对策: ["风险登记表"]

generation_strategy:
  项目概述: ai-generate
  现状分析: direct-copy
  业务架构: ai-generate
  功能架构: ai-generate
  系统集成方案: ai-decides
  数据迁移方案: ai-decides
  实施路径: ai-generate
  风险与对策: ai-generate

review_rules_static:
  项目概述: "须明确项目目标和范围"
  业务架构: "业务域不少于3个，且每域有核心流程"
  功能架构: "功能清单须覆盖所有业务域，最高优先级功能有详细说明"
  实施路径: "须覆盖业务架构中所有业务域"
  风险与对策: "风险项不少于3项"

chapter_skill_refs:
  业务架构: business_arch_chapter_skill
  功能架构: func_arch_chapter_skill

terminology_constraints:
  - { use: "业务域", not: "业务模块" }
  - { use: "应用场景", not: "使用场景" }

common_error_warnings:
  - "不要把'现有系统清单'和'现状痛点'混在同一张表中"
  - "实施路径的里程碑不能和业务架构的业务域脱节"
  - "选填章节如果纳入则必须和必填章节同等质量要求"
```
