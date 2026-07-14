|**TC ID**|**Title**|**Pre-Condition**|
| - | - | - |
|TC\_LOGIN\_01|Verify login with valid credentials|User should be on the login page|
|TC\_LOGIN\_02|Verify login with invalid username|User should be on the login page|
|TC\_LOGIN\_03|Verify login with invalid password|User should be on the login page|
|TC\_LOGIN\_04|Verify login with empty username|User should be on the login page|
|TC\_LOGIN\_05|Verify login with empty password|User should be on the login page|
|TC\_LOGIN\_06|Verify login with empty username and password|User should be on the login page|
|TC\_LOGIN\_07|Verify login using locked\_out\_user|User should be on the login page|
|TC\_LOGIN\_08|Verify password field is masked|User should be on the login page|
|TC\_LOGIN\_09|Verify Login button enables after entering credentials|User should be on the login page|
|TC\_LOGIN\_10|Verify error message disappears when editing input fields|Trigger an error message|
|TC\_LOGIN\_11|Verify login with mixed-case username variations|User should be on the login page|
|TC\_LOGIN\_12|Verify login with special characters in username|User should be on the login page|
|TC\_LOGIN\_13|Verify login with special characters in password|User should be on the login page|
|TC\_LOGIN\_14|Verify login using Enter key instead of clicking Login|User should be on the login page|
|TC\_LOGIN\_15|Verify login using problem\_user|User should be on the login page|
|TC\_LOGIN\_16|Verify login using performance\_glitch\_user|User should be on the login page|
|TC\_LOGIN\_17|Verify login using error\_user|User should be on the login page|
|TC\_LOGIN\_18|Verify login using visual\_user|User should be on the login page|



|**Test Steps**|**Test Data**|
| - | - |
|<p>1\. Enter Username</p><p>2\. Enter Password</p><p>3\. Click Login</p>|<p>Username: standard\_user</p><p>Password: secret\_sauce</p><p></p>|
|<p>1\. Enter Invalid Username</p><p>2\. Enter Invalid Password</p><p>3\. Click Login</p>|<p>Username: wrong\_user</p><p>Password: secret\_sauce</p>|
|<p>1\. Enter Valid Username</p><p>2\. Enter Invalid Username</p><p>3\. Click Login</p>|<p>Username: standard\_user</p><p>Password: wrong\_pass</p>|
|<p>1\. Leave username blank</p><p>2\. Enter valid password</p><p>3\. Click Login</p>|<p>Username: (empty)</p><p>Password: secret\_sauce</p>|
|<p>1\.Enter Valid Username</p><p>2\. Leave Password Blank</p><p>3\. Click Login</p>|<p>Username: standard\_user</p><p>Password: (empty)</p>|
|<p>1\. Leave username blank</p><p>2\. Leave Password Blank</p><p>3\. Click Login</p>|<p>Username: (empty)</p><p>Password: (empty)</p>|
|<p>1\. Enter Username</p><p>2\. Enter Password</p><p>3\. Click Login</p>|<p>Username: locked\_out\_user</p><p>Password: secret\_sauce</p>|
|<p>1\. Type password in the password field</p><p>2\. Click Login</p>|Any input|
|<p>1\. Enter Username</p><p>2\. Enter Password</p><p>3\. Click Login</p>|Valid Credentials|
|<p>1\. Enter Invalid Username</p><p>2\. Enter Invalid Password</p><p>3\. Click Login</p><p>4\. Now edit username field</p>|Invalid then Valid|
|<p>1\. Enter mixed-case username</p><p>2\. Enter password</p><p>3\. Login</p>|<p>Username: StAnDaRd\_UsEr</p><p>Password: secret\_sauce</p>|
|<p>1\. Enter special characters in username</p><p>2\. Enter valid password</p><p>3\. Click Login</p>|<p>Username: @#$%^&\*</p><p>Password: secret\_sauce</p>|
|<p>1\. Enter valid username</p><p>2\. Enter special characters in</p><p>3\. Cliick Login</p>|<p>Username: standard\_user</p><p>Password: @#$%^&\*</p>|
|<p>1\. Enter Username</p><p>2\. Enter Password</p><p>3\. Click Login</p>|<p>Username: standard\_user</p><p>Password: secret\_sauce</p><p></p>|
|<p>1\. Enter Username</p><p>2\. Enter Password</p><p>3\. Click Login</p>|<p>Username: problem\_user</p><p>Password: secret\_sauce</p><p></p>|
|<p>1\. Enter Username</p><p>2\. Enter Password</p><p>3\. Click Login</p>|<p>Username: performance\_glitch\_user</p><p>Password: secret\_sauce</p><p></p>|
|<p>1\. Enter Username</p><p>2\. Enter Password</p><p>3\. Click Login</p>|<p>Username: visual\_user</p><p>Password: secret\_sauce</p><p></p>|
|<p>1\. Enter Username</p><p>2\. Enter Password</p><p>3\. Click Login</p>|<p>Username: error\_user</p><p>Password: secret\_sauce</p><p></p>|


|**Expected Result**|**Actual Result**|**Status**|**Comments**|
| - | - | - | - |
|User successfully logs in and is redirected to Products page|User successfully logged in and was redirected to Products page|**Pass**||
|Error message: "Username and password do not match any user"|Error message: "Username and password do not match any user" was shown|**Pass**||
|Error message is displayed|Error message was displayed|**Pass**||
|Error message: "Username is required"|Error message: "Username is required" was shown|**Pass**||
|Error message: "Password is required"|Error message: "Password is required" was shown|**Pass**||
|Error: "Username is required"|Error: "Username is required" was shown|**Pass**||
|Error: "Sorry, this user has been locked out."|Error: "Sorry, this user has been locked out." was shown|**Pass**||
|Password is masked (●●●●●)|Password was masked (●●●●●)|**Pass**||
|Login button should be enabled|Login button was enabled|**Pass**||
|Error message resets/disappears|Error message resets/disappeared|**Pass**||
|Login should fail unless system is case-insensitive.|Login failed as the system is case-sensitive|**Pass**||
|Error message: "Username and password do not match any user"|Error message: "Username and password do not match any user"was shown|**Pass**||
|Error message should be displayed|Error message was displayed|**Pass**||
|User successfully logs in and is redirected to Products page|User successfully logged in and was redirected to Products page|**Pass**||
|User successfully logs in and is redirected to Products page|User successfully logged in and was redirected to Products page|**Pass**||
|User successfully logs in and is redirected to Products page|User successfully logged in and was redirected to Products page|**Pass**||
|User successfully logs in and is redirected to Products page|User successfully logged in and was redirected to Products page|**Pass**||
|User successfully logs in and is redirected to Products page|User successfully logged in and was redirected to Products page|**Pass**||

|**Name :Shrinkhala Oli**|||
| - | - | - |
|**Project Name :**|||
|**Date of Testing :**|||
|**Environmet Type:**|||
||||
||||
|**TC ID**|**Title**|**Pre-Condition**|
|TC\_PL\_01|Verify that products page loads successfully|User should be logged in|
|TC\_PL\_02|Verify that all products are displayed with name, price, and image|User should be on the Products page|
|TC\_PL\_03|Verify that products can be sorted A–Z|User should be on the Products page|
|TC\_PL\_04|Verify that products can be sorted Z–A|User should be on the Products page|
|TC\_PL\_05|Verify that products can be sorted by Price Low–High|User should be on the Products page|
|TC\_PL\_06|Verify that products can be sorted by Price High–Low|User should be on the Products page|
|TC\_PL\_07|Verify clicking on a product opens its details page|User should be on the Products page|
|TC\_PL\_08|Verify product images load correctly|User should be on the Products page|
|TC\_PL\_09|Verify the “Add to Cart” button is visible for each product|User should be on the Products page|



||||
| - | - | - |
||||
||||
||||
||||
||||
|**Test Steps**|**Test Data**|**Expected Result**|
|1\. Navigate to Products page|None|Products page should load with all products displayed|
|1\. Observe the products list|None|Each product should display name, price, and image|
|1\. Select A–Z sorting option from dropdown|Sort option: A–Z|Products list should be sorted alphabetically from A to Z|
|1\. Select Z–A sorting option from dropdown|Sort option: Z–A|Products list should be sorted alphabetically from Z to A|
|1\. Select Low–High sorting option from dropdown|Sort option: Low–High|Products list should be sorted alphabetically from Low Price to High Price|
|1\. Select High–Low sorting option from dropdown|Sort option: High–Low|Products list should be sorted alphabetically from High Price to Low Price|
|1\. Click on any product|Any Product|Product details page should open showing product info, image, price, and Add to Cart button|
|1\. Observe all product images on page|None|All product images should be visible and not broken|
|1\. Check each product item|None|Add to Cart button should be present for all products|



||||
| - | - | - |
||||
||||
||||
||||
||||
|**Actual Result**|**Status**|**Comments**|
|Products page loaded with all products displayed|**Pass**||
|Each product displayed name, price, and image|**Pass**||
|Products list was sorted alphabetically from A to Z|**Pass**||
|Products list was sorted alphabetically from Z to A|**Pass**||
|Products list was sorted alphabetically from Low Price to High Price|**Pass**||
|Products list was sorted alphabetically from High Price to Low Price|**Pass**||
|Product details page opened showing product info, image, price, and Add to Cart button|**Pass**||
|All product images were visible and not broken|**Pass**||
|Add to Cart button was present for all products|**Pass**||

|**TC ID**|**Title**|**Pre-Condition**|
| - | - | - |
|TC\_CART\_01|Verify adding a single product to the cart|User should be logged in & on Products page|
|TC\_CART\_02|Verify adding multiple products to the cart|User should be logged in & on Products page|
|TC\_CART\_03|Verify adding the same product twice|User should be logged in & on Products page|
|TC\_CART\_04|Verify removing an item from the cart|Some items should be added to the cart|
|TC\_CART\_05|Verify cart icon item count updates correctly|User should be logged in & on Products page|
|TC\_CART\_06|Verify cart persists when navigating between pages|Some items should be added to the cart|
|TC\_CART\_07|Verify behavior of an empty cart|User should be logged in|
|TC\_CART\_08|Verify price accuracy for items in the cart|Item has defined price|
|TC\_CART\_09|Verify subtotal calculation without tax|Some items should be added to the cart|
|TC\_CART\_10|Verify cart contents remain after page refresh|Some items should be added to the cart|
|TC\_CART\_11|Verify adding product to cart after logout (if allowed/not allowed)|User should be logged out|
|TC\_CART\_12|Verify total calculation including tax|Some items should be added to the cart|



|**Test Steps**|**Test Data**|**Expected Result**|
| - | - | - |
|<p>1\. Click “Add to Cart” for any product</p><p>2\. Open Cart</p>|<p>Product: Any item</p><p></p>|Item should appear in cart with correct name and price|
|<p>1\. Click “Add to Cart” for 2-3 products</p><p>2\. Open Cart</p>|<p>Product: Any items</p><p></p>|Multiple items should appear in cart with correct names and prices|
|1\. Click “Add to Cart” for same item twice|<p>Product: Any item</p><p></p>|Cart should show 1 quantity|
|<p>1\. Open cart</p><p>2\. Click “Remove”</p>|<p>Product: Any item</p><p></p>|Item should be removed from cart|
|<p>1\. Add 3 items</p><p>2\. Check cart icon</p>|3 items|Cart icon should display count “3”|
|<p>1\. Add items</p><p>2\. Navigate to another page</p><p>3\. Return to cart</p>|Added Items|Cart should retain previously added items|
|1\. Open cart with no items|None|Message should show: “Your cart is empty” / No items displayed|
|<p>1\. Add item to cart</p><p>2\. Check price</p>|Product with price|Price in cart must match product listing|
|<p>1\. Add 2 items</p><p>2\. Check subtotal</p>|Product prices|Subtotal should be equal to sum of item prices|
|<p>1\. Add items</p><p>2\. Refresh page</p><p>3\. Open cart</p>|Added Items|Cart should still show all items|
|<p>1\. Log in</p><p>2\. Add item</p><p>3\. Log out</p><p>4\. Log in again</p>|<p>Product: Any item</p><p></p>|Cart should reset|
|<p>1\. Add 2 items and the tax</p><p>2\. Check Total</p>|Product prices+tax|Total sum of item and added tax prices should be accurate|



|**Actual Result**|**Status**|**Comments**|
| - | - | - |
|Item appeared in cart with correct name and price|**Pass**||
|Multiple items appeared in cart with correct names and prices|**Pass**||
|Cart showed 1 quantity|**Pass**||
|Item was removed from cart|**Pass**||
|Cart icon displayed count “3”|**Pass**||
|Cart retained previously added items|**Pass**||
|No visible message, only blank spaces|**Fail**||
|Price in cart matched product listing|**Pass**||
|Subtotal was equal sum of item prices was accurate|**Pass**||
|Cart showed all items|**Pass**||
|Cart did not reset|**Fail**||
|Total sum of item and added tax prices was not accurate|**Fail**||

|TC ID|Title|Pre-Condition|
| - | - | - |
|TC\_CHO\_01|Verify navigation to Checkout Information page|User has items in the cart|
|TC\_CHO\_02|Verify user cannot proceed with all fields empty|On Checkout Information page|
|TC\_CHO\_03|Verify error message for empty First Name|On Checkout Information page|
|TC\_CHO\_04|Verify error message for empty Last Name|On Checkout Information page|
|TC\_CHO\_05|Verify error message for empty Postal Code|On Checkout Information page|
|TC\_CHO\_06|Verify valid information allows user to continue|On Checkout Information page|
|TC\_CHO\_07|Verify Cancel button returns to Cart|On Checkout Information page|
|TC\_CHO\_08|Verify overview page displays selected items|User is on Checkout Overview page|
|TC\_CHO\_09|Verify item total is calculated correctly|At Overview page|
|TC\_CHO\_10|Verify tax calculation|At Overview page|
|TC\_CHO\_11|Verify final total calculation|At Overview page|
|TC\_CHO\_12|Verify user can finish checkout|At Overview page|
|TC\_CHO\_13|Verify Cancel button returns to Products page|At Overview page|
|TC\_CHO\_14|Verify order completion message is displayed|User is on Checkout Complete page|
|TC\_CHO\_15|Verify “Back Home” button works|User is on Checkout Complete page|
|TC\_CHO\_16|Verify if user can checkout with empty cart|User should be in checkout page with no items selected in the cart|
|TC\_CHO\_17|Verify order confirmation without payment|User should be in checkout page with the checkout form filled|



|Test Steps|Test Data|Expected Result|
| - | - | - |
|<p>1\. Go to Cart page</p><p>2\. Click Checkout</p>|None|System should navigate to Checkout information page|
|<p>1\. Leave all fields blank</p><p>2\. Click Continue</p>|Empty fields|Error message: “Error: First Name is required” should show|
|<p>1\. Leave First Name empty</p><p>2\. Enter Last Name & Postal Code</p><p>3\. Click Continue</p>|<p>Last Name: valid</p><p>Postal Code: valid</p>|Error message: “Error: First Name is required” should show|
|<p>1\. Enter First Name</p><p>2\. Leave Last Name empty</p><p>3\. Enter Postal Code</p><p>4\. Continue</p>|<p>First Name: valid</p><p>Postal Code: valid</p>|Error message: “Error: Last Name is required” should show|
|<p>1\. Enter First Name</p><p>2\. Enter Last Name</p><p>3\. Leave Postal Code Empty</p><p>4\. Continue</p>|<p>First Name: valid</p><p>Last Name: valid</p>|Error message: “Error: Postal Code is required” should show|
|<p>1\. Enter First Name</p><p>2\. Enter Last Name</p><p>3\. Enter Postal Code</p><p>4\. Continue</p>|<p>First Name: Shrinkhala</p><p>Last Name: Oli</p><p>Postal Code: 33333</p>|User should be redirected to Checkout Overview page|
|1\. Click on Cancel|None|User should return to cart page|
|1\. Review items listed|Items added earlier|All selected items should appear with correct name, quantity, and price|
|1\. Compare item prices with total under Item Total|Prices of selected items|Item Total should equal sum of product prices|
|1\. Check Total amount (Item total + tax)|Tax Calculations|Tax should be applied according to site rules|
|1\. Check Total amount (Item total + tax)|Product Prices +Tax Calculations|Total should be equal to Item Total + Tax|
|1\. Click Finish|None|User should navigatesto Checkout Complete page|
|Click Cancel|None|User is redirected to Products page|
|1\. Observe confirmation message|None|“THANK YOU FOR YOUR ORDER” message should show|
|1\. Click Back Home|None|User should be redirected to Products page|
|1\. Click Checkout|None|User should not be able to checkout with an empty cart|
|<p>1\. Click Checkout</p><p>2\. Fill checkout form</p><p>3\. Click Finish</p>|None|System should prevent order confirmation and show a message indicating that payment is required.|



|Actual Result|Status|Comments|
| - | - | - |
|System navigated to Checkout information page|Pass||
|Error message: “Error: First Name is required” was shown|Pass||
|Error message: “Error: First Name is required” was shown|Pass||
|Error message: “Error: Last Name is required” was shown|Pass||
|Error message: “Error: Postal Code is required” was shown|Pass||
|User was redirected to Checkout Overview page|Pass||
|User returned to cart page|Pass||
|All selected items appeared with correct name, quantity, and price|Pass||
|Item Total was equal to the sum of product prices|Pass||
|Tax was applied according to site rules|Pass||
|Total was equal to Item Total + Tax|Pass||
|User navigated to Checkout Complete page|Pass||
|User was redirected to Products page|Pass||
|“THANK YOU FOR YOUR ORDER” message should show|Pass||
|User was redirected to Products page|Pass||
|User checks out with an empty cart with order confirmation|Fail||
|System didnot prevent order confirmation and didnot show a message indicating that payment is required.|Fail||

|**TC ID**|**Title**|**Pre-Condition**|**Test Steps**|
| - | - | - | - |
|TC\_MENU\_01|Verify sidebar menu opens|User is logged in and on Products page|1\. Click the hamburger menu icon|
|TC\_MENU\_02|Verify sidebar menu closes|Sidebar menu is open|1\. Click close (X) icon|
|TC\_MENU\_03|Verify About link navigation|Sidebar menu is open|1\. Click on “About” in sidebar|
|TC\_MENU\_04|Verify Logout option logs user out|User is logged in and sidebar is open|1\. Click on “Logout” in sidebar|
|TC\_MENU\_05|Verify Reset App State clears cart|User has items in cart; sidebar open|<p>1\. Click “Reset App State”</p><p>2\. Navigate back to products page</p>|
|TC\_MENU\_06|Verify menu icon visible on all main pages|On Checkout Information page|1\. Check menu icon on Products page 2. Check on Cart page 3. Check on Checkout pages|
|TC\_MENU\_07|Verify sidebar displays correct menu options|User is logged in|1\. Open sidebar 2. Check listed menu items|
|TC\_MENU\_08|Verify clicking outside sidebar closes it|Sidebar menu is open|1\. Click outside the sidebar area|
|TC\_MENU\_09|Verify Reset App State resets product button|User has items in cart; sidebar open|<p>1\. Click “Reset App State”</p><p>2\. Navigate back to products page</p>|



|**Test Data**|**Expected Result**|**Actual Result**|**Status**|
| - | - | - | - |
|None|Sidebar menu should open displaying menu options|Sidebar menu opened displaying menu options|**Pass**|
|None|Sidebar menu should close and return to product view|Sidebar menu closeed and returned to product view|**Pass**|
|None|User should be redirected to the About page|User was redirected to the About page|**Pass**|
|None|User should be logged out and redirected to Login page|User was logged out and redirected to Login page|**Pass**|
|Cart Items|Cart should be empty; app state reset|Cart was empty; app state reset|**Pass**|
|None|Menu icon should be visible on all pages|Menu icon was visible on all pages|**Pass**|
|About, Logout, Reset App State|All menu items should appear with correct labels|All menu items appeared with correct labels|**Pass**|
|None|Sidebar should close instantly|Sidebar didnot close instantly|**Fail**|
|Cart Items|The product buttons should reset and unselect|The product buttons didnot reset and unselect|**Fail**|



|**Comments**|
| - |
||
||
||
||
||
||
||
||
||

