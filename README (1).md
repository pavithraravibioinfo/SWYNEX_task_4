
# SWYNEX Bioinformatics Internship
## Task 04: Document Limitations

### 1. Project Overview
This project evaluates the limitations of a supplied synthetic gene expression dataset and documents the reproducibility of the previous CPM normalization workflow.

The task focuses on:
- Identifying batch and sample-related limitations.
- Assessing data quality.
- Verifying CPM normalization reproducibility.
- Performing validation tests.
- Documenting assumptions and limitations.

### 2. Dataset Information
- **Original dataset:** practice-data.csv
- **Data dictionary:** data-dictionary.csv
- **Records:** 160
- **Original fields:** 5
- **Unique sample identifiers:** 160
- **Unique gene identifiers:** 8
- **Conditions:** control and comparison
- **Control records:** 85
- **Comparison records:** 75

The dataset was supplied by SWYNEX Technologies for educational practice. It contains synthetic data and does not represent real patient or clinical information.

### 3. Tools and Technologies
- Google Colab
- Python 3.13.18
- pandas 2.2.3
- NumPy 2.4.6

### 4. Workflow
1. Inspected the original dataset and data dictionary.
2. Loaded the previously normalized gene expression dataset.
3. Examined sample identifiers and condition distribution.
4. Assessed missing values, duplicates, data types and numerical constraints.
5. Independently recalculated CPM values to verify reproducibility.
6. Performed three validation cases.
7. Documented dataset limitations and reproducibility findings.

### 5. CPM Normalization Verification
The CPM formula used in the previous task was:

`CPM = (raw_count / library_size) * 1,000,000`

Independent recalculation produced matching CPM values using `numpy.allclose()`.

Maximum absolute difference: approximately `3.64e-12`, attributable to floating-point precision.

### 6. Limitations Identified

**Batch limitations**
- No batch identifier or batch-related metadata was supplied.
- Batch effects could not be assessed or adjusted for.

**Sample and replicate limitations**
- The biological or technical replicate structure is not documented.
- The nature of the sample identifiers cannot be confirmed from the supplied metadata.

**Normalization limitations**
- CPM accounts for library size but does not correct for gene length, composition bias, batch effects or biological variability.
- The dataset does not support conclusions about differential expression or biological significance.

### 7. Validation Results

| Test ID | Test Case | Result |
|---|---|---|
| T01 | Normal input and CPM verification | PASS |
| T02 | Empty input detection | PASS |
| T03 | Negative raw count detection | PASS |

**Total tests:** 3
**Passed:** 3
**Failed:** 0

Validation was performed using the supplied input and separate test copies.

### 8. Data Quality Summary
- Missing values: 0
- Duplicate rows: 0
- Duplicate sample-gene combinations: 0
- Negative raw counts: 0
- Zero library sizes: 0

### 9. Folder Structure

```text
SWYNEX_Bioinformatics_Task_04/
|
|-- 01_Original_Data/
|   |-- practice-data.csv
|   |-- data-dictionary.csv
|
|-- 02_Working_Data/
|   |-- normalized_gene_expression.csv
|
|-- 03_Validation/
|   |-- validation-template (1).csv
|   |-- Task04_Validation_Results.csv
|
|-- 04_Reports/
|   |-- Task04_Limitations_Report.md
|
|-- 05_Evidence/
|   |-- Evidence_01A_Original_Dataset.png
|   |-- Evidence_01B_Normalized_Dataset.png
|   |-- Evidence_02A_Sample_and_Condition_Summary.png
|   |-- Evidence_02B_Gene_Wise_Condition_Distribution.png
|   |-- Evidence_03A_Missing_Values_and_Data_Types.png
|   |-- Evidence_03B_Numeric_Constraints.png
|   |-- Evidence_04_CPM_Reproducibility.png
|   |-- Evidence_05_Validation_Results.png
|
|-- 06_Reference_Documents/
|
|-- SWYNEX_Task04_Document_Limitations.ipynb
|-- README.md
```
