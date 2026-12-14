# Homepage Test Cases

## 1. Test Case Information

| Item | Description |
|---|---|
| Project | Saleor Manual Testing Project |
| Module | Homepage |
| Testing Type | Functional Testing |
| Test Design | Black-box Testing |

## 2. Test Cases

### TC_HN_001 – Verify Homepage Loads Successfully

| Field | Description |
|---|---|
| Test Case ID | TC_HN_001 |
| Test Scenario ID | TS_HN_001 |
| Test Case Title | Verify that the homepage loads successfully |
| Preconditions | Internet connection is available. The Saleor Storefront URL is accessible. |
| Test Steps | 1. Open a web browser. <br> 2. Enter https://storefront.saleor.io/ in the address bar. <br> 3. Press Enter. <br> 4. Observe the homepage. |
| Test Data | https://storefront.saleor.io/ |
| Expected Result | The homepage should load successfully without unexpected errors. |
| Actual Result | The homepage loaded successfully after refreshing the page. |
| Status | PASS |

### TC_HN_002 – Verify Store Logo Is Displayed

| Field | Description |
|---|---|
| Test Case ID | TC_HN_002 |
| Test Scenario ID | TS_HN_002 |
| Test Case Title | Verify that the store logo is displayed |
| Preconditions | The homepage is loaded successfully. |
| Test Steps | 1. Open the homepage. <br> 2. Locate the store logo. <br> 3. Check whether the logo is visible. |
| Test Data | N/A |
| Expected Result | The store logo should be displayed clearly on the homepage. |
| Actual Result |The website logo was displayed clearly on the homepage. |
| Status | PASS |

### TC_HN_003 – Verify Navigation Menu Is Displayed

| Field | Description |
|---|---|
| Test Case ID | TC_HN_003 |
| Test Scenario ID | TS_HN_003 |
| Test Case Title | Verify that the navigation menu is displayed |
| Preconditions | The homepage is loaded successfully. |
| Test Steps | 1. Open the homepage. <br> 2. Locate the navigation menu. <br> 3. Check whether the available menu items are visible. |
| Test Data | N/A |
| Expected Result | The navigation menu should be displayed with its available items. |
| Actual Result | The navigation menu was displayed clearly on the homepage. |
| Status | PASS |

### TC_HN_004 – Verify Navigation Menu Links

| Field | Description |
|---|---|
| Test Case ID | TC_HN_004 |
| Test Scenario ID | TS_HN_004 |
| Test Case Title | Verify that navigation menu links work correctly |
| Preconditions | The homepage is loaded successfully and the navigation menu is visible. |
| Test Steps | 1. Open the homepage. <br> 2. Click an available navigation menu link. <br> 3. Observe the destination page. <br> 4. Verify that the destination matches the selected link. |
| Test Data | Available navigation menu links |
| Expected Result | Each available navigation link should navigate to its corresponding page. |
| Actual Result | The selected navigation link opened its corresponding page successfully. |
| Status | PASS |

### Test Evidence

**TC_HN_001 – Homepage Load**

![Homepage Load](../08-Test-Evidence/TC_HN_001_Homepage_Load.png)

**TC_HN_002 – Logo Visibility**

![Saleor Logo](../08-Test-Evidence/TC_HN_002_Logo_Visibility.png)

**TC_HN_003 – Navigation Menu Visibility**

![Navigation Menu](../08-Test-Evidence/TC_HN_003_Navigation_Menu.png)

**TC_HN_004 – Navigation Link Functionality**

![Navigation Link Functionality](../08-Test-Evidence/TC_HN_004_Navigation_Link_Functionality.png)
