# The Steel Slope: is SSAB on track for its 2033 climate target?

SSAB, the Swedish steelmaker, has a science-based target to cut its greenhouse gas emissions by 47.9% between 2018 and 2033. I rebuilt its emissions path from the 2025 Annual Report and compared it with a straight line to the target, to see whether "on track" depends on how you look at it.

![SSAB's emissions path compared with a straight line to the 2033 target](images/ssab_trajectory_chart.png)

## Key findings

1. **On track or behind? It depends which line you compare with.** In 2025, SSAB emitted 20.1 Mt CO₂e, exactly on its own planned path. But that is only 4.8% below 2018, and 23% above a straight line from 2018 to the 2033 target. Most of the 47.9% cut is still ahead.
2. **The big drops come from new plants, not small yearly cuts.** The path dips after the electric arc furnace in Oxelösund starts in 2027 and drops sharply after the new Luleå mill starts in 2029. Raahe converts "after 2030". Emissions even rose 2.4% from 2024 to 2025.
3. **The real risk is delivery.** Anyone who expects steady yearly progress will see SSAB as "behind" until around 2030, and then most of the reduction arrives at once. If one plant is delayed, a big share of the target moves with it. For a plan like this, I'd track project milestones as closely as the emissions number.
4. **Two targets keep each other honest.** The absolute target (−47.9%) is what the climate feels. The intensity target (−56.8% per tonne of hot-rolled steel) shows whether each tonne gets cleaner, and a 63% cap on scrap use stops SSAB reaching it just by buying more scrap. Intensity improved only 2% in 2025.

**What I learned:** for heavy industry, a single "% reduction so far" number can mislead. You need the path, the plant timeline and both kinds of target to judge progress.

![The Steel Slope infographic](images/steel_slope_infographic.png)

## What I did

1. Took SSAB's reported emissions (2018 base year, 2023, 2024 and 2025) and its planned yearly trajectory to 2033 from the 2025 Annual Report
2. Calculated the change since 2018 for each reported year
3. Drew a straight line from the 2018 base year to the 2033 target, so every year has a comparison point
4. Compared 2025 with both lines and charted them in Excel
5. Matched the drops in the path to SSAB's plant timeline (Oxelösund, Luleå, Raahe)

## Files

| File | What it is |
|---|---|
| `data/ssab_target_analysis.xlsx` | My Excel workbook: data, calculations, the chart and my notes |
| `data/ssab_trajectory.csv` | SSAB's planned path, the straight line and the reported emissions by year, in Mt CO₂e |
| `images/ssab_trajectory_chart.png` | The Excel chart |
| `images/steel_slope_infographic.png` | The ski-slope infographic I made for LinkedIn |
| `images/carousel_steel_slope.pdf` | The full LinkedIn carousel |

## Source

SSAB, *Annual Report 2025*, pages 82 and 85. Emissions cover SSAB's science-based target scope: Scope 1, Scope 2 and Scope 3 categories 1, 3 and 4.

## Limitations

- The 2026–2033 values are SSAB's own planned path as published, not my forecast
- A straight line is a simple benchmark, not what the science-based target requires each year
- I worked only from public reporting, so I can't explain the final drop from 2032 to 2033 year by year

## Tools

Excel · SBTi target methods · public company reporting

---

*A self-directed learning project by Sumera Sulaiman S, MSc Science for Sustainable Development, Linköping University.*
