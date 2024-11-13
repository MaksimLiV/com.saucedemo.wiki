# Test Case: Buy T-shirt

### Preconditions
- Access to the Sauce Labs Sample Application.
- User is logged in with one of the accepted usernames:
  - `standard_user`
  - `locked_out_user`
  - `problem_user`
  - `performance_glitch_user`
  - `error_user`
  - `visual_user`
- Password for all users: `secret_sauce`

### Steps
1. Open the Sauce Labs Sample Application [https://www.saucedemo.com/](https://www.saucedemo.com/) in Incognito mode.
2. Log in using valid credentials.
3. Confirm successful login and redirection to the products page.
4. Select a T-shirt by clicking on its image or name.
5. Confirm that the T-shirt details page is displayed.
6. Click the **Add to Cart** button.
7. Confirm that the T-shirt is added to the cart.
8. Go to the cart by clicking the cart icon or accessing the cart page directly.
9. Confirm that the cart page is displayed.
10. Review the cart and verify that the T-shirt is listed with correct details (name, price, quantity, etc.).
11. Click the **Checkout** button.
12. Confirm that the checkout information page is displayed.
13. Fill in the required checkout information (e.g., name, shipping address, payment details).
14. Click the **Continue** button.
15. Confirm that the order summary page is displayed with T-shirt details and the total amount.
16. Click the **Finish** button.
17. Confirm that the order confirmation page is displayed, indicating a successful purchase.
18. Log out from the application.
19. Confirm that the user is logged out and redirected to the login page.

### Expected Results
1. The application should behave as described at each step.
2. The test should execute without errors or exceptions.
3. All verification points should pass, confirming the accuracy of the T-shirt details, cart contents, and purchase success.