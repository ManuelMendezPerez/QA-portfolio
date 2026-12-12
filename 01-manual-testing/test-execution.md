
# Test Execution Report - Sauce Demo

## Project Information

- Application: Sauce Demo
- Tester: Manuel Mendez Perez
- Testing Type: Manual Testing
- Environment: Demo application

## Execution Summary

| Test Case | Description | Actual Result | Status |
|---|---|---|---|
| TC001 | Valid login | Inventory displayed | PASS |
| TC002 | Invalid username | Error message displayed | PASS |
| TC004 | Empty login fields | Username required | PASS |
| TC010 | Add product to cart | Product added | PASS |
| TC011 | Remove product from cart | Product removed | PASS |
| TC012 | Verify cart quantity | Quantity 2 displayed | PASS |
| TC013 | Valid checkout | Checkout overview displayed | PASS |
| TC014 | Missing checkout information | First Name required message | PASS |
| TC015 | Checkout overview | Order summary verified | PASS |

## Detailed Execution

### TC001 - Valid Login
Status: PASS
Actual Result: Successfully accessed inventory page.

### TC002 - Invalid Username
Status: PASS
Actual Result: Epic sadface: Username and password do not match any user in this service.

### TC004 - Empty Login Fields
Status: PASS
Actual Result: Epic sadface: Username is required.

### TC010 - Add Product to Cart
Status: PASS
Actual Result: Product successfully added to cart.

### TC011 - Remove Product from Cart
Status: PASS
Actual Result: Product successfully removed from cart.

### TC012 - Verify Cart Quantity
Status: PASS
Actual Result: Cart badge displayed quantity 2.

### TC013 - Valid Checkout
Status: PASS
Actual Result: Checkout overview displayed successfully.

### TC014 - Missing Checkout Information
Status: PASS
Actual Result: Error: First Name is required.

### TC015 - Verify Checkout Overview
Status: PASS
Actual Result: Product information and order summary verified.

## Final Summary

- Total executed test cases: 9
- Passed: 9
- Failed: 0
- Blocked: 0
- Pending: 6

All nine executed test cases produced the expected results.
