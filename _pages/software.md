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

Examples
------

**Right to Buy sales in England since 1980.** The package fetches every council's sales, adds them up and draws the chart.

```r
library(socialhousingR)

rtb <- sh_lahs("rtb_sales")
england <- sh_totals(rtb)
sh_plot(england)
```

<img src="/images/rtb-sales-england.svg" alt="Right to Buy sales in England by year, 1980-81 to 2024-25" style="width: 100%; max-width: 720px; height: auto;">

`england` has a row for every year from 1980-81. The table below shows only six of them, picked with this line.

```r
years <- c("1982-83", "1990-91", "2000-01", "2010-11", "2020-21", "2024-25")
england[england$year_label %in% years, c("year_label", "rtb_sales", "authorities")]
```

| Year | Homes sold | Councils reporting |
|---------|-----------:|-------------------:|
| 1982-83 | 167,123 | 354 |
| 1990-91 | 76,332 | 354 |
| 2000-01 | 52,380 | 354 |
| 2010-11 | 2,752 | 326 |
| 2020-21 | 6,918 | 312 |
| 2024-25 | 7,617 | 296 |

**Households on council waiting lists by region.**

```r
lists <- sh_lahs("waiting list")
regions <- sh_totals(lists, by = "region")
sh_plot(regions)
```

<img src="/images/waiting-lists-regions.svg" alt="Households on council waiting lists by region, 1986-87 to 2024-25" style="width: 100%; max-width: 720px; height: auto;">

The table compares two of the years in the chart, 2011-12 and 2024-25. `regions` holds every year.

```r
two <- regions[regions$year_label %in% c("2011-12", "2024-25"),
               c("la_name", "year_label", "waiting_list")]
wide <- tidyr::pivot_wider(two, names_from = year_label, values_from = waiting_list)
wide$change <- round(100 * (wide[["2024-25"]] / wide[["2011-12"]] - 1))
wide[order(-wide[["2024-25"]]), ]
```

| Region | 2011-12 | 2024-25 | Change |
|--------|--------:|--------:|-------:|
| London | 380,301 | 341,009 | -10% |
| North West | 238,822 | 209,887 | -12% |
| Yorkshire and The Humber | 242,674 | 172,536 | -29% |
| South West | 195,182 | 133,231 | -32% |
| West Midlands | 188,364 | 127,179 | -32% |
| South East | 234,736 | 117,590 | -50% |
| East of England | 163,930 | 91,871 | -44% |
| East Midlands | 120,956 | 84,013 | -31% |
| North East | 86,919 | 63,211 | -27% |

**A map by local authority.** Average housing association rents in 2025-26, with the colours set to run from blue for the lowest to red for the highest.

```r
rent <- sh_rsh("rent net")
sh_map(rent, colours = c("blue", "white", "red"))
```

<img src="/images/ha-rent-map.svg" alt="Map of average weekly housing association net rent by local authority, England, 2025-26" style="width: 100%; max-width: 620px; height: auto;">

The five highest and five lowest of the 296 local authorities on the map come from sorting the same table.

```r
latest <- rent[rent$year == max(rent$year) & !is.na(rent$ha_rent_net), c("la_name", "ha_rent_net")]
latest <- latest[order(-latest$ha_rent_net), ]
head(latest, 5)
tail(latest, 5)
```

| Highest | £ per week | Lowest | £ per week |
|---------|-----------:|--------|-----------:|
| Camden | 170.57 | Rochdale | 96.83 |
| Westminster | 166.96 | Northumberland | 96.09 |
| Harrow | 166.03 | Rossendale | 93.55 |
| Wokingham | 165.85 | County Durham | 93.22 |
| Hammersmith and Fulham | 165.73 | Pendle | 93.06 |

**Choosing places.** Names can be typed loosely, and a minus sign leaves places out.

```r
sh_plot(lists, la = c("Hackney", "Islington"))
sh_areas(lists, region = "London", la = -c("Hackney", "Islington"))
sh_map(rent, region = "London")
sh_find("empty homes")     # search for anything else in plain words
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
