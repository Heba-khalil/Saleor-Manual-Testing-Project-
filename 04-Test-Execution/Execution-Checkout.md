# Checkout Test Execution Report

## Project Information

- **Project:** Saleor Manual Testing Project
- **Application:** Saleor Storefront
- **Testing Type:** Manual Testing
- **Module:** Checkout
- **Environment:** https://storefront.saleor.io/
- **Execution Date:** 06 December 2026

## Test Execution Summary

| Total Test Cases | Passed | Failed | Blocked | Not Executed |
|---:|---:|---:|---:|---:|
| 4 | 2 | 1 | 1 | 0 |

## Test Execution Results

| Test Case ID | Test Case Description | Actual Result | Status |
|---|---|---|---|
| TC_CO_001 | Verify Checkout Page Opens Successfully | The Checkout page opened successfully and displayed the Contact and Shipping Address sections. | PASS |
| TC_CO_002 | Verify Contact and Shipping Address Fields Are Displayed | All Contact and Shipping Address fields were displayed clearly on the Checkout page. | PASS |
| TC_CO_003 | Verify Required Fields Validation | The application returned to the Email Address field when attempting to continue with all required fields left empty. No validation message was displayed. | FAIL |
| TC_CO_004 | Verify Optional Fields Can Be Left Empty | Optional fields were displayed without red borders. Full validation could not be verified because the required Email Address field was left empty. | BLOCKED |

## Notes

- Checkout testing was limited to page navigation and form validation.
- No real payment information was entered.
- No purchase was completed.
- TC_CO_003 requires further investigation because no clear validation message was displayed.
- TC_CO_004 could not be fully verified.

## Conclusion

Checkout testing is partially completed. Two test cases passed, one failed, and one was blocked. Further investigation is required for the validation behavior.
