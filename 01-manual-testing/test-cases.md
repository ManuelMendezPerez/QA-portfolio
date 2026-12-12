
# Test Cases - Sauce Demo E-commerce

## Project Information

- Application: Sauce Demo
- URL: https://www.saucedemo.com/
- Testing Type: Manual Testing
- Tester: Manuel Mendez Perez

## Login Testing

### TC001 - Login with valid credentials

Priority: High

Steps:
1. Open the login page.
2. Enter standard_user.
3. Enter secret_sauce.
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
An error message should be displayed.

### TC003 - Login with invalid password

Priority: High

Steps:
1. Open the login page.
2. Enter standard_user.
3. Enter an invalid password.
4. Click Login.

Expected Result:
An error message should be displayed.

### TC004 - Login with empty fields

Priority: High

Steps:
1. Open the login page.
2. Leave both fields empty.
3. Click Login.

Expected Result:
A validation message should be displayed.

### TC005 - Login with empty password

Priority: Medium

Steps:
1. Open the login page.
2. Enter standard_user.
3. Leave the password empty.
4. Click Login.

Expected Result:
A password validation message should be displayed.

## Product Catalog Testing

### TC006 - Verify product inventory

Priority: High

Steps:
1. Log in successfully.
2. Open the inventory page.

Expected Result:
The product catalog should be displayed.

### TC007 - Verify product information

Priority: Medium

Steps:
1. Open the inventory page.
2. Inspect product information.

Expected Result:
Products should display their name, price and image.

### TC008 - Sort products by price ascending

Priority: Medium

Steps:
1. Open the inventory page.
2. Select Price (low to high).

Expected Result:
Products should be sorted from lowest to highest price.

### TC009 - Sort products by price descending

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
3. Open the cart.

Expected Result:
The selected product should appear in the cart.

### TC011 - Remove product from cart

Priority: Medium

Precondition:
A product has been added to the cart.

Steps:
1. Open the cart.
2. Click Remove.

Expected Result:
The product should be removed.

### TC012 - Verify cart quantity

Priority: Medium

Steps:
1. Add one product to the cart.
2. Observe the cart icon.

Expected Result:
The cart badge should display quantity 1.

## Checkout Testing

### TC013 - Checkout with valid information

Priority: High

Steps:
1. Add a product to the cart.
2. Open the cart.
3. Click Checkout.
4. Complete all required fields.
5. Click Continue.

Expected Result:
The checkout overview should be displayed.

### TC014 - Checkout with missing information

Priority: High

Steps:
1. Open checkout information.
2. Leave required fields empty.
3. Click Continue.

Expected Result:
A validation message should appear.

### TC015 - Verify checkout overview

Priority: High

Steps:
1. Complete checkout information.
2. Review the order summary.

Expected Result:
Product details and order totals should be displayed correctly.

