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

The tables it reads
------

The package reads the official published tables. Each has its own function, and MHCLG's numbered live tables are asked for by number.

| Published source | Covers | How to ask for it |
|---|---|---|
| Local Authority Housing Statistics (LAHS) | Every council's annual return, 1978-79 on, including council homes and waiting lists by district | `sh_lahs("")` |
| Live table 104 | Homes by tenure, England, 1801 on | `sh_hbt()` |
| Live table 115 | Housing association homes by district, 1997 on | `sh_ha_homes()` |
| Live tables 702 and 704 | Average weekly rents by district, council and housing association, to 2022-23 | `sh_rents()` joins the two |
| Live tables 691 and 692 | Quarterly Right to Buy sales and receipts, to 2020-21 | `sh_rtb_quarterly()` joins the two |
| Social housing sales and demolitions | Sales by scheme, 1980-81 on | `sh_sales()` |
| Affordable housing supply | New affordable homes, 1991-92 on | `sh_supply()` |
| Regulator of Social Housing returns | Housing association stock and rents, 2017 on | `sh_rsh("")` |
| CORE lettings | New social lettings, England, 1995-96 on | `sh_core("")` |
| Revenue and capital outturn | Council housing finance, 2000-01 on | `sh_housing_finance()` |

An empty pair of quotes lists what a source holds: `sh_lahs("")` gives every LAHS measure, `sh_rsh("")` the Regulator's, and `sh_core("")` the CORE tables. `sh_live_table()` with nothing in the brackets lists the numbered tables, and `sh_sources()` lists every file with a link to its page on GOV.UK. Each result says where it came from when it is used, for example `Source: LAHS (cc1a)` or `Source: Live Table 115`, and `sh_cite()` gives the wording to cite.

The examples below use LAHS for Right to Buy sales and waiting lists, the affordable housing supply data for homes completed by councils, and the Regulator's returns for housing association rents.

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

`england` has a row for every year from 1980-81. The table below shows only six of them, picked with the lines under here. Every table also has `year_start` and `year_end` as numbers, for sorting and filtering.

```r
library(dplyr)

england %>%
  filter(year %in% c("1982-83", "1990-91", "2000-01", "2010-11", "2020-21", "2024-25")) %>%
  select(year, rtb_sales, authorities)
```

| year | rtb_sales | authorities |
|------|----------:|------------:|
| 1982-83 | 167,123 | 354 |
| 1990-91 | 76,332 | 354 |
| 2000-01 | 52,380 | 354 |
| 2010-11 | 2,752 | 326 |
| 2020-21 | 6,918 | 312 |
| 2024-25 | 7,617 | 296 |

**Households on council waiting lists by region.**

```r
waiting_lists <- sh_lahs("waiting list")
regions <- sh_totals(waiting_lists, by = "region")
sh_plot(regions)
```

<img src="/images/waiting-lists-regions.svg" alt="Households on council waiting lists by region, 1986-87 to 2024-25" style="width: 100%; max-width: 720px; height: auto;">

The table compares two of the years in the chart, 2011-12 and 2024-25. `regions` holds every year.

```r
regions %>%
  filter(year %in% c("2011-12", "2024-25")) %>%
  select(region = la_name, year, waiting_list) %>%
  tidyr::pivot_wider(names_from = year, values_from = waiting_list) %>%
  mutate(change = round(100 * (`2024-25` / `2011-12` - 1))) %>%
  arrange(desc(`2024-25`))
```

| region | 2011-12 | 2024-25 | change |
|--------|-----:|-----:|-----------:|
| London | 380,301 | 341,009 | -10 |
| North West | 238,822 | 209,887 | -12 |
| Yorkshire and The Humber | 242,674 | 172,536 | -29 |
| South West | 195,182 | 133,231 | -32 |
| West Midlands | 188,364 | 127,179 | -32 |
| South East | 234,736 | 117,590 | -50 |
| East of England | 163,930 | 91,871 | -44 |
| East Midlands | 120,956 | 84,013 | -31 |
| North East | 86,919 | 63,211 | -27 |

**A map by local authority.** Average weekly social rent charged by housing associations in 2025-26, with the default colours, blue for the lowest through white to red for the highest. Give your own with `colours = c("navy", "gold")`, or `colours = "viridis"` for a colour-blind-safe scale. `sh_rsh()` reads the Regulator of Social Housing's data, and that covers housing associations only. `ha_social_rent_net` is the net rent on general needs homes let at social rent. Affordable Rent is a separate measure, `ha_affordable_rent_gross`. It is only published gross, with service charges included. Council rents are in `sh_rents()`.

```r
ha_rent <- sh_rsh("ha_social_rent_net")     # housing association social rent, general needs
sh_map(ha_rent)
```

<img src="/images/ha-rent-map.svg" alt="Map of average weekly housing association net rent by local authority, England, 2025-26" style="width: 100%; max-width: 620px; height: auto;">

The five highest and five lowest of the 296 local authorities on the map come from the same table.

```r
latest <- ha_rent %>%
  filter(year == "2025-26") %>%
  select(la_name, ha_social_rent_net)

slice_max(latest, ha_social_rent_net, n = 5)
slice_min(latest, ha_social_rent_net, n = 5)
```

| Highest housing association social rent | £ per week | Lowest | £ per week |
|---------|-----------:|--------|-----------:|
| Camden | 170.57 | Pendle | 93.06 |
| Westminster | 166.96 | County Durham | 93.22 |
| Harrow | 166.03 | Rossendale | 93.55 |
| Wokingham | 165.85 | Northumberland | 96.09 |
| Hammersmith and Fulham | 165.73 | Rochdale | 96.83 |

**Two sources on one chart.** Everything the package returns is an ordinary table, so it goes straight into `dplyr` and `ggplot2`. This sets council homes sold under Right to Buy against the affordable homes councils completed, from 1991-92, the first year of the supply figures. Completed homes include acquisitions as well as new build.

```r
library(dplyr)
library(ggplot2)

# Council homes sold under Right to Buy, England, by year
sold <- sh_lahs("rtb_sales") %>%
  sh_totals() %>%
  transmute(year_start, homes = rtb_sales, series = "Sold under Right to Buy")

# Affordable homes completed by councils, England, by year
built <- sh_supply(provider = "local_authority", by = "none") %>%
  sh_totals() %>%
  transmute(year_start, homes = value, series = "Completed by councils")

# Both series on one chart
chart <- bind_rows(sold, built) %>%
  filter(year_start >= 1991) %>%
  ggplot(aes(year_start, homes / 1000, colour = series)) +
  geom_line(linewidth = 1) +
  scale_colour_manual(values = c("Sold under Right to Buy" = "#D55E00", "Completed by councils" = "#0072B2")) +
  labs(title = "Council homes sold and council homes built, England",
       x = "Financial year starting", y = "Thousand homes a year", colour = NULL,
       caption = "Source: MHCLG, Local Authority Housing Statistics and affordable housing supply.") +
  theme_minimal() +
  theme(legend.position = "bottom")
chart
```

<img src="/images/rtb-sold-and-built.svg" alt="Line chart of council homes sold under Right to Buy and affordable homes completed by councils in England, 1991-92 to 2024-25" style="width: 100%; max-width: 720px; height: auto;">

**Choosing places.** Names can be typed loosely, and a minus sign leaves places out.

```r
sh_plot(waiting_lists, la = c("Hackney", "Islington"))
sh_areas(waiting_lists, region = "London", la = -c("Hackney", "Islington"))
sh_map(ha_rent, region = "London")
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

Published figures reproduced
------

The package reproduces figures published by MHCLG, Shelter, the National Audit Office and academic work. Five of them, each a different kind of calculation, with the code.

**1. A count at a date. 1.34 million households on council waiting lists at 31 March 2025 (MHCLG).**

```r
library(dplyr)
library(tidyr)

sh_lahs("waiting_list", years = 2024) %>%
  sh_totals() %>%
  select(year, waiting_list)
#> 2024-25   1,340,527
```

**2. The peak of a series. Right to Buy sales "peaked at 167,000 in 1982/83" (Tunstall 2020).**

```r
rtb <- sh_sales(landlord = "local_authority", type = "sale") %>%
  filter(disposal_scheme == "Right to Buy")

rtb %>%
  group_by(year) %>%
  summarise(sold = sum(value)) %>%
  slice_max(sold, n = 1)
#> 1982-83   167,123
```

**3. A total over a period, and a national series. 1.8 million homes bought under Right to Buy between 1980/81 and 2013/14, and council stock down from 5.1 million in 1980 to 1.7 million in 2014 (Cole and others 2015).**

```r
rtb %>%
  filter(year_start %in% 1980:2013) %>%
  summarise(bought = sum(value))
#> 1,793,166

sh_hbt() %>%                                  # homes by tenure, England
  filter(measure == "local_authority",
         format(period_end, "%Y") %in% c("1980", "2014")) %>%
  select(period_end, value)
#> 1980-12-31   5,119,000
#> 2014-03-31   1,668,772
```

**4. A measure for every council, on one set of boundaries. The share of each council's 1980 stock sold under Right to Buy by 1991-92, the kind of exposure measure used by Disney, Gathergood, Machin and Sandi (2023).** There is no published figure to match here; the paper used CIPFA data and this builds the same idea from the open returns.

```r
stock <- sh_lahs(c("council_stock", "rtb_sales"), geography = "latest")

# Leave out councils whose stock later jumped: their 1980 base is too small
jumped <- sh_checks(stock) %>%
  filter(grepl("jumped", problem)) %>%
  pull(la_name)

exposure <- stock %>%
  filter(year_start %in% 1980:1991, !la_name %in% jumped) %>%
  group_by(la_code, la_name) %>%
  summarise(stock_1980 = council_stock[year_start == 1980],
            sold = sum(rtb_sales), .groups = "drop") %>%
  filter(stock_1980 > 1000) %>%
  mutate(percent_sold = round(100 * sold / stock_1980, 1))

median(exposure$percent_sold)
#> 25.5 per cent across 288 councils, from 2.8 to 49.4 (Crawley)
```

**5. Before and after a change in the law, by region. The Localism Act 2011 let councils decide who qualifies for their list (Bevan 2014). England's lists fell from 1.85 million in 2012 to 1.18 million in 2016 (MHCLG).**

```r
sh_lahs("waiting_list", years = c(2011, 2015)) %>%
  sh_totals(by = "region") %>%
  select(region = la_name, year, waiting_list) %>%
  pivot_wider(names_from = year, values_from = waiting_list) %>%
  mutate(change = round(100 * (`2015-16` / `2011-12` - 1))) %>%
  arrange(change)
#> West Midlands   188,364    93,792   -50
#> London          380,301   227,549   -40
#> ...
#> North West      238,822   189,501   -21
#> England: 1,851,884 and 1,184,750
```

Sources: Tunstall, B. (2020) *The Fall and Rise of Social Housing*, Policy Press. Cole, I., Green, S., McCarthy, L. and Pattison, B. (2015) *The Impact of the Existing Right to Buy*, CRESR, Sheffield Hallam University. Disney, R., Gathergood, J., Machin, S. and Sandi, M. (2023) "Does Homeownership Reduce Crime?", *The Economic Journal* 133(655). Bevan, C. (2014) "The Localism Act 2011: The Hollow Housing Law Revolution", *Modern Law Review* 77(6).

`?sh_worked_examples` in the package has all eleven, each with its source and code.

Status
------

The package is experimental. Function names and outputs may still change, and figures should be checked against the published source before they are relied on. It covers England only. If something looks wrong, please [open an issue](https://github.com/nefemanuel/socialhousingR/issues) or email me.
