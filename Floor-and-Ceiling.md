# Floor and Ceiling Counties

> **\*2026 figures are UNOFFICIAL.** The California Secretary of State (SOS) results site, electionresults.sos.ca.gov, labels the November 3, 2026 general election results "Unofficial" (semi-final unofficial results with county updates; statewide figures as of November 19, 2026, 1:59 p.m. Pacific; pulled November 19, 2026). Counties are still in the canvass: the SOS Unprocessed Ballots Report (as of 11/18/2026 5:33 p.m.) estimated 100,313 ballots statewide still to process, plus 96,238 ballots left to cure. Counties must report final official results by December 4, 2026, and the SOS certifies on December 11, 2026, so these pages need a re-run after certification. 2022 figures are the certified Statement of Vote (certificate dated the 16th day of December, 2022). **P** = Democratic share of registered voters in the SOS 15-day Report of Registration (close of registration: as of October 24, 2022 and as of October 19, 2026). Governor race only. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. These pages measure a pattern; they make no claim about intent, fraud or cause.

## How to read floor and ceiling counties

The **ceiling** counties are the five with the largest ΔG: where the Democratic share of ballots outran the Democratic share of registration by the most between 2022 and 2026\*. The **floor** counties are the five with the most Republican registration baseline (lowest 2022 P). Looking at both shows whether the biggest movements came from places with few Democrats to begin with.

## Terminology

- **Ceiling counties**: the five largest ΔG.
- **Floor counties**: the five lowest 2022 Democratic registration shares (P 2022).
- **Loss counties**: the Democratic registration count fell between the two 15-day reports. Only these run the residual step.
- **Non-loss counties**: the Democratic registration count rose or held.
- **Narrowed-out counties**: counties whose Cook's distance is above four divided by n, or whose externally studentized residual is beyond two and a half in absolute value, in either year's G-on-P fit.

## Floor and ceiling constants

| Constant | Counties | Median ΔG\* | Mean ΔG\* |
|---|---|---|---|
| **Floor constant** | the five floor counties (Lassen, Modoc, Shasta, Tehama, Calaveras) | **+8.61** | +8.02 |
| **Ceiling constant** (largest metro counties) | Los Angeles, San Diego, Orange | **+8.17** | +8.38 |
| Ceiling constant, six counties | + Riverside, San Bernardino, Santa Clara | **+8.58** | +9.38 |
| Ceiling counties (five largest ΔG) | Colusa, Merced, Tulare, Kings, Kern | +15.44 | +15.81 |
| Statewide | all 58 counties | +8.08 | +8.75 |

The constants are medians, which keeps one county from dominating a small group. Kansas's metro ceiling uses its three metro-core counties (Johnson, Sedgwick, Wyandotte); for California this page uses the three most populous counties (Census Vintage 2025), and the six-county row adds the next three. Between the floor and the metro ceiling, ΔG does not climb with county size in California: +0.17 points per tenfold population (r = 0.03, p = 0.79), essentially flat.

## Ceiling and floor detail

Largest to smallest population.

| County | Group | P 2022 | P 2026\* | S 2022 | S 2026\* | ΔG\* | Loss county |
|---|---|---|---|---|---|---|---|
| Kern | ceiling | 34.96 | 33.72 | 36.55 | 50.38 | +15.07 | no |
| Tulare | ceiling | 33.50 | 31.72 | 36.01 | 49.67 | +15.44 | no |
| Merced | ceiling | 42.88 | 39.47 | 45.12 | 58.41 | +16.69 | no |
| Shasta | floor | 22.70 | 21.14 | 26.97 | 33.07 | +7.65 | yes |
| Kings | ceiling | 33.59 | 31.24 | 34.61 | 47.37 | +15.10 | yes |
| Tehama | floor | 23.60 | 22.00 | 24.13 | 31.61 | +9.09 | yes |
| Calaveras | floor | 26.51 | 23.83 | 32.94 | 35.95 | +5.70 | yes |
| Lassen | floor | 17.04 | 15.72 | 15.58 | 23.33 | +9.07 | yes |
| Colusa | ceiling | 31.68 | 30.59 | 27.65 | 43.30 | +16.75 | no |
| Modoc | floor | 20.32 | 17.88 | 19.97 | 26.14 | +8.61 | yes |

The five lowest ΔG are San Francisco (−0.34\*), Marin (+0.97\*), San Mateo (+2.14\*), Santa Clara (+3.16\*), Alameda (+4.16\*): the Bay Area counties with the highest Democratic baselines.

## Counties narrowed out of the fit

Rule: Cook's distance above four divided by n (0.069) or |externally studentized residual| above two and a half, in either year's fit. 7 counties are narrowed out; the narrowed fits use 51.

| County | Cook's D 2022 | Studentized 2022 | Cook's D 2026\* | Studentized 2026\* | P 2022 | G 2022 | G 2026\* |
|---|---|---|---|---|---|---|---|
| San Francisco | 0.036 | +0.83 | 0.141 | −1.63 | 63.07 | +19.94 | +19.61 |
| Marin | 0.001 | −0.11 | 0.359 | −2.78 | 62.25 | +16.24 | +17.20 |
| Glenn | 0.084 | −2.19 | 0.091 | −2.36 | 28.01 | −3.85 | +9.17 |
| Lassen | 0.007 | −0.39 | 0.148 | −1.82 | 17.04 | −1.47 | +7.60 |
| Colusa | 0.085 | −2.66 | 0.015 | −1.11 | 31.68 | −4.04 | +12.71 |
| Modoc | 0.006 | −0.41 | 0.116 | −1.75 | 20.32 | −0.35 | +8.26 |
| Alpine | 0.029 | +1.79 | 0.070 | +2.77 | 42.40 | +15.86 | +24.08 |

## Over-ballot check

Three tests per county and year: ballots cast against registered voters on the 15-day report, ballots cast and registered voters against eligible residents (the SOS's own eligible count on the same report), and Democratic + Republican governor votes against ballots cast.

| Test | 2022 | 2026\* |
|---|---|---|
| Counties with ballots cast above 15-day registration | 0 | 0 |
| Counties with ballots cast above eligible residents | 0 | 0 |
| Counties with registered voters above eligible residents | 0 | 0 |
| Counties with Dem + Rep governor votes above ballots cast | 0 | 0 |
| Ballots with no governor vote, county median (% of ballots) | 1.27% | 1.12% |
| Ballots with no governor vote, statewide (% of ballots) | 1.92% | 1.57% |
| Highest turnout of 15-day registration | Amador 72.89% | Marin 72.85% |
| Highest registration of eligible | El Dorado 95.50% | Marin 95.70% |

**No over-ballot flags in either year.** The tightest margin is Alpine, with 4 ballots without a governor vote in 2022 and 6 in 2026\*. Because of same-day registration, a county could legitimately cast more ballots than its 15-day registration count; none did.

## Absentee and mail voting

- **2022:** the SOS Statement of Vote, Voter Participation Statistics by County, splits each county's total voters into precinct voters and vote-by-mail voters. Statewide, 87.52% of 2022 voters voted by mail (9,755,198 ballots); county shares range from 68.10% (Imperial) to 100.00% (Alpine), median 91.05%. The county total matches this wiki's 2022 ballots cast in all 58 counties. These are ballot counts, not votes by candidate. Across the 58 counties, a higher 2022 mail-ballot share goes with a somewhat smaller ΔG (Spearman ρ = −0.33, p = 0.012). This is a correlation only; it does not show cause.
- **2026:** the 2026\* figures used here (the results site and its County Reporting Status page) report ballots cast and candidate totals, not a split by voting method. The SOS publishes the method split in the Statement of Vote, which follows certification on December 11, 2026.
- **By candidate:** this wiki does not split governor votes by voting method for either year.

![ΔG by population, ceiling and floor counties marked](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/CA_DeltaG_by_Population.png)

*All 58 counties, ΔG\* in population order. Red: ceiling (five largest ΔG). Blue: floor (most Republican baseline).*

![County slope chart, G 2022 to G 2026](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/CA_Slope_G2022_to_G2026.png)

*Each line is one county, G 2022 to G 2026\*. Ceiling counties in red, floor counties in blue.*

## Data sources

- 2022 governor votes: SOS Statement of Vote, Governor ([xlsx](https://elections.cdn.sos.ca.gov/sov/2022-general/sov/19-governor.xlsx), [PDF](https://elections.cdn.sos.ca.gov/sov/2022-general/sov/19-governor.pdf)). Certified.
- 2022 ballots cast: SOS SOV [Voter Participation Statistics by County](https://elections.cdn.sos.ca.gov/sov/2022-general/sov/03-voter-participation-stats-by-county.pdf), Total Voters. Certified.
- Registration: SOS 15-day Report of Registration, Registration by County ([2022 xlsx](https://elections.cdn.sos.ca.gov/ror/15day-general-2022/county.xlsx), [2022 PDF](https://elections.cdn.sos.ca.gov/ror/15day-general-2022/county.pdf), [2026 xlsx](https://elections.cdn.sos.ca.gov/ror/15day-gen-2026/county.xlsx), [2026 PDF](https://elections.cdn.sos.ca.gov/ror/15day-gen-2026/county.pdf)).
- 2026\* governor votes and ballots cast: [electionresults.sos.ca.gov](https://electionresults.sos.ca.gov/returns/governor) (county governor pages and [County Reporting Status](https://electionresults.sos.ca.gov/returns/status)) and the site's data API (`api.sos.ca.gov/returns/governor/county/alameda` (one file per county), `api.sos.ca.gov/returns/maps/status/gubernatorial-general`). UNOFFICIAL.
- Population (sort order only): U.S. Census Bureau county population estimates, Vintage 2025.

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked California Formula](Locked-California-Formula) · [Graphs](Graphs) · [California County PDF Information](California-County-PDF-Information) · [Resources](Resources) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
