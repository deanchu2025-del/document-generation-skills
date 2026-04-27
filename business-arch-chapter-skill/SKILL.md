---
name: business-arch-chapter-skill
description: "Chapter-level business skill for '业务架构' (Business Architecture) chapters. Declares sub-structure, table specifications, writing constraints, validation rules, and error warnings. Consumed by document-generator when generating business architecture sections."
---

# Business Architecture Chapter Skill

Chapter-level business skill for **业务架构** (Business Architecture) chapters. This skill is loaded by the `document-generator` skill when processing chapters mapped via `chapter_skill_refs`.

Purely declarative — no generation logic.

## Sub-Structure

The "业务架构" chapter must contain these sub-sections in order:

```yaml
sub_structure:
  - 业务域划分
  - 核心业务流程
  - 业务流程图
  - 各域业务说明
```

## Table Specifications

### 业务域说明表

| Column | Description |
|--------|-------------|
| 域名称 | Business domain name |
| 业务范围 | Scope of the domain |
| 关键角色 | Key roles involved |
| 核心流程数量 | Number of core processes |

## Writing Constraints

- 每个业务域必须配流程图引用
- 跨域交互必须单独说明（不和域内流程混写）

## Validation Rules

Rules that supplement the document-level review rules:

```yaml
validation_rules:
  - "业务域不少于3个"
  - "每域至少1个核心流程描述"
```

## Common Error Warnings

Chapter-specific known mistakes (not duplicated at document level):

- 不要只画主流程而忽略异常分支
- 跨域交互不要和域内流程混写
- 业务域的划分粒度要与企业组织架构对齐

## Reference Examples

Attach exemplary business architecture chapter snippets for style reference.
