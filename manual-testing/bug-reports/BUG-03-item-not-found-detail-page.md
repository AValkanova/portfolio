# BUG-03: One product shows an "ITEM NOT FOUND" error page instead of its detail page

**Environment:** Safari, macOS, saucedemo.com

**User:** problem_user

**Severity:** High

**Related:** BUG-02 (other products open the wrong detail page)

**Steps to reproduce:**
1. Open saucedemo.com
2. Log in as problem_user with the password secret_sauce
3. On the Products page, click "Sauce Labs Fleece Jacket"

**Expected result:** The detail page of the clicked product opens, with its name, description, price and image.

**Actual result:** An error page with the heading "ITEM NOT FOUND" is shown instead of the product details.

**Screenshot:**

![ITEM NOT FOUND error page](images/bug-03-item-not-found-detail-page.png)