# Hospital Emergency Department Analysis

Introduction to Data Science project: an analysis of 9,216 emergency department visit records (April 2023 to October 2024).

> **Data warning:** this is a public practice dataset with undocumented origin. Its very even distributions suggest it is simulated. Do not present the results as facts about a real hospital.

## Objectives
- Describe arrival patterns, peak hours and patient demographics.
- Analyse waiting times, referrals, admissions and satisfaction.
- Test which factors are associated with workload and waiting time.
- Give practical recommendations.

## Technologies
Python, Jupyter Notebook, pandas, NumPy, Matplotlib, Seaborn, SciPy. Scikit-learn is not used because the data does not support a useful predictive model.

## Dataset source
- File: `dataset/Hospital ER_Data.csv` (unmodified copy)
- Requested source: https://www.kaggle.com/datasets/xavierberge/hospital-emergency-dataset
- Kaggle could not be accessed while preparing this project.
- Actually obtained from: https://github.com/kshivamr/Hospital-Patients-Data-Analysis (file `Hospital ER_Data.csv`)
- It has not been compared with the Kaggle file. Other public GitHub copies contain the same 9,216 records, with small differences in layout or gender coding.
- The licence was not stated or verified. Check the terms before sharing it further.
- SHA-256: `73f3955b3feff9554baf32c2a550a17f8bffff5f0e8844f2d0706013e308f753`

## Installation (Windows)
1. Install Python 3.10 or newer from https://www.python.org (tick "Add Python to PATH").
2. Extract the ZIP file.
3. Open Command Prompt in the extracted `Hospital_Emergency_Analysis_Project` folder.
4. Run:

       py -m venv venv
       venv\Scripts\activate
       python -m pip install -r requirements.txt


## How to run
       python -m notebook Hospital_Emergency_Analysis.ipynb

Then choose **Run > Run All Cells**. Keep the `dataset` folder beside the notebook.
