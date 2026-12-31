# SWYNEX Bioinformatics Internship – Task 04
## Documenting Dataset Limitations and CPM Reproducibility

### Project Overview

This project focuses on evaluating the limitations of a synthetic gene expression dataset and verifying the reproducibility of CPM (Counts Per Million) normalization performed in the previous task.

The main objective is to assess data quality, identify potential limitations, perform validation tests, and document the reliability and reproducibility of the analysis.

### Objectives

- Inspect and understand the original gene expression dataset.
- Identify missing values, duplicate records, and data inconsistencies.
- Examine sample identifiers and experimental conditions.
- Evaluate potential batch effects and sample-related limitations.
- Independently recalculate CPM-normalized values.
- Perform validation tests using Python.
- Document findings, assumptions, and limitations.

### Dataset Information

| Parameter | Description |
|---|---|
| Dataset type | Synthetic gene expression data |
| Total records | 160 |
| Original fields | 5 |
| Unique samples | 160 |
| Unique genes | 8 |
| Conditions | Control and Comparison |
| Control records | 85 |
| Comparison records | 75 |

**Note:** The dataset was provided by SWYNEX Technologies for educational purposes. It does not contain real patient or clinical information.

### Tools and Technologies

- **Python 3.13.18** – Data analysis and validation
- **Google Colab** – Notebook environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical calculations and CPM verification
- **GitHub** – Project documentation and version control

### Project Workflow

1. Original Dataset Inspection
2. Data Loading and Preprocessing
3. Sample and Condition Distribution Analysis
4. Missing Value and Duplicate Checks
5. Data Type and Numerical Constraint Checks
6. CPM Normalization Reproducibility Verification
7. Validation Testing
8. Dataset Limitations Assessment
9. Final Report Documentation

### CPM Normalization

Counts Per Million (CPM) is a normalization method used to account for differences in sequencing library sizes.

**Formula:**

```python
CPM = (Raw Count / Library Size) * 1000000
```

The previously normalized CPM values were independently recalculated using Python and compared with the original values.

**Result:** The recalculated values matched the original CPM values using `numpy.allclose()`.

Maximum absolute difference: approximately `3.64e-12`, due to floating-point precision.

### Validation Results

Three validation cases were performed.

| Test ID | Test Case | Result |
|---|---|---|
| T01 | Normal input and CPM verification | PASS |
| T02 | Empty input detection | PASS |
| T03 | Negative raw count detection | PASS |

**Overall Validation:**
- Total tests: 3
- Passed: 3
- Failed: 0

### Data Quality Assessment

The following checks were performed:

| Quality Check | Result |
|---|---|
| Missing values | 0 |
| Duplicate rows | 0 |
| Duplicate sample-gene combinations | 0 |
| Negative raw counts | 0 |
| Zero library sizes | 0 |

### Limitations Identified

**1. Batch Effects**
- No batch-related metadata was provided.
- Batch effects could not be evaluated or corrected.

**2. Sample and Replicate Limitations**
- Biological and technical replicate information was unavailable.
- The sample structure could not be independently confirmed.

**3. Normalization Limitations**
- CPM accounts for differences in library size.
- It does not correct for gene length, composition bias, batch effects, or biological variability.

**4. Biological Interpretation**
- The synthetic dataset is intended for educational analysis.
- It does not support reliable conclusions about differential gene expression or biological significance.

### Repository Structure

```text
SWYNEX_task_4/
│
├── 01_Original_Data/
│   ├── Original_Practice_Data.csv
│   └── Original_Data_Dictionary.csv
│
├── 02_Working_Data/
│   └── Normalized gene expression data
│
├── 03_Validation/
│   └── Validation results and test files
│
├── 04_Report/
│   └── Task 04 limitations report
│
├── 05_Evidence/
│   └── Screenshots and analysis evidence
│
├── 06_Reference_Document/
│   └── Reference materials
│
└── README.md
```

### Key Learning Outcomes

Through this task, I gained practical experience in:

- Gene expression data quality assessment.
- Data manipulation using Pandas and NumPy.
- CPM normalization and reproducibility testing.
- Identifying dataset limitations and assumptions.
- Performing validation and documenting results.
- Organizing bioinformatics projects using GitHub.

### Conclusion

This project demonstrates the importance of data quality assessment, reproducibility, and transparent documentation in bioinformatics.

Although the CPM normalization results were reproducible, the absence of batch information and replicate metadata limits further biological interpretation.

---

**Project:** SWYNEX Bioinformatics Internship – Task 04  
**Domain:** Bioinformatics | Gene Expression Data Analysis  
**Tools:** Python, Pandas, NumPy, Google Colab  
**Repository:** [SWYNEX_task_4](https://github.com/pavithraravibioinfo/SWYNEX_task_4)
