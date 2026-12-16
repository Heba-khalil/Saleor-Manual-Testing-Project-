# Product Details Test Cases

## TC_PD_001 – Verify Product Details Page Opens Successfully

**Preconditions:**
- The Saleor Storefront is accessible.
- The product listing page is displayed.
- At least one product is available.

**Test Steps:**
1. Open the product listing page.
2. Select any available product.
3. Wait for the product details page to load.

**Test Data:** Any available product.

**Expected Result:**
- The selected product details page opens successfully.
- The correct product information is displayed.

**Actual Result:** The selected product details page opened successfully.

**Status:** PASS

---

## TC_PD_002 – Verify Product Image Is Displayed

**Preconditions:**
- The product details page is open.

**Test Steps:**
1. Open any product details page.
2. Observe the product image.

**Test Data:** Any available product.

**Expected Result:**
- The product image is displayed clearly.
- The image is not broken or missing.

**Actual Result:** The product image was displayed clearly on the product details page.

**Status:** PASS

---

## TC_PD_003 – Verify Product Name and Description Are Displayed

**Preconditions:**
- The product details page is open.

**Test Steps:**
1. Observe the product name.
2. Check whether a product description is available.
3. Verify that the displayed information is readable.

**Test Data:** Any available product.

**Expected Result:**
- The product name is displayed clearly.
- The product description is displayed when available.

**Actual Result:** The product name was displayed, but no product description was available.

**Status:** PASS

---

## TC_PD_004 – Verify Product Price Is Displayed

**Preconditions:**
- The product details page is open.

**Test Steps:**
1. Observe the displayed product price.
2. Check that the price is readable.

**Test Data:** Any available product.

**Expected Result:**
- The product price is displayed clearly.

**Actual Result:** The product price was clearly displayed on the product details page.

**Status:** PASS

---

## TC_PD_005 – Verify Product Variants Can Be Selected

**Preconditions:**
- The product details page is open.
- The selected product has available variants.

**Test Steps:**
1. Observe the available product options or variants.
2. Select one available variant.
3. Observe the selected option.

**Test Data:** Any available product variant.

**Expected Result:**
- Available variants are displayed.
- The user can select an available variant.
- The selected variant is visually identifiable.

**Actual Result:** Available product variants were displayed and could be selected successfully.

**Status:** PASS

### Test Evidence

**TC_PD_001 – Product Details Page Opens**

![Product Details Page](../08-Test-Evidence/TC_PD_001_Product_Details_Page.p.png)

### Test Evidence

**TC_PD_002 – Product Image Displayed**

![Product Image](../08-Test-Evidence/TC_PD_002_Product_Image.png)

### Test Evidence

**TC_PD_003 – Product Name and Description Displayed**

![Product Name and Description](../08-Test-Evidence/TC_PD_003_Product_Name_And_Description.png)

### Test Evidence

**TC_PD_004 – Product Price Displayed**

![Product Price](../08-Test-Evidence/TC_PD_004_Product_Price.png)

### Test Evidence

**TC_PD_005 – Product Variants Selection**

![Product Variants](../08-Test-Evidence/TC_PD_005_Product_Variants.png)
