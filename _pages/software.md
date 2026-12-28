---
layout: archive
title: "R Package"
permalink: /r-package/
share_image: r-package-preview-og-image.png
author_profile: true
redirect_from:
  - /software/
---

socialhousingR
======
Getting into the study of social housing can feel daunting when it means downloading what seem like hundreds of spreadsheets from across GOV.UK. So, here's an R package that pulls together the official statistics on social housing in England. It finds the current files on GOV.UK, downloads them and returns tidy tables with one row per local authority per year. That means no spreadsheets to download or clean by hand (though feel free to rejig them however you see fit).

The package should make it easy for researchers new to R to run descriptives, plots and maps, with worked examples to get you started. And, I hope, it proves useful enough to encourage prospective (and current) researchers to take up the study of social housing (at least from a quantitative angle).

I should say up front that this is very much experimental/still in beta. While I've tested it over and over, the function names and outputs may still change, and figures should always be checked against the published source before you rely on them. If you are looking for a package related to UK house prices, planning applications, brownfield land, and local plan data, then have a look at the [ukhousing](https://cran.r-project.org/web/packages/ukhousing/index.html) R package (credit to Charles Coverdale). 

The code is on GitHub at [nefemanuel/socialhousingR](https://github.com/nefemanuel/socialhousingR).

Install
------

```r
install.packages("remotes")   # required for installing packages from GitHub
remotes::install_github("nefemanuel/socialhousingR")

# install.packages("tidyverse")   # ensure that tidyverse is installed if not already, it contains dplyr and ggplot2 which work alongside socialhousingR
```

You might be faced with this below. Ensure the packages are the latest version (type `1`), or you can skip this altogether by pressing Enter:

```text
These packages have more recent versions available.
It is recommended to update all of them.
Which would you like to update?

1: All                             
2: CRAN packages only              
3: None                            
4: glue     (1.8.0 -> 1.8.1) [CRAN]
5: cli      (3.6.3 -> 3.6.6) [CRAN]
6: vctrs    (0.6.5 -> 0.7.4) [CRAN]
7: magrittr (2.0.3 -> 2.0.5) [CRAN]
8: tibble   (3.2.1 -> 3.3.1) [CRAN]
9: curl     (8.0.0 -> 8.3.0) [CRAN]

Enter one or more numbers, or an empty line to skip updates: 
```

The tables it reads
------

The package reads the official published tables. Each has its own function, and MHCLG's numbered live tables are asked for by number.

| Published source | Covers | How to ask for it |
|---|---|---|
| Local Authority Housing Statistics (LAHS) | Every council's annual return, 1978-79 onwards, including council homes and waiting lists by district | `sh_lahs("")` |
| Live table 104 | Homes by tenure, England, 1801 onwards | `sh_hbt()` |
| Live table 115 | Housing association homes by district, 1997 onwards | `sh_ha_homes()` |
| Live tables 702 and 704 | Average weekly rents by district, council and housing association, to 2022-23 | `sh_rents()` joins the two |
| Live tables 691 and 692 | Right to Buy sales and receipts by quarter, 2006-07 to 2020-21. LAHS already has the sales by year from 1980-81, so these only add the quarters and the receipts | `sh_rtb()` gives a row for each council and year, with the yearly LAHS figures and the quarters side by side; `sh_rtb("quarterly")` gives a row for each quarter |
| Social housing sales and demolitions | Sales by scheme, 1980-81 onwards | `sh_sales()` |
| Affordable housing supply | New affordable homes, 1991-92 onwards | `sh_supply()` |
| Regulator of Social Housing returns | Housing association stock and rents, 2017 onwards | `sh_rsh("")` |
| CORE lettings | New social lettings, England, 1995-96 onwards | `sh_core("")` |
| Revenue and capital outturn | Council housing finance: capital from 2000-01, spending from 2007-08, Housing Revenue Account from 2012-13 | `sh_housing_finance()` |

An empty pair of quotes lists what a source holds: `sh_lahs("")` gives every LAHS variable, `sh_rsh("")` the Regulator's, and `sh_core("")` the CORE tables. `sh_live_table()` with nothing in the brackets lists the numbered tables, and `sh_sources()` lists every file with a link to its page on GOV.UK. Each result says where it came from when it is used, for example `Source: LAHS (cc1a)` or `Source: Live Table 115`, and `sh_cite()` gives the wording to cite.

The package also puts every year on consistent council boundaries, works out totals and rates such as the vacancy rate, and says where each figure came from and how to cite it.

How to load
------

`sh_load()` puts whole tables in your workspace under plain names, where they show in the Environment pane in RStudio and open with a click. Loading all of them is a download of approximately 99 MB. The files are kept in the package's cache folder, on Windows `C:\Users\<your name>\AppData\Local\R\cache\R\socialhousingR`, and `sh_cache_dir()` gives the folder on your computer.

Every loaded table has the same shape, a row for each place and year and a column for each variable. Tables by local authority give each one's region in a `region` column after its name. `finance` also says what kind of authority each row is in a `class` column, such as London Borough, Shire District or Shire County, and names county councils as such ("Somerset County Council"). Years are financial years, April to March. `year` is the label, such as `"2012-13"`. `year_start` is the same year as a number, the year it begins in, so 2012 means 2012-13. The same goes wherever a function takes years as numbers: `years = 2010:2024` is 2010-11 to 2024-25. In `supply` the columns are named by activity, landlord and tenure, for example `completions_la_social_rent`, and in `sales` by landlord and scheme, for example `la_rtb_sales`.

```r
library(socialhousingR)
library(tidyverse)

sh_load()  # lists the tables it can load
sh_load("all")  # loads every table
```

The examples below start from seven loaded tables. Run this once, then open any table to see what there is to chart: `View(lahs)`, `names(rents)`, `names(finance)`.

```r
sh_load(c("lahs", "supply", "rsh", "ha_homes", "hbt", "rents", "finance"))  # seven tables appear in your workspace
```

Once you know which variables you want, each table's own function fetches just those, for example `sh_lahs(c("council stock", "waiting list"))`.

Examples
------

**Right to Buy sales in England since 1980.** Every council's sales, added up and charted.

```r
england <- sh_totals(lahs, variable = "rtb_sales")
sh_plot(england)

# or by hand from the loaded table
lahs %>%
  filter(year >= "1980-81") %>%
  group_by(year) %>%
  summarise(rtb_sales = sum(rtb_sales, na.rm = TRUE)) %>%
  ggplot(aes(year, rtb_sales, group = 1)) +
  geom_line(colour = "#0072B2", linewidth = 0.8) +
  geom_point(colour = "#0072B2", size = 1.6) +
  scale_x_discrete(breaks = c("1980-81", "1985-86", "1990-91", "1995-96", "2000-01",
                              "2005-06", "2010-11", "2015-16", "2020-21")) +
  scale_y_continuous(labels = scales::comma) +
  labs(title = "RTB sales", x = "Financial year", y = "Homes",
       caption = "Right to Buy dwellings sold.\nSource: MHCLG, Local Authority Housing Statistics (b2aa).") +
  theme_minimal(base_size = 12) +
  theme(legend.position = "bottom", panel.grid.minor = element_blank(),
        plot.title = element_text(face = "bold", size = 14),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.background = element_rect(fill = "white", colour = NA),
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5))
```

<img src="/images/rtb-sales-england.svg" alt="Right to Buy sales in England by year, 1980-81 to 2024-25" style="width: 100%; max-width: 720px; height: auto;">

`england` has a row for every year from 1980-81. The table below shows only six of them, picked with the lines under here. Years written like `"1982-83"` sort in order, so they can be filtered with `>=` and `<=` as well.

```r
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
regions <- sh_totals(lahs, variable = "waiting_list", by = "region")
sh_plot(regions)

# or by hand from the loaded table, using its region column
lahs %>%
  filter(year >= "1986-87") %>%
  group_by(region, year) %>%
  summarise(waiting_list = sum(waiting_list, na.rm = TRUE)) %>%
  ggplot(aes(year, waiting_list, colour = region, group = region)) +
  geom_line(linewidth = 0.8) +
  geom_point(size = 1.6) +
  scale_colour_manual(values = c("#0072B2", "#D55E00", "#009E73", "#CC79A7", "#E69F00",
                                 "#56B4E9", "#000000", "#F0E442", "#882255")) +
  scale_x_discrete(breaks = c("1986-87", "1991-92", "1996-97", "2001-02",
                              "2006-07", "2011-12", "2016-17", "2021-22")) +
  scale_y_continuous(labels = scales::comma) +
  labs(title = "Waiting list", x = "Financial year", y = "Households", colour = NULL,
       caption = "Households on housing register (or waiting list).\nSource: MHCLG, Local Authority Housing Statistics (cc1a).") +
  guides(colour = guide_legend(ncol = 3)) +
  theme_minimal(base_size = 12) +
  theme(legend.position = "bottom", panel.grid.minor = element_blank(),
        plot.title = element_text(face = "bold", size = 14),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.background = element_rect(fill = "white", colour = NA),
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5))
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

**A map by local authority.** Average weekly social rent charged by housing associations in 2025-26, with the default colours, blue for the lowest through white to red for the highest. Give your own with `colours = c("navy", "gold")`, or `colours = "viridis"` for a colour-blind-safe scale. `sh_rsh()` reads the Regulator of Social Housing's data, and that covers housing associations only. `ha_social_rent_net` is the net rent on general needs homes let at social rent. Affordable Rent is a separate variable, `ha_affordable_rent_gross`. It is only published gross, with service charges included. Council rents are in `sh_rents()`.

```r
sh_map(rsh, variable = "ha_social_rent_net")     # housing association social rent, general needs

# or by hand from the loaded table, joined to the council boundaries
sh_boundaries() %>%
  left_join(filter(rsh, year == "2025-26"), by = "la_code") %>%
  ggplot() +
  geom_sf(aes(fill = ha_social_rent_net), colour = "grey55", linewidth = 0.15) +
  scale_fill_gradientn(colours = c("#2166AC", "#F7F7F7", "#B2182B"),
                       labels = scales::label_currency(prefix = "£")) +
  labs(title = "Housing association social rent, net", subtitle = "England, 2025-26",
       fill = "£ per week",
       caption = paste("General needs social rent: average weekly net rent, at 31 March.",
                       "Source: Regulator of Social Housing, Statistical Data Return.",
                       "Boundaries: Office for National Statistics. Contains OS data © Crown copyright and database right.",
                       sep = "\n")) +
  theme_void(base_size = 12) +
  theme(plot.background = element_rect(fill = "white", colour = NA),
        plot.title = element_text(face = "bold", size = 14),
        plot.subtitle = element_text(colour = "#4D4D4D"),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5),
        plot.margin = margin(10, 10, 10, 10))
```

<img src="/images/ha-rent-map.png" alt="Map of average weekly housing association net rent by local authority, England, 2025-26" style="width: 100%; max-width: 620px; height: auto;">

The five highest and five lowest of the 296 local authorities on the map come from the same table.

```r
latest <- rsh %>%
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

**A total, an average or a change over several years.** Give `years` a run of years and `summarise` says what to do with them. `"total"` adds them up, `"average"` gives the yearly average (mean) and `"change"` gives the percentage change from the first year to the last. On a map each place is shaded by that one figure. On a chart each place gets a bar. Councils that have since merged are counted together, so the figures sit on today's boundaries. For a rate, such as the vacancy rate, the change is in percentage points.

```r
sh_map(lahs, variable = "rtb_sales", region = "North East", years = 2010:2024, summarise = "total")
sh_map(lahs, variable = "waiting_list", region = "North East", years = 2010:2024, summarise = "average")
sh_map(lahs, variable = "waiting_list", region = "North East", years = 2010:2024, summarise = "change")
sh_plot(lahs, variable = "rtb_sales", region = "North East", years = 2010:2024, summarise = "total")   # a bar for each council
```

<img src="/images/waiting-list-average-north-east.svg" alt="Map of the North East shaded by the average number of households on council waiting lists, 2010-11 to 2024-25" style="width: 100%; max-width: 560px; height: auto;">

`ha_homes` counts housing association homes in each district on 1 April, so this maps the change in each London borough between 2010 and 2025. On a map of change white is no change, blue a fall and red a rise. London as a whole went from 370,300 to 431,040 homes.

```r
sh_map(ha_homes, region = "London", years = 2009:2024, summarise = "change") +
  labs(title = "Change in housing association homes, London",
       subtitle = "1 April 2010 to 1 April 2025")

# or work out the change by hand from the loaded table
change <- ha_homes %>%
  sh_areas(region = "London") %>%
  group_by(la_code) %>%
  mutate(change = 100 * (ha_homes / ha_homes[year == "2009-10"] - 1)) %>%
  ungroup() %>%
  filter(year == "2024-25")

sh_map(change, value = "change", region = "London") +
  labs(title = "Change in housing association homes, London",
       subtitle = "1 April 2010 to 1 April 2025", fill = "% change")
```

<img src="/images/ha-homes-change-london.svg" alt="Map of London boroughs shaded by the percentage change in housing association homes between 1 April 2010 and 1 April 2025" style="width: 100%; max-width: 620px; height: auto;">

**Two tables on one chart.** The loaded tables are ordinary tables, so they go straight into `dplyr` and `ggplot2`. This sets council homes sold under Right to Buy against the affordable homes councils completed, from 1991-92, the first year of the supply figures. Completed homes include acquisitions as well as new build.

```r
# Council homes sold under Right to Buy, and affordable homes councils completed, by year
sold  <- lahs   %>% group_by(year) %>% summarise(sold = sum(rtb_sales, na.rm = TRUE))
built <- supply %>% group_by(year) %>% summarise(built = sum(across(starts_with("completions_la_"))))

# Both series on one chart
inner_join(sold, built, by = "year") %>%
  tidyr::pivot_longer(-year, names_to = "series", values_to = "homes") %>%
  ggplot(aes(year, homes / 1000, colour = series, group = series)) +
  geom_line(linewidth = 0.8) +
  geom_point(size = 1.6) +
  scale_colour_manual(values = c(built = "#0072B2", sold = "#D55E00"),
                      labels = c(built = "Completed by councils", sold = "Sold under Right to Buy")) +
  scale_x_discrete(breaks = c("1991-92", "1996-97", "2001-02", "2006-07",
                              "2011-12", "2016-17", "2021-22")) +
  labs(title = "Council homes sold and council homes built, England",
       x = "Financial year", y = "Thousand homes a year", colour = NULL,
       caption = "Source: MHCLG, Local Authority Housing Statistics and affordable housing supply.") +
  theme_minimal(base_size = 12) +
  theme(legend.position = "bottom", panel.grid.minor = element_blank(),
        plot.title = element_text(face = "bold", size = 14),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.background = element_rect(fill = "white", colour = NA),
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5))
```

<img src="/images/rtb-sold-and-built.svg" alt="Line chart of council homes sold under Right to Buy and affordable homes completed by councils in England, 1991-92 to 2024-25" style="width: 100%; max-width: 720px; height: auto;">

**Homes by tenure since 1969.** `hbt` is the national series of homes by tenure, with a row for each year and a column for each tenure. Give `sh_plot()` several variables for one place and it draws a line for each. `smooth = TRUE` draws each line as a smooth curve through its figures and leaves the points off.

```r
tenures <- c("owner_occupied", "private_rented", "local_authority", "housing_association", "other_public_sector")

sh_plot(hbt, variable = tenures, years = 1969:2024, smooth = TRUE) +
  labs(title = "Homes by tenure, England")

# or by hand from the loaded table, with the tenures stacked into one column
hbt %>%
  filter(year >= "1969-70") %>%
  select(year, "Owner occupied" = owner_occupied, "Private rented" = private_rented,
         "Local authority" = local_authority, "Housing association" = housing_association,
         "Other public sector" = other_public_sector) %>%
  tidyr::pivot_longer(-year, names_to = "tenure", values_to = "homes", values_drop_na = TRUE) %>%
  ggplot(aes(year, homes, colour = tenure, group = tenure)) +
  geom_line(linewidth = 0.8) +
  scale_colour_manual(values = c("#0072B2", "#D55E00", "#009E73", "#CC79A7", "#E69F00")) +
  scale_x_discrete(breaks = c("1970-71", "1980-81", "1990-91", "2000-01", "2010-11", "2020-21")) +
  scale_y_continuous(labels = scales::comma) +
  labs(title = "Homes by tenure, England", x = "Financial year", y = "Homes", colour = NULL,
       caption = "Source: MHCLG, Live Table 104.") +
  guides(colour = guide_legend(ncol = 3)) +
  theme_minimal(base_size = 12) +
  theme(legend.position = "bottom", panel.grid.minor = element_blank(),
        plot.title = element_text(face = "bold", size = 14),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.background = element_rect(fill = "white", colour = NA),
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5))
```

<img src="/images/tenure-england.svg" alt="Line chart of homes in England by tenure, 1969-70 to 2024-25: owner occupied, private rented, local authority, housing association and other public sector" style="width: 100%; max-width: 720px; height: auto;">

**Council and housing association rents.** `rents` has the average weekly rent in each district to 2022-23, in the pounds of each year, with a column for council homes and a column for housing association homes.

```r
rents %>%
  filter(la_name %in% c("Hackney", "Islington"), year == "2022-23") %>%
  select(la_name, council_rent, ha_rent)
#> la_name     council_rent   ha_rent
#> Hackney           107.67    128.57
#> Islington         127.91    136.13
```

**Spending on temporary accommodation, in real terms.** `finance` has council housing spending, income and capital in thousands of pounds, with a column for each variable. `sh_notes(finance)` says what each one is.

Money in the package is in cash terms, the £s of the year it was spent. `sh_deflate()` adds a `value_real` column in the prices of the latest year, here 2025-26, using HM Treasury's [GDP deflator](https://www.gov.uk/government/collections/gdp-deflators-at-market-prices-and-money-gdp). Each cash figure is multiplied by the deflator index for 2025-26 and divided by the index for its own year. `sh_deflators()` shows the series and the release it came from. In cash terms this spending rose 3.7 times between 2008-09 and 2024-25. In real terms it rose 2.5 times.

```r
ta <- sh_totals(finance, variable = "ta_gross") %>%
  filter(year <= "2024-25") %>%
  sh_deflate(value = "ta_gross")

sh_plot(ta, value = "value_real")

# or by hand from the loaded table
finance %>%
  filter(!is.na(ta_gross), year <= "2024-25") %>%
  group_by(year) %>%
  summarise(ta_gross = sum(ta_gross)) %>%
  sh_deflate(value = "ta_gross") %>%
  ggplot(aes(year, value_real, group = 1)) +
  geom_line(colour = "#0072B2", linewidth = 0.8) +
  geom_point(colour = "#0072B2", size = 1.6) +
  scale_x_discrete(breaks = c("2008-09", "2010-11", "2012-13", "2014-15", "2016-17",
                              "2018-19", "2020-21", "2022-23", "2024-25")) +
  scale_y_continuous(labels = scales::comma) +
  labs(title = "TA gross (real terms, 2025-26 prices)", x = "Financial year", y = "£ thousand",
       caption = "Temporary accommodation: total (gross) expenditure.\nSource: MHCLG, Revenue outturn (RO4, RS) and capital outturn (COR).") +
  theme_minimal(base_size = 12) +
  theme(legend.position = "bottom", panel.grid.minor = element_blank(),
        plot.title = element_text(face = "bold", size = 14),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.background = element_rect(fill = "white", colour = NA),
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5))
```

<img src="/images/ta-spend-england.svg" alt="Line chart of gross spending on temporary accommodation by councils in England, 2008-09 to 2024-25, in thousands of pounds at 2025-26 prices" style="width: 100%; max-width: 720px; height: auto;">

**One hexagon for each council.** A map drawn by land area hands most of the page to Northumberland and Cornwall, while five of the ten longest waiting lists are in London boroughs you can barely see. [hexmap](https://github.com/mitchelloharawild/hexmap), by Mitchell O'Hara-Wild and Emi Tanaka, swaps every council for a hexagon of the same size and keeps it close to where it sits on the map. It is not on CRAN yet, so it installs from GitHub. I took the idea from Emi Tanaka's slides, [Visualising Spatial Data in R](https://emitanaka.org/slides/SARA2026/).

The loaded tables keep the code each source gave a council, and LAHS still lists Barnsley and Sheffield under their old ones. Asking for `geography = "latest"` puts every council on the code the boundaries use. `anti_join()` then shows any council left without a figure.

```r
library(sf)
library(hexmap)      # remotes::install_github("mitchelloharawild/hexmap")

councils <- sh_boundaries()
set.seed(2026)                                              # hexmap shuffles a little, so this gives the same map each time
hexes    <- hexmap(councils, layout_shape(region_name))     # regions stay in one piece

waiting <- sh_lahs("waiting list", years = 2024, geography = "latest") %>%
  mutate(households = cut(waiting_list, c(0, 1000, 2500, 5000, 10000, Inf), include.lowest = TRUE,
                          labels = c("Under 1,000", "1,000 to 2,499", "2,500 to 4,999",
                                     "5,000 to 9,999", "10,000 or more")))

anti_join(councils, waiting, by = "la_code")     # no rows, so every council has its figure

bind_rows(councils %>% st_transform(st_crs(hexes)) %>% mutate(map = "By land area"),
          hexes %>% mutate(map = "One hexagon for each council")) %>%
  left_join(waiting, by = "la_code") %>%
  ggplot() +
  geom_sf(aes(fill = households), colour = "white", linewidth = 0.1) +
  facet_wrap(~ map) +
  scale_fill_brewer(palette = "Blues") +
  labs(title = "Households on council waiting lists", subtitle = "England, 31 March 2025",
       fill = "Households",
       caption = paste("Households on housing register (or waiting list).",
                       "Source: MHCLG, Local Authority Housing Statistics (cc1a).",
                       "Boundaries: Office for National Statistics. Contains OS data © Crown copyright and database right.",
                       sep = "\n")) +
  theme_void(base_size = 12) +
  theme(plot.background = element_rect(fill = "white", colour = NA),
        plot.title = element_text(face = "bold", size = 14),
        plot.subtitle = element_text(colour = "#4D4D4D"),
        strip.text = element_text(size = 11, margin = margin(8, 0, 6, 0)),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5),
        plot.margin = margin(10, 10, 10, 10))
```

<img src="/images/waiting-list-hex.svg" alt="Two maps of households on council waiting lists in England at 31 March 2025, one drawn by land area and one with a hexagon of the same size for each council" style="width: 100%; max-width: 820px; height: auto;">

**Greying out a rate that rests on very little.** Pendle council owns one home and it is empty, so its vacancy rate is 100%. Coloured by that rate, Pendle would look like the worst place in England for empty homes. Here a council only gets a colour if it owns 1,000 homes or more. The other 136 are grey, and 26 of those own no homes at all. The hexagons are the ones made above.

```r
empty <- sh_lahs(c("vacancy rate", "council stock"), years = 2024, geography = "latest") %>%
  mutate(rate = cut(vacancy_rate, c(0, 1, 2, 3, 4, 100), include.lowest = TRUE,
                    labels = c("Under 1%", "1 to 2%", "2 to 3%", "3 to 4%", "4% or more")),
         rate = if_else(council_stock >= 1000, rate, NA))     # too few homes for a rate to mean much

hexes %>%
  left_join(empty, by = "la_code") %>%
  ggplot() +
  geom_sf(aes(fill = rate), colour = "white", linewidth = 0.2) +
  scale_fill_brewer(palette = "Blues", na.value = "grey88",
                    labels = ~ replace_na(.x, "Fewer than 1,000 homes")) +
  labs(title = "Empty council homes", subtitle = "England, 31 March 2025",
       fill = "Share of council homes",
       caption = paste("Vacant council homes as a percentage of council homes. One hexagon for each council.",
                       "Grey: the council owns fewer than 1,000 homes, or none.",
                       "Source: MHCLG, Local Authority Housing Statistics (a1a; calculated from e1a, a1a).",
                       sep = "\n")) +
  theme_void(base_size = 12) +
  theme(plot.background = element_rect(fill = "white", colour = NA),
        plot.title = element_text(face = "bold", size = 14),
        plot.subtitle = element_text(colour = "#4D4D4D"),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5),
        plot.margin = margin(10, 10, 10, 10))
```

<img src="/images/empty-homes-hex.svg" alt="Hexagon map of empty council homes as a share of council homes in England at 31 March 2025, with councils that own fewer than 1,000 homes in grey" style="width: 100%; max-width: 620px; height: auto;">

Of the councils with a colour, Woking has the highest rate, 11.0%.

**Every council in a row.** Sorting the councils from lowest to highest shows how far the ends are from the middle. Half of the 138 councils here count fewer than 3% of their homes as not decent. Birmingham counts 72.5%. Each figure is the council's own count of homes that do not meet the Decent Homes Standard.

```r
not_decent <- lahs %>%
  filter(year == "2024-25", council_stock >= 1000) %>%
  mutate(share = 100 * nondecent_homes_year_end_f16_version / council_stock) %>%
  filter(!is.na(share)) %>%
  arrange(share) %>%
  mutate(place = row_number())

ggplot(not_decent, aes(place, share)) +
  geom_point(colour = "#0072B2", size = 1.6) +
  geom_text(data = filter(not_decent, share > 25), aes(label = la_name),
            hjust = 1, nudge_x = -2.5, size = 3.4, colour = "#4D4D4D") +
  scale_y_continuous(labels = scales::label_percent(scale = 1)) +
  labs(title = "Council homes that are not decent", subtitle = "England, 31 March 2025",
       x = "Councils, lowest to highest", y = "Share of the council's homes",
       caption = paste("Number of non-decent dwellings as at 31 March, as a share of council homes.",
                       "Councils with 1,000 homes or more that gave a figure.",
                       "Source: MHCLG, Local Authority Housing Statistics (f16a, a1a).", sep = "\n")) +
  theme_minimal(base_size = 12) +
  theme(panel.grid.minor = element_blank(), panel.grid.major.x = element_blank(),
        axis.text.x = element_blank(),
        plot.title = element_text(face = "bold", size = 14),
        plot.subtitle = element_text(colour = "#4D4D4D"),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.background = element_rect(fill = "white", colour = NA),
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5))
```

<img src="/images/non-decent-councils.svg" alt="Dot plot of the share of council homes that are not decent in each council in England at 31 March 2025, sorted from lowest to highest, with Kensington and Chelsea, Southampton and Birmingham labelled" style="width: 100%; max-width: 720px; height: auto;">

**Sold and built, council by council.** Since 2012-13, 171 councils have sold homes under Right to Buy and 20 of them built more than they sold. `new_builds` counts homes the council built itself, so homes it bought are left out, unlike the supply figures in the chart further up.

```r
replaced <- sh_lahs(c("rtb sales", "new builds"), years = 2012:2024, geography = "latest") %>%
  group_by(la_name) %>%
  summarise(sold = sum(rtb_sales, na.rm = TRUE), built = sum(new_builds, na.rm = TRUE)) %>%
  filter(sold > 0)

ggplot(replaced, aes(sold, built)) +
  geom_abline(slope = 1, intercept = 0, colour = "grey60", linetype = "dashed") +
  geom_point(colour = "#0072B2", size = 1.8, alpha = 0.7) +
  ggrepel::geom_text_repel(data = filter(replaced, sold > 3000 | built > 1000), aes(label = la_name),
                           size = 3.4, colour = "#4D4D4D", segment.colour = "grey70",
                           min.segment.length = 0, seed = 1) +     # install.packages("ggrepel"), keeps the names apart
  scale_x_continuous(labels = scales::comma) +
  scale_y_continuous(labels = scales::comma) +
  labs(title = "Council homes sold and built, by council", subtitle = "England, 2012-13 to 2024-25",
       x = "Sold under Right to Buy", y = "Built by the council",
       caption = paste("Right to Buy dwellings sold, and new builds during year. Each dot is a council that sold a home.",
                       "Councils above the dashed line built more homes than they sold.",
                       "Source: MHCLG, Local Authority Housing Statistics (b2aa, a4c).", sep = "\n")) +
  theme_minimal(base_size = 12) +
  theme(panel.grid.minor = element_blank(),
        plot.title = element_text(face = "bold", size = 14),
        plot.subtitle = element_text(colour = "#4D4D4D"),
        plot.title.position = "plot", plot.caption.position = "plot",
        plot.background = element_rect(fill = "white", colour = NA),
        plot.caption = element_text(hjust = 0, colour = "#4D4D4D", size = 8.5))
```

<img src="/images/sold-and-built-councils.svg" alt="Scatter plot of council homes sold under Right to Buy against homes built by the council, for each council in England, 2012-13 to 2024-25" style="width: 100%; max-width: 720px; height: auto;">

**Choosing places.** `variable` is the name of the column to plot, and a table with many columns needs it. Names of places can be typed loosely, and a minus sign leaves places out.

```r
sh_plot(lahs, variable = "waiting_list", la = c("Hackney", "Islington"))
sh_plot(lahs, variable = "waiting_list", region = "London", la = -c("Hackney", "Islington"))
sh_map(rsh, variable = "ha_social_rent_net", region = "London")
sh_find("empty homes")     # search for anything else in plain words
```

**Your own caption.** Every chart and map says where its figures came from, underneath. To write your own, turn that off and add yours.

```r
sh_plot(lahs, variable = "waiting_list", la = "Hackney", cite = FALSE) +
  labs(caption = "My own caption")
```

Published figures reproduced
------

The package reproduces figures published by MHCLG, Shelter, the National Audit Office and academic work. Five of them, each a different kind of calculation and each matched to its published figure, with the code.

```r
sh_load(c("lahs", "sales", "rtb", "hbt", "finance"))
```

`sh_totals()` adds up every council for each year, and `variable` is the column to add up.

**1. "There were 1.34 million households on local authority housing registers" at 31 March 2025 (MHCLG, 2025).**

```r
sh_totals(lahs, variable = "waiting_list") %>% filter(year == "2024-25")
#> 1,340,527
```

**2. Right to Buy sales "peaked at 167,000 in 1982/83" (Tunstall, 2020).**

```r
sh_totals(sales, variable = "la_rtb_sales") %>% arrange(desc(la_rtb_sales))   # highest year first
#> 1982-83   167,123
```

**3. "Between 1980/81 and 2017/18, 1.9 million council homes and 0.1 million housing association homes were bought in England" (Tunstall, 2020).** The council figure matches every kind of council sale. Right to Buy alone gives 1.84 million. The housing association figure matches sales to sitting tenants. All housing association sales come to 0.24 million.

```r
# every kind of sale, added up over the years
sold <- sales %>%
  filter(year >= "1980-81", year <= "2017-18") %>%
  summarise(across(ends_with("_sales"), ~ sum(.x, na.rm = TRUE)))

sold %>% select(starts_with("la_")) %>% sum()   # all council sales
#> 1,882,682
sold$la_rtb_sales                               # Right to Buy alone
#> 1,843,801
sold %>% select(starts_with("ha_")) %>% sum()   # all housing association sales
#> 240,548
sold$ha_sitting_tenant_sales                    # to sitting tenants
#> 124,585
```

**4. "1.8 million properties in England were purchased under RTB between 1980/81 and 2013/14. The number of dwellings owned by local authorities in England declined from 5.1 million in 1980 to 1.7 million in 2014." (Cole et al., 2015).**

```r
sh_totals(rtb, variable = "rtb_sales") %>%
  filter(year >= "1980-81", year <= "2013-14") %>%
  summarise(sum(rtb_sales))
#> 1,793,166

hbt %>% filter(year %in% c("1980-81", "2013-14")) %>% select(year, local_authority)
#> 1980-81   5,118,000
#> 2013-14   1,668,772
```

**5. "£2.13 billion spent on temporary accommodation by local authorities in 2023-24" (National Audit Office, 2025).**

```r
sh_totals(finance, variable = "ta_gross") %>% filter(year == "2023-24")   # in thousands of pounds
#> 2,127,183
```

Sources, in alphabetical order:

- Cole, I., Green, S., McCarthy, L. and Pattison, B. (2015) *The Impact of the Existing Right to Buy and the Implications for the Proposed Extension of Right to Buy to Housing Associations*. CRESR, Sheffield Hallam University.
- MHCLG (2025) *Social housing lettings in England, tenants: April 2024 to March 2025*.
- National Audit Office (2025) *Local government financial sustainability*.
- Tunstall, B. (2020) *The Fall and Rise of Social Housing: 100 Years on 20 Estates*. Bristol: Policy Press, chapter 14.

`?sh_worked_examples` in the package has all eleven, each with its source and code.

Status
------

The package is live at the time you are reading this. If something looks wrong or you would like to make suggestions, please [open an issue](https://github.com/nefemanuel/socialhousingR/issues) or drop me an email!

<style>
.copy-code { display: block; margin: -0.9em 0 1.3em auto; padding: 0.2em 0.8em; font-size: 0.72em; font-family: inherit; color: #333; background: #f2f3f3; border: 1px solid #c9cdd0; border-radius: 4px; cursor: pointer; }
.copy-code:hover, .copy-code:focus { background: #e3e6e8; }
</style>
<script>
document.addEventListener("DOMContentLoaded", function () {
  var blocks = document.querySelectorAll("div.highlighter-rouge:not(.language-text):not(.language-plaintext), figure.highlight");
  Array.prototype.forEach.call(blocks, function (block) {
    var pre = block.querySelector("pre");
    if (!pre) { return; }
    var button = document.createElement("button");
    button.type = "button";
    button.className = "copy-code";
    button.textContent = "Copy";
    button.setAttribute("aria-label", "Copy the code above");
    button.addEventListener("click", function () {
      var text = pre.innerText.replace(/\n+$/, "");
      var done = function () { button.textContent = "Copied"; setTimeout(function () { button.textContent = "Copy"; }, 1500); };
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(done);
      } else {
        var area = document.createElement("textarea");
        area.value = text; document.body.appendChild(area); area.select();
        document.execCommand("copy"); document.body.removeChild(area); done();
      }
    });
    block.insertAdjacentElement("afterend", button);
  });
});
</script>
