
# SWYNEX Bioinformatics Internship
## Task 04: Document Limitations

### 1. Project Overview
This task evaluates the limitations of the supplied synthetic gene expression
dataset and documents the reproducibility of the previous CPM normalization
workflow.

The dataset was supplied by SWYNEX Technologies for educational practice.
It contains fictional data and does not represent real patient or clinical data.

### 2. Dataset Description
- Original input: practice-data.csv
- Records: 160
- Fields: 5
- Unique sample identifiers: 160
- Unique gene identifiers: 8
- Conditions: control and comparison
- Control records: 85
- Comparison records: 75

The data dictionary describes sample_id and gene_id as synthetic identifiers.

### 3. Batch Limitations
The supplied dataset and data dictionary do not contain a batch identifier
or batch-related experimental metadata.

Therefore, batch effects cannot be assessed or adjusted for using the
available information. The absence of a batch column does not establish
that batch effects are absent.

### 4. Sample and Replicate Limitations
All 160 sample identifiers are unique and occur once in the dataset.
Each of the eight gene identifiers occurs 20 times.

The supplied metadata does not establish whether the sample identifiers
represent independent biological samples, technical replicates, or
other simulated observations.

Biological replicate structure and sample-level experimental relationships
cannot therefore be confirmed.

### 5. Condition Distribution
The dataset contains 85 control records and 75 comparison records.

All eight genes are represented in both conditions. However, the
gene-wise distribution is not identical. For example, GENE-003 has
5 comparison records and 15 control records.

This is a descriptive observation of the supplied synthetic dataset,
not evidence of biological sampling bias.

### 6. Data Quality Assessment
The following checks were performed on the original input:

- Missing values: 0
- Duplicate rows: 0
- Duplicate sample-gene combinations: 0
- Negative raw counts: 0
- Zero library sizes: 0
- Negative library sizes: 0
- Minimum raw count: 45
- Minimum library size: 101710

These checks indicate that the inspected input satisfies the selected
data-quality constraints.

### 7. Normalization and Reproducibility
The previous workflow calculated Counts Per Million (CPM) using:

CPM = (raw_count / library_size) * 1000000

The normalized output contains 160 records and six fields, including
the additional normalized_count_cpm field.

Independent CPM recalculation produced matching values using numpy.allclose.
The maximum absolute difference was approximately 3.64e-12, attributable
to floating-point precision.

The normalized output contained:
- Missing CPM values: 0
- Negative CPM values: 0
- Zero CPM values: 0
- Infinite CPM values: 0

### 8. Normalization Limitations
CPM normalization accounts for differences in library size but does not
correct for gene length, composition bias, batch effects, or biological
variability.

The supplied data does not support conclusions about differential
expression or biological significance.

### 9. Validation Results
Three validation cases were performed:

- T01: Normal input and independent CPM reproduction - PASS.
- T02: Empty dataset detection - PASS.
- T03: Negative raw count detection - PASS.

Total validation cases: 3
Passed: 3
Failed: 0

The validation tests demonstrate the selected checks on the supplied
practice input and separate test copies. They do not establish that a
complete production pipeline has been tested.

### 10. Reproducibility
The workflow was performed using:
- Google Colab
- Python
- pandas
- NumPy
- Original supplied practice-data.csv
- Previous normalized_gene_expression.csv

The original input was preserved separately from the working data.
Validation cases used separate test data copies.

To reproduce the CPM check, calculate:

CPM = (raw_count / library_size) * 1000000

Then compare the calculated values with normalized_count_cpm.

### 11. Assumptions and Limitations
- The supplied dataset is synthetic educational practice data.
- Formal licence details were not included in the supplied materials.
- Biological sample and replicate definitions are not established.
- Batch metadata is unavailable.
- Biological interpretation and clinical use are outside the scope of this task.

### 12. Conclusion
The supplied dataset passed the selected data-quality checks, and the
previous CPM normalization results were independently reproducible.

However, missing batch metadata, undocumented biological replicate
structure, synthetic identifiers, and limited experimental information
restrict biological interpretation.

The workflow is suitable for educational practice and reproducibility
demonstration, but the dataset should not be treated as validated
experimental or clinical evidence.
