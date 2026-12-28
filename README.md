## 🛒 OpenCart – End-to-End Manual Testing & QA Documentation

![Testing Type](https://img.shields.io/badge/Testing%20Type-Manual%20Testing-blue?style=flat-square)
![Test Scenarios](https://img.shields.io/badge/Test%20Scenarios-68-blueviolet?style=flat-square)
![Test Cases](https://img.shields.io/badge/Test%20Cases-96-informational?style=flat-square)
![Pass Rate](https://img.shields.io/badge/Recorded%20Pass%20Rate-100%25-brightgreen?style=flat-square)
![Defects](https://img.shields.io/badge/Defects%20Logged-0-lightgrey?style=flat-square)
![FR Coverage](https://img.shields.io/badge/Functional%20Coverage-100%25-brightgreen?style=flat-square)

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
- [Limitations and Roadmap](#-limitations-and-roadmap)
- [Author](#-author)

---

## 📌 Project Overview

A manual testing portfolio project on the **OpenCart** demo e-commerce website. It covers requirements, test planning, test scenarios, test cases, traceability, execution reporting, defect reporting and a test summary.

---

## 🌐 Application Under Test

- **Application:** OpenCart demo store
- **URL:** https://demo.opencart.com/
- **Type:** E-commerce web application
- **Environment:** Google Chrome 159.0.8154.113 on Windows 11 (26H2)
- **Approach:** Manual, black-box, system testing

---

## 🎯 Project Objectives

1. Define 63 functional and 10 non-functional requirements.
2. Plan the scope, approach, risks and exit criteria.
3. Design 68 test scenarios and 96 detailed test cases.
4. Record execution results.
5. Trace requirements to scenarios and test cases.
6. Report coverage gaps and limitations.

---

## 📁 Repository Structure

```
OpenCart-Manual-Testing/
├── .gitignore
├── README.md
├── 01_Requirements_Specification_Document.docx
├── 02_Test_Plan_Document.docx
├── 03_Test_Scenarios.xlsx
├── 04_Detailed_Test_Cases.xlsx
├── 05_Requirement_Traceability_Matrix.xlsx
├── 06_Test_Execution_Report.xlsx
├── 07_Defect_Report.xlsx
└── 08_Test_Summary_Report.docx
```

---

## 📑 STLC Deliverables

| # | Artifact | File | Details |
|---|---|---|---|
| 1 | Requirements | `01_Requirements_Specification_Document.docx` | 63 functional, 10 non-functional |
| 2 | Test Plan | `02_Test_Plan_Document.docx` | Scope, strategy, risks, criteria |
| 3 | Test Scenarios | `03_Test_Scenarios.xlsx` | TS-001 to TS-068 |
| 4 | Test Cases | `04_Detailed_Test_Cases.xlsx` | TC-001 to TC-096 |
| 5 | Traceability Matrix | `05_Requirement_Traceability_Matrix.xlsx` | 73 requirements |
| 6 | Execution Report | `06_Test_Execution_Report.xlsx` | Execution log and statistics |
| 7 | Defect Report | `07_Defect_Report.xlsx` | Blank defect-entry template |
| 8 | Summary Report | `08_Test_Summary_Report.docx` | Results and conclusion |

---

## 📋 Test Scenarios and Scope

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

---

## 📊 Test Execution Results

Results are as recorded by the tester. Screenshots were not captured.

| Metric | Count |
|---|---:|
| Test cases designed | 96 |
| Passed | 96 |
| Failed | 0 |
| Blocked | 0 |
| Not executed | 0 |
| Defects logged | 0 |

---

## 🔗 Requirement Traceability Matrix

| Module | Requirement IDs | Test Case IDs |
|---|---|---|
| Home Page | FR-001 to FR-004 | TC-001 to TC-006 |
| Registration | FR-005 to FR-011 | TC-007 to TC-019 |
| Login | FR-012 to FR-016 | TC-020 to TC-026 |
| Account Management | FR-017 to FR-020 | TC-027 to TC-035 |
| Product Categories | FR-021 to FR-023 | TC-036 to TC-040 |
| Product Search | FR-024 to FR-027 | TC-041 to TC-047 |
| Product Details | FR-028 to FR-033 | TC-048 to TC-056 |
| Product Comparison | FR-034 to FR-036 | TC-057 to TC-061 |
| Wishlist | FR-037 to FR-039 | TC-062 to TC-066 |
| Shopping Cart | FR-040 to FR-046 | TC-067 to TC-077 |
| Checkout | FR-047 to FR-056 | TC-078 to TC-087 |
| Order Management | FR-056 to FR-060 | TC-088 to TC-092 |
| Logout | FR-061 to FR-063 | TC-093 to TC-096 |

- **Functional requirements:** 63 of 63 mapped to test cases.
- **Non-functional requirements:** 3 fully covered, 5 partly covered, 2 not covered (NFR-004 responsiveness, NFR-005 page load time).

---

## 🧪 Testing Methodologies

The following testing techniques and methodologies were applied:

- **Functional testing:** Validating the major application functionalities.

- **Positive Testing:** Testing the application with valid inputs.

- **Negative Testing:**  Testing invalid inputs and unexpected conditions.

- **Validation Testing:** Checking field validations and error messages.

- **Boundary value analysis:** Checking input boundaries and limits.

- **Equivalence partitioning:**  Grouping valid and invalid test data.

- **UI Testing:** Checking interface elements and navigation.

- **System Testing:**  Validating end-to-end application workflows.
---

## 🐛 Defect Reporting

No defects were logged in this test cycle. `07_Defect_Report.xlsx` provides a template with severity, priority, status, steps to reproduce, expected result and actual result.

---

## 🛠️ Tools and QA Skills

## Tools Used

Microsoft Excel

Microsoft Word

Google Chrome

Visual Studio Code

Git

GitHub

## QA Skills Demonstrated

Software Testing Life Cycle (STLC)

Requirement Analysis

Test Planning

Test Scenario Design

Test Case Design

Manual Test Execution

Positive and Negative Testing

Requirement Traceability

Defect Reporting

Test Summary Reporting

---

## 🔍 How to Explore This Project

1. Start with the README to understand the project.
2. Review the Requirements Specification Document.
3. Read the Test Plan to understand the testing approach.
4. Explore the Test Scenarios and Detailed Test Cases.
5. Review the Requirement Traceability Matrix.
6. Check the Test Execution Report.
7. Explore the Defect Report and Test Summary Report.

---

## 💡 Limitations and Roadmap

**Limitations**
Screenshots were not captured during the recorded execution cycle.

Payment gateway integration and email delivery verification were outside the testing scope.

Performance and detailed responsiveness testing were not performed.

The OpenCart public demo application may change or reset its data.

**Future Enhancements**
Capture and maintain screenshot evidence during a new test cycle.

Perform additional browser compatibility and responsive testing.

Expand non-functional testing coverage.

Learn and implement automation testing for major e-commerce workflows.

---

## 👨‍💻 Author

**Krishnam Raju Putta**

*Aspiring QA Engineer | Manual Testing | Software Testing*

- **GitHub:** https://github.com/krishputta786
- **Portfolio:** https://krishputta786.github.io/My_Portfolio/
- **LinkedIn:** https://www.linkedin.com/in/krishnam-raju-putta-273a8127a/

---

⭐ Thank you for exploring my OpenCart Manual Testing Project!