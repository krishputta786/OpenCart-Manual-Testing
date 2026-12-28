# 🛒 OpenCart – End-to-End Manual Testing & QA Documentation

![Testing Type](https://img.shields.io/badge/Testing%20Type-Manual%20Testing-blue?style=flat-square)
![Test Scenarios](https://img.shields.io/badge/Test%20Scenarios-68-blueviolet?style=flat-square)
![Test Cases](https://img.shields.io/badge/Test%20Cases-96-informational?style=flat-square)
![Pass Rate](https://img.shields.io/badge/Recorded%20Pass%20Rate-100%25-brightgreen?style=flat-square)
![Defects](https://img.shields.io/badge/Defects%20Identified-0-lightgrey?style=flat-square)

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Application Under Test](#-application-under-test)
- [Project Objectives](#-project-objectives)
- [Repository Structure](#-repository-structure)
- [STLC Deliverables](#-stlc-deliverables)
- [Test Scenarios and Scope](#-test-scenarios-and-scope)
- [Test Execution Results](#-test-execution-results)
- [Requirement Traceability Matrix](#-requirement-traceability-matrix)
- [Testing Methodologies](#-testing-methodologies)
- [Defect Reporting](#-defect-reporting)
- [Tools and QA Skills](#-tools-and-qa-skills)
- [How to Explore This Project](#-how-to-explore-this-project)
- [Limitations and Future Enhancements](#-limitations-and-future-enhancements)
- [Author](#-author)

---

## 📌 Project Overview

This is an end-to-end **Manual Testing Portfolio Project** performed on the OpenCart demo e-commerce website.

The project follows the Software Testing Life Cycle (STLC), covering requirement analysis, test planning, test scenario identification, detailed test case design, test execution, requirement traceability, defect reporting, and test summary preparation.

The main objective is to validate the major functionalities of an e-commerce application and demonstrate practical knowledge of manual testing concepts and QA documentation.

## 🌐 Application Under Test

| Details | Information |
|---|---|
| Application | OpenCart Demo Store |
| Application URL | https://demo.opencart.com/ |
| Application Type | E-commerce Web Application |
| Testing Type | Manual Testing |
| Testing Approach | Black-box Testing |
| Testing Level | System Testing |
| Browser | Google Chrome |
| Operating System | Windows 11 |

## 🎯 Project Objectives

1. Analyze and document functional and non-functional requirements.
2. Prepare a structured test plan defining scope, approach, risks, and exit criteria.
3. Design 68 high-level test scenarios.
4. Create 96 detailed test cases with preconditions, test data, execution steps, and expected results.
5. Execute test cases and record actual results.
6. Maintain a Requirement Traceability Matrix (RTM).
7. Maintain a defect report.
8. Prepare a test summary report based on execution results.

## 📁 Repository Structure

```text
OpenCart-Manual-Testing/
│
├── README.md
│
├── Documents/
│   ├── 01_Requirements_Specification_Document.docx
│   ├── 02_Test_Plan_Document.docx
│   ├── 03_Test_Scenarios.xlsx
│   ├── 04_Detailed_Test_Cases.xlsx
│   ├── 05_Requirement_Traceability_Matrix.xlsx
│   ├── 06_Test_Execution_Report.xlsx
│   ├── 07_Defect_Report.xlsx
│   └── 08_Test_Summary_Report.docx
│
└── Screenshots/
```

## 📑 STLC Deliverables

| # | Artifact | File | Description |
|---|---|---|---|
| 1 | Requirements Specification Document | `01_Requirements_Specification_Document.docx` | Functional and non-functional requirements |
| 2 | Test Plan | `02_Test_Plan_Document.docx` | Scope, strategy, risks, schedule, and criteria |
| 3 | Test Scenarios | `03_Test_Scenarios.xlsx` | 68 scenarios (TS-001 to TS-068) |
| 4 | Detailed Test Cases | `04_Detailed_Test_Cases.xlsx` | 96 test cases (TC-001 to TC-096) |
| 5 | RTM | `05_Requirement_Traceability_Matrix.xlsx` | Functional requirement traceability |
| 6 | Test Execution Report | `06_Test_Execution_Report.xlsx` | Execution status and actual results |
| 7 | Defect Report | `07_Defect_Report.xlsx` | Defect tracking template |
| 8 | Test Summary Report | `08_Test_Summary_Report.docx` | Overall testing results and conclusion |

## 📋 Test Scenarios and Scope

A total of 68 test scenarios were identified across 13 application modules.

| Module | Scenario IDs | Scenarios | Test Cases |
|---|---|---:|---:|
| Home Page | TS-001 to TS-005 | 5 | 6 |
| Registration | TS-006 to TS-012 | 7 | 13 |
| Login | TS-013 to TS-018 | 6 | 7 |
| Account Management | TS-019 to TS-023 | 5 | 9 |
| Product Categories | TS-024 to TS-027 | 4 | 5 |
| Product Search | TS-028 to TS-032 | 5 | 7 |
| Product Details | TS-033 to TS-038 | 6 | 9 |
| Product Comparison | TS-039 to TS-042 | 4 | 5 |
| Wishlist | TS-043 to TS-046 | 4 | 5 |
| Shopping Cart | TS-047 to TS-053 | 7 | 11 |
| Checkout | TS-054 to TS-061 | 8 | 10 |
| Order Management | TS-062 to TS-065 | 4 | 5 |
| Logout | TS-066 to TS-068 | 3 | 4 |
| **Total** | | **68** | **96** |

## 📊 Test Execution Results

The following results are based on the recorded test execution cycle.

| Metric | Count |
|---|---:|
| Total Test Cases Designed | 96 |
| Test Cases Executed | 96 |
| Passed | 96 |
| Failed | 0 |
| Blocked | 0 |
| Not Executed | 0 |
| Defects Identified | 0 |

**Recorded Pass Rate: 100%**

All 96 test cases passed during the recorded execution cycle. No defects were identified within the tested scope and environment.

*Note: Screenshots were not captured during this test cycle. The recorded results do not establish that the application is completely defect-free.*

## 🔗 Requirement Traceability Matrix

The Requirement Traceability Matrix establishes the relationship between functional requirements, test scenarios, and detailed test cases.

The RTM includes 63 functional requirements (FR-001 to FR-063) mapped to corresponding test coverage.

It helps to:

- Verify functional requirement coverage.
- Identify requirements associated with test cases.
- Track testing progress.
- Identify potential coverage gaps.

Non-functional requirements are documented separately in the Requirements Specification Document and are not included in the current functional RTM coverage count.

## 🧪 Testing Methodologies

The following testing techniques and methodologies were applied:

- **Functional Testing:** Validating the major application functionalities.
- **Positive Testing:** Testing the application with valid inputs.
- **Negative Testing:** Testing invalid inputs and unexpected conditions.
- **Validation Testing:** Checking field validations and error messages.
- **Boundary Value Analysis:** Checking input boundaries and limits.
- **Equivalence Partitioning:** Grouping valid and invalid test data.
- **UI Testing:** Checking interface elements and navigation.
- **System Testing:** Validating end-to-end application workflows.

## 🐛 Defect Reporting

No defects were identified during the recorded test execution cycle.

The `07_Defect_Report.xlsx` document provides a structured template for recording defects, including:

- Defect ID
- Defect Description
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity
- Priority
- Status

The defect report is maintained for documenting defects in future testing cycles.

## 🛠️ Tools and QA Skills

### Tools Used

- Microsoft Excel
- Microsoft Word
- Google Chrome
- Visual Studio Code
- Git
- GitHub

### QA Skills Demonstrated

- Software Testing Life Cycle (STLC)
- Requirement Analysis
- Test Planning
- Test Scenario Design
- Test Case Design
- Manual Test Execution
- Positive and Negative Testing
- Requirement Traceability
- Defect Reporting
- Test Summary Reporting

## 🔍 How to Explore This Project

1. Start with the README to understand the project.
2. Review the Requirements Specification Document.
3. Read the Test Plan to understand the testing approach.
4. Explore the Test Scenarios and Detailed Test Cases.
5. Review the Requirement Traceability Matrix.
6. Check the Test Execution Report.
7. Explore the Defect Report and Test Summary Report.

## 💡 Limitations and Future Enhancements

### Limitations

- Screenshots were not captured during the recorded execution cycle.
- Payment gateway integration and email delivery verification were outside the testing scope.
- Performance and detailed responsiveness testing were not performed.
- The OpenCart public demo application may change or reset its data.

### Future Enhancements

- Capture and maintain screenshot evidence during a new test cycle.
- Perform additional browser compatibility and responsive testing.
- Expand non-functional testing coverage.
- Learn and implement automation testing for major e-commerce workflows.

## 👨‍💻 Author

**Krishnam Raju Putta**

*Aspiring QA Engineer | Manual Testing | Software Testing*

- **GitHub:** https://github.com/krishputta786
- **Portfolio:** https://krishputta786.github.io/My_Portfolio/
- **LinkedIn:** Add your LinkedIn profile URL

---

⭐ Thank you for exploring my OpenCart Manual Testing Project!