---
name: func-arch-chapter-skill
description: "Chapter-level business skill for '功能架构' (Functional Architecture) chapters. Declares sub-structure, table specifications, writing constraints, validation rules, and error warnings. Consumed by document-generator when generating functional architecture sections."
---

# Functional Architecture Chapter Skill

Chapter-level business skill for **功能架构** (Functional Architecture) chapters. This skill is loaded by the `document-generator` skill when processing chapters mapped via `chapter_skill_refs`.

Purely declarative — no generation logic.

## Sub-Structure

The "功能架构" chapter must contain these sub-sections in order:

```yaml
sub_structure:
  - 功能总览图
  - 分域功能清单
  - 功能优先级矩阵
  - 与现有系统差异对比
```

## Table Specifications

### 产品需求矩阵表

| Column | Description |
|--------|-------------|
| 功能名称 | Function name |
| 所属业务域 | Associated business domain |
| 优先级 | Priority: 高 / 中 / 低 |
| 新建/改造/复用 | Build new / Modify / Reuse |
| 说明 | Description |

### 功能清单表

| Column | Description |
|--------|-------------|
| 功能编号 | Function ID |
| 功能名称 | Function name |
| 所属域 | Associated domain |
| 详细说明 | Detailed description |

## Writing Constraints

- 功能清单按业务域分组
- 每个功能标注优先级和新建/改造/复用

## Validation Rules

Rules that supplement the document-level review rules:

```yaml
validation_rules:
  - "功能清单须覆盖业务架构中所有业务域"
  - "最高优先级功能须有详细说明"
```

## Common Error Warnings

Chapter-specific known mistakes (not duplicated at document level):

- "新建/改造/复用"的判断必须引用现状分析章节的结论
- 功能清单不能遗漏现状分析中已列出的现有系统对应的功能
- 优先级标注要和实施路径的里程碑呼应

## Reference Examples

Attach exemplary functional architecture chapter snippets for style reference.
