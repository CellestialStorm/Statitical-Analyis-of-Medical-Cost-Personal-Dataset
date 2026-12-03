# Statistical Analysis of Medical Cost Personal Dataset

An exploratory and statistical analysis of the insurance charges dataset. The project examines whether age, BMI, smoking status, region, sex, and number of children are associated with medical insurance charges.

## Project Files

| File | Description |
|---|---|
| `insurance.csv` | Original dataset containing 1,338 records |
| `cleaned_insurance.csv` | Deduplicated dataset with 1,337 records and an engineered `age_bmi_index` feature |
| `analysis.ipynb` | Main EDA, visualization, and hypothesis-testing notebook |
| `statical_analysis.ipynb` | Data cleaning, descriptive statistics, covariance, and Pearson correlation notebook |
| `Insurance Dataset Exploratory Data Analysis Report.pdf` | Exported analysis report |
| `01_charges_distribution.png` | Charges and log-transformed charges distributions |
| `02_charges_by_region_smoker.png` | Charges by region and smoking status |
| `03_bmi_vs_charges_smoker.png` | BMI against charges by smoking status |
| `04_spearman_heatmap.png` | Spearman correlation heatmap |

## Dataset

The dataset has seven original variables:

- `age`: Age of the insured person
- `sex`: `male` or `female`
- `bmi`: Body mass index
- `children`: Number of dependents
- `smoker`: `yes` or `no`
- `region`: Northeast, northwest, southeast, or southwest
- `charges`: Individual medical insurance charges

The original data has no missing values and contains one duplicate row. The cleaned dataset retains 1,337 rows. The derived `age_bmi_index` column is the product of age and BMI.

## Descriptive Analysis

After deduplication:

| Variable | Mean | Median | Standard deviation |
|---|---:|---:|---:|
| Age | 39.22 | 39.00 | 14.04 |
| BMI | 30.66 | 30.40 | 6.10 |
| Children | 1.096 | 1.000 | 1.206 |
| Charges | $13,279.12 | $9,386.16 | $12,110.36 |

Medical charges have a strong right-skewed distribution with skewness approximately `1.515`. The mean is substantially higher than the median. Log transformation makes the distribution less skewed, although it remains multimodal.

## Statistical Tests

All tests use a significance level of `alpha = 0.05`.

### Normality

- **Shapiro-Wilk, charges:** `W = 0.8148`, `p = 1.1960e-36`
- **Shapiro-Wilk, BMI:** `W = 0.9939`, `p = 2.5753e-05`

Both variables significantly depart from normality. Charges in particular have a heavily skewed distribution, so non-parametric tests are useful alongside parametric comparisons.

### Smoker vs. Non-Smoker Charges

- **Welch's t-test:** `t = 32.7423`, `p = 6.2617e-103`
- **Mann-Whitney U:** `U = 283859.0`, `p = 5.7470e-130`
- **Cohen's d:** `3.160`

Smokers have substantially higher medical charges than non-smokers. Both tests reject the null hypothesis of equal distributions, and the large effect size indicates a very strong practical difference.

### Region vs. Charges

- **One-way ANOVA:** `F = 2.9261`, `p = 0.0328`
- **Kruskal-Wallis:** `H = 4.6225`, `p = 0.2016`

The parametric ANOVA result indicates some regional difference in mean charges, while the non-parametric Kruskal-Wallis result does not indicate a significant difference in regional distributions. Tukey HSD was also performed as a multiple-comparison check.

### Smoking Status vs. Region

- **Chi-square test:** `chi-square = 7.2779`, `dof = 3`, `p = 0.0635`

The association between smoking status and region is not statistically significant at `alpha = 0.05`.

### Age and BMI Correlations with Charges

- **Age covariance:** `50,736.8337`
- **Age vs. charges, Pearson r:** `0.2983`
- **Age vs. charges, Spearman rho:** `0.5335`, `p = 3.1878e-99`
- **BMI covariance:** `14,657.6285`
- **BMI vs. charges, Pearson r:** `0.1984`

Age and charges show a positive relationship; the Spearman result indicates a stronger monotonic association than the Pearson linear coefficient. BMI has a weaker positive linear relationship with charges overall.

## Visualizations

### 1. Charges Distribution

![Charges distribution](01_charges_distribution.png)

The original charges distribution is right-skewed, with most records at lower charges and a long tail of high-cost cases. A `log(1 + charges)` transformation reduces skewness.

### 2. Charges by Region and Smoking Status

![Charges by region and smoking status](02_charges_by_region_smoker.png)

The box plot shows that smokers consistently incur higher charges across all four regions. The gap between smoking groups is larger than the differences between regions.

### 3. BMI vs. Charges by Smoking Status

![BMI versus charges by smoking status](03_bmi_vs_charges_smoker.png)

BMI and charges have a much stronger positive relationship for smokers than for non-smokers. This suggests an interaction: high BMI is associated with especially high charges among smokers.

### 4. Spearman Correlation Matrix

![Spearman correlation matrix](04_spearman_heatmap.png)

- Age and charges: `rho = 0.53`
- BMI and charges: `rho = 0.12`
- Number of children and charges: `rho = 0.13`
- Age, BMI, and number of children have weak associations with one another

## Key Conclusions

- Smoking status is the strongest observed factor associated with higher medical charges.
- Charges are highly right-skewed and are not normally distributed.
- Age has a moderate monotonic relationship with charges.
- BMI has a weaker overall relationship with charges but appears more consequential for smokers.
- Regional mean differences are mixed across the parametric and non-parametric tests, and there is no significant smoking-by-region association.

## Setup and Usage

Use Python 3 and a Jupyter environment. Install the primary dependencies with:

```bash
python -m pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
```

Launch Jupyter from the project directory:

```bash
jupyter notebook
```

Open `analysis.ipynb` for the main EDA and test workflow, or `statical_analysis.ipynb` for covariance and Pearson correlation calculations. Both notebooks read `insurance.csv` by relative path.
