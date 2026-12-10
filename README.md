# TOP2AA
# project2-tcga-p53
# Does TOP2A respond to p53 loss in lung squamous cell carcinoma?
Whether TOP2A expression changes when p53 is lost in lung squamous cell carcinoma (LUSC). Notebook 01 cleans the raw patient data and builds Table 1. Notebook 02 runs the expression analysis.

**Gene:** TOP2A  **Cancer type:** LUSC

## How to run

Open each notebook in Google Colab, set `STUDENT_ID` to your Sussex username in the first code cell, then use **Runtime → Restart and run all**. The data downloads automatically.

## Code design

- **Missing values become NaN before converting to numbers.** `load_and_clean` replaces "not reported", "--" and blanks first so that follow-up time can be a real float.
- **One function for both comparisons.** `compare_groups` takes the column and the two labels, so tumour vs normal and MUT vs WT use the same code.
- **Mann–Whitney U and medians.** Expression data is skewed, so we use a rank-based test and medians instead of a t-test and means.
- **Unknown TP53 status is dropped,** not treated as wild-type.
- **`run_analysis` reuses the earlier functions,** so the whole analysis runs from one call.

## Answer

In LUSC, TOP2A is significantly higher in TP53-mutant than wild-type tumours (median log2 TPM 5.47 vs 4.95, difference = +0.53; Mann–Whitney U, p = 6.6 × 10⁻⁵; n = 396 vs 78), which fits TOP2A being a proliferation gene.
