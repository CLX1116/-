# 工作包 2026-11-26-ingest-ch01

## 目标

将《世界设计史》第1卷第1章按 compact-v4 摄入，并写回首批知识元。

## 结果

- 处理包：`03-processing/2020-margolin-prehistory/`
- 覆盖：47 blocks / 112 行；unread=0；无候选审查缺口=0
- 候选：20（applied 14，deferred 6）
- 写回：14 张 KU（terms 8、procedures 1、persons 3、works 1、places 1）
- apply plan：`06-runtime/automation/2026-11-26-ingest-ch01/apply-plan.jsonl`

## 发现

- md 两处页边界缺失，已用 PDF p.2–p.3 对照补读，记入 `omission_count = 2`。
- 6 张图片已视觉检查：封面、奥杜韦砍斫器、阿舍利手斧、奥瑞纳工具、绿岩斧、绳文陶罐。

## 门禁结果

- `validate_processing_package.py`：`valid: true`，issues 为空。
- `audit_repo.py --summary`：结构门禁 119/130；frontmatter 20/20；验证语义 20/20；数据流 10/10；报告时效 10/10；内容质量 findings 0。
- 定向测试：`test_validate_processing_package`（6）、`test_build_discovery_index`（10）、`test_build_knowledge_graph_data`（4）、`test_build_translation_index`（4）全部通过。
- 生成投影：`candidate-index.jsonl`（20 候选）、`discovery-manifest.json`、`translation-index.yml`（12 条）、`current-health.json`、`governance-backlog.md`、`knowledge-graph-data.*`（14 节点 / 0 边）、`generated-projections-manifest.json`。

## 未解决 / 需要另立工作包

- P0-RULE-DRIFT：30 条规则漂移，主要为模板级既有问题（05-outputs 资产未登记、`01-domain/index.md` 引用的候选队列文件缺失、verification-log 范围说明、claim-registry 总数、output gallery 快照）。不影响本次处理包机械验收，但未清零。
- 领域仍配置为信息图表史；本章对象未挂入 A–E 维度（研究债务）。
- 正式 relation、外部验证与层级挂载均未执行。
- 6 个 deferred 候选：能人、史前、书写系统、复合工具、新石器时代、阿杰尔高原。
- `origin.pdf` 已按用户要求排除在 Git 之外；本地仍在，克隆后处理包的来源指纹只覆盖已提交资产。
