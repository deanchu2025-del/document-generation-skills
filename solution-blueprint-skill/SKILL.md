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
workflow: ["plan", "confirm_outline", "generate_matrix", "confirm_matrix", "generate", "review"]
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
    - "每个已确认需求须在正文中有对应内容承接（需求覆盖度检查）"
    - "需求跟踪矩阵中覆盖状态为'已覆盖'的需求，对应章节中须有明确的解决方案描述"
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
- 需求跟踪矩阵中标记为"已确认"的需求，正文中必须有对应内容承接
- 需求矩阵中同一需求映射到多个章节时，各章节承接内容不应重复而应互补

## Requirements Matrix Configuration

需求跟踪矩阵配置（基于金蝶 V10.0 标准模板）。document-generator Phase 3 读取此配置生成矩阵。

```yaml
requirements_matrix:
  template_path: "templates/需求跟踪矩阵模板.xlsx"  # 标准模板路径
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
      - { key: "mapped_process_id", name: "对应流程编号", description: "该需求映射到的流程编号（如 FIN-AP-01-01）" }
      - { key: "coverage_status", name: "覆盖状态", description: "已覆盖 / 部分覆盖 / 未覆盖", dropdown: true }
      - { key: "mapping_notes", name: "映射备注", description: "部分覆盖或未覆盖时的说明和建议" }

  # Zone C: 交付追踪区（项目管理侧，蓝图阶段主要回填设计文档列）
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

定义需求模块→业务域→蓝图章节→流程编号的映射逻辑，供 document-generator Phase 3 使用。

```yaml
matrix_mapping_rules:
  # 模块到业务域的默认映射
  module_to_domain:
    供应商管理: "供应链-采购"
    采购管理: "供应链-采购"
    仓储管理: "供应链-仓储"
    应付管理: "财务-应付"
    应收管理: "财务-应收"
    总账管理: "财务-总账"
    费用管理: "财务-费用"
    固定资产: "财务-固定资产"
    存货核算: "财务-存货核算"
    生产制造: "生产制造"
    薪酬管理: "人力-薪酬"
    组织人事: "人力-组织"
    假勤管理: "人力-假勤"
    CRM: "CRM"
    PLM: "PLM"

  # 业务域到蓝图章节的映射规则
  domain_to_chapter_pattern: "[业务域N] 业务流程"

  # 流程编号前缀（引用 process_coding 配置）
  process_id_prefix_source: "process_coding.domain_prefixes"

  # 映射策略
  mapping_strategy:
    - "先按模块名匹配 module_to_domain 表"
    - "再按业务域名定位对应的一级章节"
    - "在该章节下按需求内容语义匹配最相关的流程子章节"
    - "如无法匹配到流程级别，则映射到业务域概览章节"
    - "同一需求可映射到多个流程（1对多），用分号分隔"

  # 自定义扩展说明
  note: "以上为推荐映射，项目可在 Phase 3 确认时自定义调整"
```
