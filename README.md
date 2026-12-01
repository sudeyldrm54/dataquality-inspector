# DATA QUALITY INSPECTOR

## Project Overview
 Data Quality Inspector is a web-based application developed to help students, researchers, and data analysts inspect the quality of structured datasets. It identifies common data quality issues, including missing values and duplicate records, and presents the analysis results through a structured quality report.
 The application also provides data cleaning suggestions to help users understand possible ways to address detected issues. Users can inspect the results through a simple web interface without writing complex data analysis code.

## Problem
 Structured datasets may contain missing values, duplicate records, and other quality issues that can affect the reliability of data analysis. Identifying these problems manually can be time-consuming and difficult, especially for users without advanced programming knowledge.
 Data Quality Inspector addresses this problem by providing an accessible tool for inspecting datasets, identifying common quality issues, and presenting the results in an understandable format.

## Objectives
The main objectives of the project are:
- To develop a web-based interface for dataset inspection.
- To identify missing values and duplicate records.
- To generate structured data quality reports.
- To provide cleaning suggestions based on detected issues.
- To make dataset quality assessment easier for students, researchers, and data analysts.

## Main Features
The following features are currently implemented:
- **CSV File Upload:** Users can upload a dataset through the web interface.
- **File Reading and Validation:** The application attempts UTF-8 encoding first and uses Latin-1 as a fallback.
- **Dataset Information:** Displays the file name, number of rows, and number of columns.
- **Data Preview:** Shows the first 10 rows of the uploaded dataset.
- **Missing Value Detection:** Calculates total missing values, missing value ratios, and missing values per column.
- **Duplicate Detection:** Identifies duplicate rows in the dataset.
- **Quality Report:** Generates a structured report with check statuses such as Completed, Issues Found, and Passed.
- **Report Download:** Allows users to download the generated quality report as a CSV file.
- **Cleaning Suggestions:** Provides recommendations such as mean imputation for numerical columns, mode imputation for categorical or text columns, and reviewing duplicate records.
- **Error Handling:** Displays error messages when an uploaded file is empty or cannot be read.


## Architecture
The application follows a modular architecture consisting of the following components:
- **User Interface:** Provides the web interface through Streamlit.
- **File Handling:** Reads uploaded files and converts them into pandas DataFrames.
- **Error Handling:** Manages invalid, empty, or unreadable input files.
- **Data Quality Analysis:** Detects missing values and duplicate records.
- **Report Generation:** Creates a structured data quality report.
- **Cleaning Suggestions:** Generates recommendations based on detected data quality issues.

The main application interface is implemented in `src/app.py`, while data quality analysis and cleaning suggestion functions are organized in `src/data_quality.py`.

The application processes uploaded datasets in memory and does not require a database.

## Technology Stack
| Technology | Purpose |
|---|---|
| Python 3.15.2 | Main programming language |
| Streamlit 1.66.1 | Web application framework |
| pandas 3.1.0 | Data processing and analysis |
| Git | Version control |
| GitHub | Source code hosting and project management |

## Installation
### Prerequisites
- Python
- pip
- Git
### Clone the Repository

```bash
git clone https://github.com/sudeyldrm54/dataquality-inspector.git
cd dataquality-inspector
```

### Install Dependencies

```bash
python -m pip install -r requirements.txt
```

## Configuration

No additional configuration or database setup is required.

The application processes uploaded datasets in memory during the user session. Project dependencies are listed in `requirements.txt`.

## Running the Project

To start the application, run:

```bash
python -m streamlit run src/app.py
```

After executing the command, Streamlit opens the application in a web browser. If it does not open automatically, use the local URL displayed in the terminal.

## Running Tests

The automated unit, integration, and boundary tests are located in:

`tests/test_data_quality.py`

To execute the automated tests, run:

```bash
python -m unittest tests.test_data_quality -v
```

The project includes 21 test cases:

- 5 Unit Tests
- 6 Integration Tests
- 6 System/UI Tests
- 4 Boundary Tests

Of these, 15 tests were executed automatically, while the 6 System/UI tests were performed manually.

All 21 test cases passed during the completed testing process.

## Usage

1. Start the application using the Streamlit command.
2. Open the application in your web browser.
3. Upload a CSV dataset.
4. Review the dataset information and data preview.
5. Inspect the missing value analysis.
6. Review the duplicate detection results.
7. Examine the generated data quality report.
8. Review the suggested cleaning actions.
9. Download the quality report if needed.

## Screenshots / Demo

<img width="1808" height="885" alt="test1" src="https://github.com/user-attachments/assets/e84fc865-da17-4ca7-81d1-bd43456d3844" />

<img width="1831" height="845" alt="test2" src="https://github.com/user-attachments/assets/b8c3f668-fbf4-48d9-b965-daab3dd4c901" />

<img width="1870" height="835" alt="test3" src="https://github.com/user-attachments/assets/5880de2b-f17b-4a9d-b6f2-d480eb2fa965" />


## Repository Structure

```text
dataquality-inspector/
│
├── src/
│   ├── app.py
│   └── data_quality.py
│
├── tests/
│   └── make_test_files.py
│
├── test_data/
│
├── requirements.txt
├── README.md
└── .gitignore
```

## Known Limitations

- The current analysis focuses on missing values and duplicate records.
- Inconsistent categories, invalid entries, and unusual numerical values are not currently analyzed.
- Cleaning suggestions are provided for user review but are not automatically applied.
- Interactive cleaning approval and execution have not yet been implemented.
- Before-and-after data quality comparison has not yet been implemented.
- Whitespace-only cells are not currently treated as missing values by the analysis.

## Future Improvements

Possible future improvements include:

- Implementing interactive cleaning approval and execution.
- Adding before-and-after data quality comparisons.
- Expanding data quality checks to identify inconsistent categories and invalid entries.
- Improving the handling of whitespace-only values.
- Adding further validation and testing for different dataset structures.

## Authors

**Sude Nur Yıldırım**  
Software Engineering Department  
Altınbaş University

## References

- [Python Documentation](https://docs.python.org/3/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [pandas Documentation](https://pandas.pydata.org/docs/)
- [GitHub Repository](https://github.com/sudeyldrm54/dataquality-inspector)


## GitHub Issues
- [Issue #1: Define functional and non-functional requirements](https://github.com/sudeyldrm54/dataquality-inspector/issues/1)
- [Issue #2: Prepare project scope and use cases](https://github.com/sudeyldrm54/dataquality-inspector/issues/2)
- [Issue #3: Plan the first prototype](https://github.com/sudeyldrm54/dataquality-inspector/issues/3)
- [Issue #4: Implement FR-01 and FR-02 prototype](https://github.com/sudeyldrm54/dataquality-inspector/issues/4)
