# A/B Testing — Marketing Ad Effectiveness (Ad vs PSA)

End-to-end A/B testing analysis in Python to measure whether showing **ads** increases **conversion rate** compared to a **PSA control** group.

## TL;DR (Headline Results)

**Experiment size**
- Total users: **588,101**
- Ad group (treatment): **564,577** (96.0%)
- PSA group (control): **23,524** (4.0%)

**Conversion**
- Control (PSA): **1.785%** (420 / 23,524)
- Treatment (Ad): **2.555%** (14,423 / 564,577)
- Absolute lift: **+0.7692 pp**
- Relative lift: **+43.1%**
- 95% CI (absolute lift): **[0.5951 pp, 0.9434 pp]**

**Stats test**
- Two-proportion z-test (one-tailed, $H_1: p_{ad} > p_{psa}$): **z = 7.3701**, **p < 1e-6**

**Validity check (SRM)**
- Sample Ratio Mismatch flagged (chi-square): **$\chi^2$ = 497,768.83**, **p < 1e-6**
- Interpretation note: the split is **highly imbalanced (96/4)**, so treat the result as **statistically significant but not a clean randomized A/B test** without additional validation.

## Key Visuals

![Experiment overview: group sizes and conversion rates](Charts/01_group_overview.png)

![Statistical test results and lift CI](Charts/05_test_results.png)

## Business Questions

- Do ads increase conversion rate vs PSA control?
- Is the observed lift statistically significant?
- Is the experiment assignment credible (SRM / randomization checks)?
- When (day/time) does ad impact look strongest?
- How does conversion behave by ad exposure level?

## Approach (What's in the Notebook)

1. **Data QA**: schema, null checks, basic sanity checks
2. **SRM detection**: chi-square test on group assignment
3. **Overall conversion**: conversion rate by group
4. **Hypothesis test**: one-tailed two-proportion z-test + confidence interval
5. **Segment analysis**:
	 - By **day of week**
	 - By **hour of day** and **time blocks**
	 - By **ad exposure buckets**

## Segment Highlights

- Best day for ads (largest lift): **Tuesday** (**+1.599 pp** lift)
- Best time block: **Night (23–5)**
- Highest lift by exposure bucket: **Very High (50+)**

Supporting charts:
- ![Conversion by day](Charts/03_conversion_by_day.png)
- ![Conversion by hour](Charts/04_conversion_by_hour.png)
- ![Segments (day / time / exposure)](Charts/06_segment_by_day.png)
- ![Segments (time blocks)](Charts/07_segment_by_hour.png)
- ![Segments (exposure)](Charts/08_segment_by_exposure.png)

## Tech Stack

- Python (Jupyter)
- pandas, numpy
- matplotlib, seaborn
- scipy, statsmodels

## How to Run

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate

pip install -r requirements.txt
jupyter lab
```

Then open `ab-testing-marketing-analysis.ipynb`.

## Project Structure

```
ab-testing-marketing-analysis/
	ab-testing-marketing-analysis.ipynb
	marketing_AB.csv
	requirements.txt
	README.md
	Charts/
		01_group_overview.png
		02_ad_exposure_dist.png
		03_conversion_by_day.png
		04_conversion_by_hour.png
		05_test_results.png
		06_segment_by_day.png
		07_segment_by_hour.png
		08_segment_by_exposure.png
```

## Notes / Limitations

- **SRM is flagged** (assignment imbalance). The lift is statistically significant, but the split suggests this may not be a clean randomized experiment.
- **Exposure buckets** can be affected by selection effects (users who stay longer may see more ads).
- Business decision should include **cost/ROI validation** (practical significance).

## Author

**Ritinder Kaur** · [GitHub](https://github.com/ritscode17)
