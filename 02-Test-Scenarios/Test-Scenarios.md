# Test Scenarios

##  Introduction

This document contains the test scenarios identified for the Saleor Storefront application.

The purpose is to define the main functionalities that will be tested before creating detailed test cases.

## 1. Homepage & Navigation

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS_HN_001 | Verify that the homepage loads successfully. | The homepage should load without errors. |
| TS_HN_002 | Verify that the store logo is displayed. | The store logo should be visible. |
| TS_HN_003 | Verify that the navigation menu is displayed. | The navigation menu should be visible. |
| TS_HN_004 | Verify that navigation menu links work correctly. | Each available menu link should navigate to the correct page. |


## 2. Product Listing

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS_FP_001 | Verify that the Featured Products section is displayed. | The Featured Products section should be visible. |
| TS_FP_002 | Verify that featured product details are displayed. | Product images, names, and prices should be visible. |
| TS_CAT_001 | Verify that the By Category section is displayed. | The By Category section and available categories should be visible. |
| TS_CAT_002 | Verify that selecting a category opens its corresponding page. | The selected category page should open successfully. |
| TS_CAT_003 | Verify that displayed products belong to the selected category. | All displayed products should belong to the selected category.t images should load correctly. |

## 3. Product Details

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS_PD_001 | Verify that clicking a product opens its details page. | The selected product details page should open. |
| TS_PD_002 | Verify that product information is displayed. | Product information should be visible. |
| TS_PD_003 | Verify that product images are displayed on the details page. | Product images should load correctly. |
| TS_PD_004 | Verify that available product variants can be selected. | The user should be able to select an available variant. |

## 4. Shopping Cart

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS_SC_001 | Verify that a product can be added to the shopping cart. | The selected product should be added to the cart. |
| TS_SC_002 | Verify that the product quantity can be updated. | The cart should reflect the updated quantity. |
| TS_SC_003 | Verify that a product can be removed from the shopping cart. | The selected product should be removed from the cart. |

## 5. Search

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS_SR_001 | Verify that the search feature is available. | The search feature should be accessible if provided. |
| TS_SR_002 | Verify that searching for an existing product returns relevant results. | Relevant products should be displayed. |
| TS_SR_003 | Verify that searching for a non-existing product displays an appropriate response. | An appropriate no-results message should be displayed. |
| TS_SR_004 | Verify that the search handles empty input. | The application should handle empty search input appropriately. |

## 6. Checkout

| Scenario ID | Test Scenario | Expected Result |
|---|---|---|
| TS_CO_001 | Verify that the user can proceed from the cart to checkout. | The checkout process should open if available. |
| TS_CO_002 | Verify that required checkout fields are validated. | Required fields should display appropriate validation messages. |
| TS_CO_003 | Verify that invalid input is handled correctly during checkout. | Invalid input should be rejected with appropriate feedback. |
| TS_CO_004 | Verify that the order summary displays the correct information. | The order summary should reflect the selected products and quantities. |

##  Notes

- These scenarios are preliminary and will be validated against the actual application features.
- Scenarios related to unavailable features will be reviewed and updated.
- Detailed test cases will be created for each confirmed scenario.
- Test execution results will be documented separately.
- No real payment or purchase will be performed during testing.
