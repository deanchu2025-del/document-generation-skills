---
name: solution-blueprint-skill
description: "Declarative business skill for enterprise solution blueprint (业务蓝图) documents. Defines outline template, document elements, generation strategies, review rules, and terminology constraints. Consumed by document-generator skill. Use when generating solution blueprints, IT planning documents, or enterprise architecture deliverables."
---

# Solution Blueprint Business Skill

This is a **document-level business skill** for generating enterprise solution blueprints (业务蓝图). It is purely declarative — no generation logic, no prompts, no model calls.

This skill is consumed by the `document-generator` skill. See [document-generator](../document-generator/SKILL.md) for the orchestration protocol.

## Workflow

```yaml
workflow: ["plan", "generate", "review"]
```

## Runtime Fetches

Before passing configs to document-generator, fetch from system APIs:

| Config | API | Purpose |
|--------|-----|---------|
| System template | Template center API | Cover, headers/footers, styles for final .docx assembly |
| Document type config | Document config API | Parsing rules and standard outline format |
| Dynamic review rules | Review rules API | Project-specific, admin-configured review criteria |

## Outline Template

```yaml
outline_template:
  - { name: "项目概述", level: 1, required: true }
  - { name: "现状分析", level: 1, required: true }
  - { name: "业务架构", level: 1, required: true }
  - { name: "功能架构", level: 1, required: true }
  - { name: "系统集成方案", level: 1, required: false }
  - { name: "数据迁移方案", level: 1, required: false }
  - { name: "实施路径", level: 1, required: true }
  - { name: "风险与对策", level: 1, required: true }
```

## Document Elements

Each chapter requires specific content components:

```yaml
document_elements:
  项目概述:
    - 项目背景表
  现状分析:
    - 现状痛点表
    - 现有系统清单
  业务架构:
    - 业务域说明表
    - 核心业务流程图
  功能架构:
    - 产品需求矩阵表
    - 功能清单表
  系统集成方案:
    - 接口清单表
  数据迁移方案:
    - 数据迁移对照表
  实施路径:
    - 里程碑计划表
  风险与对策:
    - 风险登记表
```

## Generation Strategy Presets

Per-chapter default strategy (user can override during planning phase):

```yaml
generation_strategy:
  项目概述: ai-generate
  现状分析: direct-copy
  业务架构: ai-generate
  功能架构: ai-generate
  系统集成方案: ai-decides
  数据迁移方案: ai-decides
  实施路径: ai-generate
  风险与对策: ai-generate
```

## Review Rules (Static)

Baseline review criteria — merged with dynamic rules at runtime:

```yaml
review_rules_static:
  项目概述:
    - "须明确项目目标和范围"
  业务架构:
    - "业务域不少于3个，且每域有核心流程"
  功能架构:
    - "功能清单须覆盖所有业务域"
    - "最高优先级功能须有详细说明"
  实施路径:
    - "须覆盖业务架构中所有业务域"
  风险与对策:
    - "风险项不少于3项"
```

## Chapter Skill References

Complex chapters with dedicated chapter-level skills:

```yaml
chapter_skill_refs:
  业务架构: business-arch-chapter-skill
  功能架构: func-arch-chapter-skill
```

## Terminology Constraints

```yaml
terminology_constraints:
  - { use: "业务域", not: "业务模块" }
  - { use: "应用场景", not: "使用场景" }
```

## Common Error Warnings

Global cross-chapter warnings (chapter-specific warnings are in chapter-level skills):

- 不要把"现有系统清单"和"现状痛点"混在同一张表中
- 实施路径的里程碑不能和业务架构的业务域脱节
- 选填章节如果纳入则必须和必填章节同等质量要求

## Reference Examples

Attach exemplary blueprint snippets in a separate file for style reference. See [examples/blueprint-style-guide.md](examples/blueprint-style-guide.md) if available.
