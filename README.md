# Marketing A/B Testing: Measuring Ad Campaign Impact

A statistical A/B testing project that evaluates whether users exposed to a marketing advertisement convert at a higher rate than users in a public-service-announcement (PSA) control group.

The analysis covers data preparation, hypothesis formulation, sample-size and power analysis, traffic feasibility, hypothesis testing, and effect-size interpretation.

## Project objective

Evaluate whether exposure to an advertisement is associated with a meaningful improvement in user conversion compared with the PSA/control group.

## Dataset

The notebook expects a CSV file named **`marketing_AB.csv`** in the project root.

The dataset used in the analysis contains **588,101 records** and includes:

| Column | Description |
|---|---|
| `user id` | User identifier |
| `test group` | Experiment group (`ad` or `psa`) |
| `converted` | Whether the user converted |
| `total ads` | Number of ads viewed |
| `most ads day` | Day on which the user saw the most ads |
| `most ads hour` | Hour at which the user saw the most ads |

The original export also contained an `Unnamed: 0` index column, which the notebook removes during cleanup.

> **Dataset note:** The CSV is not included in this repository. Add the dataset locally as `marketing_AB.csv` before running the notebook. Do not commit private or licensed data unless you have permission to redistribute it.

## Tools and libraries

- Python
- pandas and NumPy
- SciPy
- statsmodels
- Jupyter Notebook

## Repository structure

```text
marketing-ab-testing/
├── Marketing_AB_Testing.ipynb
├── marketing_AB.csv          # Add locally; not included in this repository
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/marketing-ab-testing.git
cd marketing-ab-testing
```

### 2. Create and activate a virtual environment

**Windows**
```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Place `marketing_AB.csv` in the repository root, alongside the notebook.

### 5. Run the notebook

```bash
jupyter notebook Marketing_AB_Testing.ipynb
```

Run the cells from top to bottom.

## Analysis workflow

1. **Data loading and cleanup** — load the CSV, inspect data types and null counts, and remove the redundant index column.
2. **Hypothesis definition** — establish the null and alternative hypotheses for the relationship between ad exposure and conversion.
3. **Baseline conversion and business target** — calculate the PSA group's baseline conversion rate and define a hypothetical 50% relative conversion lift as the planning target.
4. **Power and sample-size analysis** — use Cohen's *h*, a 5% significance level, and 80% statistical power to estimate the required sample size.
5. **Traffic feasibility** — estimate whether a hypothetical traffic rate of 50 users/day (standard deviation 7) can meet the sample target within 90 or 85 days.
6. **Experiment evaluation** — construct a 2×2 contingency table, run a chi-square test of independence, and calculate odds and risk ratios.

## Key findings from the notebook

| Metric | Result |
|---|---:|
| PSA/control conversion rate | 1.785% |
| Ad-group conversion rate | 2.555% |
| Absolute conversion-rate lift | 0.77 percentage points |
| Relative conversion-rate lift | Approximately 43% |
| Chi-square statistic | 54.006 |
| Chi-square p-value | 1.999 × 10⁻¹³ |
| Odds ratio (ad vs. PSA) | 1.442 |
| Risk ratio (ad vs. PSA) | 1.431 |
| Planned sample size | 4,256 users per group (8,512 total) |

The notebook's chi-square test indicates a statistically significant association between experiment group and conversion outcome. The observed conversion rate is higher in the ad group than in the PSA group.

### Traffic feasibility assumptions

The notebook models daily traffic as having a mean of 50 users and a standard deviation of 7 users:

- **90 days:** expected cumulative traffic of 4,500 users; estimated probability of reaching 4,256 users is 99.988%.
- **85 days:** expected cumulative traffic of 4,250 users; estimated probability of reaching 4,256 users is approximately 46%.

These are the notebook's traffic-model estimates. They are not a substitute for checking allocation between experiment groups, eligibility, or actual daily traffic.

## Interpretation

The observed relative lift is approximately 43%, below the hypothetical 50% planning target but still statistically significant in the analyzed dataset. The odds ratio and risk ratio are both above 1, indicating higher conversion in the ad group.

**Important:** Statistical significance does not, by itself, establish causality. A causal interpretation depends on sound randomization, correct experiment implementation, and the absence of material assignment or measurement problems. The notebook evaluates the supplied group labels and outcomes; it does not independently audit the experiment's randomization process.

## Limitations and possible extensions

- Verify user-level uniqueness and experiment assignment before interpreting results.
- Report confidence intervals for conversion rates and the absolute/relative lift.
- Check whether the experiment groups were randomized and balanced appropriately.
- Consider segment-level analysis by ad exposure, day, and hour, while accounting for multiple comparisons.
- Validate the traffic assumptions and model experiment allocation separately from total traffic.

## Author

Add your name, profile, and contact links here.

## License

No license has been selected. Unless a license is added, the default copyright applies and reuse permissions are not granted.
