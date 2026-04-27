---
name: domain-blueprint-skill
description: "Declarative business skill for domain-level blueprints (业务域分册蓝图). Covers single-domain blueprints such as '应付管理蓝图', '费用报销蓝图', etc. Consumed by document-generator skill. Use when generating domain-specific blueprints, single-module blueprints, or '业务域分册蓝图'. For project-level blueprints spanning multiple domains, use solution-blueprint-skill instead."
---

# Domain Blueprint Skill

**Document-level business skill** for domain-level blueprints (业务域分册蓝图). Covers single-domain blueprints that drill into one business area with full process detail — e.g. "应付管理业务蓝图", "费用报销蓝图", "薪酬管理蓝图".

Purely declarative — consumed by `document-generator` skill.

For project-level blueprints spanning multiple business domains, use `solution-blueprint-skill`.

## Workflow

```yaml
workflow: ["plan", "confirm_outline", "generate_matrix", "confirm_matrix", "generate", "review"]
```

## Runtime Fetches

| Config | API | Purpose |
|--------|-----|---------|
| System template | Template center API | Cover page, headers/footers, styles |
| Document type config | Document config API | Standard outline format, parsing rules |
| Dynamic review rules | Review rules API | Project-specific review criteria |
| Process coding rules | Process config API | Process ID prefix and numbering scheme for this domain |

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

  # ===== 项目概述 =====
  - name: "项目概述"
    level: 1
    required: true
    children:
      - { name: "项目背景", level: 2, required: true }
      - { name: "项目目标", level: 2, required: true }
      - { name: "实施组织范围", level: 2, required: true }
      - { name: "术语解释", level: 2, required: true }
      - { name: "总体业务设计", level: 2, required: false, note: "业务架构，可选" }
      - { name: "总体功能架构设计", level: 2, required: false, note: "应用架构，可选" }
      - { name: "系统集成总览", level: 2, required: false, note: "集成框架，可选" }
      - { name: "组织架构总体设计", level: 2, required: false }
      - { name: "流程图说明", level: 2, required: true }

  # ===== 业务概述与总体蓝图 =====
  - name: "[业务域] 业务概述与总体蓝图"
    level: 1
    required: true
    children:
      - { name: "[业务域] 业务概述", level: 2, required: true }
      - name: "[业务域] 总体业务架构"
        level: 2
        required: true
        children:
          - { name: "业务架构图", level: 3, required: true }
          - { name: "流程清单", level: 3, required: true }
      - { name: "[业务域] 系统应用架构", level: 2, required: false }
      - { name: "岗位列表与职责说明", level: 2, required: false }
      - name: "基础数据设计"
        level: 2
        required: false
        children:
          - { name: "基础数据范围识别", level: 3, required: true }
          - { name: "基础数据管控策略", level: 3, required: true }
          - { name: "[基础数据N]", level: 3, dynamic: true }
      - name: "重点解决方案设计"
        level: 2
        required: false
        children:
          - { name: "[解决方案N]", level: 3, dynamic: true }

  # ===== 各流程详细章节（动态展开）=====
  # 每个流程分类为一个一级章节，内含多个流程子章节
  # 每个流程子章节下可有多个场景变体
  - name: "[流程分类M]"
    level: 1
    required: true
    dynamic: true
    repeat_per: "process_category"
    children:
      - name: "[流程N]"
        level: 2
        dynamic: true
        repeat_per: "process_in_category"
        children:
          - name: "[场景V]"
            level: 3
            dynamic: true
            repeat_per: "scene_variant"
            chapter_skill: "process-chapter-skill"

  # ===== 权限管理 =====
  - name: "权限管理"
    level: 1
    required: false
    children:
      - { name: "权限设计原则", level: 2, required: true }
      - { name: "权限矩阵", level: 2, required: true }

  # ===== 客户化开发清单（汇总）=====
  - { name: "客户化开发清单", level: 1, required: false }

  # ===== 附件 =====
  - { name: "附件", level: 1, required: false }
```

## Document Elements

```yaml
document_elements:
  # ----- 前置结构 -----
  封面:
    - 客户名称
    - 项目名称
    - 文档标题（含业务域名称）
    - 编写方
    - 日期
  文档控制:
    - 文档信息表（列：文档名称、版本号）
    - 版本更新记录表（列：日期、作者、审核人、版本号、修改说明）
    - 方案签字确认表（列：角色、姓名、签字、日期）

  # ----- 前言 -----
  文档说明:
    - 文档编写背景与使用方式说明
  流程图说明:
    - 流程图图例表（列：图例、名称、说明）

  # ----- 项目概述 -----
  项目背景:
    - 项目背景描述文本
  项目目标:
    - 建设目标描述
    - 该业务域的核心建设内容
  实施组织范围:
    - 组织范围表（列：序号、公司名称、公司性质/注册地）
  术语解释:
    - 术语定义列表（列：术语、解释）

  # ----- 业务概述与总体蓝图 -----
  "[业务域] 业务概述":
    - 该业务域整体业务概述描述文本
  业务架构图:
    - 该业务域业务架构/总体蓝图图
  流程清单:
    - 流程清单表（列：流程分类编号、流程分类名称、流程编号、流程名称）
  岗位列表与职责说明:
    - 岗位列表表（列：序号、岗位名称、职责说明、涉及流程）
  基础数据范围识别:
    - 基础数据清单表（列：序号、数据名称、数据类型、维护部门）
  基础数据管控策略:
    - 管控策略描述
  "[解决方案N]":
    - 解决方案描述（含业务场景、系统方案、会计处理）

  # ----- 各流程详细章节 -----
  "[场景V]":
    - 由 process-chapter-skill 定义（流程信息卡片 + 流程图 + 流程说明表 + 关键控制点 + 详细解决方案 + 客户化开发清单）

  # ----- 权限管理 -----
  权限矩阵:
    - 权限矩阵表（列：功能模块、功能操作、角色1、角色2、...）

  # ----- 客户化开发清单（汇总）-----
  客户化开发清单:
    - 开发清单汇总表（列：序号、流程编号、客户化开发内容、优先级、功能说明）
```

## Generation Strategy Presets

```yaml
generation_strategy:
  封面: direct-copy
  文档控制: direct-copy
  前言: ai-generate
  项目概述: ai-decides
  "[业务域] 业务概述与总体蓝图": ai-decides
  "[流程分类M]": ai-generate    # 各流程章节逐个AI生成
  权限管理: ai-decides
  客户化开发清单: ai-generate    # 汇总各流程章节的开发清单
  附件: direct-copy
```

## Process Coding Rules

流程编号体系，用于流程清单和各流程章节的编号。分册蓝图仅包含单一业务域的编号前缀：

```yaml
process_coding:
  format: "{domain_prefix}-{category_seq}-{process_seq}"
  example_prefixes:
    应付管理: "FIN-AP"
    应收管理: "FIN-AR"
    总账: "FIN-GL"
    存货核算: "FIN-INV"
    固定资产: "FIN-FA"
    费用管理: "FIN-EX"
    财务共享: "FSSC"
    采购管理: "SCM-PO"
    仓储管理: "SCM-WH"
    销售管理: "SCM-SO"
    生产制造: "MFG"
    薪酬管理: "HR-PAY"
    组织人事: "HR-ORG"
    假勤管理: "HR-ATT"
    CRM: "CRM"
    PLM: "PLM"
  note: "项目可自定义编号前缀，以上为推荐值"
```

## Review Rules (Static)

```yaml
review_rules_static:
  文档控制:
    - "版本更新记录表不能为空"
    - "签字确认表须列出双方项目经理"
  前言:
    - "流程图图例说明须包含文档中实际使用的所有图例"
  项目概述:
    - "术语解释须覆盖文档中使用的所有专业术语"
    - "实施组织范围须列出全部纳入实施的组织"
  "[业务域] 业务概述与总体蓝图":
    - "业务架构图不能缺失"
    - "流程清单须覆盖后续所有流程章节，每个流程有唯一编号"
    - "流程编号须符合 process_coding 规则"
    - "如有岗位列表，岗位须在后续流程说明表中被引用"
  "[流程分类M]":
    - "每个流程须使用 process-chapter-skill 标准结构"
    - "每个流程至少有一个通用场景"
    - "每个场景须有完整的流程信息卡片和流程说明表"
  权限管理:
    - "权限矩阵中的角色须与流程说明表中出现的角色一致"
    - "权限矩阵中的功能模块须覆盖全部流程分类"
  客户化开发清单:
    - "汇总表中的开发需求须与各流程章节中的开发清单一致"
    - "每项需求须标注来源流程编号"
  _global:
    - "全文流程编号须与流程清单一致"
    - "各章节引用的流程图须实际存在"
    - "文档中出现的所有角色须在岗位列表中有定义（如有岗位列表章节）"
    - "每个已确认需求须在正文中有对应内容承接（需求覆盖度检查）"
    - "需求跟踪矩阵中覆盖状态为'已覆盖'的需求，对应章节中须有明确的解决方案描述"
```

## Chapter Skill References

```yaml
chapter_skill_refs:
  "[场景V]": process-chapter-skill    # 所有流程场景子章节
```

## Terminology Constraints

```yaml
terminology_constraints:
  - { use: "业务域", not: "业务模块" }
  - { use: "应用场景", not: "使用场景" }
  - { use: "流程编号", not: "流程代码" }
  - { use: "客户化开发", not: "定制开发" }
  - { use: "场景变体", not: "场景分支" }
  - { use: "岗位", not: "职位" }
```

## Common Error Warnings

```yaml
common_error_warnings:
  - "流程清单中的流程数量必须和正文中实际展开的流程数量一致"
  - "流程分类章节的标题须与流程清单中的分类名称一致"
  - "汇总客户化开发清单时须去重（同一个需求在多个流程中出现只保留一条）"
  - "基础数据设计章节中提到的基础数据须在后续流程说明表中被引用"
  - "权限矩阵中的角色命名须与流程说明表中完全一致（如'共享应付会计'不能简写为'应付会计'）"
  - "重点解决方案设计中的会计处理须与相关流程章节中的相关会计处理保持一致"
  - "需求跟踪矩阵中标记为'已确认'的需求，正文中必须有对应内容承接"
  - "需求矩阵中同一需求映射到多个场景时，各场景承接内容不应重复而应互补"
```

## Requirements Matrix Configuration

需求跟踪矩阵配置（基于金蝶 V10.0 标准模板）。document-generator Phase 3 读取此配置生成矩阵。

分册蓝图的矩阵映射范围仅限单一业务域内的流程分类和流程。

```yaml
requirements_matrix:
  template_path: "templates/需求跟踪矩阵模板.xlsx"
  output_path: "output/需求跟踪矩阵-v{version}.xlsx"

  # Zone A: 需求定义区（用户输入侧）
  input_zone:
    columns:
      - { key: "requirement_id", name: "需求编号", description: "唯一序号，自动递增", required: true }
      - { key: "module", name: "模块", description: "需求所属业务模块", required: true }
      - { key: "source_description", name: "需求源描述", description: "用户原始需求的详细描述", required: true }
      - { key: "status", name: "需求状态", description: "当前状态", dropdown: true }
      - { key: "change_status", name: "变更状态", description: "相对基线的变更情况", dropdown: true }
      - { key: "inclusion_reason", name: "收录理由", description: "需求来源和纳入原因", dropdown: true }
      - { key: "owner", name: "所有者", description: "需求责任人", required: false }
      - { key: "source", name: "来源", description: "需求获取渠道", required: false }
      - { key: "priority", name: "优先级别", description: "优先级", dropdown: true }
      - { key: "version", name: "版本", description: "需求纳入的版本号", required: false }
      - { key: "stability", name: "稳定性", description: "需求成熟度", dropdown: true }
      - { key: "complexity", name: "复杂度", description: "实现难度", dropdown: true }
      - { key: "acceptance_criteria", name: "验收标准", description: "需求验收的具体标准描述", required: false }

  # Zone B: 蓝图映射区（AI 生成，用户确认）
  mapping_zone:
    columns:
      - { key: "mapped_chapter", name: "对应蓝图章节", description: "该需求映射到的蓝图章节名称（可1对多，分号分隔）" }
      - { key: "mapped_process_id", name: "对应流程编号", description: "该需求映射到的流程编号" }
      - { key: "coverage_status", name: "覆盖状态", description: "已覆盖 / 部分覆盖 / 未覆盖", dropdown: true }
      - { key: "mapping_notes", name: "映射备注", description: "部分覆盖或未覆盖时的说明和建议" }

  # Zone C: 交付追踪区（项目管理侧）
  delivery_zone:
    columns:
      - { key: "design_doc", name: "设计文档（版本，日期，内容）", description: "蓝图/设计文档的交付追踪" }
      - { key: "code", name: "代码（版本，日期，内容）", description: "开发交付追踪" }
      - { key: "test_case", name: "测试用例（版本，日期，内容）", description: "测试交付追踪" }
      - { key: "acceptance", name: "验收交付（版本，日期，可交付成果）", description: "最终验收追踪" }

  # 数据有效性（下拉选项源）
  dropdown_sources:
    需求状态: [需求调研中, 需求待确认, 需求已确认, 需求设计, 需求开发, 需求测试, 需求关闭]
    变更状态: [原始, 变更, 新增, 删除]
    收录理由: [客户要求, 标委会要求, 自身业务需要, 对接业务需要, 其他]
    优先级别: [低, 中, 高]
    稳定性: [可修改需求, 可复用需求, 无歧义需求, 可开发需求, 其他]
    复杂度: [一般, 较复杂, 复杂, 非常复杂]
    覆盖状态: [已覆盖, 部分覆盖, 未覆盖]
```

## Matrix Mapping Rules

分册蓝图的映射规则：需求仅映射到本业务域内的流程分类→流程→场景变体。

```yaml
matrix_mapping_rules:
  # 分册蓝图只包含单一业务域，无需 module_to_domain 映射
  scope: "single_domain"

  # 域内映射：流程分类→流程→场景
  domain_to_chapter_pattern: "[流程分类M]"
  process_pattern: "[流程N]"
  scene_pattern: "[场景V]"

  # 映射策略
  mapping_strategy:
    - "确认需求属于本业务域（不属于的标记为'超出范围'）"
    - "按需求内容语义匹配最相关的流程分类"
    - "在流程分类下匹配具体流程"
    - "如流程有多个场景变体，匹配到最相关的场景"
    - "如无法匹配到流程级别，映射到业务域概览章节"
    - "同一需求可映射到多个流程/场景（1对多），用分号分隔"

  note: "以上为推荐映射，项目可在 Phase 3 确认时自定义调整"
```

## Comparison with solution-blueprint-skill

| Dimension | solution-blueprint-skill | domain-blueprint-skill (this) |
|-----------|--------------------------|-------------------------------|
| Scope | Multiple business domains | Single business domain |
| Process detail | standard (lighter) | detailed (full) |
| Chapter depth | Domain overview + process sub-chapters | Process category → Process → Scene variant |
| Has 基础数据设计 | No (too granular for project level) | Yes |
| Has 重点解决方案设计 | No | Yes |
| Has 权限管理 | No | Yes |
| Has 客户化开发汇总 | No (each process has its own) | Yes (汇总表) |
| Typical page count | 50-200 pages | 30-120 pages per domain |
