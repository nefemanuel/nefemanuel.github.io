---
layout: archive
title: "R Package"
permalink: /r-package/
author_profile: true
redirect_from:
  - /software/
---

socialhousingR
======

An R package for official statistics on social housing in England. It finds the current files on GOV.UK, downloads them and returns tidy tables with one row per local authority per year, so there are no spreadsheets to download or clean by hand.

The code is on GitHub at [nefemanuel/socialhousingR](https://github.com/nefemanuel/socialhousingR).

Install
------

```r
install.packages("remotes")
remotes::install_github("nefemanuel/socialhousingR")
```

A first result
------

```r
library(socialhousingR)

sh_find("waiting list")                          # search in plain words
lists <- sh_lahs("waiting list")                 # every council, every year
sh_plot(lists, la = c("Hackney", "Islington"))   # a chart of two of them
```

What it covers
------

* Council housing by local authority from 1978-79, from the Local Authority Housing Statistics. This includes stock, empty homes, waiting lists, lettings, evictions and sales.
* Housing association stock, rents, sales and empty homes from the Regulator of Social Housing, by area and by landlord.
* New affordable homes, and sales and demolitions by scheme.
* Local authority housing spending, income and capital from 2000-01.
* New lettings from CORE and the national series in the housing live tables.

It also puts every year on consistent council boundaries, works out totals and rates such as the vacancy rate, and says where each figure came from and how to cite it.

Status
------

The package is experimental. Function names and outputs may still change, and figures should be checked against the published source before they are relied on. It covers England only. If something looks wrong, please [open an issue](https://github.com/nefemanuel/socialhousingR/issues) or email me.

Its development is supported by the Economic and Social Research Council (ES/P000649/1).
