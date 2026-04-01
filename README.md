# 🚀 Selenium + Robot Framework + Python Automation

This project demonstrates a complete test automation framework using Robot Framework with Python, integrating Selenium (UI), API testing, and Database validation.

---

## 📌 Project Overview

This framework showcases end-to-end automation using Robot Framework with:
- UI Automation (Selenium)
- API Testing
- Database Validation
- CI/CD Integration (Jenkins)

---

## 🧰 Tech Stack

- Robot Framework
- Python
- Selenium Library (70%)
- API Testing Libraries (20%)
- Database Library (10%)
- Jenkins (CI/CD)

---

## ✨ Features

- HTML Reports (report.html, log.html)
- Detailed execution logs
- Tagging support (run specific tests)
- Data-driven testing
- Parameterization
- Setup & Teardown (test case & suite level)
- Parallel execution (thread-safe using pabot)
- CI/CD integration with Jenkins

---

## 📁 Project Structure

```
selenium-robot-python-automation/
│
├── tests/                 # Test cases
├── resources/             # Keywords & reusable files
├── variables/             # Test data
├── reports/               # Reports (generated after execution)
├── requirements.txt       # Dependencies
└── README.md
```

---

## ⚙️ Setup Instructions

### 1. Clone Repository
```
git clone https://github.com/priyankapateltest-lab/selenium-robot-python-automation.git
cd selenium-robot-python-automation
```

### 2. Create Virtual Environment
```
python -m venv venv
```

### 3. Activate Environment
- Windows:
```
venv\Scripts\activate
```
- Mac/Linux:
```
source venv/bin/activate
```

### 4. Install Dependencies
```
pip install -r requirements.txt
```

---

## ▶️ Run Tests

### Run all tests
```
robot tests/
```

### Run by tag
```
robot -i smoke tests/
```

### Run in parallel
```
pabot tests/
```

---

## 📊 Reports

After execution, open:
- report.html
- log.html

---

## 🔗 CI/CD (Jenkins)

- Automate test execution
- Schedule runs
- Generate reports
- Integrate with pipelines

---

## 📌 Use Cases

- Web UI automation (login, forms, navigation)
- API testing (GET, POST, validation)
- Database validation (data checks)

---

## 🤝 Contribution

Feel free to fork and contribute by:
- Adding new test cases
- Improving framework
- Enhancing reports

---

## 📧 Contact

For any queries, feel free to connect.

---

💡 This project is useful for learning real-time automation using Robot Framework with Python.
