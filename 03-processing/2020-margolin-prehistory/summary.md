# 摄入摘要 — 2020-margolin-prehistory

## 来源

- 书名：维克多·马格林（Victor Margolin）《世界设计史》第1卷，第1章《史前时代》
- 版本：江苏凤凰美术出版社，2020 年（中文版）
- 章包：`02-sources/2020-margolin-prehistory/`（md + content_list + layout + model + 6 张图片；`origin.pdf` 仅本地保留，按用户要求不纳入 Git）
- 处理 profile：`compact-v4`
- 处理范围：`02-sources/2020-margolin-prehistory/ch01-prehistoric.md`（L1–L112）

## 覆盖

- source blocks：47；已读 47；未读 0；无候选审查缺口 0
- 行覆盖：112/112
- 语义阅读边界：md 全文 + PDF 10 页对照 + 6 张图片视觉检查

## 候选与写回

- 候选：20（applied 14，deferred 6）
- 写回 KU：14 张，位于 `04-knowledge/units/`
- deferred：cand-2020mp-homo-habilis, cand-2020mp-prehistory, cand-2020mp-writing-systems, cand-2020mp-composite-tool, cand-2020mp-neolithic, cand-2020mp-tassili

## 发现的来源问题

- md L11→L13 跨页缺失：PDF p.2 末至 p.3 首的一段文字未进入 md，已用 PDF 原文对照补读。
- md L23→L25 栏边界缺失：`类文字（proto-writing）`定义句未完整进入 md，已用 PDF p.3 对照补读。
- 两处缺口记入 `semantic_acceptance.omission_count = 2`，状态为 `accepted_with_findings`。

## 未解决

- 领域配置仍为「信息可视化史与信息图表史」，本章为世界设计史；A–E 维度未挂载，KUs 的层级字段保留为研究债务。
- 正式 relation 未建立；`## 相关知识元` 只是展示链接。
- 未做外部交叉验证；全部 KU 为单源 `source_backed`、`consensus: tentative`。
- 具体洞穴、新石器工艺、陶器工艺等仅作语境保留，未单独建卡。
- `origin.pdf` 不纳入 Git；处理包指纹只覆盖已提交资产，克隆后需从本地来源恢复该 PDF。
