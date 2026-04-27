# Document Generation Skills

Enterprise document generation skill suite for AI agents. Based on a two-layer architecture: **generic skills** (how to write) + **business skills** (what to write).

## Architecture

```
document-generator (generic)       → Orchestrates plan-generate-review workflow
solution-blueprint-skill (biz)     → Project-level blueprint (全业务域蓝图)
domain-blueprint-skill (biz)       → Domain-level blueprint (业务域分册蓝图)
process-chapter-skill (chapter)    → Standardized process sub-chapter template
docx / pdf / pptx (format)         → Final file assembly (not included, use existing)
```

## Skills

### document-generator (Generic)
The core orchestrator. Defines the universal 5-phase document generation protocol:
1. **Initialize** — Load business skill, fetch system configs
2. **Plan** — Generate outline, elements, review rules, strategies → user confirms
3. **Generate & Review** — Chapter-by-chapter with 3 strategies (AI-generate / direct-copy / AI-decides), degradation handling, and dual-dimension review (rule check + format check)
4. **Assemble** — JSON intermediate layer → format skill (docx/pdf/pptx)
5. **Archive** — Write metadata to document index

### solution-blueprint-skill (Business — Document Level)
Declarative config for project-level enterprise solution blueprints (项目级业务蓝图). Covers full-scope implementations spanning multiple business domains. Structure: 封面 → 文档控制 → 前言 → 项目概述 → 总体架构规划 → [各业务域详细流程] → 系统配置方案 → 报表与业务单据清单 → 实施路径 → 风险与对策.

### domain-blueprint-skill (Business — Document Level)
Declarative config for domain-level blueprints (业务域分册蓝图). Covers single-domain blueprints with full process detail. Structure: 封面 → 文档控制 → 前言 → 项目概述 → 业务概述与总体蓝图(含基础数据/重点方案) → [各流程分类→流程→场景] → 权限管理 → 客户化开发清单 → 附件.

### process-chapter-skill (Business — Chapter Level)
Unified chapter-level skill for all process sub-chapters. Defines the standardized internal structure: 流程信息卡片 → 业务概述 → 流程图 → 流程说明表 → 关键控制点 → 管理提升点 → 详细解决方案 → 客户化开发清单. Supports two detail levels (standard for project-level, detailed for domain-level). Replaces the former `business-arch-chapter-skill` and `func-arch-chapter-skill`.

## Installation

Copy any skill directory to your agent's skill folder:

```bash
# QoderWork
cp -r document-generator ~/.qoderwork/skills/
cp -r solution-blueprint-skill ~/.qoderwork/skills/
cp -r domain-blueprint-skill ~/.qoderwork/skills/
cp -r process-chapter-skill ~/.qoderwork/skills/
```

## Extending

To support a new document type, create a new business skill following the spec in `document-generator/references/business-skill-spec.md`. The document-generator and format skills require zero changes.

## License

MIT
