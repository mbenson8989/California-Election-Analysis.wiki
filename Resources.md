# Resources

> **\*2026 figures are UNOFFICIAL.** The California Secretary of State labels the November 3, 2026 general election results "Unofficial" (pulled November 19, 2026). Counties are still in the canvass and the SOS certifies on December 11, 2026. Every 2026 number on this page will change.

This page collects the vote-flip graphics, the Guarantee Clause post draft, and the sources behind them. It does not change the [Locked California Formula](Locked-California-Formula) page.

Method origin: [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)

## Ten highest vote-flip counties

**What "flip" means here.** No California county's Democratic governor vote fell, so a literal Democratic vote drop does not exist. The honest flip is this: **Democratic registration** fell in 25 counties while **Democratic governor votes** rose in all of them. A registration drop is not a vote drop.

**Ranking rule.** Among those 25 counties, rank by the rise in surplus S from 2022 to 2026\*, where S = (Democratic governor votes ÷ ballots cast × 100) − D, and D = Democratic share of registered voters (15-day Report of Registration), in percentage points. On this wiki's other pages the same quantity is G = S − P. Residual = 2026\* S minus the 2026\* California surplus fit S = 24.8929 × (D/100) + 7.6085. Only 25 counties qualify, so these ten are a top ten, not a full list.

![California ten highest vote-flip counties, 2026 UNOFFICIAL](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/CA_ten_counties_summary.png)

| Rank | County | Democratic registration 2022 → 2026\* | Change | Democratic governor votes 2022 → 2026\* | Change | S 2022 → 2026\* | S rise (pts) | Residual (pts) |
|---|---|---|---|---|---|---|---|---|
| 1 | Kings | 20,670 → 19,100 | −1,570 | 9,389 → 16,577 | +7,188 | +1.02 → +16.12 | +15.10 | +0.74 |
| 2 | Imperial | 41,600 → 40,738 | −862 | 16,711 → 27,175 | +10,464 | +7.15 → +20.84 | +13.69 | +2.42 |
| 3 | Stanislaus | 109,731 → 108,828 | −903 | 55,311 → 85,177 | +29,866 | +3.00 → +16.60 | +13.60 | +0.01 |
| 4 | Sutter | 16,406 → 16,036 | −370 | 9,082 → 13,733 | +4,651 | +0.83 → +14.26 | +13.43 | −0.58 |
| 5 | San Joaquin | 170,362 → 168,776 | −1,586 | 85,498 → 128,306 | +42,808 | +3.84 → +17.18 | +13.34 | −0.54 |
| 6 | Fresno | 197,395 → 197,070 | −325 | 98,417 → 149,941 | +51,524 | +4.98 → +18.09 | +13.11 | +1.23 |
| 7 | Glenn | 4,019 → 3,815 | −204 | 1,930 → 3,155 | +1,225 | −3.85 → +9.17 | +13.02 | −5.11 |
| 8 | Tehama | 8,764 → 8,199 | −565 | 5,024 → 6,854 | +1,830 | +0.53 → +9.62 | +9.09 | −3.47 |
| 9 | Lassen | 2,515 → 2,411 | −104 | 1,444 → 2,124 | +680 | −1.47 → +7.60 | +9.07 | −3.92 |
| 10 | Trinity | 2,299 → 2,175 | −124 | 1,860 → 2,217 | +357 | +8.91 → +17.69 | +8.78 | +2.96 |

Two independent passes from the raw SOS files (A: structured parsers; B: separate text parsers) matched on every figure used here. Downloads: [county table (CSV)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/CA_vote_flip_top10.csv), [summary (MD)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/CA_vote_flip_summary.md).

### County cards

[![#1 Kings County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/01_Kings.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/01_Kings.png)

[![#2 Imperial County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/02_Imperial.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/02_Imperial.png)

[![#3 Stanislaus County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/03_Stanislaus.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/03_Stanislaus.png)

[![#4 Sutter County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/04_Sutter.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/04_Sutter.png)

[![#5 San Joaquin County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/05_San_Joaquin.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/05_San_Joaquin.png)

[![#6 Fresno County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/06_Fresno.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/06_Fresno.png)

[![#7 Glenn County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/07_Glenn.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/07_Glenn.png)

[![#8 Tehama County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/08_Tehama.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/08_Tehama.png)

[![#9 Lassen County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/09_Lassen.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/09_Lassen.png)

[![#10 Trinity County](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/10_Trinity.png)](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/flip/10_Trinity.png)

## The Guarantee Clause

**Draft X post (not posted; 278 characters):**

> Did you know? It's NOT your job to prove our elections are free and fair. The Guarantee Clause puts that on the government. EO 14399 (Mar. 31, 2026, 91 FR 17125) cites it, and says the feds have an "unavoidable duty" (Art. II) to maintain public confidence in election outcomes.

![Not your job. Their duty. U.S. Constitution, Article IV, Section 4](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/guarantee/guarantee_clause_1200x675.png)

**Citation notes**

- U.S. Const. art. IV, sec. 4: "The United States shall guarantee to every State in this Union a Republican Form of Government." ([National Archives transcript](https://www.archives.gov/founding-docs/constitution-transcript))
- Executive Order 14399, "Ensuring Citizenship Verification and Integrity in Federal Elections," signed March 31, 2026, 91 Fed. Reg. 17125: [Federal Register](https://www.federalregister.gov/documents/2026/04/03/2026-06601/ensuring-citizenship-verification-and-integrity-in-federal-elections) · [official PDF](https://www.govinfo.gov/content/pkg/FR-2026-04-03/pdf/2026-06601.pdf)
- The order's authority clause cites Art. IV, Sec. 4: "the Federal Government's constitutional obligation to guarantee a republican form of Government to every State in the Union, U.S. Const. Art. IV, Sec. 4."
- "Unavoidable duty" is in Sec. 1 and is tied to **Article II**, not the Guarantee Clause: "The Federal Government has an unavoidable duty under Article II of the Constitution of the United States to enforce Federal law, which includes preventing violations of Federal criminal law and maintaining public confidence in election outcomes."
- The guarantee runs from the federal government, so the post says "the government."
- Morissa's essay on the order: [EO 14399: They Built It Anyway](https://moebenson.substack.com/p/eo-14399-they-built-it-anyway)

Graphic files: [1200×675](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/guarantee/guarantee_clause_1200x675.png) · [1080×1350](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/guarantee/guarantee_clause_1080x1350.png) · [post notes](https://raw.githubusercontent.com/mbenson8989/California-Election-Analysis/main/graphics/guarantee/guarantee_clause_post.md)

## Sources

- California Secretary of State: [Statement of Vote, Nov. 8, 2022](https://www.sos.ca.gov/elections/prior-elections/statewide-election-results/general-election-nov-8-2022/statement-vote), [Report of Registration](https://www.sos.ca.gov/elections/report-registration/15day-general-2026), [electionresults.sos.ca.gov](https://electionresults.sos.ca.gov/)
- Code and data: [California-Election-Analysis](https://github.com/mbenson8989/California-Election-Analysis)

---
*2026 figures UNOFFICIAL until the SOS certifies on December 11, 2026.*
