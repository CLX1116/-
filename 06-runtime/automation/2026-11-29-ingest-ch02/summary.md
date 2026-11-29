# 工作包 2026-11-29-ingest-ch02

## 目标

将《世界设计史》第1卷第2章按 compact-v4 摄入，并写回首批知识元。

## 结果

- 处理包：`03-processing/2020-margolin-early-civilizations/`
- 覆盖：41 blocks / 266 行；unread=0；无候选审查缺口=0
- 候选：34（applied 25，deferred 8，no_delta 1）
- 写回：25 张 KU
- apply plan：`06-runtime/automation/2026-11-29-ingest-ch02/apply-plan.jsonl`

## 门禁结果

- `validate_processing_package.py`：`valid: true`，issues 为空。
- `audit_repo.py --summary`：结构门禁 119/130；frontmatter 20/20；验证语义 20/20；内容质量 findings 0；数据流 10/10；报告时效 10/10。
- 定向测试：`test_validate_processing_package`（6）、`test_build_discovery_index`（10）、`test_build_translation_index`（4）、`test_build_knowledge_graph_data`（4）全部通过。
- 派生投影：`candidate-index.jsonl` 共 54 条（applied 39、deferred 14、no_delta 1）；`translation-index.yml` 35 条；图谱 39 节点 / 0 边；`current-health.json`、`governance-backlog.md`、`generated-projections-manifest.json` 已刷新。
- 图片：11/11 已逐张视觉检查。

## 未解决 / 需要另立工作包

- P0-RULE-DRIFT：32 条规则漂移，主要为模板级既有问题（05-outputs 资产未登记、候选队列文件缺失、verification-log 范围、claim-registry 总数、output gallery 快照）。不影响本次处理包机械验收，但未清零。
- 领域仍配置为信息图表史；本章对象未挂入 A–E 维度（研究债务）。
- 正式 relation、外部验证与层级挂载均未执行；39 张 KU 全部为单源 `source_backed`、`tentative`。
- 8 个 deferred 候选：文明、犁、卡马瑞斯陶器、线形文字 A/B、中国汉字、范铸法、冶铁、瓮棺文化；另有 1 个 no_delta（绳文陶器，已在第1章建卡）。
- 本章变更尚未 commit/push。
