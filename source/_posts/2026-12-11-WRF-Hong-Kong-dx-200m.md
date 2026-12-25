---
layout: post
title: WRF | Hong Kong dx=200m 
categories: [WRF]
tags: [WRF, MPAS, NWP]
author: wpsze
date: 2026-12-11 06:01:00
math: true
mathjax: true
mathjax_autoNumber: true
mermaid: true
index_img: https://i.imgur.com/w5tPsFI.png
banner_img: https://i.imgur.com/w5tPsFI.png
---

# namelist setup

```namelist.wps
export MAX_DOM="4"

export set_parent_grid_ratio="1, 5, 5, 5"
export set_i_parent_start="1, 161, 127, 144"
export set_j_parent_start="1, 79, 133, 137"
export set_e_we="346, 416, 421, 481"
export set_e_sn="272, 371, 411, 381"

export dxy1="25000"
# # better setting is be 180s/120s/90s/
export timestep="90" # 324s is 6x but in drder to match timing of fdda then set it as 180
```

![](https://i.imgur.com/i3St0e1.png)

# geo_em.d0*

{% gi 4 2-2 %}
![](https://i.imgur.com/xtyIMCs.png)
![](https://i.imgur.com/1xNHi9Z.png)
![](https://i.imgur.com/VN7B3v2.png)
![](https://i.imgur.com/w5tPsFI.png)
{% endgi %}

- 目前的landuse顯然有誤；針對香港地區，必須重新建立一套解析度達 200 公尺的合適landuse，特別是針對香港機場三跑的部分。

{% gi 4 2-2 %}
![](https://i.imgur.com/c9uUz85.png)
![](https://i.imgur.com/TwfBtOd.png)
{% endgi %}


# Results

{% gi 4 2-2 %}
![](https://i.imgur.com/Hb9GM6P.gif)
![](https://i.imgur.com/tAc40XP.gif)
![](https://i.imgur.com/ypYnN4k.gif)
![](https://i.imgur.com/ZEwjXh7.gif)
{% endgi %}

## Zoom in HKIA (dx=200m)
{% gi 4 2-2 %}
![](https://i.imgur.com/VJcWfIe.gif)
![](https://i.imgur.com/92VbPkJ.png)
{% endgi %}