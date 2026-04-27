# Document Generation Skills

Enterprise document generation skill suite for AI agents. Based on a two-layer architecture: **generic skills** (how to write) + **business skills** (what to write).

## Architecture

```
document-generator (generic)     → Orchestrates plan-generate-review workflow
solution-blueprint-skill (biz)   → Declares blueprint document structure & rules  
business-arch-chapter-skill (biz)→ Declares business architecture chapter specs
func-arch-chapter-skill (biz)    → Declares functional architecture chapter specs
docx / pdf / pptx (format)       → Final file assembly (not included, use existing)
```

## Skills

### document-generator (Generic)
The core orchestrator. Defines the universal 5-phase document generation protocol:
1. **Initialize** — Load business skill, fetch system configs
2. **Plan** — Generate outline, elements, review rules, strategies → user confirms
3. **Generate & Review** — Chapter-by-chapter with 3 strategies (AI-generate / direct-copy / AI-decides), degradation handling, and dual-dimension review (rule check + format check)
4. **Assemble** — JSON intermediate layer → format skill (docx/pdf/pptx)
5. **Archive** — Write metadata to document index

### solution-blueprint-skill (Business)
Declarative config for enterprise solution blueprints (业务蓝图). Contains: 8-chapter outline template, document elements per chapter, generation strategy presets, static review rules, terminology constraints, and common error warnings.

### business-arch-chapter-skill (Chapter-level Business)
Declares sub-structure, table specs (业务域说明表), writing constraints, and validation rules for Business Architecture (业务架构) chapters.

### func-arch-chapter-skill (Chapter-level Business)
Declares sub-structure, table specs (产品需求矩阵表, 功能清单表), writing constraints, and validation rules for Functional Architecture (功能架构) chapters.

## Installation

Copy any skill directory to your agent's skill folder:

```bash
# QoderWork
cp -r document-generator ~/.qoderwork/skills/
cp -r solution-blueprint-skill ~/.qoderwork/skills/
cp -r business-arch-chapter-skill ~/.qoderwork/skills/
cp -r func-arch-chapter-skill ~/.qoderwork/skills/
```

## Extending

To support a new document type, create a new business skill following the spec in `document-generator/references/business-skill-spec.md`. The document-generator and format skills require zero changes.

## License

MIT
