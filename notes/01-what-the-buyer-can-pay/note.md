# What the Buyer Can Pay

**A ceiling on AI lab revenue from spend per worker, open-model lag and switching**

Jungyoon Lim. Variant Perception, Note 1. December 2026.

Most forecasts of AI revenue start from the seller. They take what the labs earned last year and ask how long the line can keep its slope. This note starts from the buyer. A company pays for AI out of what AI adds to a worker's output, and that has been measured: engineers with coding agents merge about a quarter more work. Employers now spend about 4% of the wage on it, roughly a fifth of that gain. That share rose twentyfold in three quarters. It cannot rise twentyfold again, because nobody pays more for a tool than the tool is worth. So the question here is not how fast revenue has grown. It is how much room is left under that bound, across all the work AI can do, and how quickly cheaper open models take the work the frontier has already won. Asked that way, the answer for 2027 is growth of one and a half to two and a half times. OpenAI's plan needs six to eight.

## Summary

**Conventions.** Amounts are in US dollars (B = billion, T = trillion). Numbers are rounded. Multiples compare the annualised rate in September of a year with the rate in September 2026, so "2027" means September 2027. Derivations and a guide to the variables will follow.

A *ceiling* in this note is what enterprise AI spend would be if every worker adopted AI at a given spend per worker. It is that spend, as a share of the wage, times the wage bill of the work AI can do (defined under "What is measured").

**What the commitments need.** The plan's fixed commitments are USD 92B for 2027, against a run-rate of USD 50B in late 2026, and rise to USD 203B by 2030. For the plan's 2027 revenue to arrive from a run-rate that was flat through November, enterprise revenue has to grow 6 to 8 times in a year. The cases up to USD 1.5T give 1.5 to 2.5 times, and the highest case gives 3.7.

**What holds across the cases.**

- Tokens grow faster than lab revenue, in every case and every year.
- Growth slows in 2027 at every ceiling up to USD 1.5T, even if the frontier moves three times as fast: at most three times, after 5.4 times in 2026. At a ceiling of USD 3T that faster frontier gives five times, just under 2026.
- At every ceiling here the model gives less 2027 revenue than OpenAI's reported plan: 28% to 43% less at ceilings up to USD 1.5T, and 18% to 27% less at the highest.
- By the end of 2030 the cash gap on that plan's commitments is USD 235B to 380B at ceilings up to USD 1.5T, against USD 133B on the plan's own numbers. About half of that spread comes from the ceiling. The other half comes from how fast consumer revenue grows, which the model does not cover. The plan runs short of cash in 2028 by its own figures, so the year is not a finding of the model.

**What decides the rest.** Two things.

- *Spend per worker, as a share of the wage.* It sets the level of revenue. The bound on it is the value AI adds, which verification holds down: more can be generated than people can check.
- *How fast work moves to open models.* It sets when revenue turns. The data do not pin it down. If it doubles, revenue in 2030 is a quarter to a third lower. If it halves, revenue is a fifth to a third higher. If it stops, there is no peak before 2032.

Three signals track these, and each has a projection below: spend per developer next quarter (P1), enterprise spend in September 2027 (P2) and the open-model share of tokens (P3).

**The range, in round numbers.** If spend per worker stays near today's level, enterprise spend grows about one and a half times in 2027 and lab revenue peaks at roughly twice today's, around 2029. If it rises until vendors keep half of the measured value added, spend grows about two and a half times and lab revenue peaks at four to five times today's, around 2030. Six observations do not support more precision than that.

Both ends are weak. The low end is where the model fits history worst (an error of 0.39 against 0.25), because spend per worker has been rising fast. The high end rests on "half", which is a convention for splitting a gain between buyer and seller and not a finding. A second output measure in the same data would put it higher.

The range holds under three conditions:

1. spend per worker stops rising before vendors keep more than half of the value AI adds;
2. customers keep moving work to open models at about the fitted rate;
3. the output AI adds per worker stays near today's measured level, about a quarter in checkable work and less elsewhere.

**What it costs to be wrong.**

| If this is wrong | What happens | Who carries it |
|---|---|---|
| Checking gets cheap and the gain per worker doubles | Lab revenue peaks near ten times today's, not two to five, and a year or two later | Anyone who acted on the low range. This is the larger error: the high side is open, and the low side is bounded near today's level only while frontier prices hold, which the model assumes. |
| Spend per worker stalls at today's level | Lab revenue peaks at under twice today's | Whoever funded capacity for more |
| Switching doubles in speed | Revenue peaks a year or two earlier, a quarter to a third lower by 2030 | The labs |
| Switching stops | No peak before 2032 | Buyers, who keep paying frontier prices |
| The plan's revenue does not arrive | A cash gap of USD 235B to 380B by the end of 2030, against USD 133B on the plan's own numbers | New shareholders if the gap is filled with equity, lenders if with debt, compute suppliers if commitments are cut |

## Projections

**P1. Spend per developer next quarter.** DX reports AI spend per developer per quarter: USD 63, 173, 569 and 1,314 from the fourth quarter of 2025 to the third quarter of 2026. The projection is on its figure for the fourth quarter of 2026. It tests condition 1 directly and resolves when that report is published.

| Fourth-quarter figure | Annualised, share of wage | What it means |
|---|---|---|
| below USD 1,500 | under 5% | Spend per worker is levelling off near today's level. |
| USD 1,500 to 2,500 | 5% to 8% | Still rising, more slowly than in any earlier quarter. |
| USD 2,500 to 3,600 | 8% to 12% | Rising at close to the old pace, towards half of the measured value added. |
| above USD 3,600 | over 12% | Past half of the measured value added within one quarter. Condition 1 fails unless the gain has risen. |

**P2. Enterprise spend in September 2027.** The series is the enterprise deployment spend in the annual survey used for calibration, an annualised run-rate of USD 177B in September 2026.

| Enterprise spend in 2027 | Multiple of 2026 | Spend per worker at full adoption |
|---|---|---|
| below USD 275B | under 1.55 | Below today's level, or adoption stalls. |
| USD 275B to 340B | 1.55 to 1.9 | Between today's 4.4% of the wage and about 7%. The model fits history worst here. |
| USD 340B to 400B | 1.9 to 2.3 | Between 7% and 9%. |
| USD 400B to 700B | 2.3 to 4 | Between 9% and about 30%. Half of the measured value added is 12% (USD 460B). Half of the heavy-use gain is 25% (USD 654B). |
| above USD 700B | over 4 | Vendors keep more than half of even the heavy-use gain, or the gain has multiplied. The claim is wrong. |

No figure on the survey's basis exists after September. The two largest labs' combined run-rate rose about 8% in October, and one of them was reported flat through November. If total spend has grown 7% to 19% since September, the run-rate is USD 190B to 210B.

**P3. Open-model share of tokens in 2027.** It was 19% in 2026. Read it with the open-model share of model spend, which was 4%: the two together separate faster switching from cheaper open models.

| Share of tokens in 2027 | Share of model spend | What it means | Effect on lab revenue in 2030 |
|---|---|---|---|
| below 15% | about 2% | Work has stopped moving to open models. | No peak before 2032 |
| 15% to 24% | 4% to 5% | Switching at about half the fitted rate. A much larger market gives this too, and P2 tells them apart. | A fifth to a third higher |
| 24% to 31% | about 7% | Switching at the fitted rate, open-model prices holding. | As in the results table |
| 31% to 38% | 4% to 5% | Open-model prices fell by half again. | Under 1% lower |
| above 38% | about 12% | Switching about twice as fast. | A quarter to a third lower |

## What is measured

- **Output.** Engineers who adopted coding agents merged 24% more pull requests, and 50% more in weeks of heavy use (Microsoft, early 2026). AI writes about a quarter of merged code and headcount has not fallen by a quarter, so firms are paying for AI on top of payroll.
- **Spend per developer.** About USD 5,300 a year (USD 1,314 a quarter in DX's sample of more than 500 companies). One vendor's documentation gives USD 150 to 250 a month across its enterprise deployments, and other published figures run from about USD 2,400 to 7,200 a year. DX's second-quarter report computed spend from token counts at model rates. If the third-quarter figure is built the same way, it is an estimate and not a bill, and it leaves out seat fees.
- **Vendor share.** Against a mean US wage of USD 120,000 for computer and mathematical work, spend is 4.4% of the wage (range 2% to 6%), which is 18% of the value added at the 24% gain (range 8% to 25%). A year ago vendors kept about 1% of the value added, with spend at 0.2% of the wage.
- **Timing.** The 24% gain was measured when spend per developer was between a seventh and a half of today's. It has not been measured again.
- **A second measure, not used.** In the same DX sample, weekly pull requests per developer rose 75.5% over the four quarters in which spend per developer rose twenty-one times. That is a change over time across a whole sample, not a comparison of adopters with others. If all of it were due to AI, vendors would be keeping about 6% of the value added and not 18%, and half of the value added would be 38% of the wage. The ceilings in this note use the 24% figure.
- **A discount on the gain.** Merged pull requests are not value. A discount changes the vendor share and not the ceiling at a given spend per worker. It lowers the bound: if value is half of what the count suggests, half of the value added is 6% of the wage and not 12%.

**The ceiling.** Spend per worker as a share of the wage, times an effective wage bill of USD 12.6T. A USD 30T knowledge-worker wage bill splits into four parts: checkable work (USD 7.8T), counted in full; partly checkable and hard-to-check work (USD 6.3T and 11.6T), counted at 40% and 20%; and hands-on or in-person work (USD 4.3T), counted at zero. The sector split is from US occupational wage data and my allocation; the 40% and 20% are assumptions.

## The model

Tasks are indexed by $`x`$, the base-2 logarithm of task length, so one unit is one doubling. Addressable value has one peak:

```math
w(x) = A\, e^{\alpha (x - x^{\ast})} \cdot \frac{1}{1 + e^{(x - x^{\ast})(\alpha + 1/\lambda_{\downarrow})}}
```

The frontier $`F`$ moves at speed $`u`$. Open models trail it by a gap $`G`$ that they close at rate $`\beta`$:

```math
\dot F = u, \qquad \dot G = u - \gamma_O - \beta G
```

A task is adopted at rate $`\rho`$ once the frontier reaches it. Work on frontier models moves to open models at rate $`\sigma`$ once they reach it:

```math
a(x,t) = 1 - e^{-\rho\,(t - T_F(x))_{+}}, \qquad \partial_t a_F = \rho\,(1 - a)\,\mathbf{1}[x \le F] - \sigma\, a_F\,\mathbf{1}[x \le O]
```

Here $`O = F - G`$ is the open-model frontier, $`\gamma_O`$ is the speed at which open models advance on their own, and $`T_F(x)`$ is the time at which the frontier reaches task $`x`$. In the first equation, $`A`$ sets the level of addressable value and $`\lambda_{\downarrow}`$ is the scale, in doublings, over which it falls off past the peak.

Work pays a share $`\kappa_F`$ of its value on frontier models and $`\kappa_O`$ on open ones. A fraction $`\phi`$ of work has an open-ended payoff and pays a premium that vanishes with the gap. Lab revenue is the window only the frontier can serve, plus work open models could do that still pays frontier prices, plus open-ended work. Total spend adds work on open models.

Two further features. The ratio $`\kappa_O/\kappa_F`$ follows a path in time. Work priced at $`\kappa`$ has volume proportional to $`\kappa^{-\epsilon}`$, with $`\epsilon`$ estimated.

## Calibration

| Quantity | Value | Basis |
|---|---|---|
| Frontier speed $`u`$ | 3.3 doublings a year (1.7 before 2024) | METR horizon doubling time |
| Open-model lag | 4 months | Epoch AI capability gap |
| Price ratio $`\kappa_O/\kappa_F`$ | 0.52 up to 2025, 0.18 in 2026, held after | Derived from the survey's shares of tokens and spend in each year |
| Adoption rate $`\rho`$ | 0.5 a year for coding, 0.33 for other work | Share of code written by AI; assumed |
| Levels and slope $`\alpha`$ | fitted | Six spend observations, 2023 to 2026 |
| Switching rate $`\sigma`$ | switching time 3.3 to 4.9 years | 2026 open-model token share of 19% |
| Elasticity $`\epsilon`$ | 0.2 to 0.6 | 2025 open-model token share of 11% |
| Peak location $`x^{\ast}`$ | 3.7 to 0.7 doublings behind the frontier | Set so the market equals the ceiling |
| $`\phi`$, $`G_0`$, $`\gamma_O/u`$, $`\lambda_{\downarrow}`$ | 0.2, 1, 0.3, 2 | Assumed |

The ranges are across ceilings from USD 0.55T to 1.5T. Everything below uses this calibration.

## Results

**By ceiling.** Lab revenue is a multiple of 2026.

| Spend per worker, share of wage | Vendor share of value added | Ceiling (USD T) | Elasticity | Fit error | Spend 2027 (USD B) | Lab 2027 | 2028 | 2030 | Revenue peaks | Open tokens 2027 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2%: low end of today's range | 8% | 0.25 | 0.0 | 0.61 | 221 | 1.21 | 1.28 | 1.19 | 1.28 in 2028 | 27% |
| 4.4%: today | 18% | 0.55 | 0.2 | 0.39 | 276 | 1.51 | 1.74 | 1.71 | 1.78 in 2029 | 29% |
| 6%: high end of today's range | 25% | 0.76 | 0.3 | 0.32 | 318 | 1.75 | 2.16 | 2.26 | 2.29 in 2029 | 29% |
| 12% | 50% | 1.51 | 0.6 | 0.25 | 460 | 2.53 | 3.73 | 4.56 | 4.56 in 2030 | 27% |
| 25% | 50% of the heavy-use gain | 3.15 | 0.7 | 0.24 | 654 | 3.65 | 6.64 | 9.42 | 9.63 in 2031 | 24% |

The first two rows fit history badly, because spend per developer has been rising fast. Tokens grow faster than lab revenue in every row: 3.1 times by 2030 in the second row and 8.4 times in the fourth.

**What makes revenue turn.** The same cases with switching turned off from 2027.

| Ceiling (USD T) | Switching | 2028 | 2030 | 2032 | Revenue peaks | 2030 spend, share of ceiling |
|---|---|---|---|---|---|---|
| 0.55 | as fitted | 1.74 | 1.71 | 1.45 | 2029 | 64% |
| 0.55 | off from 2027 | 2.43 | 3.17 | 3.53 | not by 2032 | 98% |
| 1.51 | as fitted | 3.73 | 4.56 | 4.33 | 2030 | 63% |
| 1.51 | off from 2027 | 4.50 | 6.64 | 7.69 | not by 2032 | 75% |

The ceiling sets the level of revenue and switching sets the turn.

**No independent check against 2025.** The survey has open models at 11% of tokens and 6% of model spend in 2025, and 19% and 4% in 2026. The model reproduces all four numbers, and none of that is a test. The token shares are fitted, and the price ratios were derived from the same token and spend shares, so the spend shares come back by construction. It would be easy to call this a check the model passes. It is an identity.

**Sensitivity to open models.** Lab revenue as a multiple of 2026, with one change from 2027.

| Ceiling (USD T) | Change | 2028 | 2030 | Revenue peaks | Open tokens 2027 |
|---|---|---|---|---|---|
| 0.55 | none | 1.74 | 1.71 | 1.78 in 2029 | 29% |
| 0.55 | open-model price halves again | 1.73 | 1.69 | 1.76 in 2029 | 31% |
| 0.55 | switching twice as fast | 1.32 | 1.14 | 1.32 in 2028 | 41% |
| 0.55 | switching half as fast | 2.04 | 2.26 | 2.26 in 2030 |  |
| 1.51 | none | 3.73 | 4.56 | 4.56 in 2030 | 27% |
| 1.51 | open-model price halves again | 3.71 | 4.54 | 4.54 in 2030 | 36% |
| 1.51 | switching twice as fast | 3.16 | 3.40 | 3.45 in 2029 | 40% |
| 1.51 | switching half as fast | 4.09 | 5.45 | 5.63 in 2031 |  |

A cheaper open model barely moves lab revenue here, and that is a limit of the model and not a result. The switching rate does not depend on the price gap, so a lower price only makes the work already on open models cheaper: total spend is 2% to 4% lower in 2027 and 5% to 9% lower by 2030. In practice a wider gap should speed switching, and the switching rows show what that would do.

**Against other forecasts.** OpenAI and Anthropic combined ran at about USD 121B in September 2026. Published figures are for the end of 2027. The forecasts run from two times to more than seven, and one company's own plan does the work of a consensus. That spread is itself a reading of sentiment.

| Source | Combined run-rate, end of 2027 | What has to be true, in this note's terms |
|---|---|---|
| Situational Awareness LP, 24 November 2026 | above USD 1T | A frontier at least twice as fast and a market near USD 15T, together (see below). |
| Epoch AI scenarios, December 2026 | USD 497B, 707B or 986B | All three are above every case here at today's frontier speed. The highest case gives about USD 390B to 420B on the same bridge. |
| Avenir, trend line | USD 292B | The top of this note's range. |
| Analyst average for Anthropic plus OpenAI's own forecast | about USD 235B booked in 2027, roughly USD 325B to 340B at the end of the year | Just above this note's range. |
| **This note** | **USD 170B to 255B in September 2027; about USD 180B to 295B by December; about USD 160B to 220B booked** | Spend per worker between today's level and half of the measured value added. |

The bridge takes enterprise work as 85% of one lab's revenue and 30% to 40% of the other's, applies the model's index (1.5 to 2.5) to it, and grows consumer revenue 30% to 60%. Those shares are my assumptions. Booked revenue for a calendar year is the run-rate summed along a smooth path between September figures. OpenAI's run-rate was reported flat from September to the end of November, so its path starts from USD 50B in December and not in September. Lab by lab, booked 2027 revenue is USD 98B to 146B for Anthropic against an analyst average of 130, and USD 60B to 76B for OpenAI against its own forecast of 105. The sell-side consensus is just above the top of the note's range, and the whole difference is one lab's own plan.

**A faster frontier.** The largest forecast assumes models speed up their own research. So the cases are re-run with the frontier moving faster. Figures are the combined run-rate of the two labs at the end of 2027 in USD B, on the most favourable bridge assumptions.

| Ceiling or market (USD T) | Frontier as now | Twice as fast from 2027 | Three times as fast from 2027 |
|---|---|---|---|
| 0.55 | 196 | 205 | 207 |
| 1.51 | 296 | 319 | 328 |
| 3.15 | 416 | 493 | 526 |
| about 15 | 685 | 1,258 | 1,619 |

A faster frontier alone does little at the ceilings in this note, because the work it unlocks is past the peak of addressable value. A trillion takes both a frontier at least twice as fast and a market near USD 15T. In this note's terms that market is spend per worker above the whole wage, which is possible only if AI creates work well beyond today's wage bill. That is the forecast's premise, and this note does not model it. So the disagreement is about new work, not about speed.

**Against OpenAI's reported plan.** The comparison uses the same lab and the same method as the bridge: a run-rate of USD 50B, flat through November 2026, with enterprise work at 30% to 40% of revenue following the model's index. Consumer revenue is not modelled, so two growth rates are shown separately. Ranges within a row are across the enterprise share. The lab starts 2027 with USD 100B of cash. Annual cost is half of revenue plus fixed commitments of USD 92B, 168B, 192B and 203B for 2027 to 2030, as derived from press reports of the plan. Revenue is booked, in USD B; cash is at year end with no outside funding.

| Ceiling (USD T) | Consumer growth a year | 2027 revenue | 2030 revenue | 2030 as share of plan | Cash at end of 2028 | Cash at end of 2030 |
|---|---|---|---|---|---|---|
| The plan |  | 105 | 350 |  | -30 | -133 |
| 0.55 | 30% | 60 to 61 | 112 to 116 | 32% to 33% | -91 to -90 | -382 to -380 |
| 0.55 | 60% | 65 to 66 | 199 to 217 | 57% to 62% | -79 to -78 | -306 to -291 |
| 1.51 | 30% | 68 to 71 | 157 to 167 | 45% to 48% | -75 to -70 | -327 to -311 |
| 1.51 | 60% | 73 to 76 | 253 to 258 | 72% to 74% | -62 to -58 | -238 to -235 |
| 3.15 | 30% | 76 to 82 | 226 to 258 | 64% to 74% | -56 to -44 | -245 to -203 |
| 3.15 | 60% | 82 to 86 | 327 to 345 | 93% to 99% | -43 to -32 | -157 to -127 |

- **2027.** The gap to plan is 28% to 43% at ceilings up to USD 1.5T and 18% to 27% at the highest. It depends little on consumer growth.
- **2030.** Consumer growth moves 2030 revenue by about as much as the ceiling does. Going from 30% to 60% a year adds USD 85B to 100B of revenue and closes USD 75B to 90B of the cash gap. Going from the lowest ceiling to USD 1.5T adds about USD 45B and closes about USD 60B.
- **Cash.** Every row is negative in 2028, and so is the plan's own, so the model adds nothing on the year. By 2030 every row but the most favourable is further short than the plan.

## What the data cannot settle

- **Market size and elasticity trade off.** A small market with inelastic demand and a larger market with elastic demand reproduce both years of token shares equally well. The estimated elasticity runs from zero under USD 0.4T to 0.7 from USD 3T up.
- **The elasticity is the wrong one.** It is the response of work done on open models to their price. The claim needs the response of demand for the final product, which the model does not contain.
- **Six observations cannot separate the cases.** Fit error is 0.24 to 0.26 for every market from USD 1.3T up. The data come from a time when spend was far from any ceiling. 2027 is the first informative year.
- **Why switching is slow.** Slow switching, new adopters skipping the frontier and customers who never switch all fit today's token share. This was shown under an older calibration and has not been run again under this one.

## Limitations

- One axis of difficulty orders all work, and it comes from a benchmark weighted toward software.
- The output gain is measured once, in one company, by merged pull requests, with no measure of quality. Its extension to other sectors is an assumption.
- Spend per developer comes from one sample. The four quarterly figures agree across three secondary reports, but the report itself is behind a download form and I have not read it. Its coverage is unknown. Developers outside the US earn less and pay the same prices.
- The vendor share is a constant. In practice it is set by competition between labs, the gap to open models and switching costs. For the same reason "half of the value added" is a convention.
- The switching rate does not respond to the price gap between frontier and open models.
- Whether added output is wanted is not modelled. With weak demand for it, the gain becomes fewer people.
- Six spend observations, mostly from one survey, and my own split between coding and other work. The survey's page says revenue is shown as an annualised run-rate and dates its open-model shares to September of each year, but it does not state the basis of the 2023 to 2025 spend totals.
- The price ratio before 2025 and after 2026 is assumed.
- Labs are one firm. One index is applied to both labs, which rules out gains or losses of share between them.
- Consumer revenue is not modelled.
- If labs sell finished work and not tokens, their revenue would not show cleanly in the survey figure that P2 uses.
- Swarms, a lag for hard-to-check work, frontier-speed shocks and the feedback from cash to capability were explored under an older calibration and are not in this note.
- Sources and number checks are recorded in `verification.md`, in this folder. Nobody other than the author and the AI model that wrote the code has re-derived the results.

## How this note was made

The model was developed in conversation with an AI model (Claude), which drafted the derivations, the simulation code and a first version of the text. Earlier drafts contained errors that review caught, including an approximation that overstated one revenue term by about a factor of twenty and a mix-up between run-rate and annual revenue. The claims, the choice of assumptions and any remaining errors are mine.

## Data

- METR, capability update of 20 November 2026. <https://metr.org/blog/2026-11-20-q4-2026-capability-update/>
- Epoch AI, open versus closed capability gap. <https://epoch.ai/data-insights/open-closed-eci-gap>
- Menlo Ventures, 2026: The State of Enterprise AI, 3 November 2026: spend of USD 176.8B; USD 1.7B, 8.5B and 33B in 2023 to 2025; open-source models at 19% of tokens and 4% of spend, from 11% and 6%. <https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/>
- Murphy-Hill and others, 2026, on Microsoft's rollout of coding agents. <https://doi.org/10.48550/arXiv.2607.01418>
- DX, State of AI Impact in Engineering: Q3 Report, October 2026. <https://getdx.com/report/state-of-ai-impact-in-engineering-q3-report/> Figures read from secondary reports, including Amplifying, Coding Agents in 2026. <https://amplifying.ai/research/coding-agents-2026>
- Anthropic, Claude Code documentation, cost page: about USD 13 per developer per active day and USD 150 to 250 per developer per month across enterprise deployments. <https://code.claude.com/docs/en/costs>
- DX pricing guide: USD 200 to 600 a month per developer for teams mixing tools. <https://getdx.com/blog/ai-coding-assistant-pricing/>
- US Bureau of Labor Statistics, Occupational Employment and Wage Statistics, May 2025. <https://www.bls.gov/news.release/ocwage.t01.htm>
- ARK Invest estimate of the knowledge-worker wage bill: about USD 30T excluding China.
- Anthropic's prospectus (run-rate of USD 81B at the end of October 2026) and press reports of OpenAI's run-rate (about USD 50B at the end of September and November) and plan.

## Disclosures

This note is for information only and is not investment advice or a recommendation to buy or sell any security. It uses public sources only. The views are my own and not those of my past, present or future employer. I have accepted a position at an artificial intelligence company. The note was drafted with an AI model made by one of the companies it discusses (see "How this note was made"). Forecasts here are conditional on stated assumptions and will be wrong in ways the note tries to list.