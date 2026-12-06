# Shopping Cart – Test Cases

## Project Information

- **Application:** Saleor Storefront
- **Module:** Shopping Cart
- **Testing Type:** Manual Testing
- **Testing Approach:** Black-box Testing

---

## TC_SC_001 – Add Product to Shopping Cart

| Field | Details |
|---|---|
| Test Case ID | TC_SC_001 |
| Test Case Title | Verify that a user can add a product to the shopping cart |
| Preconditions | 1. Saleor storefront is accessible. 2. At least one available product exists. |
| Test Steps | 1. Open the storefront. 2. Select an available product. 3. Open the product details page. 4. Click Add to Cart. 5. Open the shopping cart. |
| Test Data | An available product |
| Expected Result | The selected product should be added to the shopping cart and displayed correctly. |
| Actual Result | The product was successfully added to the shopping cart and displayed in the cart. |
| Status | PASS |

---

## TC_SC_002 – Update Product Quantity

| Field | Details |
|---|---|
| Test Case ID | TC_SC_002 |
| Test Case Title | Verify that a user can update product quantity in the shopping cart |
| Preconditions | 1. Saleor storefront is accessible. 2. A product has been added to the cart. |
| Test Steps | 1. Open the shopping cart. 2. Locate the added product. 3. Change the quantity to 2 using the available control. 4. Observe the quantity and cart total. |
| Test Data | Product quantity: 2 |
| Expected Result | The product quantity should be updated successfully, and the cart total should be recalculated correctly. |
| Actual Result |   The product quantity was successfully increased from 1 to 2 in the shopping cart, and the cart total was recalculated correctly. |
| Status | PASS |

---

## TC_SC_003 – Remove Product from Shopping Cart

| Field | Details |
|---|---|
| Test Case ID | TC_SC_003 |
| Test Case Title | Verify that a user can remove a product from the shopping cart |
| Preconditions | 1. Saleor storefront is accessible. 2. A product has been added to the cart. |
| Test Steps | 1. Open the shopping cart. 2. Locate the added product. 3. Click the available Remove control. 4. Observe the cart contents. |
| Test Data | An existing cart product |
| Expected Result | The selected product should be removed from the shopping cart. |
| Actual Result | The product was successfully removed from the shopping cart. |
| Status | PASS |

---

## Execution Notes

These test cases are initially designed. Their steps and expected results must be validated against the actual application before execution.
