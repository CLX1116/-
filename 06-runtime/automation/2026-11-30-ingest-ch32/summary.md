# 工作包 2026-11-30-ingest-ch32

## 目标

将 2020-margolin-near-middle-east 按 compact-v4 摄入，并写回知识元。

## 结果

- 处理包：`03-processing/2020-margolin-near-middle-east/`
- 覆盖：42 blocks / 1197 行；unread=0；无候选审查缺口=0
- 候选：37（applied 25，deferred 10，no_delta 2）
- 写回：25 张 KU
- apply plan：`06-runtime/automation/2026-11-30-ingest-ch32/apply-plan.jsonl`

## 未解决

- 领域仍配置为信息图表史；本章对象未挂入 A–E 维度。
- 正式 relation、外部验证与层级挂载均未执行。
