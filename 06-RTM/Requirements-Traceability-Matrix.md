# Requirements Traceability Matrix (RTM)

## 1. Project Information

- **Project:** Saleor Manual Testing Project
- **Application:** Saleor Storefront
- **Testing Type:** Manual Testing

## 2. Traceability Matrix

| Requirement ID | Requirement Description | Test Scenario ID | Test Case ID | Status |
|---|---|---|---|---|
| REQ_HN_001 | Homepage loads successfully | TS_HN_001 | TC_HN_001 | PASS |
| REQ_HN_002 | Website logo is displayed clearly | TS_HN_002 | TC_HN_002 | PASS |
| REQ_HN_003 | Navigation menu is displayed clearly | TS_HN_003 | TC_HN_003 | PASS |
| REQ_HN_004 | Navigation links open the corresponding pages | TS_HN_004 | TC_HN_004 | PASS |
| REQ_FP_001 | Featured Products section is displayed | TS_FP_001 | TC_FP_001 | PASS |
| REQ_FP_002 | Featured product details are displayed | TS_FP_002 | TC_FP_002 | PASS |
| REQ_CAT_001 | By Category section is displayed | TS_CAT_001 | TC_CAT_001 | PASS |
| REQ_CAT_002 | Users can navigate to a selected category | TS_CAT_002 | TC_CAT_002 | PASS |
| REQ_CAT_003 | Products belong to the selected category | TS_CAT_003 | TC_CAT_003 | PASS |
| REQ_PD_001 | Product details page opens successfully | TS_PD_001 | TC_PD_001 | PASS |
| REQ_PD_002 | Product image is displayed | TS_PD_002 | TC_PD_002 | PASS |
| REQ_PD_003 | Product name and description are displayed when available | TS_PD_003 | TC_PD_003 | PASS |
| REQ_PD_004 | Product price is displayed | TS_PD_004 | TC_PD_004 | PASS |
| REQ_PD_005 | Product variants can be selected | TS_PD_005 | TC_PD_005 | PASS |
| REQ_SC_001 | Users can add a product to the shopping cart | TS_SC_001 | TC_SC_001 | PASS |
| REQ_SC_002 | Users can update product quantity in the cart | TS_SC_002 | TC_SC_002 | PASS |
| REQ_SC_003 | Users can remove a product from the cart | TS_SC_003 | TC_SC_003 | PASS |
| REQ_SR_001 | Search field is available | TS_SR_001 | TC_SR_001 | PASS |
| REQ_SR_002 | Search displays relevant products | TS_SR_002 | TC_SR_002 | PASS |
| REQ_SR_003 | Appropriate message is displayed when no products match the search | TS_SR_003 | TC_SR_003 | PASS |
| REQ_SR_004 | Empty search input is validated | TS_SR_004 | TC_SR_004 | PASS |
| REQ_CO_001 | Checkout page opens successfully | TS_CO_001 | TC_CO_001 | PASS |
| REQ_CO_002 | Contact and Shipping Address fields are displayed | TS_CO_002 | TC_CO_002 | PASS |
| REQ_CO_003 | Required checkout fields are validated | TS_CO_003 | TC_CO_003 | PASS |
| REQ_CO_004 | Optional checkout fields can be left empty | TS_CO_004 | TC_CO_004 | BLOCKED |

## 3. Coverage Summary

- **Total Requirements:** 25
- **Requirements Mapped to Test Cases:** 25
- **Passed:** 24
- **Failed:** 0
- **Blocked:** 1
- **Not Executed:** 0

## 4. Notes

- All 25 requirements are mapped to test scenarios and test cases.
- 24 test cases passed successfully.
- TC_CO_004 remains blocked because optional fields validation could not be fully verified.
- No confirmed application defects have been documented.
- Checkout testing did not include real payment information or completing a purchase.
