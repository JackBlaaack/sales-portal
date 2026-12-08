# UI Test Cases: Products Module

## Summary

**Module:** Products
**Purpose:** Test manager catalog functionality including list, search, filter, sort, pagination, create, edit, and delete operations.

## Test Data

### Valid Products
```
Product 1:
  - ID: prod_001
  - Name: iPhone 15 Pro
  - Manufacturer: Apple
  - Price: 99999
  - Amount: 50
  - Notes: Test product notes

Product 2:
  - ID: prod_002
  - Name: Galaxy S24
  - Manufacturer: Samsung
  - Price: 89999
  - Amount: 30
  - Notes: Samsung flagship

Product 3:
  - ID: prod_003
  - Name: Pixel 8 Pro
  - Manufacturer: Google
  - Price: 79999
  - Amount: 25
  - Notes: Google flagship
```

### Invalid Products (Negative Test Cases)
```
Invalid Product (Empty Name):
  - Name: ""
  - Price: 500
  - Manufacturer: Apple

Invalid Product (Short Name):
  - Name: "XY"
  - Price: 500
  - Manufacturer: Apple

Invalid Product (Invalid Manufacturer):
  - Name: Test Product
  - Price: 500
  - Manufacturer: "Different Brand"

Invalid Product (Price too low):
  - Name: Valid Product
  - Price: 0

Invalid Product (Price too high):
  - Name: Valid Product
  - Price: 100000

Invalid Product (Price invalid):
  - Name: Valid Product
  - Price: "not_a_number"
```

---

## TC-001: View Products List (Happy Path)

**Description: Verify that user can view the products list page all products are displayed correctly with sorting and pagination.

**Priority:** P0 (Critical)

**Preconditions:**
- Browser is open and logged in as Admin user
- Admin user has necessary permissions to view products
- At least one product exists in the database

**Steps:**
1. Navigate to Products page via main navigation or URL `/products`
2. Wait for products table to load completely
3. Verify the table displays with the following columns: Name, Price, Manufacturer, Created On
4. Verify row action buttons: Details, Edit, Delete
5. Check that search bar is present
6. Check that Filter button is present
7. Click pagination controls (if more than limit per page exists)

**Expected Results:**
- [ ] Products table is visible
- [ ] All columns are displayed in correct order: Name, Price, Manufacturer, Created On
- [ ] At least one product row is displayed
- [ ] Each row has three action icon buttons: Details (info icon), Edit (pencil icon), Delete (trash icon)
- [ ] Search bar is visible with Search button (disabled initially)
- [ ] Filter button is visible in utility row
- [ ] Pagination controls are visible at bottom of table (if applicable)
- [ ] No loading spinner after initial load completes
- [ ] No error messages are displayed
- [ ] Page title is "Products"
- [ ] "+ Add Product" button is visible in header

**Actual Results:**
- [ ] Products table is visible
- [ ] All columns are displayed in correct order
- [ ] At least one product row is displayed
- [ ] Each row has action buttons
- [ ] Search bar is visible
- [ ] Filter button is visible
- [ ] Pagination controls are visible
- [ ] No loading spinner
- [ ] No error messages
- [ ] Page title is correct
- [ ] "+ Add Product" button is visible

**Status:** PASS / FAIL

---

## TC-002: Search Products by Name

**Description: Verify that search functionality works correctly when searching for products by name.

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least 3 products exist with different names

**Steps:**
1. Navigate to Products page
2. In search input field, type "iPhone"
3. Verify that Search button becomes enabled (not disabled)
4. Click Search button or press Enter
5. Wait for search results to load

**Expected Results:**
- [ ] Search input contains "iPhone"
- [ ] A chip is displayed: "Search: iPhone"
- [ ] The table shows only products matching "iPhone" in name
- [ ] Products that don't contain "iPhone" are NOT displayed
- [ ] Loading spinner appears during search request
- [ ] Loading spinner disappears when results are returned
- [ ] If no matches found: "No records found." message is displayed
- [ ] Total count in table shows number of matching products
- [ ] Pagination is updated based on search results

**Actual Results:**
- [ ] Search input contains correct text
- [ ] Chip is displayed with correct label
- [ ] Table shows only matching products
- [ ] Non-matching products are filtered out
- [ ] Loading spinner appeared
- [ ] Loading spinner disappeared
- [ ] Appropriate message is shown if no matches
- [ ] Total count is correct

**Status:** PASS / FAIL

---

## TC-003: Search Products by Price

**Description: Verify that search functionality works when searching for products by price.

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least 3 products exist with different prices

**Steps:**
1. Navigate to Products page
2. In search input field, type "89999"
3. Click Search button
4. Check which products are displayed

**Expected Results:**
- [ ] Search input contains "89999"
- [ ] A chip is displayed: "Search: 89999"
- [ ] The table shows only products matching price 89999
- [ ] Products with different prices are NOT displayed
- [ ] At least one matching product is shown

**Actual Results:**
- [ ] Search input contains correct value
- [ ] Chip is displayed
- [ ] Table shows only matching products
- [ ] Non-matching products are filtered out
- [ ] At least one match found

**Status:** PASS / FAIL

---

## TC-004: Search Products by Word Limit (Boundary Test)

**Description: Verify that search respects the 40-character limit for search input.

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded

**Steps:**
1. Navigate to Products page
2. In search input field, type a 40-character string (maximum allowed length)
3. Verify that text input does NOT allow typing beyond 40 characters
4. Try to type or paste 41st character

**Expected Results:**
- [ ] Search input accepts exactly 40 characters
- [ ] Search input does NOT accept 41st character (blocked or trimmed)
- [ ] No error message is displayed for reaching the limit (input should block gracefully)
- [ ] User can still search with the 40-character string

**Actual Results:**
- [ ] 40 characters accepted
- [ ] 41st character blocked
- [ ] No error shown (graceful blocking OR appropriate error)
- [ ] Search works with max length

**Status:** PASS / FAIL

---

## TC-005: Filter Products by Manufacturer

**Description: Verify that manufacturer filter functionality works correctly.

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least 2 products from different manufacturers exist (e.g., Apple, Samsung)

**Steps:**
1. Navigate to Products page
2. Click "Filter" button
3. Verify Filter modal opens
4. In modal, select manufacturer checkbox "Apple"
5. Click "Apply" or "Save" button in modal

**Expected Results:**
- [ ] Filter modal closes
- [ ] A chip is displayed: "Manufacturer: Apple"
- [ ] Table shows only products from Manufacturer: Apple
- [ ] Products from other manufacturers are NOT displayed
- [ ] "Select All" (or equivalent) checkbox behavior works correctly
- [ ] Multiple manufacturer chips can be selected and displayed together

**Actual Results:**
- [ ] Modal closed
- [ ] Chip displayed with correct label
- [ ] Only Apple products shown
- [ ] Non-Apple products hidden
- [ ] Works correctly
- [ ] Multiple filters work

**Status:** PASS / FAIL

---

## TC-006: Filter Products by Multiple Manufacturers

**Description: Verify that multiple manufacturer filters can be applied simultaneously.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least 3 different manufacturers exist

**Steps:**
1. Navigate to Products page
2. Click "Filter" button
3. In modal, select "Apple" AND "Samsung"
4. Click "Apply" button

**Expected Results:**
- [ ] Two chips are displayed: "Manufacturer: Apple", "Manufacturer: Samsung"
- [ ] Table shows only products from Apple OR Samsung
- [ ] Products from other manufacturers are hidden
- [ ] Search button shows "Remove" icon or "×" on both chips
- [ ] Clicking remove icon on one chip removes that filter and updates results

**Actual Results:**
- [ ] Two chips displayed correctly
- [ ] Products from selected manufacturers only
- [ ] Other products hidden
- [ ] Remove icons visible
- [ ] Individual chip removal works

**Status:** PASS / FAIL

---

## TC-007: Remove Filter Chips

**Description: Verify that filter chips can be removed individually and table updates accordingly.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least one filter chip is displayed (e.g., "Search: iPhone" or "Manufacturer: Apple")

**Steps:**
1. On Products page, verify filter chip(s) are visible
2. Click "×" (remove icon) on one filter chip
3. Wait for table to update

**Expected Results:**
- [ ] The clicked chip is removed from display
- [ ] Table refreshes automatically to show more/all results
- [ ] Other filter chips (if any) remain visible
- [ ] If all chips removed, table shows all products
- [ ] No network call is made when clicking remove (state-only update)
- [ ] Search input is cleared if search chip was removed

**Actual Results:**
- [ ] Chip removed
- [ ] Table refreshed
- [ ] Other chips remain
- [ ] All products shown when all removed
- [ ] No unnecessary network call
- [ ] Input cleared if search removed

**Status:** PASS / FAIL

---

## TC-008: Sort Products by Name (Ascending)

**Description: Verify that products can be sorted by name in ascending order A-Z.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least 3 products with different names exist

**Steps:**
1. On Products page, locate the "Name" column header
2. Click on sort icon in "Name" column header
3. Click again to toggle to ascending order (if not already)
4. Verify the table refreshes

**Expected Results:**
- [ ] Sort icon on "Name" column is visible
- [ ] Clicking sort icon toggles sort order
- [ ] Products in table are sorted alphabetically by name (A-Z)
- [ ] Sort indicator (arrow) showsAscending direction
- [ ] Sort persists when navigating (within session) if stored in state
- [ ] Total count remains same

**Actual Results:**
- [ ] Sort icon visible
- [ ] Sort toggles
- [ ] Products sorted A-Z by name
- [ ] Arrow shows correct direction
- [ ] Sort state maintained
- [ ] Count unchanged

**Status:** PASS / FAIL

---

## TC-009: Sort Products by Price (Descending)

**Description: Verify that products can be sorted by price in descending order (highest first).

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least 3 products with different prices exist

**Steps:**
1. On Products page, locate the "Price" column header
2. Click on sort icon in "Price" column header until descending order is shown (icon should indicate down arrow)
3. Wait for table to refresh if needed
4. Verify the order of products

**Expected Results:**
- [ ] Sort icon on "Price" column is visible
- [ ] Sort indicator (arrow) points down (descending)
- [ ] Products in table are sorted from highest price to lowest price
- [ ] Sorting state persists during navigation
- [ ] Total count remains same

**Actual Results:**
- [ ] Sort icon visible
- [ ] Arrow points down
- [ ] Products sorted descending by price
- [ ] State maintained
- [ ] Count unchanged

**Status:** PASS / FAIL

---

## TC-010: Sort Products by Created On (Asc/Desc)

**Description: Verify that products can be sorted by creation date.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least 3 products exist

**Steps:**
1. On Products page, locate the "Created On" column header
2. Click on sort icon in "Created On" column
3. Click again to toggle between ascending and descending
4. Verify the order of products

**Expected Results:**
- [ ] Sort icon on "Created On" column is visible
- [ ] Clicking toggles between ascending (oldest first) and descending (newest first)
- [ ] Products are sorted correctly by creation date/time
- [ ] Sort direction arrow indicates current order
- [ ] Total count remains same

**Actual Results:**
- [ ] Sort icon visible
- [ ] Sort toggles correctly
- [ ] Products sorted by date
- [ ] Arrow correct
- [ ] Count unchanged

**Status:** PASS / FAIL

---

## TC-011: View Product Details (Read-only Modal)

**Description: Verify that product details can be viewed in a read-only modal.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least one product exists

**Steps:**
1. On Products page, find a product row
2. Click the "Details" icon (info icon) in the row actions cell
3. Wait for Product Details modal to open
4. Verify the modal content

**Expected Results:**
- [ ] Product Details modal opens
- [ ] All fields are displayed: Name, Manufacturer, Price, Amount, Notes, Created On
- [ ] All fields are NOT editable (read-only)
- [ ] Timestamps are properly formatted (if shown in Created On or similar fields)
- [ ] Modal has a "Close" button
- [ ] No "Save Changes" or "Delete" buttons in modal
- [ ] Modal overlay blocks content behind it
- [ ] Escape key closes modal

**Actual Results:**
- [ ] Modal opened
- [ ] All fields displayed
- [ ] Fields are read-only
- [ ] Timestamps formatted
- [ ] Close button exists
- [ ] No action buttons present
- [ ] Overlay works
- [ ] Escape key closes modal

**Status:** PASS / FAIL

---

## TC-012: Navigate to Edit from Details Modal

**Description: Verify that user can navigate to edit page from product details modal.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least one product exists

**Steps:**
1. On Products page, find a product row
2. Click the "Details" icon (info icon) in the row actions cell
3. In the Product Details modal, look for an "Edit" button or link

**Expected Results:**
- [ ] Product Details modal is open
- [ ] An "Edit" action is visible (button or link)
- [ ] Clicking "Edit" navigates to edit URL (e.g., `/products/:productId/edit`)
- [ ] Edit page is loaded with product data pre-filled

**Actual Results:**
- [ ] Modal is open
- [ ] Edit action visible
- [ ] Navigation to edit page works
- [ ] Edit page loads with data

**Status:** PASS / FAIL

---

## TC-013: Create New Product (Valid Data)

**Description: Verify that a new product can be created with valid data.

**Priority:** P0 (Critical)

**Preconditions:**
- Browser is open and logged in as Admin user
- User has permissions to create products
- Products page is loaded

**Steps:**
1. On Products page, click "+ Add Product" button in header
2. Wait for Create Product page/form to load
3. Fill in the form with valid data:
   - Name: "iPhone 15 Pro Max"
   - Manufacturer: Select "Apple" from dropdown
   - Price: "109999"
   - Amount: "100"
   - Notes: "Text input test for notes field. Can include various characters. Checking length validation."
4. Verify all fields show no validation errors
5. Click "Save New Product" button
6. Wait for creation to complete

**Expected Results:**
- [ ] Create Product page/form is displayed
- [ ] Manufacturer dropdown shows all valid options: Apple, Samsung, Google, Microsoft, Sony, Xiaomi, Amazon, Tesla
- [ ] All input fields are valid (no red borders or error messages)
- [ ] "Save New Product" button is enabled
- [ ] Clicking save shows loading spinner on button
- [ ] Success toast notification is displayed: "Product was successfully created"
- [ ] User is redirected back to Products list page
- [ ] New product appears in the products list
- [ ] New product is at the top of the list OR in sorted position
- [ ] No error toast is displayed

**Actual Results:**
- [ ] Page/form displayed
- [ ] All manufacturers listed
- [ ] No validation errors
- [ ] Save button enabled
- [ ] Loading shown
- [ ] Success toast displayed
- [ ] Redirect occurred
- [ ] Product appears in list
- [ ] Product positioned correctly
- [ ] No error toast

**Status:** PASS / FAIL

**Bug Notes:** (Describe any bugs found during execution)

---

## TC-014: Create Product with Empty Name (Validation)

**Description: Verify that product creation fails when Name field is empty.

**Priority:** P0 (Critical)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- User is on Create Product page

**Steps:**
1. Navigate to Create Product page
2. Leave Name field empty
3. Fill other required fields with valid data:
   - Manufacturer: "Apple"
   - Price: "500"
4. Click "Save New Product" button
5. Observe validation behavior

**Expected Results:**
- [ ] "Save New Product" button is disabled
- [ ] Name field shows validation error (red border or error message below field)
- [ ] Error message indicates that Name is required
- [ ] Form does not submit (no network request made)
- [ ] User remains on Create Product page
- [ ] No success toast is displayed

**Actual Results:**
- [ ] Save button disabled
- [ ] Validation error shown on Name field
- [ ] Error message indicates required field
- [ ] Form did not submit
- [ ] User stayed on page
- [ ] No success toast

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-015: Create Product with Short Name (Validation - Boundary)

**Description: Verify that product creation fails when Name is too short (less than 3 characters).

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- User is on Create Product page

**Steps:**
1. Navigate to Create Product page
2. In Name field, type "XY" (2 characters)
3. Fill other required fields with valid data:
   - Manufacturer: "Samsung"
   - Price: "500"
4. Click "Save New Product" button

**Expected Results:**
- [ ] "Save New Product" button is disabled
- [ ] Name field shows validation error
- [ ] Error message indicates Name must be at least 3 characters
- [ ] Form does not submit
- [ ] User remains on Create Product page
- [ ] No success toast is displayed

**Actual Results:**
- [ ] Save button disabled
- [ ] Validation error shown
- [ ] Error message is appropriate
- [ ] No submission
- [ ] User stayed on page
- [ ] No success toast

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-016: Create Product with Invalid Manufacturer (Validation)

**Description: Verify that product creation fails when Manufacturer is invalid (not in dropdown list).

**Priority:** P0 (Critical)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- User is on Create Product page
- Note: Manufacturer dropdown allows ONLY predefined values

**Steps:**
1. Navigate to Create Product page
2. Fill valid data in all required fields:
   - Name: "Test Product"
   - Price: "500"
3. Do NOT select any manufacturer (leave dropdown on placeholder/unselected state)
   - Attempt to select a value that doesn't match the predefined list (if the UI allows custom input)

**Expected Results:**
- [ ] "Save New Product" button is disabled (no manufacturer selected)
- [ ] Manufacturer field shows validation error (red border or message below)
- [ ] Error message indicates Manufacturer is required
- [ ] Form does not submit
- [ ] User remains on Create Product page

**Actual Results:**
- [ ] Save button disabled
- [ ] Validation error shown
- [ ] Error message indicates required field
- [ ] No submission
- [ ] User stayed on page

**Status:** PASS / FAIL

**Bug Notes:** (Note how the UI handles manufacturer selection - dropdown autocomplete, select, etc.)

---

## TC-017: Create Product with Invalid Price Zero (Validation)

**Description: Verify that product creation fails when Price is 0 (outside valid range).

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- User is on Create Product page

**Steps:**
1. Navigate to Create Product page
2. Fill valid data in all required fields except Price:
   - Name: "Invalid Price Test"
   - Manufacturer: "Google"
3. In Price field, type "0"
4. Click "Save New Product" button

**Expected Results:**
- [ ] "Save New Product" button is disabled or click shows error
- [ ] Price field shows validation error (red border or error message below)
- [ ] Error message indicates Price must be at least 1
- [ ] Form does not submit (or submits and returns error)
- [ ] No success toast is displayed

**Actual Results:**
- [ ] Save button disabled/error on click
- [ ] Validation error shown
- [ ] Error message indicates minimum value
- [ ] No submission / got error
- [ ] No success toast

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-018: Create Product with Invalid Price Too High (Validation - Boundary)

**Description: Verify that product creation fails when Price exceeds maximum (99999).

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- User is on Create Product page

**Steps:**
1. Navigate to Create Product page
2. Fill valid data in other required fields:
   - Name: "High Price Test"
   - Manufacturer: "Sony"
3. In Price field, type "100000" (exceeds 99999)
4. Click "Save New Product" button

**Expected Results:**
- [ ] "Save New Product" button is disabled or click shows error
- [ ] Price field shows validation error
- [ ] Error message indicates Price must be less than or equal to 99999
- [ ] Form does not submit (or submits and returns validation error)
- [ ] No success toast is displayed

**Actual Results:**
- [ ] Save button disabled/error
- [ ] Validation error shown
- [ ] Error message is appropriate
- [ ] No submission / got validation error
- [ ] No success toast

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-019: Create Product with Invalid Price Text (Validation)

**Description: Verify that product creation fails when Price field contains non-numeric text.

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- User is on Create Product page

**Steps:**
1. Navigate to Create Product page
2. Fill valid data in other required fields:
   - Name: "Text Price Test"
   - Manufacturer: "Xiaomi"
3. In Price field, type "not_a_number" or "abc123"
4. Click "Save New Product" button

**Expected Results:**
- [ ] "Save New Product" button is disabled or click shows error
- [ ] Price field shows validation error (type error or cannot contain letters message)
- [ ] Error message indicates Price must be a valid number
- [ ] Form does not submit (or submits and returns validation error)
- [ ] No success toast is displayed

**Actual Results:**
- [ ] Save button disabled/error
- [ ] Validation error shown
- [ ] Error message is appropriate
- [ ] No submission / got validation error
- [ ] No success toast

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-020: Clear All Fields in Create Form

**Description: Verify that "Clear all" button resets all form fields to empty/default state.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- User is on Create Product page
- Form has been partially filled with data

**Steps:**
1. On Create Product page, fill some fields with data:
   - Name: "Partial Fill"
   - Manufacturer: "Apple"
   - Price: "500"
   - Notes: "Some notes text"
2. Click "Clear all" button
3. Verify form state

**Expected Results:**
- [ ] All form fields are cleared to empty (Name, Price, Amount, Notes)
- [ ] Manufacturer dropdown resets to default/placeholder state
- [ ] "Save New Product" button is disabled (since required fields are empty)
- [ ] No validation errors are displayed
- [ ] User can start fresh input

**Actual Results:**
- [ ] All fields cleared
- [ ] Manufacturer reset
- [ ] Save button disabled
- [ ] No validation errors
- [ ] Can start fresh input

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-021: Back Navigation from Create Page

**Description: Verify that "Back" button/style on Create Product page navigates back to products list.

**Priority:** P3 (Low)

**Preconditions:**
- Browser is open and logged in as Admin user
- User is on Create Product page

**Steps:**
1. On Create Product page, locate the Back link/button
2. Click the Back control
3. Verify navigation

**Expected Results:**
- [ ] User navigates to Products list page
- [ ] URL changes to `/products`
- [ ] No changes are saved (if form was partially filled)
- [ ] Products list is displayed

**Actual Results:**
- [ ] Navigated to list
- [ ] URL changed to /products
- [ ] No unsaved changes
- [ ] List displayed

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-022: Edit Product (Valid Update)

**Description: Verify that an existing product can be edited with valid data.

**Priority:** P0 (Critical)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least one product exists with ID: `prod_001`

**Steps:**
1. On Products page, find product "iPhone 15 Pro"
2. Click "Edit" icon (pencil icon) in the row actions cell
3. Wait for Edit Product page to load
4. Verify form is pre-filled with existing product data:
   - Name: "iPhone 15 Pro" (pre-filled)
   - Manufacturer: "Apple" (selected)
   - Price: "99999" (pre-filled)
   - Amount: "50" (pre-filled)
   - Notes: "Test product notes" (pre-filled if exists)
5. Modify one or more fields (e.g., change Name to "iPhone 15 Pro Updated")
6. Verify all fields show no validation errors
7. Click "Save Changes" button
8. Wait for update to complete

**Expected Results:**
- [ ] Edit Product page/form is displayed
- [ ] All fields are pre-filled with existing data
- [ ] All input fields are valid after modification (no red borders or error messages)
- [ ] "Save Changes" button is enabled
- [ ] Page title or button text indicates Edit mode (different from Create)
- [ ] Clicking save shows loading spinner on button
- [ ] Success toast notification is displayed: "Product was successfully updated"
- [ ] User is redirected back to Products list page
- [ ] Updated product data is visible in the products list
- [ ] The updated Name field "iPhone 15 Pro Updated" is displayed in list

**Actual Results:**
- [ ] Edit page displayed
- [ ] Fields pre-filled correctly
- [ ] No validation errors
- [ ] Save button enabled
- [ ] Edit mode indicated
- [ ] Loading shown on save
- [ ] Success toast displayed
- [ ] Redirected to list
- [ ] Updated data visible
- [ ] Updated name displayed

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-023: Edit Product with Empty Name (Validation)

**Description: Verify that product update fails when Name is cleared (empty string).

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- User is on Edit Product page for an existing product

**Steps:**
1. Navigate to Edit Product page
2. Form is pre-filled with existing data
3. Clear the Name field (delete all text)
4. Verify that validation error appears
5. Try to click "Save Changes" button

**Expected Results:**
- [ ] Name field shows validation error (required field)
- [ ] "Save Changes" button is disabled
- [ ] Form does not submit when button is clicked
- [ ] No success toast is displayed
- [ ] User remains on Edit page
- [ ] Original product data remains unchanged in database

**Actual Results:**
- [ ] Validation error shown
- [ ] Save button disabled
- [ ] No submission
- [ ] No success toast
- [ ] User stayed on page
- [ ] Data unchanged

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-024: Delete Product (Happy Path)

**Description: Verify that a product can be deleted successfully via confirmation dialog.

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least one product exists and is NOT referenced in any order
- Product ID to delete: `prod_001`

**Steps:**
1. On Products page, locate product "iPhone 15 Pro"
2. Click "Delete" icon (trash icon) in the row actions cell
3. Wait for confirmation modal to open
4. Verify modal shows product name and confirmation message
5. Click "Yes, Delete" button in modal
6. Observe behavior after confirmation

**Expected Results:**
- [ ] "Delete product?" modal appears with product name
- [ ] Modal has two buttons: "Yes, Delete" (primary/danger style), "Cancel"
- [ ] Both modal buttons are enabled initially
- [ ] Clicking "Yes, Delete" disables both buttons and shows loading spinner
- [ ] Request is sent to delete endpoint
- [ ] Success toast notification is displayed: "Product was successfully deleted"
- [ ] Selected product row is removed from the table
- [ ] Table pagination adjusts correctly (if this was the last item on the page)
- [ ] No error toast is displayed
- [ ] Total count decreases by 1

**Actual Results:**
- [ ] Modal appears with correct details
- [ ] Two buttons present
- [ ] Buttons enabled initially
- [ ] Buttons disabled and loading shown on confirm
- [ ] Request sent
- [ ] Success toast displayed
- [ ] Product removed from table
- [ ] Pagination adjusts
- [ ] No error toast
- [ ] Count decreased

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-025: Cancel Delete Product Dialog

**Description: Verify that delete can be cancelled via modal without deleting the product.

**Priority:** P3 (Low)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least one product exists
- Product ID: `prod_002`

**Steps:**
1. On Products page, locate product "Galaxy S24"
2. Click "Delete" icon (trash icon) in the row actions cell
3. Wait for confirmation modal to open
4. Click "Cancel" button

**Expected Results:**
- [ ] "Delete product?" modal closes
- [ ] User remains on Products list page
- [ ] Product "Galaxy S24" is still visible in the table (NOT deleted)
- [ ] No network request for deletion is made
- [ ] No toast notifications are displayed
- [ ] No changes to total product count

**Actual Results:**
- [ ] Modal closed
- [ ] User stayed on list page
- [ ] Product still visible
- [ ] No network request
- [ ] No toasts
- [ ] Count unchanged

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-026: Delete Product Referenced in Order (Guard Rail Test)

**Description: Verify that a product referenced in an order cannot be deleted (backend guard).

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- Product with ID `prod_001` is referenced in at least one existing order

**Steps:**
1. On Products page, locate product "iPhone 15 Pro" (which is in orders)
2. Click "Delete" icon (trash icon) in the row actions cell
3. Wait for confirmation modal to open
4. Verify modal shows product name and confirmation message
5. Click "Yes, Delete" button
6. Observe behavior

**Expected Results:**
- [ ] "Delete product?" modal appears with product name
- [ ] Clicking "Yes, Delete" shows loading state on buttons
- [ ] Request is sent to delete endpoint
- [ ] Backend rejects deletion with error (409 "Product is assigned to an order")
- [ ] Error toast notification is displayed: "Unable to delete products. Please try again later." or similar message
- [ ] Product "iPhone 15 Pro" remains in the table (NOT deleted)
- [ ] Modal closes automatically
- [ ] Total count remains unchanged

**Actual Results:**
- [ ] Modal appeared
- [ ] Loading shown
- [ ] Request sent
- [ ] Backend rejection occurred
- [ ] Error toast displayed
- [ ] Product not deleted from table
- [ ] Modal closed
- [ ] Count unchanged

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-027: Export Products (All to CSV)

**Description: Verify that all products can be exported to CSV file.

**Priority:** P1 (High)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- At least one product exists

**Steps:**
1. On Products page, verify utility row contains export functionality
2. Locate and click "Export" button (download icon)
3. Verify export dialog/modal appears
4. In export dialog, ensure "CSV" format is selected (if format selection is shown)
5. Click "Export" or "Download" button
6. Verify file download starts
7. Check downloaded file

**Expected Results:**
- [ ] Export button/dialog is accessible
- [ ] Export modal opens (if applicable) OR file download starts immediately
- [ ] Format "CSV" is selected or default
- [ ] Clicking export shows loading state
- [ ] Browser downloads a `.csv` file
- [ ] File name is meaningful (e.g., `products_YYYY-MM-DD.csv` or `products.csv`)
- [ ] CSV file contains correct headers: _id, name, price, manufacturer, createdOn
- [ ] CSV file contains product data (at least one row)
- [ ] Pagination state or current filters do NOT affect export (all products exported)
- [ ] Success toast is displayed OR download is acknowledged
- [ ] Exported data matches current product list data (before any edits)

**Actual Results:**
- [ ] Export accessible
- [ ] Modal opens OR download starts
- [ ] CSV format selected
- [ ] Loading shown
- [ ] File downloaded
- [ ] File name is appropriate
- [ ] File has correct headers
- [ ] File has data
- [ ] All products exported (not just page)
- [ ] Success displayed
- [ ] Data matches current list

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-028: Export Products with Filters Applied

**Description: Verify that export respects active filters (backend capability may vary).

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is loaded
- Multiple products from different manufacturers exist

**Steps:**
1. Navigate to Products page
2. Apply a manufacturer filter: select "Apple"
3. Verify table shows only Apple products
4. Click "Export" button
5. Ensure "CSV" format is selected
6. Click "Export" button
7. Check downloaded file

**Expected Results:**
- [ ] Search or filter chip(s) visible: "Manufacturer: Apple"
- [ ] Table shows only filtered products
- [ ] Exported CSV file contains ONLY Apple products
- [ ] Products from other manufacturers are NOT in CSV
- [ ] Export respects the current filter state
- [ ] OR: If backend exports ALL products regardless of filters, this should be documented behavior

**Actual Results:**
- [ ] Chip visible
- [ ] Table shows filtered results
- [ ] CSV contains only filtered items
- [ ] Non-filtered items excluded
- [ ] Export behavior consistent (respecting filters OR documented as all)

**Status:** PASS / FAIL

**Bug Notes:** (Note what the backend actually does - filters respected or ignored)

---

## TC-029: Loading States

**Description: Verify that loading states are displayed appropriately across the Products module.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is accessible

**Test Steps:**
1. Navigate to Products page for first time
2. Verify table loading state (spinner/overlay)
3. Use search to trigger data fetch
4. Apply a filter to trigger data fetch
5. Sort products to trigger data fetch
6. Navigate to Create Product page
7. Submit create form
8. Navigate to Edit Product page
9. Submit edit form
10. Delete a product

**Expected Results:**
- [ ] Initial page load shows spinner overlay on table
- [ ] Spinner disappears when data arrives
- [ ] Search shows loading indication (button spinner or table skeleton)
- [ ] Filter application shows loading state
- [ ] Sort action shows brief loading indication
- [ ] Create page loads without unnecessary loading delays
- [ ] Create form submit shows button loading state
- [ ] Edit page loads without unnecessary loading delays
- [ ] Edit form submit shows button loading state
- [ ] Delete request shows loading on "Yes, Delete" button
- [ ] No loading states get "stuck" (always resolve)

**Actual Results:**
- [ ] Initial load spinner shown
- [ ] Spinner resolved
- [ ] Search has loading indicator
- [ ] Filter has loading indicator
- [ ] Sort has loading indicator
- [ ] Create page loads smoothly
- [ ] Create submit has loading
- [ ] Edit page loads smoothly
- [ ] Edit submit has loading
- [ ] Delete has loading
- [ ] No stuck loading states

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-030: Empty States

**Description: Verify that empty states display appropriate messages when no products exist or search/filter returns no results.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Products page is accessible

**Test Scenarios:**

**Scenario A: Database has no products**
1. Access Products page for first time
2. Verify table element still exists (container)
3. Read the empty state message

**Scenario B: Search returns no results**
1. On Products page, enter a search term that won't match any products (e.g., "NonExistentProduct999")
2. Click Search button
3. Wait for results
4. Read the empty state message

**Scenario C: Filter returns no results**
1. Apply a filter for a manufacturer that has no products
2. Wait for results
3. Read the empty state message

**Expected Results:**
- [ ] Scenario A: Message "No products created yet" is displayed
- [ ] Scenario A: Table structure is visible (headers) but no data rows
- [ ] Scenario B: Message "No records found." is displayed (search context)
- [ ] Scenario B: Chips (search filters) remain visible so user can clear them
- [ ] Scenario C: Message "No records found." is displayed (filter context)
- [ ] Scenario C: Filter chips remain visible so user can remove/change filters
- [ ] No error messages are shown for empty results
- [ ] Empty state is clear and user-friendly

**Actual Results:**
- [ ] Scenario A: correct message shown
- [ ] Scenario A: table structure visible
- [ ] Scenario B: correct message
- [ ] Scenario B: chips visible
- [ ] Scenario C: correct message
- [ ] Scenario C: chips visible
- [ ] No errors shown
- [ ] Empty state is clear

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-031: URL Navigation and Direct Access

**Description: Verify that products module routes work correctly and respect access control.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user

**Test Steps:**
1. In browser address bar, directly navigate to: `http://localhost:8585/products`
2. Verify Products list page loads
3. Click "+ Add Product" button
4. Note URL: should be `http://localhost:8585/products/add`
5. Copy the URL
6. Click on a product's "Edit" icon (e.g., for "iPhone 15 Pro")
7. Note URL: should be `http://localhost:8585/products/prod_001/edit`
8. Click "Back" or navigate to list again
9. Verify URL is: `http://localhost:8585/products`

**Expected Results:**
- [ ] Direct `/products` URL loads the products list page
- [ ] "+ Add Product" navigates to `/products/add`
- [ ] Product list is accessible via direct URL
- [ ] Product edit URL follows pattern `/products/{productId}/edit`
- [ ] All URLs use HashRouter format (including `#`)
- [ ] URL changes are reflected in browser address bar
- [ ] Page refresh works correctly

**Actual Results:**
- [ ] /products loads
- [ ] /products/add loads
- [ ] Edit loads with correct pattern
- [ ] Pattern is correct
- [ ] HashRouter used
- [ ] Address bar updates
- [ ] Refresh works

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-032: Responsive Design (Mobile)

**Description: Verify that Products module is responsive and works correctly on mobile devices.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Browser DevTools can simulate mobile view

**Test Steps:**
1. On Desktop, navigate to Products page
2. Open DevTools and enable mobile device emulation (e.g., iPhone 12 Pro viewport: 393x852)
3. Verify layout adapts:
   - Header with "+ Add Product" button
   - Search bar and Filter button
   - Table columns and data
   - Pagination controls
4. Try horizontal scrolling if table is wide
5. Try interactions on mobile:
   - Tap "+ Add Product" button
   - Tap search input and type
   - Tap "Filter" button (verify modal is full-screen on mobile)
   - Tap product row actions menu (if mobile uses menu for row actions)
   - Tap "Edit" or "Delete"
6. Verify no horizontal scrollbar outside table

**Expected Results:**
- [ ] On mobile view, layout adapts correctly
- [ ] "+ Add Product" button is tap-friendly ( adequate size and placement)
- [ ] Search input is usable on mobile (tappable, good sizing)
- [ ] Filter button is tappable
- [ ] Table columns: horizontally scrollable if needed, no page-level horizontal scroll
- [ ] Pagination controls are visible and tappable
- [ ] Row actions (Edit/Delete) are accessible (buttons OR menu on mobile)
- [ ] Modals (Create, Edit, Filter, Delete confirm) are full-screen or appropriately sized
- [ ] All interactions work smoothly on mobile

**Actual Results:**
- [ ] Layout adapts correctly
- [ ] Add button accessible
- [ ] Search usable
- [ ] Filter usable
- [ ] Table scrolls horizontally only if needed
- [ ] Pagination visible
- [ ] Actions accessible
- [ ] Modals appropriate size
- [ ] Interactions work

**Status:** PASS / FAIL

**Bug Notes:**

---

## TC-033: Error Handling and Messages

**Description: Verify that error states and messages are handled consistently across the Products module.

**Priority:** P2 (Medium)

**Preconditions:**
- Browser is open and logged in as Admin user
- Backend may return errors (network, server, validation)

**Test Scenarios:**

**Scenario A: Network Error on List Load**
1. Navigate to Products page
2. Simulate network issue (e.g., throttling in DevTools Network tab or stop backend service)
3. Observe behavior

**Scenario B: Server Error (500) on Create**
1. Navigate to Create Product page
2. Fill valid form data
3. Trigger a server error (e.g., malformed backend response or simulate 500 error)
4. Click Save
5. Observe behavior

**Scenario C: Concurrent Modification (Edit Conflict)**
1. On one browser tab, open Edit Product page
2. Make a change to a field and click Save
3. On another browser tab, open the same product's Edit page
4. Make a different change and click Save (after the first save)
5. Observe behavior

**Expected Results:**
- [ ] Scenario A: Error message is displayed (e.g., "Failed to load products. Please try again later.")
- [ ] Scenario A: Retry mechanism or "Reload" button is available
- [ ] Scenario A: Empty state still shows table structure (no data but UI intact)
- [ ] Scenario B: Error toast is displayed on Create page
- [ ] Scenario B: User is informed of the error (not generic "Something went wrong")
- [ ] Scenario B: No data corruption occurs (user can retry with corrected data)
- [ ] Scenario C: Second save succeeds (data overwritten) OR user is warned about conflict (depending on backend implementation)
- [ ] All error messages are consistent in style and tone
- [ ] Toast notifications have appropriate icons (error/info/success)
- [ ] No uncaught exceptions or white screen of death

**Actual Results:**
- [ ] Scenario A: error message shown
- [ ] Scenario A: retry available
- [ ] Scenario A: UI intact
- [ ] Scenario B: error toast displayed
- [ ] Scenario B: message is descriptive
- [ ] Scenario B: no corruption
- [ ] Scenario C: second save succeeded or conflict detected
- [ ] Messages consistent
- [ ] Appropriate icons
- [ ] No crashes

**Status:** PASS / FAIL

**Bug Notes:**

---

## Test Summary

| Test Category | Total Tests | Passed | Failed | Pass Rate |
|-------------|-------------|--------|--------|-----------|
| List, Search, Filter | TC-001 to TC-008 |   |    |    % |
| Create Product | TC-013 to TC-021 |   |    |    % |
| View Details | TC-011 to TC-012 |   |    |    % |
| Edit Product | TC-022 to TC-023 |   |    |    % |
| Delete Product | TC-024 to TC-026 |   |    |    % |
| Export | TC-027 to TC-028 |   |    |    % |
| Loading/Empty States | TC-029 to TC-030 |   |    |    % |
| Navigation/URL | TC-031 |   |    |    % |
| Responsive | TC-032 |   |    |    % |
| Error Handling | TC-033 |   |    |    % |
| **TOTAL** | **33** |   |    |   % |

---

## Notes

- Created test cases based on UI requirements: `docs/ui-requirements/products.md`
- Aligned with backend API requirements: `docs/api-requirements/products.md`
- Followed admin-frontend conventions from `admin-frontend/AGENTS.md`
- Tested both happy paths and edge cases
- Validation tests cover all field requirements (Name 3-40 chars, Price 1-99999, Manufacturer from list)
  - Manufacturer: Apple
  - Price: 500
  - Notes: Text input test for notes field. Can include various characters. Checking length validation.  - Some fields may have min char counts (Name: 3-40 args), some have range (Price: 1-99999), some are required (all but Notes)
  - Manufacturer must be from predefined list (Apple, Samsung, Google, Microsoft, Sony, Xiaomi, Amazon, Tesla)
  - Notes is optional and likely has a character limit (e.g., <=250) with preventing `<` or `>` characters.
  - Expected field types and validation logic for each field.
  - Frontend validation rules (disabled states, error messages, realtime vs on-submit).
  Frontend/backend validation alignment (sync with API validation rules).
  - Professional tone appropriate for error messages.
  - Note any issues with toast notifications (visibility, duration, stacking).
  - Any behavior not explicitly covered by requirements but observed during testing. - Invisible characters/spaces padding.
  - Frontend handling of whitespace and trim behavior.
  - Mobile-specific validation edge cases if applicable.
  - Accessibility considerations (screen reader compatibility if applicable) - mandatory (Name, Manufacturer, Price), optional (Notes, Amount)
  - Disabled states for buttons
  - Data integrity checks
  - Expected formats
  - Browser-specific behaviors (if consistent bugs not environment-specific)
  - Test environment details (browser version, device/app used)

---

*Test cases saved to: `UI_TEST_CASES_PRODUCTS.md`*
*Date created: 2026-04-26*
*Total test cases: 33*
