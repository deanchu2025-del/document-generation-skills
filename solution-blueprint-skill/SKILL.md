---
name: solution-blueprint-skill
description: "Declarative business skill for project-level enterprise solution blueprints (项目级业务蓝图). Covers full-scope IT implementation blueprints spanning multiple business domains. Consumed by document-generator skill. Use when generating project blueprints, full-scope IT blueprints, or '全业务领域蓝图'. For single-domain blueprints (分册), use domain-blueprint-skill instead."
---

# Solution Blueprint Skill (Project-Level)

**Document-level business skill** for project-level enterprise solution blueprints (项目级业务蓝图). Covers full-scope implementations spanning multiple business domains (e.g. finance + supply chain + manufacturing + HR + CRM).

Purely declarative — consumed by `document-generator` skill.

For single-domain blueprints (业务域分册蓝图, e.g. "应付管理蓝图"), use `domain-blueprint-skill`.

## Workflow

```yaml
workflow: ["plan", "generate", "review"]
```

## Runtime Fetches

| Config | API | Purpose |
|--------|-----|---------|
| System template | Template center API | Cover page, headers/footers, styles |
| Document type config | Document config API | Standard outline format, parsing rules |
| Dynamic review rules | Review rules API | Project-specific review criteria |
| Process coding rules | Process config API | Process ID prefix and numbering scheme per domain |

## Outline Template

```yaml
outline_template:
  # ===== 前置结构 =====
  - { name: "封面", level: 0, required: true, type: "cover" }
  - { name: "文档控制", level: 0, required: true, type: "control" }
  - { name: "目录", level: 0, required: true, type: "toc" }

  # ===== 前言 =====
  - name: "前言"
    level: 1
    required: true
    children:
      - { name: "文档目的", level: 2, required: true }
      - { name: "文档读者", level: 2, required: true }
      - { name: "文档说明", level: 2, required: true }
      - { name: "名词解释", level: 2, required: true }
      - { name: "流程图图例说明", level: 2, required: true }

  # ===== 项目概述 =====
  - name: "项目概述"
    level: 1
    required: true
    children:
      - { name: "项目背景", level: 2, required: true }
      - { name: "项目目标和价值", level: 2, required: true }
      - { name: "组织范围", level: 2, required: true }
      - { name: "实施范围", level: 2, required: true }

  # ===== 总体架构规划 =====
  - name: "总体架构规划"
    level: 1
    required: true
    children:
      - { name: "应用架构", level: 2, required: true }
      - { name: "业务架构", level: 2, required: false }
      - { name: "技术架构", level: 2, required: true }
      - { name: "集成架构", level: 2, required: false }
      - { name: "流程清单", level: 2, required: true }

  # ===== 各业务域详细流程（动态展开）=====
  # 以下为占位，实际章节由项目实施范围决定
  # 每个业务域为一个一级章节，内含多个流程子章节
  # 每个流程子章节使用 process-chapter-skill 标准模板
  - name: "[业务域N] 业务流程"
    level: 1
    required: true
    dynamic: true  # 根据实施范围动态生成
    repeat_per: "business_domain"
    children:
      - { name: "[业务域N] 业务蓝图概览", level: 2, required: true }
      - name: "[流程M]"
        level: 2
        dynamic: true
        repeat_per: "process_in_domain"
        chapter_skill: "process-chapter-skill"

  # ===== 系统配置方案 =====
  - name: "系统配置方案"
    level: 1
    required: false
    children:
      - { name: "编码定义方案", level: 2, required: true }
      - { name: "系统配置清单", level: 2, required: true }
      - { name: "系统辅助功能", level: 2, required: false }

  # ===== 报表与业务单据清单 =====
  - name: "报表与业务单据清单"
    level: 1
    required: false
    children:
      - { name: "业务单据清单", level: 2, required: true }
      - { name: "报表清单", level: 2, required: true }

  # ===== 实施路径 =====
  - { name: "实施路径", level: 1, required: true }

  # ===== 风险与对策 =====
  - { name: "风险与对策", level: 1, required: false }
```

## Document Elements

```yaml
document_elements:
  # ----- 前置结构 -----
  封面:
    - 客户名称
    - 项目名称
    - 文档标题
    - 编写方
    - 日期
  文档控制:
    - 版本更新记录表（列：版本号、更新日期、更新简述、创建人）
    - 分发人员表（列：姓名、角色/职务）
    - 签字确认表（列：角色、姓名、签字、日期）

  # ----- 前言 -----
  名词解释:
    - 术语定义列表（管理单元、组织单元、业务组织等核心概念）
  流程图图例说明:
    - 流程图图例表（列：图例、名称、说明）

  # ----- 项目概述 -----
  项目背景:
    - 项目背景描述文本
  项目目标和价值:
    - 建设目标描述
    - 衡量指标列表
  组织范围:
    - 组织范围表（列：序号、公司名称、公司性质/注册地）
  实施范围:
    - 实施范围表（列：模块、子模块、实施要点内容说明）

  # ----- 总体架构规划 -----
  应用架构:
    - 应用架构图
  业务架构:
    - 业务架构图
  技术架构:
    - 技术架构图
  集成架构:
    - 集成架构图
  流程清单:
    - 流程清单总表（列：分类编号、分类名称、流程编号、流程名称、明细流程编号、明细流程名称）

  # ----- 各业务域详细流程 -----
  "[业务域N] 业务蓝图概览":
    - 该业务域整体蓝图概览图
  "[流程M]":
    - 由 process-chapter-skill 定义（流程信息卡片 + 流程图 + 流程说明表 + 关键控制点表 + 管理提升点表 + 开发需求）

  # ----- 系统配置方案 -----
  编码定义方案:
    - 编码定义表（列：业务对象、编码规则名称、编码规则定义、编码示例）
  系统配置清单:
    - 系统配置清单表（列：业务分类、数据编码、数据名称、配置说明）

  # ----- 报表与业务单据 -----
  业务单据清单:
    - 业务单据清单表（列：序号、模块、业务单据名称、业务用途、业务单据类型）
  报表清单:
    - 报表清单表（列：序号、模块、报表名称、业务用途、报表类型）

  # ----- 实施路径 -----
  实施路径:
    - 里程碑计划表
```

## Generation Strategy Presets

```yaml
generation_strategy:
  封面: direct-copy           # 从系统模板获取
  文档控制: direct-copy        # 从系统模板获取
  前言: ai-generate           # 基于项目信息生成
  项目概述: ai-decides         # 素材充足则复用，否则AI生成
  总体架构规划: ai-decides     # 架构图通常来自素材，流程清单AI汇总
  "[业务域N] 业务流程": ai-generate  # 流程章节逐个AI生成
  系统配置方案: direct-copy     # 通常来自系统预设
  报表与业务单据清单: direct-copy  # 通常来自系统预设
  实施路径: ai-generate
  风险与对策: ai-generate
```

## Process Coding Rules

流程编号体系，用于流程清单总表和各流程章节的编号：

```yaml
process_coding:
  format: "{domain_prefix}-{sequence}"
  domain_prefixes:
    财务-应付: "FIN-AP"
    财务-应收: "FIN-AR"
    财务-总账: "FIN-GL"
    财务-存货核算: "FIN-INV"
    财务-固定资产: "FIN-FA"
    财务-费用: "FIN-EX"
    供应链-采购: "SCM-PO"
    供应链-仓储: "SCM-WH"
    生产制造: "MFG"
    人力-组织: "HR-ORG"
    人力-人事: "HR-EMP"
    人力-假勤: "HR-ATT"
    CRM: "CRM"
    PLM: "PLM"
```

## Review Rules (Static)

```yaml
review_rules_static:
  文档控制:
    - "版本更新记录表不能为空"
    - "签字确认表须列出双方项目经理"
  前言:
    - "名词解释须覆盖文档中使用的所有专业术语"
    - "流程图图例说明须包含文档中实际使用的所有图例"
  项目概述:
    - "组织范围表须列出全部纳入实施的组织"
    - "实施范围表须覆盖所有业务域及其实施要点"
  总体架构规划:
    - "应用架构图和技术架构图不能缺失"
    - "流程清单总表须覆盖全部业务域，每个流程有唯一编号"
    - "流程编号须符合 process_coding 规则"
  "[业务域N] 业务流程":
    - "每个业务域须有概览图"
    - "该域下每个流程须使用 process-chapter-skill 标准结构"
  系统配置方案:
    - "编码规则须覆盖全部业务单据类型"
  实施路径:
    - "里程碑须覆盖全部业务域"
  _global:
    - "全文流程编号须与流程清单总表一致"
    - "各章节引用的流程图须实际存在"
```

## Chapter Skill References

```yaml
chapter_skill_refs:
  "[流程M]": process-chapter-skill    # 所有流程子章节
```

## Terminology Constraints

```yaml
terminology_constraints:
  - { use: "业务域", not: "业务模块" }
  - { use: "应用场景", not: "使用场景" }
  - { use: "流程编号", not: "流程代码" }
  - { use: "客户化开发", not: "定制开发" }
```

## Common Error Warnings

- 流程清单总表的流程数量必须和正文中实际展开的流程数量一致
- 不同业务域的流程编号前缀不能混用
- 实施范围表列出的模块必须和正文中的业务域章节一一对应
- 组织范围表中的组织必须和各流程说明中涉及的组织保持一致
- 系统配置清单中的编码规则必须和各流程中使用的单据编号呼应
