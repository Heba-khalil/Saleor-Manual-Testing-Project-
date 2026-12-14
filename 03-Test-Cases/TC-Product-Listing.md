
## Featured Products Test Cases

### TC_FP_001 – Verify Featured Products Section Is Displayed


**Preconditions:**
- The Saleor Storefront is accessible.
- The homepage is loaded successfully.

**Test Steps:**
1. Open the homepage.
2. Locate the Featured Products section.
3. Observe the displayed products.

**Test Data:** N/A

**Expected Result:**
- The Featured Products section is displayed.
- Featured products are visible to the user.

**Actual Result:** The Featured Products section was displayed successfully, and products were visible under it.

**Status:** PASS

---

### TC_FP_002 – Verify Featured Product Details Are Displayed

**Preconditions:**
- The homepage is loaded.
- Featured products are displayed.

**Test Steps:**
1. Locate the Featured Products section.
2. Check the displayed product information.
3. Observe the product names, images, and prices where available.

**Test Data:** N/A

**Expected Result:**
- Product images and names are displayed clearly.
- Prices are displayed where applicable.

**Actual Result:** Product images, names, and prices were clearly displayed.

**Status:** PASS

---

## Product Categories Test Cases

### TC_CAT_001 – Verify By Category Section Is Displayed

**Preconditions:**
- The Saleor Storefront is accessible.
- The homepage is loaded successfully.

**Test Steps:**
1. Open the homepage.
2. Locate the By Category section.
3. Observe the available categories.

**Test Data:** N/A

**Expected Result:**
- The By Category section is displayed.
- Available product categories are visible.

**Actual Result:** The By Category section was displayed successfully, and product categories were clearly visible.

**Status:** PASS

---

### TC_CAT_002 – Verify Category Navigation

**Preconditions:**
- The homepage is loaded.
- The By Category section is displayed.

**Test Steps:**
1. Locate the By Category section.
2. Select a category.
3. Observe the page that opens.

**Test Data:** Any available category.

**Expected Result:**
- The selected category page opens successfully.
- The page displays products belonging to the selected category.

**Actual Result:** The selected T-shirts category page opened successfully.

**Status:** PASS

---

### TC_CAT_003 – Verify Products Belong to the Selected Category

**Preconditions:**
- A category has been selected.
- The category page is loaded.

**Test Steps:**
1. Open a category page.
2. Observe the displayed products.
3. Check whether the displayed products belong to the selected category.

**Test Data:** Any available category.

**Expected Result:**
- Products displayed belong to the selected category.
- Products from unrelated categories are not displayed.

**Actual Result:** All displayed products belonged to the selected T-shirts category.

**Status:** PASS

### Test Evidence

**TC_FP_001 – Featured Products Section**

![Featured Products Section](../08-Test-Evidence/TC_FP_001_Featured_Products_Section.png)

### Test Evidence

**TC_FP_002 – Featured Product Details**

![Featured Product Details](../08-Test-Evidence/TC_FP_002_Featured_Product_Details.png)

### Test Evidence

**TC_CAT_001 – By Category Section**

![By Category Section](../08-Test-Evidence/TC_CAT_001_By_Category_Section.png)

### Test Evidence

**TC_CAT_002 – Category Navigation**

![Category Navigation](../08-Test-Evidence/TC_CAT_002_Category_Navigation.png)

### Test Evidence

**TC_CAT_003 – Products Belong to Selected Category**

![Products By Category](../08-Test-Evidence/TC_CAT_003_Products_By_Category.png)
