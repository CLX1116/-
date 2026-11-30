# 工作包 2026-11-30-ingest-ch26

## 目标

将 `2020-margolin-scandinavia` 按 compact-v4 全文摄入，复核既有知识元并写回新增知识元。

## 结果

- 处理包：`03-processing/2020-margolin-scandinavia/`
- 覆盖：72 blocks / 408 行；unread=0；无候选审查缺口=0；72 个语义单元
- 候选：75（applied 29，deferred 40，no_delta 6）
- 本轮新增写回：13 张 KU
- 既有复核：16 张 KU（与全文一致，无结构性改动）
- apply plan：`06-runtime/automation/2026-11-30-ingest-ch26/apply-plan.jsonl`（29 条 create）

## 本轮新增 KU

- 人物：格雷戈尔·波尔森、威廉·科格、约瑟夫·弗兰克、布鲁诺·马森、奥托·布鲁诺
- 作品：赛纳椅（1925）、沃尔沃 ÖV4（1927）、PH 4-3 台灯（1927）、Eva 椅（1934）、布拉格提卡餐具（1933）
- 机构：阿拉伯公司、奥列佛玻璃厂、瑞典锡

## 说明

- 上一轮处理包语义验收自述为“基于脱敏提纲、未逐段全文复读”。本轮由 Agent 逐段通读 L1–L408，重建 source-map、semantic-units 与 candidate-ledger，并将既有 KU 的 `limits` 说明更正为“基于全文摄入”。
- 75 个候选中含 40 个 deferred 项（代表性人物、机构、作品、术语、事件），保留在账本中供后续专题包处理，不代表已写回；长尾对象只保留在 source-map 覆盖记录中，不转为积压。

## 未解决

- 领域仍配置为信息图表史；本章对象未挂入 A–E 维度。
- 正式 relation、外部验证与层级挂载均未执行。
- 参考文献目录按书目块整体登记，未逐条建立 KU。
