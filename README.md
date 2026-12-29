# PA Well Watch

Interactive maps of where, when and how natural gas wells were drilled in Pennsylvania from 2000 to 2023.

**Live site: [shubhamupreti49.github.io/PA-Well-Watch](https://shubhamupreti49.github.io/PA-Well-Watch/)**

## What it shows

The site covers 34,518 gas wells with a recorded drilling start date.

| Period | Wells drilled | Horizontal |
| :-- | --: | --: |
| 2000–2004 | 7,329 | 0% |
| 2005–2009 | 13,185 | 5.7% |
| 2010–2014 | 8,534 | 82.3% |
| 2015–2019 | 3,475 | 99.6% |
| 2020–2023 (four years) | 1,995 | 99.7% |

Over this period, drilling shifted from vertical to horizontal wells and concentrated in the northeast and southwest of the state.

## Data and method

- **Source:** Pennsylvania DEP oil and gas well records, from the PASDA MapServer (layer 22, May 2026 release; 223,912 records)
- **Maps:** made in R with ggplot2
- **Limitation:** about 38% of horizontal wells have no recorded start date, so they are left out and the counts are conservative

The repository holds the finished report as one self-contained file, `index.html`.

## Context

Made by [Shubham Upreti](https://shubhamupreti.com.np) during Hackman Summer Research 2026 at Franklin & Marshall College.
