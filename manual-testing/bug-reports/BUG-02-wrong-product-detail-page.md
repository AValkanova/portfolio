# BUG-02: Clicking a product opens the detail page of a different product

**Environment:** Safari, macOS, saucedemo.com

**User:** problem_user

**Severity:** High

**Steps to reproduce:**
1. Open saucedemo.com
2. Log in as problem_user with the password secret_sauce
3. On the Products page, click the first product (the backpack)

**Expected result:** The detail page of the clicked product opens, showing the backpack with its own name, description, price and image.

**Actual result:** Five of the six products open the detail page of a different product. The sixth product shows an error page, reported separately in BUG-03.

**Screenshot:**

![Backpack clicked, fleece jacket detail page shown](images/bug-02-wrong-product-detail-page.png)