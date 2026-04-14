# Schema 规范 v1

本文件定义型号页和型号数据的所有字段。任何 schema 变更**先改此文件**，再动代码和数据。

## 版本

- v1 — 2026-04-14 — 初版，三层架构

## 架构总览

```
┌─────────────────────────────────────────┐
│  Tags Layer（横切品牌的筛选维度）          │
│  chronograph, gmt, diver, dress, ...    │
├─────────────────────────────────────────┤
│  Brand Extension Layer（品牌专属字段）   │
│  rolex: bezel_type, crown_guards        │
│  iwc:   complication, pilot_category    │
│  cartier: case_shape, gem_setting       │
├─────────────────────────────────────────┤
│  Core Layer（所有品牌共享）              │
│  brand, ref, movement, diameter_mm, ... │
└─────────────────────────────────────────┘
```

---

## Core 层 — 必填字段

| 字段 | 类型 | 说明 | 示例 |
|---|---|---|---|
| `brand` | string | 品牌 slug | `rolex` |
| `collection` | string | 系列 slug | `submariner` |
| `ref` | string | 官方 ref 号，大写无空格 | `126610LN` |
| `title` | string | 页面标题（Hugo 用） | `Rolex Submariner Date 126610LN` |
| `nickname_cn` | string[] | 中文别称 | `["黑水鬼"]` |
| `years_produced` | string | "YYYY-YYYY" 或 "YYYY-present" | `2020-present` |
| `status` | enum | `current` / `discontinued` / `vintage` / `limited` | `current` |
| `movement` | string | 机芯型号 | `Cal. 3235` |
| `diameter_mm` | number | 表径 | `41` |
| `thickness_mm` | number | 厚度 | `12.5` |
| `lug_to_lug_mm` | number | 耳距 | `48` |
| `case_material` | enum | 见下 | `steel` |
| `water_resistance_m` | number | 防水深度（米），不防水填 `0` | `300` |
| `dial_options` | string[] | 表盘颜色/样式数组 | `["黑色", "蓝色"]` |
| `bracelet_options` | string[] | 表带类型数组 | `["Oyster 904L 钢"]` |
| `predecessor` | string\|null | 上一代 ref | `116610LN` |
| `successor` | string\|null | 下一代 ref | `null` |
| `msrp` | object | `{currency, amount, as_of}` | 见下 |
| `tags` | string[] | 横切标签 | `["diver", "automatic"]` |
| `sources` | object[] | 引用源数组 | 见下 |

### case_material 枚举

`steel` / `gold-yellow` / `gold-white` / `gold-rose` / `gold-everose` / `platinum` / `two-tone` / `titanium` / `ceramic` / `bronze` / `carbon` / `other`

混合材质用 `two-tone` 或 `other` 并在 extension 里说明。

### msrp 对象

```yaml
msrp:
  currency: CNY     # ISO 4217
  amount: 95000
  as_of: "2025-01"  # YYYY-MM
```

二级市场价格不放 `msrp`，放 `extension.secondary_market_ref`（字符串，带免责声明）。

### sources 数组

```yaml
sources:
  - url: "https://www.rolex.com/watches/submariner/m126610ln-0001.html"
    title: "Rolex Submariner Date official page"
    tier: 1                    # 1=官方 2=权威媒体 3=专业档案 4=中文源
    accessed: "2026-04-14"
  - url: "https://www.hodinkee.com/articles/..."
    title: "Hodinkee hands-on"
    tier: 2
    accessed: "2026-04-14"
```

每款至少 **2 条不同 tier** 的源。

---

## Brand Extension 层

在 `data/brands/{brand}.yaml` 里声明。校验器会拒绝未声明的字段。

格式：

```yaml
# data/brands/rolex.yaml
brand: rolex
display_name:
  en: "Rolex"
  zh: "劳力士"
website: "https://www.rolex.com"
source_priority:
  - rolex.com
  - hodinkee.com
  - bobswatches.com
  - fratellowatches.com

fields:
  bezel_type:
    type: enum
    values: [ceramic-unidirectional, aluminum-unidirectional, ceramic-bidirectional, engraved, smooth, fluted, gem-set]
    required: false

  crown_guards:
    type: boolean
    required: false

  nickname_category:
    type: enum
    values: [sport, dress, vintage]
    required: false
```

型号 yaml 里用：

```yaml
extension:
  bezel_type: ceramic-unidirectional
  crown_guards: true
```

---

## Tags 层

所有可用 tag 集中在 `data/tags.yaml`：

```yaml
complication:
  - chronograph
  - gmt
  - perpetual-calendar
  - annual-calendar
  - moonphase
  - world-timer
  - dual-time

style:
  - diver
  - pilot
  - dress
  - field
  - racing
  - everyday

case:
  - integrated_bracelet
  - cushion
  - tonneau
  - square
  - rectangular

size:
  - 36mm-class     # 34-37
  - 40mm-class     # 38-41
  - 42mm-class     # 42-43
  - oversize       # 44+

power:
  - automatic
  - manual
  - quartz
  - hand-wound
```

标签不限于以上，但新增需在此文件登记。**禁止**出现单个型号用 10+ 个 tag 的情况，控制在 3–6 个。

---

## 型号 YAML 完整示例

```yaml
# data/models/rolex/126610ln.yaml
brand: rolex
collection: submariner
ref: "126610LN"
title: "Rolex Submariner Date 126610LN"
nickname_cn: ["黑水鬼"]
years_produced: "2020-present"
status: current
movement: "Cal. 3235"
diameter_mm: 41
thickness_mm: 12.5
lug_to_lug_mm: 48
case_material: steel
water_resistance_m: 300
dial_options: ["黑色"]
bracelet_options: ["Oyster 904L 钢带"]
predecessor: "116610LN"
successor: null
msrp:
  currency: CNY
  amount: 79800
  as_of: "2025-01"
tags: [diver, automatic, 40mm-class, chronometer]
sources:
  - url: "https://www.rolex.com/watches/submariner"
    title: "Rolex Submariner official"
    tier: 1
    accessed: "2026-04-14"
  - url: "https://www.hodinkee.com/..."
    title: "Hodinkee review"
    tier: 2
    accessed: "2026-04-14"
extension:
  bezel_type: ceramic-unidirectional
  crown_guards: true
```

---

## Markdown 页面 front matter

`content/brands/rolex/submariner/126610ln.md`：

```markdown
---
title: "Rolex Submariner Date 126610LN"
brand: rolex
ref: "126610LN"
data_source: "data/models/rolex/126610ln.yaml"   # Hugo 模板由此读数据
date: 2026-04-14
draft: false
---

（散文正文：历史脉络、升级要点、佩戴观察导读。400-800 字。
不重复 yaml 里的规格数据——模板会自动渲染规格表。）
```

规格表由 Hugo partial `layouts/partials/spec-table.html` 根据 yaml 自动渲染，散文部分**不要手写规格表**，会产生数据不一致。

---

## Schema 演进规则

1. 新增 Core 字段：需回填所有已有型号。三思。
2. 新增某品牌 extension 字段：只影响该品牌，低成本。
3. 废弃字段：标 `deprecated: true` 至少保留一个 Phase 再删除。
4. 任何 schema 改动 bump 本文件顶部的版本号，在 CHANGELOG 区记录。

## CHANGELOG

- v1 (2026-04-14): 初版
