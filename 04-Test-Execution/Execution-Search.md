# Search Test Execution Report

## Project Information

- **Project:** Saleor Manual Testing Project
- **Application:** Saleor Storefront
- **Testing Type:** Manual Testing
- **Module:** Search
- **Environment:** https://storefront.saleor.io/
- **Execution Date:** 06 December 2026

## Test Execution Summary

| Total Test Cases | Passed | Failed | Blocked | Not Executed |
|---:|---:|---:|---:|---:|
| 4 | 4 | 0 | 0 | 0 |

## Test Execution Results

| Test Case ID | Test Case Description | Actual Result | Status |
|---|---|---|---|
| TC_SR_001 | Verify Search Functionality Is Available | The search functionality was accessible, and the search input field was displayed successfully. | PASS |
| TC_SR_002 | Verify Search Returns Relevant Products | Relevant products were displayed successfully after entering the product search term. | PASS |
| TC_SR_003 | Verify Search with Non-Existing Product | The application displayed: "We couldn't find any products matching your search. Try a different term or browse our categories." | PASS |
| TC_SR_004 | Verify Search with Empty Input | The application prevented submitting an empty search field and displayed the validation message: "Please fill out this field." | PASS |

## Conclusion

All four executed test cases passed successfully. The search functionality was accessible, returned relevant products, displayed an appropriate message for non-existing products, and prevented empty search submissions.

