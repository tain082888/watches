---
# ========== 页面元数据 ==========
title: "{{ replace .Name "-" " " | title }}"
date: {{ .Date }}
draft: true

# ========== Schema 必填字段（见 docs/SCHEMA.md）==========
brand: ""                    # rolex / iwc / cartier / ...
collection: ""               # 系列 slug
ref: ""                      # 官方 ref 号，大写
nickname_cn: []              # 中文别称，例：["黑水鬼"]
years_produced: ""           # "2020-present" 或 "1988-2008"
status: ""                   # current / discontinued / vintage / limited
movement: ""                 # 例："Cal. 3235"
diameter_mm: 0
thickness_mm: 0
lug_to_lug_mm: 0
case_material: ""            # steel/gold-yellow/gold-white/gold-rose/platinum/two-tone/titanium/ceramic/other
water_resistance_m: 0
dial_options: []
bracelet_options: []
predecessor: null            # 上一代 ref，首代写 null
successor: null              # 下一代 ref，在产款写 null
msrp:
  currency: CNY
  amount: 0
  as_of: ""                  # YYYY-MM
tags: []                     # 见 data/tags.yaml
sources:
  - url: ""
    title: ""
    tier: 1                  # 1=官方 2=权威媒体 3=专业档案 4=中文源
    accessed: ""             # YYYY-MM-DD

# ========== 品牌扩展字段（必须在 data/brands/{brand}.yaml 里声明过）==========
extension: {}

# ========== 页面关联（Hugo 用于反向链接）==========
related_reviews: []
related_comparisons: []
---

<!--
散文正文规则（详见 CLAUDE.md §4）：
- 400-800 字
- 不重复 front matter 里的规格数据（规格表由模板自动渲染）
- 写历史脉络、升级要点、佩戴观察导读
- 段落不超过 6 行
- 超出部分拆到 reviews/

结构建议：
## 历史与定位
## 关键变化（相对前代）
## 佩戴与尺寸直觉
## 延伸阅读（related_reviews / related_comparisons）
-->

## 历史与定位

<!-- TODO -->

## 关键变化

<!-- TODO: 对比 predecessor 的核心升级点 -->

## 佩戴与尺寸直觉

<!-- TODO: 结合 diameter/thickness/lug_to_lug 给体感描述 -->
