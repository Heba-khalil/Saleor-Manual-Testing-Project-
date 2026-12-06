# Saleor Manual Testing Project

## Project Overview

This project focuses on manual testing of the [Saleor Storefront](https://storefront.saleor.io/), an e-commerce web application.

The goal is to evaluate the application's functionality, identify potential issues, and document test cases and execution results.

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
| Homepage & Navigation | Homepage loading, logo, navigation menu and links |
| Product Listing | Featured products, categories and category navigation |
| Product Details | Product images, names, descriptions, prices and variants |
| Shopping Cart | Adding products, updating quantities and removing products |
| Search | Search availability, relevant results, no-results behavior and empty input validation |
| Checkout | Checkout page, contact fields, shipping address and form validation |

## Testing Activities

- Analyzing application behavior.
- Designing test scenarios and test cases.
- Executing manual test cases.
- Recording actual and expected results.
- Reporting and tracking potential defects.
- Preparing test execution reports.
- Maintaining a Requirements Traceability Matrix (RTM).
- Preparing a Test Summary Report.

## Test Execution Summary

| Total Test Cases | Passed | Failed | Blocked | Not Executed |
|---:|---:|---:|---:|---:|
| 25 | 24 | 0 | 1 | 0 |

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
│  
