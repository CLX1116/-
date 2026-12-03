# 工作包 2026-11-30-ingest-li-lijia-chuxueji

## 目标

将李丽佳《〈初学记〉中的器物设计史料考释》（《创意设计源》2020年第3期）按 compact-v4 摄入，并完成知识元分析与写回。

## 结果

- 来源包：`02-sources/2020-li-lijia-chuxueji-utensil-design/`
- 处理包：`03-processing/2020-li-lijia-chuxueji-utensil-design/`
- 覆盖：54 blocks / 154 行；unread=0；无候选审查缺口=0
- 候选：34（applied 20，deferred 13，no_delta 1）
- 写回：20 张 KU（全部新建）
- apply plan：`06-runtime/automation/2026-11-30-ingest-li-lijia-chuxueji/apply-plan.jsonl`

## 主要知识增量

- 出版层：《初学记》《三才图会》。
- 人物层：徐坚、唐玄宗。
- 术语层：漏刻、屏风、香炉、古灯，以及博山炉、被中香炉/香薰球、执柄香炉三个子类型。
- 规程层：块范法、失蜡法。
- 作品层：长信宫灯、雁鱼灯、错银铜牛灯、错金博山炉、法门寺银香囊、马王堆木胎髹漆屏风、满城漏刻。

## 未解决

- 领域仍配置为信息图表史；本论文对象未挂入 A–E 维度。
- 两条 claim 候选（三证方法、《初学记》的统治阶级视角）保留为 deferred，未写回 claim registry。
- 器物年代仅有朝代信息，works 文件名采用朝代后缀；尺寸、铭文、收藏单位多处未载。
- 正式 relation、外部验证与层级挂载均未执行。
