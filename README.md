# Integrated Python-Based Productivity Management System

An end-to-end Python application designed to manage daily tasks, persist records using JSON storage, analyze productivity trends with **Pandas**, and generate visual insights with **Matplotlib**. Built as a unified, modular system ready for Google Colaboratory or local execution.

---

## Features

* **Complete Task Management (CRUD):** Add, view, update, delete, and search/filter tasks by keyword, category, or status.
* **Persistent JSON Storage:** Automatically loads and saves task records (`tasks_data.json`), seeding realistic sample data on first run.
* **Productivity Analytics:** Calculates completion rates, total hours logged, average effort per task, and category-wise time breakdowns using `pandas`.
* **Visual Dashboard:** Generates and saves a 3-panel visual report (`productivity_dashboard.png`) featuring status distributions, category effort bar charts, and priority workload stacks.
* **Robust Input Validation & Testing:** Enforces strict schema validation with custom exception handling and includes a built-in automated test suite.

---

## Project Structure

```text
├── productivity_tracker.py       # Main unified Python application
├── tasks_data.json               # Auto-generated persistent task database
├── productivity_dashboard.png    # Generated analytics visualization chart
├── Capstone_Submission_Report.md # Project documentation & test report
└── README.md                     # Project overview and execution guide
```

---

## How to Run in Google Colab

1. Open [Google Colaboratory](https://colab.research.google.com/).
2. Create a **New Notebook**.
3. Copy the entire contents of `productivity_tracker.py` into a code cell (or upload the `.py` file and run `!python productivity_tracker.py`). 
4. Run the cell (`Shift + Enter`).
5. Use the interactive menu (`1–8`) in the cell output to manage tasks, view analytics charts (`6`), or run the automated test suite (`7`).

---

## How to Run Locally

### Prerequisites
* Python 3.8+
* `pandas` and `matplotlib`

### Installation & Execution
```bash
# Clone the repository
git clone https://github.com/your-username/productivity-management-system.git
cd productivity-management-system

# Install dependencies
pip install pandas matplotlib

# Run the application
python productivity_tracker.py
```

---

## Sample Output & Analytics

Running Option `6` generates both a console summary and a multi-chart dashboard:

* **Task Status Breakdown:** Pie chart showing Pending, In Progress, and Completed percentages.
* **Hours Logged by Category:** Bar chart comparing time spent across `Work`, `Study`, `Personal`, `Health`, and `Finance`.
* **Workload by Priority & Status:** Stacked bar chart illustrating task bottlenecks across `High`, `Medium`, and `Low` priorities.
