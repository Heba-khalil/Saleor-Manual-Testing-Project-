# Checkout Test Cases

## TC_CO_001 – Verify Checkout Page Opens Successfully

**Preconditions:**
- The Saleor Storefront is accessible.
- At least one product has been added to the shopping cart.
- The shopping cart page is accessible.

**Test Steps:**
1. Open the Shopping Cart.
2. Click the Checkout button.
3. Wait for the Checkout page to load.

**Test Data:** N/A

**Expected Result:**
- The Checkout page opens successfully.
- The Contact and Shipping Address sections are displayed.

**Actual Result:**
The Checkout page opened successfully and displayed the Contact and Shipping Address sections.

**Status:** PASS

---

## TC_CO_002 – Verify Contact and Shipping Address Fields Are Displayed

**Preconditions:**
- The Checkout page is open.

**Test Steps:**
1. Locate the Contact section.
2. Observe the Email Address field.
3. Locate the Shipping Address section.
4. Observe the available address fields.

**Test Data:** N/A

**Expected Result:**
- The Email Address field is displayed.
- The available Shipping Address fields are displayed clearly.
- Field labels are readable.

**Actual Result:** All Contact and Shipping Address fields were displayed clearly on the Checkout page.

**Status:** PASS

---

## TC_CO_003 – Verify Required Fields Validation

**Preconditions:**
- The Checkout page is open.

**Test Steps:**
1. Leave required fields empty.
2. Attempt to continue with checkout.
3. Observe the validation messages.

**Test Data:** Empty required fields.

**Expected Result:**

The application prevents continuing when required information is missing.

Required fields are visually highlighted to indicate missing information.

**Actual Result:**
The application prevented continuing and highlighted the required fields with red borders after clicking Continue while leaving them empty.

**Status:** PASS

---

## TC_CO_004 – Verify Optional Fields Can Be Left Empty

**Preconditions:**
- The Checkout page is open.

**Test Steps:**
1. Locate fields marked as optional.
2. Leave optional fields empty.
3. Complete only the required fields if needed to test the next step.
4. Observe the application behavior.

**Test Data:** Empty optional fields.

**Expected Result:**
- Optional fields can be left empty without triggering required-field validation.

**Actual Result:** The optional fields (Company, Apartment/Suite, and Phone) were displayed without red borders. The optional fields validation could not be fully verified because the required Email Address field was left empty.

**Status:** BLOCKED

### Test Evidence

**TC_CO_001 – Checkout Page Opens Successfully**

![Checkout Page](../08-Test-Evidence/TC_CO_001_Checkout_Page.png)

### Test Evidence

**TC_CO_002 – Contact and Shipping Address Fields Displayed**

![Checkout Fields](../08-Test-Evidence/TC_CO_002_Checkout_Fields.png)

### Test Evidence

**TC_CO_003 – Required Fields Validation**

![Contact Required Fields](../08-Test-Evidence/TC_CO_003_Contact_Required_Fields.png)

![Shipping Required Fields](../08-Test-Evidence/TC_CO_003_Shipping_Required_Fields.png)

### Test Evidence

**TC_CO_004 – Optional Fields Can Be Left Empty**

![Optional Checkout Fields](../08-Test-Evidence/TC_CO_004_Optional_Fields.png)
