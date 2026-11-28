# BUG-01: All products have the same image on the product list

**Environment:** Safari, macOS, saucedemo.com

**User:** problem_user

**Severity:** Medium

**Steps to reproduce:**
1. Open saucedemo.com
2. Log in as problem_user with the password secret_sauce
3. View the product list on the Products page

**Expected result:** Each product shows its own image, matching the product (this is what standard_user sees).

**Actual result:** Every product shows the same picture of a dog instead of its own image.

**Screenshot:**

![All products show the same dog image](images/bug-01-same-image-for-all-products.png)