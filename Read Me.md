# SARMAAN II Coverage Data Processing

This repository contains Python scripts (in Jupyter Notebook format) for processing and transforming data from the **SARMAAN II Coverage Evaluation Study**. The workflow is designed to take raw data exports, merge related information, apply a database schema, and produce cleaned, analysis-ready datasets.

## Project Overview

The primary goal of this project is to automate the data preparation pipeline. The entire process is broken down into two main stages, each corresponding to a Jupyter Notebook:

1.  **Data Merging (`sarmaan_script_coverage_V2.ipynb`)**: Merges household and net information from different sheets of the raw data file based on unique submission IDs. This stage creates standardized sheets used by the next step.
2.  **Schema Mapping (`sarmaan_ii_db_coverage_script_V2.ipynb`)**: Applies a predefined schema from `coverage_schema.xlsx` to rename and structure the merged data into a database-friendly format.
---

## 📂 File Structure

The project directory contain the following files:

-   `sarmaan_script_coverage_V2.ipynb`: Notebook to merge raw data sheets (Stage 1).
-   `sarmaan_ii_db_coverage_script_V2.ipynb`: Notebook to apply schema mapping and generate final cleaned files (Stage 2).
-   `coverage_schema.xlsx`: The schema file that maps raw data column names to the final database column names.

---

## 🛠️ How to Use

### Prerequisites

Ensure you have a Python environment setup and the following libraries installed. We recommend using a Jupyter environment (e.g., JupyterLab or VS Code with the Jupyter extension) to run the notebooks.

```sh
pip install pandas openpyxl

````
Workflow
Prepare Input Files:

Place the raw data file, named eg. SARMAAN_II_COVERAGE_EVALUATION_STUDY_KATSINA.xlsx, in the root directory.

Ensure the coverage_schema.xlsx file is also in the root directory and correctly defines the column mappings.

Run the Scripts (Sequential Execution): Execute the notebooks in the following order, as each stage relies on the output of the preceding stage:

Notebooks code
1	sarmaan_script_coverage_V2.ipynb	
             Data Merging: Merges sheets and updates the raw Excel file with two new standardized sheets (Household Info - Coverage Data and Net Info - Coverage Data).
        
2	sarmaan_ii_db_coverage_script_V2.ipynb	
            Schema Mapping: Reads the standardized sheets and the schema file to generate the final cleaned datasets.
