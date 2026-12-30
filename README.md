# Prompt Hub

收录 [AIHOT 上数字生命卡兹克的 28 条提示词](https://aihot.news/prompts)，可在 Nowli 中搜索、预览和填写变量。

[学习（4）](#学习) · [思辨（8）](#思辨) · [认识自己（3）](#认识自己) · [Coding（13）](#coding)

## 接入 Nowli

1. 打开 **设置 → Prompt Hub → 管理来源 → 添加来源**，选择 GitHub。
2. 仓库填 `rockybean/prompt-hub`，分支填 `main`，子目录填 `prompts`。
3. 扫描后核对四个分组和 28 条提示词，确认添加。

在聊天输入框打开 Prompt Hub，选中提示词后按需填空。例如选择 [把一切优化 100 倍](prompts/Coding/100x.md)，在「目标能力」里填写「并发处理」。插入后可在草稿中修改。要长期保存自己的版本，请先复制到工作区。

## 收录约定

- 每条提示词对应一个 Markdown 文件，沿用原站分组和链接短名。目录决定分组，`labels` 记录用途和方法。
- 正文保留原文，仅将填空规范为 `{{变量名}}`。表格中「—」表示可直接插入。用途说明和填空提示放在 `description`，不会插入草稿。
- 提示词原作者为数字生命卡兹克。每条的 `source` 指向 AIHOT 详情页，原文权利归原作者所有。

## 学习

| 提示词 | 标签 | 填空 | 出处 |
| --- | --- | --- | --- |
| [打破认知盲区](prompts/学习/blind-spots.md) | 知识拓展、自测 | — | [原文](https://aihot.news/prompts/blind-spots) |
| [双层解释法](prompts/学习/explain-twice.md) | 概念解释、分层学习 | 概念或问题 | [原文](https://aihot.news/prompts/explain-twice) |
| [反向拆解](prompts/学习/reverse-engineer.md) | 案例分析、逆向拆解 | 优秀范例、学习目标 | [原文](https://aihot.news/prompts/reverse-engineer) |
| [横纵分析法](prompts/学习/deep-research.md) | 深度研究、对比分析 | 研究对象 | [原文](https://aihot.news/prompts/deep-research) |

## 思辨

| 提示词 | 标签 | 填空 | 出处 |
| --- | --- | --- | --- |
| [苏格拉底式提问](prompts/思辨/socratic-questions.md) | 问题澄清、苏格拉底式提问 | 困惑与背景 | [原文](https://aihot.news/prompts/socratic-questions) |
| [双向钢人论证](prompts/思辨/steelman.md) | 决策分析、观点论证 | 决策问题与选项 | [原文](https://aihot.news/prompts/steelman) |
| [第一性原理](prompts/思辨/first-principles.md) | 第一性原理、问题拆解 | 问题 | [原文](https://aihot.news/prompts/first-principles) |
| [专家会诊](prompts/思辨/expert-panel.md) | 多视角分析、方案评估 | 问题与约束 | [原文](https://aihot.news/prompts/expert-panel) |
| [跨领域借解](prompts/思辨/borrow-solutions.md) | 跨领域类比、问题拆解 | 背景与卡点 | [原文](https://aihot.news/prompts/borrow-solutions) |
| [用最小实验替代空想](prompts/思辨/smallest-experiment.md) | 决策分析、实验设计 | 选择或想法、实验周期 | [原文](https://aihot.news/prompts/smallest-experiment) |
| [和 AI 辩论](prompts/思辨/debate.md) | 观点论证、反向验证 | 观点 | [原文](https://aihot.news/prompts/debate) |
| [预演失败](prompts/思辨/premortem.md) | 风险评估、失败预演 | 项目或想法 | [原文](https://aihot.news/prompts/premortem) |

## 认识自己

| 提示词 | 标签 | 填空 | 出处 |
| --- | --- | --- | --- |
| [挖掘隐藏天赋](prompts/认识自己/hidden-talents.md) | 自我探索、优势识别 | — | [原文](https://aihot.news/prompts/hidden-talents) |
| [人生设计术](prompts/认识自己/life-design.md) | 人生规划、多视角分析 | — | [原文](https://aihot.news/prompts/life-design) |
| [设计人生的意义](prompts/认识自己/meaning-of-life.md) | 自我探索、价值观 | — | [原文](https://aihot.news/prompts/meaning-of-life) |

## Coding

| 提示词 | 标签 | 填空 | 出处 |
| --- | --- | --- | --- |
| [找到根因再修](prompts/Coding/fix-the-root-cause.md) | 故障排查、根因分析、第一性原理 | — | [原文](https://aihot.news/prompts/fix-the-root-cause) |
| [先对齐喜好，再出三版](prompts/Coding/three-versions.md) | 需求澄清、方案设计 | — | [原文](https://aihot.news/prompts/three-versions) |
| [别默认我的问题是对的](prompts/Coding/question-my-question.md) | 问题澄清、前提检验 | — | [原文](https://aihot.news/prompts/question-my-question) |
| [推演二阶、三阶影响](prompts/Coding/second-order.md) | 影响分析、风险评估 | — | [原文](https://aihot.news/prompts/second-order) |
| [去别的领域找最优解](prompts/Coding/other-fields.md) | 跨领域类比、方案设计 | — | [原文](https://aihot.news/prompts/other-fields) |
| [先假设方案是错的](prompts/Coding/assume-its-wrong.md) | 反向验证、方案评估 | — | [原文](https://aihot.news/prompts/assume-its-wrong) |
| [清掉历史包袱](prompts/Coding/legacy-baggage.md) | 技术债、代码重构、Git | — | [原文](https://aihot.news/prompts/legacy-baggage) |
| [假设明天有人接手](prompts/Coding/next-engineer.md) | 代码可读性、代码重构、项目交接 | — | [原文](https://aihot.news/prompts/next-engineer) |
| [找出最慢的 PR](prompts/Coding/slowest-prs.md) | 性能优化、代码审查、PR | 天数 | [原文](https://aihot.news/prompts/slowest-prs) |
| [同样的坑不踩第二遍](prompts/Coding/same-mistake-once.md) | 故障复盘、根因分析、工程规范 | 时间范围 | [原文](https://aihot.news/prompts/same-mistake-once) |
| [复杂留给系统，别留给用户](prompts/Coding/complexity-is-ours.md) | 用户体验、设计审查 | — | [原文](https://aihot.news/prompts/complexity-is-ours) |
| [动效做到苹果那种丝滑](prompts/Coding/apple-smooth-motion.md) | 用户体验、动效设计、设计审查 | — | [原文](https://aihot.news/prompts/apple-smooth-motion) |
| [把一切优化 100 倍](prompts/Coding/100x.md) | 性能优化、第一性原理、方案评估 | 目标能力 | [原文](https://aihot.news/prompts/100x) |
