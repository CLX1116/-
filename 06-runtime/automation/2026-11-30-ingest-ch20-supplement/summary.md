# 工作包 2026-11-30-ingest-ch20-supplement

## 目标

在 `2026-11-30-ingest-ch20` 已完成 33 项候选（18 applied / 12 deferred / 3 no_delta）的基础上，复读第20章全文，补齐 deferred 中可直接建档的设计史对象，并补入原候选账本遗漏的显著知识元。

## 来源与范围

- 来源：`02-sources/2020-margolin-soviet-union/ch20-soviet-union.md`（L1–L419）
- 来源版本：`sha256:997309731765f52be61f379f2fc5a6aaab1f4e21d59efec933a9fea4840ed4f5`
- 处理包：`03-processing/2020-margolin-soviet-union/`（compact-v4，机械校验通过）
- 本包为补充工作包，不改写历史 candidate ledger；状态转换写入 `candidate-decision-ledger.jsonl`。

## 裁决结果

- 由 deferred 转为 applied：8 项
  - 柳博芙·波波娃、吉加·维尔托夫、《左派艺术》、《关于它》、罗斯塔之窗、宣传列车、卢博克、锤子与镰刀
- 新增并 applied：10 项
  - 阿列克谢·甘、奥西普·布里克、奥尔加·罗扎诺瓦、谢尔盖·切霍宁、弗谢沃洛德·梅耶赫德、古斯塔夫·克鲁特西斯、罗斯塔通讯社、戈斯达特出版社、生产艺术、《小道消息》电影海报
- 合计写回：18 张 KU
- 仍 deferred：4 项
  - 1905年讽刺期刊（期刊群边界宽、多散佚）
  - 鼓动宣传（政治宣传制度，非器物主线）
  - 新经济政策（经济政策史，非设计本体）
  - 伊戈尔·西科斯基（革命前航空史，与苏联设计主线弱相关）

## 覆盖与质量

- 全文复读：51/51 source blocks，419/419 行；未读 0；遗漏 0（本包 acceptance 边界内）。
- 新增 KU 均为 `confidence: medium`、`consensus: tentative`、`evidence_status: source_backed`、单源。
- 正文引用均回指第20章行号；`## 相关知识元` 链接已通过断链检查（本包新增链接 0 断链）。
- 现有 19 处 Markdown 断链均为历史 KU 的既有问题，本包未新增。

## 未解决

- 领域配置仍为信息可视化史；本章对象尚未挂入 A–E 维度，保留为研究债务。
- 正式 relation、claim 登记、外部交叉验证与层级挂载未执行。
- `olga-rozanova.md` 的生卒年（1886—1981）依来源正文，与通行艺术史年表可能不符，已在 limits 标注待外部核验。
- 斯坦伯格兄弟、苏丁、恰什尼克、塔特林教学、拉玛诺娃、勒布德夫、马尔沙克、捷林加特等仍只在相关 KU 正文中出现，未单独建卡；可作为后续专题补充候选。
