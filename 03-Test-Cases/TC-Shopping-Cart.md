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

### Test Evidence

**TC_SC_001 – Add Product to Shopping Cart**

**Screenshot 1: Shopping cart displaying the added product**

![Shopping Cart - Added Product](../08-Test-Evidence/TC_SC_001_Add_Product_To_Cart.png)

**Screenshot 2: Shopping cart icon showing the item count**

![Cart Icon - Item Count](../08-Test-Evidence/TC_SC_001_Add_Product_To_Cart2.png)

**TC_SC_002 – Update Product Quantity**

![Updated Product Quantity](../08-Test-Evidence/TC_SC_002_Update_Product_Quantity.png)

**TC_SC_003 – Remove Product from Shopping Cart**

![Removed Product from Cart](../08-Test-Evidence/TC_SC_003_Remove_Product_From_Cart.png)
