# Employee Wellness Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy) ![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

## Project Overview

This project explores employee wellness and mental health experiences using exploratory data analysis (EDA) in Python. It examines survey responses related to reported treatment, work interference, employer benefits, wellness programs, medical leave and workplace support.

The project uses a 2014 survey dataset containing 1,048 responses and 28 columns. The analysis is presented through a Jupyter notebook and a PowerPoint presentation.

## Problem Statement

XYZ Technical Solutions wants to understand employee wellness experiences and identify opportunities to improve workplace support. Limited awareness of available benefits, uncertainty about medical leave and concerns about discussing mental health may create barriers to accessing support.

The aim is to analyze survey responses, identify patterns and provide practical recommendations for improving workplace wellness policies. XYZ Technical Solutions is the project scenario, not a verified source of the survey data.

## Project Objectives

- Clean and prepare the survey dataset for analysis.
- Understand reported treatment patterns across demographic groups.
- Explore how mental health conditions interfere with work.
- Evaluate awareness of employer benefits, care options and wellness programs.
- Compare responses across remote-work arrangements and organization sizes.
- Understand workplace attitudes and willingness to discuss mental health.
- Present actionable business recommendations supported by descriptive analysis.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Python | Data analysis and preprocessing |
| Pandas | Data cleaning, grouping and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Jupyter Notebook | Interactive analysis and documentation |
| PowerPoint | Presentation of findings |

## Dataset Overview

| Attribute | Details |
| --- | --- |
| Dataset | `employee_wellness_dataset.csv` |
| Survey year | 2014 |
| Records | 1,048 |
| Original columns | 28 |
| File format | CSV |
| Data type | Self-reported survey responses |

### Important Dataset Columns

| Column | Description |
| --- | --- |
| `Age`, `Gender`, `Country` | Respondent demographics |
| `family_history` | Reported family history of mental illness |
| `treatment` | Reported treatment status |
| `work_interfere` | Frequency of mental health interference with work |
| `no_employees` | Organization size |
| `remote_work`, `tech_company` | Work arrangement and company type |
| `benefits`, `care_options` | Employer benefits and care information |
| `wellness_program`, `seek_help` | Wellness programs and help-seeking support |
| `anonymity`, `leave` | Confidentiality and medical leave perceptions |
| `mental_health_consequence` | Expected consequences of discussing mental health |
| `coworkers`, `supervisor` | Willingness to discuss mental health at work |

## Project Structure

```text
employee-wellness-analysis/
├── data/
│   └── employee_wellness_dataset.csv
├── notebooks/
│   └── Employee_Wellness_Analysis.ipynb
├── presentation/
│   └── Employee_Wellness_Presentation.pptx
├── README.md
├── requirements.txt
└── .gitignore
```

## Analysis Workflow

```mermaid
flowchart TD
    A[Data Collection] --> B[Data Understanding]
    B --> C[Data Cleaning and Preprocessing]
    C --> D[Exploratory Data Analysis]
    D --> E[Data Visualization]
    E --> F[Key Insights]
    F --> G[Business Recommendations]
```

### Data Cleaning and Preprocessing

- Inspected dataset dimensions, data types, unique values and missing values.
- Checked for exact duplicate rows; none were found.
- Removed the serial number column from the working dataframe.
- Converted timestamps to datetime format.
- Standardized inconsistent categorical values and gender labels.
- Treated six ages outside the 18–100 range as missing without removing the complete responses.
- Restored apparent spreadsheet-converted organization-size labels (`5-Jan` and `25-Jun`) to `1-5` and `6-25`.
- Retained missing answers where possible and represented missing work-interference responses as `Not reported`.

## Exploratory Data Analysis

### Part A — Core Analysis

| No. | Analysis | Focus |
| --- | --- | --- |
| 1 | Treatment analysis | Distribution of reported treatment status |
| 2 | Age-group analysis | Treatment patterns across age groups |
| 3 | Gender analysis | Treatment patterns across gender categories |
| 4 | Family history analysis | Association between family history and treatment |
| 5 | Work interference analysis | Frequency of interference with work |
| 6 | Workplace benefits analysis | Awareness of employer-provided benefits |
| 7 | Care options analysis | Awareness of available care options |
| 8 | Wellness program analysis | Employer wellness program responses |
| 9 | Help-seeking support analysis | Workplace help-seeking resources |
| 10 | Medical leave and workplace attitudes | Leave access and perceived consequences |

### Part B — Challenge Questions

| No. | Analysis | Focus |
| --- | --- | --- |
| 11 | Remote work comparison | Treatment and work interference by remote-work status |
| 12 | Organization size analysis | Treatment and work interference across company sizes |
| 13 | Workplace support and openness | Willingness to talk to coworkers and supervisors |

The notebook uses frequency distributions, percentage calculations, cross-tabulations, bar charts and stacked bar charts to compare survey responses.

## Key Findings

| Metric | Result |
| --- | ---: |
| Total survey responses | 1,048 |
| Respondents reporting treatment | 48.9% |
| Respondents unsure about employer mental health benefits | 329 |
| Respondents unsure about care options | 263 |
| Respondents expecting negative consequences from discussing mental health | 244 |
| Respondents unsure about those consequences | 380 |
| Respondents unsure about medical leave | 462 |
| Reported treatment rate among remote workers | 51.4% |
| Reported treatment rate among non-remote workers | 47.7% |

### Business Insights

- **Benefits awareness:** Many respondents are uncertain about available mental health benefits and care options, suggesting a need for clearer communication.
- **Medical leave:** Uncertainty about medical leave highlights an opportunity to explain policies and procedures more effectively.
- **Workplace culture:** Concerns about negative consequences suggest that trust and confidentiality deserve attention.
- **Remote work:** Reported treatment rates are relatively close across remote and non-remote groups. The survey does not establish that remote work causes differences in wellbeing.
- **Workplace openness:** 62.1% of respondents were willing to talk to some coworkers, while 41.9% answered Yes to discussing mental health with supervisors.
- **Organization size:** Treatment and work-interference patterns vary across organization sizes, suggesting that support practices may need to be adapted to different workplaces.

## Business Recommendations

1. Communicate available mental health benefits and care options clearly.
2. Provide managers with training on respectful communication and confidentiality.
3. Simplify medical leave policies and explain how employees can access support.
4. Encourage a supportive workplace culture without stigma or negative treatment.
5. Conduct periodic anonymous surveys to evaluate employee awareness and workplace support at an aggregate level.

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/gprajyot/employee-wellness-analysis.git
cd employee-wellness-analysis
```

### 2. Install Dependencies

Make sure Python is installed, then run:

```bash
python -m pip install -r requirements.txt
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/Employee_Wellness_Analysis.ipynb` and run the cells in order using **Run All**. The notebook is configured to locate the dataset from the repository root or the notebooks directory.

## Project Deliverables

- [Python analysis notebook](notebooks/Employee_Wellness_Analysis.ipynb) — data preprocessing, EDA, visualizations and insights.
- [Survey dataset](data/employee_wellness_dataset.csv) — input data, subject to redistribution permission.
- [Project presentation](presentation/Employee_Wellness_Presentation.pptx) — PowerPoint presentation.

## Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- Handling missing and inconsistent data
- Descriptive statistics and cross-tabulation
- Data visualization using Python
- Business insight generation and data storytelling

## Limitations and Responsible Use

- The survey is historical and self-reported; findings may not represent current workplace conditions or all employees.
- Missing answers can affect the denominators used in comparisons.
- Group-level associations do not establish causation.
- Reported treatment status is not a clinical diagnosis or a measure of individual treatment needs.
- The analysis should not be used to make individual employment decisions.
- Dataset provenance and redistribution permission have not been verified. Review the raw data, free-text comments and notebook outputs for personal information before publishing publicly.

## Conclusion

The analysis identifies opportunities to improve employee wellness support through clearer communication of benefits, better medical leave guidance and a more supportive workplace culture. The findings demonstrate how exploratory data analysis can turn survey responses into practical organizational insights while respecting the limitations of the data.

## Author

**Prajyot Gharat**

GitHub: [gprajyot](https://github.com/gprajyot)
