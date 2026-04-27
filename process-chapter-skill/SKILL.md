---
name: process-chapter-skill
description: "Chapter-level business skill for standardized process sub-chapters (流程子章节标准模板). Declares the internal structure for each individual process within a blueprint — including process info card, flow diagram, activity table, control points, improvement points, and development requirements. Consumed by document-generator via chapter_skill_refs. Replaces the former business-arch-chapter-skill and func-arch-chapter-skill."
---

# Process Chapter Skill

Chapter-level business skill for **流程子章节** (Process Sub-Chapter). This skill defines the standardized internal structure for every individual process chapter inside a business blueprint — whether project-level or domain-level.

Purely declarative — consumed by `document-generator` skill via `chapter_skill_refs`.

Replaces the former `business-arch-chapter-skill` and `func-arch-chapter-skill` with a unified, real-world-aligned template.

## Applicable Scope

This skill applies to **every process sub-chapter** that appears under a business domain chapter (e.g. "采购应付及付款流程", "费用预算编制流程", "应付入账处理"). It does NOT apply to domain-level overview sections or non-process chapters.

## Detail Level

Process chapters have two detail levels, determined by the parent document type:

```yaml
detail_levels:
  standard:
    description: "Used in project-level blueprints (项目级蓝图). Lighter weight."
    parent_skill: solution-blueprint-skill
  detailed:
    description: "Used in domain-level blueprints (业务域分册蓝图). Full detail."
    parent_skill: domain-blueprint-skill
```

## Sub-Structure

```yaml
sub_structure:
  # ===== 流程信息卡片 =====
  - name: "流程信息卡片"
    required_in: [standard, detailed]
    description: "Process identification card with metadata"

  # ===== 业务概述 =====
  - name: "业务概述"
    required_in: [detailed]
    optional_in: [standard]
    description: "Narrative description of the business context and purpose of this process"

  # ===== 流程图 =====
  - name: "流程图"
    required_in: [standard, detailed]
    description: "Visual flow diagram (cross-functional swimlane preferred)"

  # ===== 流程说明表 =====
  - name: "流程说明表"
    required_in: [standard, detailed]
    description: "Step-by-step activity table with roles, inputs, and outputs"

  # ===== 关键控制点 =====
  - name: "关键控制点"
    required_in: [detailed]
    optional_in: [standard]
    description: "Key control points linked to specific activities"

  # ===== 管理提升点 =====
  - name: "管理提升点"
    required_in: [detailed]
    optional_in: [standard]
    description: "Management improvement opportunities enabled by the new system"

  # ===== 详细解决方案 =====
  - name: "详细解决方案"
    required_in: [detailed]
    optional_in: []
    description: "Detailed solution design including system config, accounting treatment, and reports"
    children:
      - { name: "业务解决方案描述", required: true }
      - { name: "关键系统配置", required: true }
      - { name: "相关会计处理", required: false }
      - { name: "相关报表与查询", required: false }

  # ===== 客户化开发清单 =====
  - name: "客户化开发清单"
    required_in: [detailed]
    optional_in: [standard]
    description: "Customization development requirements for this process"
    children:
      - { name: "需求汇总", required: true }
      - { name: "接口开发", required: false }
      - { name: "功能开发", required: false }
```

## Table Specifications

### 流程信息卡片表

The process info card is rendered as a key-value metadata table at the top of each process chapter.

```yaml
process_info_card:
  columns:
    - { name: "流程编号", description: "Unique process ID following process_coding rules (e.g. FIN-AP-01-01)", required: true }
    - { name: "流程名称", description: "Full process name", required: true }
    - { name: "流程概述", description: "Brief summary of what this process covers and its business purpose", required: true }
    - { name: "适用范围", description: "Which organizations, scenarios, or conditions this process applies to", required: true }
    - { name: "相关流程", description: "Predecessor and successor processes", required: true }
    - { name: "流程主责部门", description: "Primary responsible department", required: false }
    - { name: "流程版本", description: "Version number of this process design", required: false }
  layout: "vertical-kv"  # Key on left, value on right, one row per field
```

### 流程说明表

The activity-level description table.

```yaml
process_activity_table:
  columns:
    - { name: "编号", description: "Activity sequence number (10, 20, 30...)", required: true }
    - { name: "活动名称", description: "Name of the activity/step", required: true }
    - { name: "活动描述", description: "Detailed description of what happens in this step, including decision logic", required: true }
    - { name: "角色", description: "Responsible role for this activity", required: true }
    - { name: "输入", description: "Input documents or data", required: false }
    - { name: "输出", description: "Output documents or data", required: false }
  numbering: "increments-of-10"  # 10, 20, 30... to allow insertions
```

### 关键控制点表

```yaml
control_point_table:
  columns:
    - { name: "活动编号", description: "References an activity number from the activity table", required: true }
    - { name: "关键控制点", description: "Name of the control point", required: true }
    - { name: "检查内容", description: "What to check and how to verify compliance", required: true }
    - { name: "责任人", description: "Person or role responsible for the control", required: true }
```

### 管理提升点表

```yaml
improvement_point_table:
  columns:
    - { name: "序号", description: "Sequential number", required: true }
    - { name: "分类", description: "Category: 管理提升 / 流程效率 / 风险管控 / 数据质量", required: true }
    - { name: "管理提升点", description: "Description of the improvement enabled by the new system", required: true }
```

### 客户化开发清单表

```yaml
customization_dev_table:
  columns:
    - { name: "序号", description: "Sequential number", required: true }
    - { name: "需求名称", description: "Name of the customization requirement", required: true }
    - { name: "需求概述", description: "Brief description of what needs to be developed", required: true }
    - { name: "优先级", description: "Priority: 高 / 中 / 低", required: false }
    - { name: "备注", description: "Additional notes", required: false }
```

### 接口开发表

```yaml
interface_dev_table:
  columns:
    - { name: "序号", description: "Sequential number", required: true }
    - { name: "需求", description: "Related requirement name", required: true }
    - { name: "接口名称", description: "Interface name", required: true }
    - { name: "接口内容描述", description: "What data flows through, direction, format", required: true }
    - { name: "涉及系统", description: "External systems involved", required: true }
```

### 功能开发表

```yaml
function_dev_table:
  columns:
    - { name: "序号", description: "Sequential number", required: true }
    - { name: "需求", description: "Related requirement name", required: true }
    - { name: "功能名称", description: "Function/feature name", required: true }
    - { name: "功能描述", description: "What the function does", required: true }
    - { name: "备注", description: "Additional notes", required: false }
```

## Writing Constraints

```yaml
writing_constraints:
  流程信息卡片:
    - "流程编号必须遵循父文档的 process_coding 规则"
    - "流程概述须在3-5句话内说明该流程的目的、输入/输出和适用场景"
    - "相关流程须明确列出前序流程和后序流程名称"
  业务概述:
    - "须包含业务背景、当前痛点和目标状态"
    - "不超过3段落，避免冗长"
  流程图:
    - "优先使用跨职能泳道图(Swimlane)，泳道按角色划分"
    - "每个活动节点须与流程说明表中的编号对应"
    - "判断节点须标注Yes/No分支"
    - "流程图中的角色/泳道名称须与流程说明表中的角色列一致"
  流程说明表:
    - "活动编号按10的倍数递增（10, 20, 30...），以便后续插入"
    - "活动描述须包含判断条件的具体说明（如：审批通过则进入步骤N，不通过则退回步骤M）"
    - "每个活动至少标注一个角色"
    - "异常/退回路径必须在活动描述中说明，不能仅在流程图中体现"
  关键控制点:
    - "活动编号必须引用流程说明表中实际存在的活动"
    - "检查内容须具体到可执行的验证动作，不能仅写'审核'"
  管理提升点:
    - "分类必须为：管理提升 / 流程效率 / 风险管控 / 数据质量 之一"
    - "每个提升点须说明'从什么变为什么'，即AS-IS vs TO-BE"
  客户化开发清单:
    - "如无开发需求，须显式标注'无'"
    - "接口开发须说明数据流向（源系统→目标系统）"
```

## Validation Rules

Rules that supplement the document-level review rules:

```yaml
validation_rules:
  - "流程编号须符合父文档 process_coding 规则"
  - "流程说明表中的活动数量须与流程图中的活动节点数量一致"
  - "关键控制点表中引用的活动编号必须在流程说明表中存在"
  - "流程图中的角色名称须与流程说明表中的角色列完全一致"
  - "如流程有判断分支，流程说明表中必须有对应的判断条件描述"
  - "流程信息卡片中的相关流程引用须在同一蓝图中实际存在"
  - "管理提升点至少1条（新系统必然带来管理变化）"
  - "流程章节须覆盖需求跟踪矩阵中映射到该流程的全部已确认需求点"
  - "流程说明表和详细解决方案中的描述须体现对映射需求的承接"
```

## Common Error Warnings

Chapter-specific known mistakes (not duplicated at document level):

```yaml
common_error_warnings:
  - "流程图中有判断节点但流程说明表中没有对应的判断条件描述"
  - "活动编号不连续（如10, 20, 40跳过30），除非是故意预留"
  - "关键控制点的检查内容过于笼统（如仅写'审核确认'而无具体内容）"
  - "管理提升点只写了TO-BE状态而没有说明AS-IS状态的问题"
  - "客户化开发清单中的需求与其他流程的需求重复（应在文档级汇总去重）"
  - "流程说明表中的角色写了具体人名而非岗位/角色名"
  - "流程概述与适用范围混淆——概述说明做什么，适用范围说明谁在什么条件下使用"
  - "相关流程只列了前序流程而遗漏后序流程，或反之"
```

## Process Coding Reference

Process chapter numbering inherits from the parent document's `process_coding` configuration. Example:

```yaml
process_coding_examples:
  # Domain prefix from parent → sequence within domain → scene variant
  "FIN-AP-01-01": "财务应付域 → 第1个流程分类 → 第1个流程"
  "FIN-AP-02-01": "财务应付域 → 第2个流程分类 → 第1个流程"
  "MD-FSSC-P01-01": "MD财务共享 → 第1个流程分类 → 第1个流程"
  "SCM-PO-01": "供应链采购域 → 第1个流程"
```

The process chapter skill does NOT define coding rules itself — it references whatever `process_coding` system the parent document skill declares.

## Capability Skill References

声明流程子章节生成时依赖的通用能力 skill，供 document-generator Phase 4 调用：

```yaml
capability_skill_refs:
  # 流程图生成：基于流程说明表自动生成泳道图
  flowchart_generation: flowchart-generation-skill
  # 素材检索：检索与该流程相关的素材
  material_retrieval: material-retrieval-skill
  # 文档审查：生成后自动审查该流程章节
  document_review: document-review-skill
```

## Requirements Coverage

流程章节须承接需求跟踪矩阵中映射到该流程的需求：

```yaml
requirements_coverage:
  # document-generator 在 Phase 4 传入该流程的映射需求列表
  input: "mapped_requirements[]"
  # 承接方式：需求内容须体现在以下位置之一
  coverage_locations:
    - "业务概述（如需求涉及业务场景描述）"
    - "流程说明表的活动描述（如需求涉及具体操作步骤）"
    - "详细解决方案（如需求涉及系统配置或会计处理）"
    - "客户化开发清单（如需求需要开发实现）"
  # 审查时逐条验证
  verification: "document-review-skill 在嵌入模式下逐条检查每个映射需求是否被覆盖"
```

## Scene Variants

A single process may have multiple scene variants (场景). Each variant is a sub-section under the process:

```yaml
scene_variants:
  structure:
    - name: "通用场景"
      required: true
      description: "The default/most common scenario for this process"
    - name: "场景N: [场景名称]"
      required: false
      dynamic: true
      description: "Variant scenarios (e.g. 退货, 质保金, 返利, 紧急付款)"
  rules:
    - "每个流程至少有一个通用场景"
    - "每个场景变体内部结构与通用场景相同（流程信息卡片 → 流程图 → 流程说明表 → ...）"
    - "场景变体仅描述与通用场景的差异部分，无差异的表格可标注'同通用场景'"
```
