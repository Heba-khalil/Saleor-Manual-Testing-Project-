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
| Shopping Cart | 3 | 1 | 0 | 0 | 2 |
| Search | 4 | 4 | 0 | 0 | 0 |
| Checkout | 4 | 2 | 1 | 1 | 0 |
| **Total** | **25** | **21** | **1** | **1** | **2** |

## 4. Test Execution Status

- **Passed:** 21 test cases
- **Failed:** 1 test case
- **Blocked:** 1 test case
- **Not Executed:** 2 test cases

## 5. Defect Summary

One test case failed during Checkout validation testing.

- **Related Test Case:** TC_CO_003
- **Module:** Checkout
- **Observation:** The application returned to the Email Address field when attempting to continue with all required fields empty. No validation message was displayed.
- **Status:** Requires further investigation.

No confirmed application defects have been documented in the Bug Reports file yet.

## 6. Limitations

- Checkout testing was limited to page navigation and form validation.
- No real payment information was entered.
- No purchase was completed.
- Optional fields validation could not be fully verified.
- Two Shopping Cart test cases remain not executed.

## 7. Conclusion

A total of 25 test cases were documented across six application modules.

21 test cases passed, one failed, one was blocked, and two were not executed.

The testing identified a Checkout validation observation that requires further investigation. Additional execution is also needed for the remaining Shopping Cart test cases.

The project remains
