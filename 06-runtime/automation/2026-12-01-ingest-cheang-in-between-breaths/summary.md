# 工作包 2026-12-01-ingest-cheang-in-between-breaths

## 目标

将 2023-cheang-in-between-breaths 按 compact-v4 摄入，并写回知识元。

## 结果

- 处理包：`03-processing/2023-cheang-in-between-breaths/`
- 覆盖：240 blocks / 470 行；unread=0；无候选审查缺口=0
- 候选：80（applied 50，deferred 29，no_delta 1）
- 新建 KU：49 张；更新 KU：1 张
- apply plan：`06-runtime/automation/2026-12-01-ingest-cheang-in-between-breaths/apply-plan.jsonl`

## 未解决

- 卷期页码未载；对话片段无说话者标识。
- claim、relation 全部 deferred；层级挂载与外部验证未执行。
