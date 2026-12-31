# Practice dashboard: five-client portfolio, 26 weeks

> **Every number on this page is invented** to demonstrate reporting method. It is not client data or a result I achieved.

Source file: [portfolio-26-weeks.csv](../data/portfolio-26-weeks.csv) (130 rows).

## Scorecard
| Client | Sessions | Orders | Conversion | Revenue | Spend | Revenue / spend | On time |
|---|---|---|---|---|---|---|---|
| Client A (retail) | 186,287 | 3,302 | 1.77% | $198,278 | $45,088 | 4.4x | 92% |
| Client B (SaaS) | 234,898 | 4,374 | 1.86% | $257,877 | $63,415 | 4.1x | 92% |
| Client C (wellness) | 283,909 | 5,672 | 2.00% | $344,917 | $78,799 | 4.4x | 90% |
| Client D (auto parts) | 329,202 | 6,804 | 2.07% | $410,099 | $99,036 | 4.1x | 92% |
| Client E (services) | 375,381 | 8,119 | 2.16% | $498,498 | $122,510 | 4.1x | 91% |

## Weekly revenue, all clients
```mermaid
%%{init: {'themeVariables': {'xyChart': {'plotColorPalette': '#14906f'}}}}%%
xychart-beta
  title "Invented weekly revenue (USD)"
  x-axis "Week" 1 --> 26
  y-axis "USD" 0 --> 99173
  line [58815, 53256, 51665, 58232, 61008, 58440, 61978, 63039, 62151, 61283, 61750, 63351, 64239, 62936, 67419, 65796, 73019, 68013, 70541, 73376, 73024, 67484, 70231, 78628, 73757, 86238]
```

## Revenue mix
```mermaid
pie
  title Share of invented revenue
  "Client A (retail)" : 198278
  "Client B (SaaS)" : 257877
  "Client C (wellness)" : 344917
  "Client D (auto parts)" : 410099
  "Client E (services)" : 498498
```

## How to read it
Total invented revenue is $1,709,669. Start with conversion and revenue-to-spend, then on-time delivery. A client with rising sessions but weak conversion needs page and offer work before more traffic. Revenue / spend is not profit or ROI, because product costs are excluded.
