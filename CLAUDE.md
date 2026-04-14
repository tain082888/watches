# CLAUDE.md — 名表百科协作契约

> 这份文件是 Claude 和本项目之间的契约。任何 session 开始前必读。所有写作、生成、修改动作都以此为准。

## 1. 项目目标与非目标

**目标**：为个人收藏建立一个多品牌、全历史型号的结构化腕表知识库。读者默认是三年后的 owner 本人，其次是偶尔分享给同好。

**非目标**（明确不做）：
- 不做二级市场交易撮合、不预测价格走势
- 不做维修/保养教程
- 不做广告、带货、会员体系
- 不在型号页写"选购建议"式主观内容（放到 reviews/）

## 2. 目录契约

| 路径 | 放什么 | 不放什么 |
|---|---|---|
| `content/brands/{brand}/{collection}/{ref}.md` | 型号档案页（结构化描述 + 简短导读） | 长篇评测、主观选购建议 |
| `content/reviews/` | 上手评测、长期佩戴感受 | 型号规格表 |
| `content/comparisons/` | 两款/多款横向对比 | 单款描述 |
| `content/news/` | 新品发布、停产公告、调价、品牌动态 | 评论性分析 |
| `content/guides/` | 科普（ref 号规则、机芯代际、术语） | 具体型号讨论 |
| `data/models/{brand}/{ref}.yaml` | 型号的结构化数据（Hugo 用） | 散文 |
| `data/brands/{brand}.yaml` | 品牌扩展 schema 定义 | 具体型号数据 |
| `data/glossary.yaml` | 术语表 | |
| `assets/images/{brand}/{ref}/` | 该 ref 的所有图片 | |
| `docs/` | 项目自身文档（PRD、SCHEMA、ROADMAP） | **不发布到站点** |

`docs/` 在 `hugo.toml` 里通过 `ignoreFiles` 排除构建。

## 3. Schema 契约（三层）

详见 `docs/SCHEMA.md`。此处是要点速查。

### 3.1 Core 层 — 每款表必填

所有品牌共享，缺字段视为数据不完整：

```yaml
brand:              # "rolex" | "iwc" | "cartier" | ...
collection:         # 系列英文 slug，如 "submariner"
ref:                # 官方 ref 号，如 "126610LN"
nickname_cn:        # 中文别称数组，可空 []
years_produced:     # "2020-present" 或 "1988-2008"
status:             # "current" | "discontinued" | "vintage"
movement:           # 机芯型号，如 "Cal. 3235"
diameter_mm:        # 数字
thickness_mm:       # 数字
lug_to_lug_mm:      # 数字
case_material:      # "steel" | "gold-yellow" | "gold-white" | "gold-rose" | "platinum" | "two-tone" | "titanium" | "ceramic"
water_resistance_m: # 数字，不防水写 0
dial_options:       # 字符串数组
bracelet_options:   # 字符串数组
predecessor:        # 上一代 ref，首代写 null
successor:          # 下一代 ref，在产款写 null
msrp:               # { currency: "CNY", amount: 95000, as_of: "2025-01" }
tags:               # 横切标签，见 3.3
sources:            # 引用源数组，每条 { url, title, accessed }
```

### 3.2 Brand-extension 层 — 品牌专属

在 `data/brands/{brand}.yaml` 里声明该品牌额外字段。型号 yaml 里用 `extension:` 包一层：

```yaml
extension:
  # 字段必须在 data/brands/rolex.yaml 里声明过
  bezel_type: "ceramic-unidirectional"
  crown_guards: true
```

Schema 校验脚本会检查 extension 里的 key 是否都在品牌定义里。

### 3.3 Tags 层 — 横切品牌

用于跨品牌筛选和对比。允许值见 `data/tags.yaml`（稍后建）。示例：

```yaml
tags: [chronograph, integrated_bracelet, automatic, 40mm-class]
```

## 4. 写作风格

- **语气**：中性考据。避免"神表"、"YYDS"、"封神"这类表述。情感色彩放到 reviews/。
- **ref 号**：全大写，不加连字符，如 `126610LN` 不是 `126610-LN`。
- **中文别称**：可在正文首次出现时用括号标注，如"Submariner 日历款（俗称黑水鬼）"。标题不用别称。
- **价格写法**：`¥95,000（2025年1月公价）`。必须带日期。二级市场价格加"参考"二字。
- **尺寸单位**：毫米用 mm，克重用 g，防水用 m。数字和单位之间有空格。
- **段落**：单段不超过 6 行。型号页散文部分总长 400-800 字，超出部分拆到 reviews/。

## 5. 事实源优先级

写任何事实性内容时，按此顺序查证：

1. **一级源**（品牌官网）：rolex.com, iwc.com, cartier.com。规格数据以此为准。
2. **二级源**（权威媒体）：hodinkee.com, fratellowatches.com, monochrome-watches.com, watchtime.com。历史和停产款的主要依据。
3. **三级源**（专业档案）：bobswatches.com Reference Library（Rolex ref 最全）、chronometrie.com。
4. **中文源**：腕表之家、万表、Chrono24 中文页。**仅用于对照，不作为首引**。

每个型号页必须在 `sources:` 字段列出至少 2 个不同级别的源。

## 6. 图片规则

- 路径：`assets/images/{brand}/{ref}/`
- 命名：`{ref}-{view}.{ext}`，view ∈ {front, side, back, dial, bracelet, wrist, lifestyle}。例：`126610ln-front.jpg`
- 每张图**必须**在同目录 `_meta.yaml` 里记录：

```yaml
- file: 126610ln-front.jpg
  source: "rolex.com"
  license: "official"    # "official" | "media-cited" | "own" | "ai-generated"
  attribution: "© Rolex"
  notes: ""
```

- **禁止**：AI 生成"看起来像某个具体 ref 的真表图"（可生成示意图、信息图、线稿）；hotlink 其他站的图；使用来源不明的图。
- 尺寸：长边 1600px 以内，Hugo 构建时再按需 resize。

## 7. 三种增量工作流（SOP）

### 7.1 新增型号（new-ref）

输入：ref 号 + 品牌。

步骤：
1. 读 `data/brands/{brand}.yaml` 确认扩展字段
2. 读 `archetypes/model.md` 作为模板
3. WebFetch 品牌官网该 ref 页面 → 提取规格填 Core 字段
4. 创建 `content/brands/{brand}/{collection}/{ref}.md`
5. 创建 `data/models/{brand}/{ref}.yaml`（结构化数据镜像）
6. 若有前代 ref，在前代的 `successor` 字段回填
7. 创建 `assets/images/{brand}/{ref}/` 空目录 + `_meta.yaml` 占位
8. 产出**待办清单**交给 owner：缺哪些图、哪些字段没查到、哪些来源只找到一个

### 7.2 更新已有型号（update-ref）

触发：停产、调价、发现事实错误、owner 纠正。

步骤：
1. 只改 `data/models/{brand}/{ref}.yaml` 数据字段（不碰散文）
2. 在 `sources:` 新增验证链接
3. 如是状态变更（如 `status: current → discontinued`），同时更新 `years_produced`
4. commit message 用 `fix(brand): ...` 或 `update(brand): ...`

### 7.3 新增评测/对比/资讯（new-content）

输入：类型 + 涉及的 refs。

步骤：
1. 在对应目录建 md 文件
2. front matter 必含 `related_refs: [126610LN, ...]`（Hugo 会自动在型号页底部列出反向链接）
3. 评测/对比**不重复**型号页的规格表，只写观点和对比

## 8. 命名与 Slug 约定

- 品牌 slug：全小写，无空格。`rolex` `iwc` `cartier` `patek-philippe` `audemars-piguet`
- 系列 slug：全小写，连字符。`submariner` `gmt-master-ii` `pilot-mark` `tank-must`
- ref slug：**小写**的 ref 号，去掉任何特殊符号。文件名 `126610ln.md`，页面标题仍用 `126610LN`
- 文章 slug：`review-126610ln-18month`、`compare-sub-vs-gmt-2024`

## 9. Don'ts（死线）

- ❌ 跨 ref 合并页面（即使非常相似的两款也各写各的）
- ❌ 在型号页写长篇评测或选购建议（拆到 reviews/）
- ❌ 使用未经查证的中文圈数据作为首引
- ❌ AI 生成仿真产品图
- ❌ 不带日期的价格
- ❌ 不带 source 的事实断言
- ❌ front matter 缺字段就提交（先填 `null` 或 `unknown`，标注到待办）
- ❌ 给型号页加 `nickname_cn` 以外的营销性标题

## 10. 与 Claude 协作的通用规则

- 每次 session 首先读本文件 + `docs/SCHEMA.md`
- 任何新增/修改操作完成后，输出一个**变更清单**给 owner（改了哪些文件、为什么）
- 不确定的字段标 `unknown` 而不是编造
- 遇到 schema 冲突（某字段无法归类）**先停下来询问 owner**，不要自己扩字段
- 涉及超过 5 个文件的批量操作，先出计划清单，待 owner 确认再执行
