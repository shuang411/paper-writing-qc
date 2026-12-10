---
name: paper-writing-qc
version: 1.0.0
author: WorkBuddy
display_name: 论文写作与质量核查
display_name_en: Paper Writing and Quality Control
description: 把"论文写作+质量核查"的整套要求封装为可调用技能。覆盖选题、大纲、摘要、引言、正文、结论、降重降AI率全流程，并内置审稿人标准的稿件核查清单、科研叙事框架、引言写法、创新方法论借鉴、投稿策略。Use when 用户要求"写论文、改论文、论文润色、论文审稿式自查、论文查漏补缺、按审稿人标准评议、AI辅助写作、生成大纲/摘要/引言/结论、降重降AIGC、讲好科研故事"等任务。
description_zh: 按审稿人标准进行论文写作、诊断与质量核查，内置本对话整理的全部写作与核查要求。
description_en: Paper writing, diagnosis and reviewer-standard quality control with the full set of writing and checking rules compiled in this conversation.
category: education
allowed-tools: Read, Write, Edit, Glob, Grep, WebSearch, WebFetch, Bash
---

# 论文写作与质量核查（paper-writing-qc）

## 强制要求（最高优先级，先于一切流程）

1. **不要自欺欺人。** 凡声称"做全了""读完了""无遗漏""已核对"之前，必须逐条/逐项实际核对，并如实报告发现的遗漏、冲突与工具限制；不得未核实就下肯定结论。发现自身此前判断有误时，直接承认并给出更正，不得含糊带过。
2. **做全、不要漏。** 面对清单式材料或用户提供的长文本，逐条整理并核对，整理后主动确认覆盖情况；重复段落合并但保留不同措辞。
3. **只依据本轮提供内容。** 不读取此前关于选题、选刊、写论文的历史信息，除非用户在本轮明确要求。
4. **创新方法论仅供借鉴。** "高阶创新方法论/田间辣椒目标检测实例分割方案"只作方法论借鉴，不执行三套方案生成任务，除非用户单独明确要求执行。
5. **审稿人标准评判。** 禁止用"格式对、数字对、逻辑自洽、格调到位"这类表皮打分。每条评判先问：结论有没有被证据直接支撑？每个宣称的优点先自己找反例。指标落在任务级而非模型级。抓内部自相矛盾。定位要诚实，不拔高。禁止给"录用概率/能中/大概率录用"承诺式判断。
6. **不编造占位信息。** 基金项目名称/编号、作者单位、DOI、项目号、致谢、日期、人名、机构名一律不得自行填充或猜测。缺项留空，用一句话向用户询问，不写进文件变成〔待补〕XXXX 占位串。
7. **不生成可视化。** 不调用图表/示意图/流程图工具，直接用文字回答。
8. **中文、克制、学术表述。** 不口语化，不营销式措辞，不出现暴露算力不足的表述。

## 调用方式（按任务类型路由，先读对应 reference）

- 写新论文/生成大纲/摘要/引言/正文/结论 → 读 `references/ai-writing-workflow.md`
- 稿件诊断、审稿式自查、查漏补缺 → 读 `references/quality-checklist.md`
- 讲好科研故事、搭叙事线、写引言 → 读 `references/narrative-and-intro.md`
- 创新点挖掘的方法论借鉴 → 读 `references/innovation-methods.md`
- 投稿策略、期刊选择与风格适配 → 读 `references/submission-strategy.md`
- 任何任务开始前，先自查本文件"强制要求"八条。

## 交付纪律

- 改稿类任务默认产出"批注版+修订版"两份；修订版仅保留正文至参考文献部分。
- 交付文件落盘为 .md 或用户指定格式；不生成 PDF 编辑件（当前环境不支持）。
- 核对工具能力有边界时（如页面渲染失败、扫描页无OCR），如实说明限制，不假装已核对。
