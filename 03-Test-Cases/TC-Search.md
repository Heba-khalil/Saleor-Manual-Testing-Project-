# Search Test Cases

## TC_SR_001 – Verify Search Functionality Is Available

**Preconditions:**
- The Saleor Storefront is accessible.
- The homepage is loaded successfully.

**Test Steps:**
1. Open the homepage.
2. Locate the search icon or search bar.
3. Check that the search option is visible and accessible.

**Test Data:** N/A

**Expected Result:**
- The search option is displayed clearly.
- The user can access the search functionality.

**Actual Result:** The search functionality was accessible, and the search input field was displayed successfully.

**Status:** PASS

---

## TC_SR_002 – Verify Search Returns Relevant Products

**Preconditions:**
- The search functionality is accessible.
- The storefront contains products.

**Test Steps:**
1. Open the search functionality.
2. Enter the name of an existing product.
3. Submit the search.
4. Observe the search results.

**Test Data:** An existing product name.

**Expected Result:**
- Relevant products matching the search term are displayed.

**Actual Result:** Relevant products were displayed successfully after entering the product search term.

**Status:** PASS

---

## TC_SR_003 – Verify Search with Non-Existing Product

**Preconditions:**
- The search functionality is accessible.

**Test Steps:**
1. Open the search functionality.
2. Enter a product name that does not exist.
3. Submit the search.
4. Observe the result.

**Test Data:** `NonExistingProduct12345`

**Expected Result:**
- No unrelated products are displayed.
- An appropriate no-results message or empty state is shown.

**Actual Result:**
The application displayed a "No results" message:
"We couldn't find any products matching your search. Try a different term or browse our categories."

**Status:** PASS

---

## TC_SR_004 – Verify Search with Empty Input

**Preconditions:**
- The search functionality is accessible.

**Test Steps:**
1. Open the search functionality.
2. Leave the search field empty.
3. Submit the search.
4. Observe the application behavior.

**Test Data:** Empty input.

**Expected Result:**
- The application handles an empty search without an unexpected error.

**Actual Result:**
The application prevented submitting an empty search field and displayed the validation message: "Please fill out this field."

**Status:** PASS

### Test Evidence

**TC_SR_001 – Search Functionality Available**

![Search Field](../08-Test-Evidence/TC_SR_001_Search_Field.png)

### Test Evidence

**TC_SR_002 – Search for an Existing Product**

![Search Results](../08-Test-Evidence/TC_SR_002_Search_Results.png)

### Test Evidence

**TC_SR_003 – Search for a Non-Existing Product**

![No Search Results](../08-Test-Evidence/TC_SR_003_No_Search_Results.png)

### Test Evidence

**TC_SR_004 – Empty Search Validation**

![Empty Search Validation](../08-Test-Evidence/TC_SR_004_Empty_Search_Validation.png)
