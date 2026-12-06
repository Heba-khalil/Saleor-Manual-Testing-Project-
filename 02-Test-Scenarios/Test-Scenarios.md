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
| TS_PD_001 | Verify that the product details page opens successfully. | The selected product details page should open successfully. |
| TS_PD_002 | Verify that the product image is displayed on the details page. | The product image should be displayed clearly. |
| TS_PD_003 | Verify that the product name and description are displayed when available. | The product name and available description should be visible. |
| TS_PD_004 | Verify that the product price is displayed. | The product price should be visible and correctly formatted. |
| TS_PD_005 | Verify that available product variants can be selected. | The user should be able to select an available product variant. |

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
| TS_CO_001 | Verify that the checkout page opens successfully. | The checkout page should open successfully. |
| TS_CO_002 | Verify that Contact and Shipping Address fields are displayed. | All available Contact and Shipping Address fields should be displayed clearly. |
| TS_CO_003 | Verify that required checkout fields are validated. | The application should prevent continuing when required fields are empty and provide appropriate validation feedback. |
| TS_CO_004 | Verify that optional checkout fields can be left empty. | Optional fields should not be required to proceed with checkout. |

##  Notes

- These scenarios are preliminary and will be validated against the actual application features.
- Scenarios related to unavailable features will be reviewed and updated.
- Detailed test cases will be created for each confirmed scenario.
- Test execution results will be documented separately.
- No real payment or purchase will be performed during testing.
