
# Test Cases - E-commerce Website

Application: Sauce Demo
URL: https://www.saucedemo.com/

## Login Testing

### TC001 - Login with valid credentials

Priority: High

Preconditions:
- Login page is accessible.
- A valid demo account is available.

Steps:
1. Open the login page.
2. Enter a valid username.
3. Enter the valid password.
4. Click Login.

Expected Result:
The user should successfully access the inventory page.

### TC002 - Login with invalid username

Priority: High

Steps:
1. Open the login page.
2. Enter an invalid username.
3. Enter a valid password.
4. Click Login.

Expected Result:
An appropriate error message should be displayed.

### TC003 - Login with invalid password

Priority: High

Steps:
1. Open the login page.
2. Enter a valid username.
3. Enter an invalid password.
4. Click Login.

Expected Result:
An appropriate error message should be displayed.

### TC004 - Login with empty fields

Priority: High

Steps:
1. Open the login page.
2. Leave username and password empty.
3. Click Login.

Expected Result:
A validation message should indicate that the username is required.

### TC005 - Login with empty password

Priority: Medium

Steps:
1. Open the login page.
2. Enter a valid username.
3. Leave the password empty.
4. Click Login.

Expected Result:
A validation message should indicate that the password is required.

## Product Catalog Testing

### TC006 - Verify product inventory

Priority: High

Steps:
1. Log in with valid credentials.
2. Open the inventory page.

Expected Result:
The product catalog should be displayed.

### TC007 - Verify product information

Priority: Medium

Steps:
1. Open the inventory page.
2. Inspect the displayed products.

Expected Result:
Each product should display its name, price and image.

### TC008 - Sort products by price low to high

Priority: Medium

Steps:
1. Open the inventory page.
2. Select Price (low to high).

Expected Result:
Products should be sorted from lowest to highest price.

### TC009 - Sort products by price high to low

Priority: Medium

Steps:
1. Open the inventory page.
2. Select Price (high to low).

Expected Result:
Products should be sorted from highest to lowest price.

## Shopping Cart Testing

### TC010 - Add product to cart

Priority: High

Steps:
1. Open the inventory page.
2. Click Add to cart on a product.
3. Open the shopping cart.

Expected Result:
The selected product should appear in the cart.

### TC011 - Remove product from cart

Priority: Medium

Preconditions:
- A product has been added to the cart.

Steps:
1. Open the shopping cart.
2. Click Remove on the selected product.

Expected Result:
The product should be removed from the cart.

### TC012 - Verify cart badge

Priority: Medium

Steps:
1. Add one product to the cart.
2. Observe the cart icon.

Expected Result:
The cart badge should display the correct quantity.

## Checkout Testing

### TC013 - Continue checkout with valid information

Priority: High

Steps:
1. Add a product to the cart.
2. Open the cart.
3. Click Checkout.
4. Enter first name, last name and postal code.
5. Click Continue.

Expected Result:
The checkout overview page should be displayed.

### TC014 - Continue checkout with missing information

Priority: High

Steps:
1. Open the checkout information page.
2. Leave the required fields empty.
3. Click Continue.

Expected Result:
A validation message should be displayed.

### TC015 - Verify checkout overview

Priority: High

Preconditions:
- A product has been added to the cart.
- Checkout information has been completed.

Steps:
1. Open the checkout overview page.
2. Review product details and order summary.

Expected Result:
Product information, subtotal and total should be displayed correctly.

