# vulngraph-gnn

*CVE Severity Analysis and Prediction on the Unified Cybersecurity Knowledge Graph*

---

## Team information

- Eryna Plong - rplong@angelo.edu
- Bunlong Tan - btan@angelo.edu
- Tanner Love - tlove10@angelo.edu

## Project repo

GitHub: <https://github.com/minty-exit/vulngraph-gnn.git>

## Project description

New software vulnerabilities (CVEs) are published every day, but the National Vulnerability Database (NVD) often takes weeks or months to analyze them and assign a severity score. Until then, security teams have no reliable way to tell which new vulnerabilities matter most. This project studies CVE severity using NVD data and the Unified Cybersecurity Knowledge Graph (UCKG), which is a graph that links CVEs to related weaknesses, products and attack patterns. We will explore what drives a vulnerability's severity, predict its CVSS score and severity level, and test whether the links in the knowledge graph improve those predictions. The goal is to help analysts prioritize newly published vulnerabilities before an official score is available.

## Datasets

**1. [NVD CVE records](https://nvd.nist.gov/developers/vulnerabilities)** (also listed on Data.gov)

- Provider: NIST
- Size: approx. 300,000 CVE records
- Features: CVE ID (text); description (text); published date (date); CVSS base score (numeric, 0.0 to 10.0); severity level (category: LOW, MEDIUM, HIGH, CRITICAL); attack vector, attack complexity, privileges required, user interaction and scope (categories); confidentiality, integrity and availability impact (categories); impact and exploitability sub-scores (numeric); weakness type, CWE (category); vendor and product (category)
- Purpose: main source of CVE attributes and severity labels

**2. UCKG (Unified Cybersecurity Knowledge Graph)**

- Provider: Angelo State University research lab
- Size: graph database; counts taken from our copy
- Features: CVE, CWE, CAPEC, CPE, ATT&CK and D3FEND nodes (category) with text properties, and the links between them
- Purpose: provides the graph structure for node classification

## Project details

### 1. CVE Severity & CVSS Distribution Analysis (Exploratory Data Analysis)

**Objective:** Explore the distribution, completeness, and relationships of vulnerability characteristics within UCKG.

**Methods:**

- Pandas for data cleaning and exploration
- Summary statistics and frequency distributions
- Histograms, bar charts, and boxplots
- Correlation analysis of numerical CVSS metrics
- Missing-value analysis
- Comparison of severity distributions across publication years

### 2. Drivers of High-Severity Vulnerabilities (Feature Importance & Selection)

**Objective:** Identify and evaluate features associated with high-severity vulnerabilities using interpretable machine learning and statistical techniques.

**Methods:**

- Random Forest classification
- Feature importance and permutation importance
- Chi-square tests for suitable categorical features
- Feature selection and ranking
- Precision, recall, and F1-score evaluation
- Comparison of complete historical features and publication-time-available features

### 3. CVSS Base Score Prediction (Linear / Polynomial Regression)

**Objective:** Predict the continuous CVSS Base Score (0.0 to 10.0) from impact and exploitability sub-metrics.

**Methods:**

- Multiple Linear Regression
- Ridge/Lasso Regression
- MSE / RMSE / R² Evaluation

### 4. CVE Grouping (Clustering)

**Objective:** Group CVEs with similar descriptions and characteristics, and compare the groups with their weakness types (CWE).

**Methods:**

- K-Means clustering
- Silhouette score evaluation

### 5. CVSS Severity Level Prediction (Node Classification)

**Objective:** Predict severity level (LOW, MEDIUM, HIGH, CRITICAL) of a newly added CVE node without full metric evaluations.

**Methods:**

- Random Forest
- XGBoost
- GCN (Graph Convolutional Networks)
- Macro-F1 / per-class precision and recall evaluation
- Confusion matrix

## References

1. Boyer, A., Dogdu, E., Choupani, R., Watson, J.S., Sanchez, D., Ametu, A. (2024). Toward a Unified Cybersecurity Knowledge Graph: Leveraging Ontologies and Open Data Sources. In: Han, H. (eds) Recent Advances in Next-Generation Data Science. SDSC 2024. Communications in Computer and Information Science, vol 2158. Springer, Cham. <https://doi.org/10.1007/978-3-031-67871-4_2>
2. NIST National Vulnerability Database, CVE API 2.0. [nvd.nist.gov](https://nvd.nist.gov/developers/vulnerabilities)
3. FIRST (2019). Common Vulnerability Scoring System v3.1: Specification Document. [first.org/cvss](https://www.first.org/cvss/v3.1/specification-document)
4. Breiman, L. Random Forests. *Machine Learning* **45**, 5–32 (2001). <https://doi.org/10.1023/A:1010933404324>
5. Kipf, Thomas N., and Max Welling. "Semi-supervised classification with graph convolutional networks." *arXiv preprint arXiv:1609.02907* (2016).
6. Robert Tibshirani, Regression Shrinkage and Selection Via the Lasso, *Journal of the Royal Statistical Society: Series B (Methodological)*, Volume 58, Issue 1, January 1996, Pages 267–288, <https://doi.org/10.1111/j.2517-6161.1996.tb02080.x>
