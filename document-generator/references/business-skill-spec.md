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
| `chapter_skill_refs` | Mapping of chapters to chapter-level skills (e.g. {"[流程M]": "process-chapter-skill"}) |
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

## Example A: Project-Level Blueprint (solution-blueprint-skill)

Covers full-scope implementations spanning multiple business domains.

```yaml
document_type: "项目级业务蓝图"
workflow: ["plan", "generate", "review"]

outline_template:
  - { name: "封面", level: 0, required: true, type: "cover" }
  - { name: "文档控制", level: 0, required: true, type: "control" }
  - { name: "前言", level: 1, required: true }        # 文档目的/读者/说明/名词解释/流程图图例说明
  - { name: "项目概述", level: 1, required: true }     # 项目背景/目标和价值/组织范围/实施范围
  - { name: "总体架构规划", level: 1, required: true } # 应用架构/业务架构/技术架构/集成架构/流程清单
  - name: "[业务域N] 业务流程"                          # 动态展开，每域一个一级章节
    level: 1
    dynamic: true
    repeat_per: "business_domain"
    children:
      - { name: "[业务域N] 业务蓝图概览", level: 2 }
      - { name: "[流程M]", level: 2, dynamic: true, chapter_skill: "process-chapter-skill" }
  - { name: "系统配置方案", level: 1, required: false }  # 编码定义方案/系统配置清单
  - { name: "报表与业务单据清单", level: 1, required: false }
  - { name: "实施路径", level: 1, required: true }
  - { name: "风险与对策", level: 1, required: false }

document_elements:
  封面: ["客户名称", "项目名称", "文档标题", "编写方", "日期"]
  文档控制: ["版本更新记录表", "分发人员表", "签字确认表"]
  前言: ["文档目的", "文档读者", "名词解释", "流程图图例表"]
  项目概述: ["项目背景", "建设目标", "组织范围表", "实施范围表"]
  总体架构规划: ["应用架构图", "技术架构图", "流程清单总表"]
  "[流程M]": "→ process-chapter-skill (流程信息卡片+流程图+流程说明表+关键控制点+管理提升点)"
  系统配置方案: ["编码定义表", "系统配置清单表"]
  报表与业务单据清单: ["业务单据清单表", "报表清单表"]
  实施路径: ["里程碑计划表"]

generation_strategy:
  封面: direct-copy
  文档控制: direct-copy
  前言: ai-generate
  项目概述: ai-decides
  总体架构规划: ai-decides
  "[业务域N] 业务流程": ai-generate
  系统配置方案: direct-copy
  报表与业务单据清单: direct-copy
  实施路径: ai-generate
  风险与对策: ai-generate

chapter_skill_refs:
  "[流程M]": process-chapter-skill

terminology_constraints:
  - { use: "业务域", not: "业务模块" }
  - { use: "流程编号", not: "流程代码" }
  - { use: "客户化开发", not: "定制开发" }
```

## Example B: Domain-Level Blueprint (domain-blueprint-skill)

Covers a single business domain with full process detail.

```yaml
document_type: "业务域分册蓝图"
workflow: ["plan", "generate", "review"]

outline_template:
  - { name: "封面", level: 0, required: true, type: "cover" }
  - { name: "文档控制", level: 0, required: true, type: "control" }
  - { name: "前言", level: 1, required: true }
  - { name: "项目概述", level: 1, required: true }     # 含术语解释/流程图说明
  - name: "[业务域] 业务概述与总体蓝图"
    level: 1
    required: true
    children:
      - { name: "业务概述", level: 2 }
      - { name: "业务架构图 + 流程清单", level: 2 }
      - { name: "岗位列表与职责说明", level: 2, required: false }
      - { name: "基础数据设计", level: 2, required: false }
      - { name: "重点解决方案设计", level: 2, required: false }
  - name: "[流程分类M]"                                  # 动态展开，每个流程分类一个一级章节
    level: 1
    dynamic: true
    repeat_per: "process_category"
    children:
      - name: "[流程N] → [场景V]"
        level: 2
        dynamic: true
        chapter_skill: "process-chapter-skill"            # 详细级别 (detailed)
  - { name: "权限管理", level: 1, required: false }
  - { name: "客户化开发清单", level: 1, required: false } # 汇总表
  - { name: "附件", level: 1, required: false }

chapter_skill_refs:
  "[场景V]": process-chapter-skill
```

## Example C: Chapter-Level Skill (process-chapter-skill)

Shows how a chapter-level skill declares the internal structure of each process sub-chapter.

```yaml
chapter_type: "流程子章节"

sub_structure:
  - { name: "流程信息卡片", required_in: [standard, detailed] }
  - { name: "业务概述", required_in: [detailed], optional_in: [standard] }
  - { name: "流程图", required_in: [standard, detailed] }
  - { name: "流程说明表", required_in: [standard, detailed] }
  - { name: "关键控制点", required_in: [detailed], optional_in: [standard] }
  - { name: "管理提升点", required_in: [detailed], optional_in: [standard] }
  - { name: "详细解决方案", required_in: [detailed] }
  - { name: "客户化开发清单", required_in: [detailed], optional_in: [standard] }

table_specs:
  流程信息卡片: [流程编号, 流程名称, 流程概述, 适用范围, 相关流程]
  流程说明表: [编号, 活动名称, 活动描述, 角色, 输入, 输出]
  关键控制点表: [活动编号, 关键控制点, 检查内容, 责任人]
  管理提升点表: [序号, 分类, 管理提升点]
  客户化开发清单: [序号, 需求名称, 需求概述, 优先级]

validation_rules:
  - "流程编号须符合父文档 process_coding 规则"
  - "流程说明表活动数量须与流程图中的活动节点一致"
  - "关键控制点引用的活动编号须在流程说明表中存在"
```
