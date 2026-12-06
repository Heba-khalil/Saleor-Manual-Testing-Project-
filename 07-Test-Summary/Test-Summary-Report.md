# Test Summary Report

## 1. Project Information

- **Project:** Saleor Manual Testing Project
- **Application:** Saleor Storefront
- **Testing Type:** Manual Testing
- **Environment:** https://storefront.saleor.io/
- **Execution Date:** 06 December 2026
- **Project Status:** In Progress

## 2. Testing Scope

The testing covered the following modules:

- Homepage & Navigation
- Product Listing
- Product Details
- Shopping Cart
- Search
- Checkout

## 3. Test Execution Summary

| Module | Total | Passed | Failed | Blocked | Not Executed |
|---|---:|---:|---:|---:|---:|
| Homepage & Navigation | 4 | 4 | 0 | 0 | 0 |
| Product Listing | 5 | 5 | 0 | 0 | 0 |
| Product Details | 5 | 5 | 0 | 0 | 0 |
| Shopping Cart | 3 | 3 | 0 | 0 | 0 |
| Search | 4 | 4 | 0 | 0 | 0 |
| Checkout | 4 | 3 | 0 | 1 | 0 |
| **Total** | **25** | **24** | **0** | **1** | **0** |

## 4. Test Execution Status

- **Passed:** 24 test cases
- **Failed:** 0 test cases
- **Blocked:** 1 test case
- **Not Executed:** 0 test cases

## 5. Defect Summary

No confirmed application defects have been documented in the Bug Reports file.

The required fields validation test (TC_CO_003) passed because the application highlighted empty required fields with red borders and prevented continuing.

One test case remains blocked:

- **Related Test Case:** TC_CO_004
- **Module:** Checkout
- **Reason:** Optional fields validation could not be fully verified because the required fields were left empty.

## 6. Limitations

- Checkout testing was limited to page navigation and form validation.
- No real payment information was entered.
- No purchase was completed.
- Optional fields validation could not be fully verified.

## 7. Conclusion

A total of 25 test cases were documented across six modules.

24 test cases passed successfully, while one test case remained blocked.

No confirmed application defects were identified during the executed tests.

The project is still in progress.
