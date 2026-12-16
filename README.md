# Saleor Manual Testing Project

## Project Overview

This project focuses on manual testing of the Saleor Storefront, an e-commerce web application.

The goal is to evaluate the application's functionality, identify potential issues, execute test cases, and document testing results with supporting evidence.

## Application Under Test

- **Application:** Saleor Storefront
- **Live Demo:** https://storefront.saleor.io/
- **Source Code:** https://github.com/saleor/storefront
- **Testing Type:** Manual Testing
- **Project Status:** In Progress

## Testing Scope

The project covers the following application modules:

| Module | Testing Scope |
|---|---|
| Homepage & Navigation | Homepage loading, logo visibility, navigation menu and links |
| Product Listing | Featured products, product details, categories and category navigation |
| Product Details | Product images, names, descriptions, prices and variants |
| Shopping Cart | Adding products, updating quantities and removing products |
| Search | Search availability, relevant results, no-results behavior and empty input validation |
| Checkout | Checkout page, contact fields, shipping address and form validation |

## Testing Activities

- Analyzing application behavior and requirements.
- Designing test scenarios and test cases.
- Executing manual test cases.
- Recording actual and expected results.
- Reporting and tracking potential defects.
- Preparing test execution reports.
- Maintaining a Requirements Traceability Matrix (RTM).
- Preparing a Test Summary Report.
- Capturing and documenting test execution evidence.

## Test Execution Summary

| Total Test Cases | Passed | Failed | Blocked | Not Executed |
|---:|---:|---:|---:|---:|
| 25 | 24 | 0 | 1 | 0 |

### Module Execution Summary

| Module | Total | Passed | Blocked |
|---|---:|---:|---:|
| Homepage & Navigation | 4 | 4 | 0 |
| Product Listing | 5 | 5 | 0 |
| Product Details | 5 | 5 | 0 |
| Shopping Cart | 3 | 3 | 0 |
| Search | 4 | 4 | 0 |
| Checkout | 4 | 3 | 1 |
| **Total** | **25** | **24** | **1** |

## Repository Structure

```text
Saleor-Manual-Testing-Project/
│
├── README.md
│
├── 01-Project-Documentation/
│   ├── Application-Overview.md
│   └── Test-Plan.md
│
├── 02-Test-Scenarios/
│   └── Test-Scenarios.md
│
├── 03-Test-Cases/
│   ├── TC-Homepage.md
│   ├── TC-Product-Listing.md
│   ├── TC-Product-Details.md
│   ├── TC-Shopping-Cart.md
│   ├── TC-Search.md
│   └── TC-Checkout.md
│
├── 04-Test-Execution/
│   ├── Execution-Homepage.md
│   ├── Execution-Product-Listing.md
│   ├── Execution-Product-Details.md
│   ├── Execution-Shopping-Cart.md
│   ├── Execution-Search.md
│   └── Execution-Checkout.md
│
├── 05-Bug-Reports/
│   └── Bug-Reports.md
│
├── 06-RTM/
│   └── Requirements-Traceability-Matrix.md
│
├── 07-Test-Summary/
│   └── Test-Summary-Report.md
│
└── 08-Test-Evidence/
    └── Test execution screenshots
```

## Test Evidence

This project includes 27 screenshots documenting test execution across all six application modules.

The screenshots are organized in the `08-Test-Evidence` folder and linked to their corresponding test cases.

### Evidence Coverage

| Module | Number of Screenshots |
|---|---:|
| Homepage & Navigation | 4 |
| Product Listing | 5 |
| Product Details | 5 |
| Shopping Cart | 4 |
| Search | 4 |
| Checkout | 5 |
| **Total** | **27** |

## Defect Summary

No confirmed application defects have been documented in this project.

One checkout test case remains blocked because optional field validation could not be fully verified while the required fields were empty.

## Testing Limitations

- Testing was performed manually on the Saleor Storefront demo.
- No real payment information was entered.
- No actual purchase was completed.
- Optional checkout field validation requires further verification.

## Tools & Techniques

- Manual Testing
- Test Scenario Design
- Test Case Design
- Functional Testing
- Positive and Negative Testing
- Regression Testing
- Requirements Traceability Matrix (RTM)
- Defect Reporting
- GitHub
- Markdown

## Project Conclusion

A total of 25 test cases were designed and executed across six application modules.

- 24 test cases passed.
- 0 test cases failed.
- 1 test case remained blocked.
- 0 test cases remained unexecuted.

The project demonstrates practical experience in manual testing, test documentation, test execution, evidence collection, and reporting.

**Project Status:** In Progress
