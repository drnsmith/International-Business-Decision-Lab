# Shared scenario and data

*International Business Decision Lab · Dr Natalya Smith · Proposed teaching resource, not yet evaluated in the classroom.*

[← Back to the repository overview](../README.md)

> **Kōwhai Outdoor Co.** *(fictional)* is a New Zealand maker of outdoor clothing and equipment, selling mainly in New Zealand through its own stores and online. The board wants to enter one new market within two years. The shortlist is Australia, Vietnam and Indonesia.

**Country data (real).** World Bank, 2025 values, retrieved December 2026.

| Measure | Australia | Vietnam | Indonesia |
|---|---|---|---|
| GDP (US$ billion) | 1,798.5 | 514.7 | 1,445.6 |
| Population (millions) | 27.6 | 101.6 | 285.7 |
| GDP per capita (US$) | 65,130 | 5,066 | 5,060 |
| GDP growth (%) | 1.35 | 8.02 | 5.11 |
| Government effectiveness | 1.75 | 0.18 | 0.26 |
| Regulatory quality | 1.67 | -0.14 | 0.11 |
| Control of corruption | 1.84 | -0.11 | -0.51 |
| Institutional distance from New Zealand | 0.12 | 1.90 | 1.92 |

Governance measures are Worldwide Governance Indicators estimates (about -2.5 to +2.5, higher is better), built from surveys and expert assessments, each with a margin of error. Institutional distance is the average absolute gap from New Zealand (government effectiveness 1.87, regulatory quality 1.85, control of corruption 1.89) on the three governance measures. Sources: World Bank World Development Indicators and Worldwide Governance Indicators.

**Written for the exercise.** The firm, the AI recommendation, the regional risk briefing in Lesson 3 and the shock events are written for teaching and labelled as such in the application.

The data make the decision a genuine trade-off. Australia is the largest, richest and institutionally closest market but grows slowly. Vietnam grows fastest. Indonesia has the largest population. Both are institutionally distant from New Zealand.

## Refreshing the data

The values sit in the `REAL` and `NZ` objects in `index.html`. To update them, retrieve the latest year from the World Bank API for Australia (AUS), Vietnam (VNM), Indonesia (IDN) and New Zealand (NZL):

| Measure | World Bank indicator code |
|---|---|
| GDP (current US$) | `NY.GDP.MKTP.CD` |
| GDP per capita (current US$) | `NY.GDP.PCAP.CD` |
| GDP growth (annual %) | `NY.GDP.MKTP.KD.ZG` |
| Population | `SP.POP.TOTL` |
| Government effectiveness | `GOV_WGI_GE.EST` |
| Regulatory quality | `GOV_WGI_RQ.EST` |
| Control of corruption | `GOV_WGI_CC.EST` |

Institutional quality and institutional distance are calculated in the page from the three governance estimates.
