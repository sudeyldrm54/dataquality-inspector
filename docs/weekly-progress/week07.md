
# Week 7 – Reproducibility, Installation and Integration

## Objective
The objective of Week 7 was to verify system integration, document project dependencies, prepare installation instructions, and evaluate whether the project can be reproduced by another developer.

## Completed Tasks
- Reviewed the integration of the Streamlit interface and data quality analysis modules.
- Verified CSV upload, dataset analysis, quality report generation, and report download.
- Documented the development environment and hardware requirements.
- Prepared installation and execution instructions.
- Reviewed project dependencies and GitHub repository structure.
- Tested the application and automated test suite.

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/sudeyldrm54/dataquality-inspector.git
cd dataquality-inspector
```

Create and activate a virtual environment:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run the application:

```bash
python -m streamlit run src/app.py
```

Run automated tests:

```bash
python -m unittest tests.test_data_quality -v
```

## Testing and Reproducibility
The application workflow and installation instructions were reviewed. The automated test suite was executed successfully. System/UI tests were performed manually.

