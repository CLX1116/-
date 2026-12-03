# 摄入摘要 — 2020-he-zhenji-art-deco

## 来源

- 文献：何振纪，《“装饰艺术运动”名实说》，《创意设计源》2020年第3期：4–10。
- 来源包：`02-sources/2020-he-zhenji-art-deco/`（正文 md + extraction JSON + 6 张图版；PDF 不入库）
- 处理 profile：`compact-v4`
- 处理范围：`02-sources/2020-he-zhenji-art-deco/art-deco-name.md`（L1–L105）

## 覆盖

- source blocks：35；已读 35；未读 0；无候选审查缺口 0
- 行覆盖：105/105
- 说明：原文为双栏 PDF 转换，L49–L57 出现版面重排（L57→L51→L49→L53 为实际阅读顺序），已在 su010 记录 continuity 与 uncertainty；行跨度仍按文件原序记录。

## 候选与写回

- 候选：38（applied 22，deferred 9，no_delta 7）
- 写回 KU：22 张
  - 新建 17 张：`terms/arts-decoratifs`、`events/paris-exposition-arts-decoratifs-1925`、`institutions/ecole-nationale-des-arts-decoratifs`、`institutions/compagnie-des-arts-francais`、`persons/louis-sue`、`persons/andre-mare`、`persons/pierre-chareau`、`persons/jean-dunand`、`publications/lart-decoratif-daujourdhui`、`publications/interieurs-de-sue-et-mare`、`publications/art-deco-of-the-20s-and-30s`、`works/e-1027-villa`、`works/ruhlmann-corner-cabinet-1916`、`works/ruhlmann-indore-table-1932`、`works/hotel-du-collectionneur-1925`、`works/chrysler-building-1930`、`works/normandie-poster-1932`
  - 合并 5 张：`terms/art-deco`、`persons/le-corbusier`、`persons/eileen-gray`、`persons/ruhlmann`、`institutions/societe-des-artistes-decorateurs`（各追加第二来源，source_count=2）
- deferred：`cand-hz-art-deco-department-store-studios`, `cand-hz-art-deco-traditional-roster`, `cand-hz-art-deco-individual-roster`, `cand-hz-art-deco-modern-roster`, `cand-hz-art-deco-slater-tea-service`, `cand-hz-art-deco-pursell-poster`, `cand-hz-art-deco-gray-screens`, `cand-hz-art-deco-claim-naming`, `cand-hz-art-deco-claim-not-movement`
- no_delta：`cand-hz-art-deco-perriand`, `cand-hz-art-deco-mallet-stevens`, `cand-hz-art-deco-cassandre`, `cand-hz-art-deco-guimard`, `cand-hz-art-deco-art-nouveau`, `cand-hz-art-deco-werkbund`, `cand-hz-art-deco-bauhaus`

## 未解决

- 领域配置仍为信息可视化史；本论文对象未挂 A–E 维度。
- 两条 claim 候选（命名回溯、非运动论）已记录但未写回；`claim-registry.yml` 仍为空，待 claim/evidence 治理启用。
- 正文与参考文献存在 1856/1858 年、Hillary Gelson 拼写、Pierre Chareau 译名（查理奥/夏罗）等内部不一致，已在 semantic unit 中标注，未做外部核对。
- 正式 relation、外部验证与层级挂载未执行。
