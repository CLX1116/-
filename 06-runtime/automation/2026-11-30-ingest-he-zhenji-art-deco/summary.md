# 工作包 2026-11-30-ingest-he-zhenji-art-deco

## 目标

将何振纪《“装饰艺术运动”名实说》（《创意设计源》2020年第3期）按 compact-v4 摄入，并完成知识元分析与写回。

## 结果

- 来源包：`02-sources/2020-he-zhenji-art-deco/`
- 处理包：`03-processing/2020-he-zhenji-art-deco/`
- 覆盖：35 blocks / 105 行；unread=0；无候选审查缺口=0
- 候选：38（applied 22，deferred 9，no_delta 7）
- 写回：22 张 KU（新建 17，合并 5）
- apply plan：`06-runtime/automation/2026-11-30-ingest-he-zhenji-art-deco/apply-plan.jsonl`

## 主要知识增量

- 术语层：区分 Arts décoratifs（19世纪艺术门类）与 Art Deco（20世纪风格标签）；补充 Art Deco 的回溯命名史与“非运动”判断。
- 事件层：1925年巴黎现代工业装饰艺术国际博览会。
- 机构层：国立装饰艺术学院、法国艺术公司；合并补充装饰艺术家协会。
- 人物层：苏尔、马雷、夏罗、杜南德；合并补充柯布西耶、格雷、鲁尔曼。
- 出版层：《今日装饰艺术》《苏尔与马雷的室内装饰》《20世纪二三十年代的装饰艺术运动》。
- 作品层：E-1027别墅、鲁尔曼1916年墙角柜与1932年印多尔桌、典藏酒店、克莱斯勒大厦、诺曼底号海报。

## 未解决

- 领域仍配置为信息图表史；本论文对象未挂入 A–E 维度。
- 两条 claim 候选（命名回溯、非运动论）保留为 deferred，未写回 claim registry。
- 原文存在版面重排与少量内部不一致（1856/1858、Gelson 拼写、Chareau 译名），已在 semantic unit 标注，未做外部核对。
- 正式 relation、外部验证与层级挂载均未执行。
