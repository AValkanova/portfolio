# Login page test cases 

| ID    | Title                     | Steps                                | Expected result        |
|-------|---------------------------|--------------------------------------|------------------------|
| TC-01 | Login with valid user     | 1. Open saucedemo.com<br>2. Enter valid username and password<br>3. Click Login| User sees the dashboard |
| TC-02 | Login with wrong password | 1. Open saucedemo.com<br>2. Enter valid username, wrong password<br>3. Click Login| Error message appears |
| TC-03 | Login with empty fields   | 1. Open saucedemo.com<br>2. Click Login without entering anything | Username required message appears |
| TC-04 | Login with locked-out user | 1. Open saucedemo.com<br>2. Enter username locked_out_user and the valid password<br>3. Click Login| User is not logged in and a "locked out" error message is shown |
| TC-05 | Login with empty username | 1. Open saucedemo.com<br>2. Leave username empty, enter the valid password<br>3. Click Login| User is not logged in and a "Username is required" error is shown |
| TC-06 | Login with empty password | 1. Open saucedemo.com<br>2. Enter a valid username, leave password empty<br>3. Click Login| User is not logged in and a "Password is required" error is shown |
| TC-07 | Login with unknown username | 1. Open saucedemo.com<br>2. Enter unknown username and any password<br>3. Click Login| User is not logged in and an error says username and password do not match |
| TC-08 | Username is case-sensitive | 1. Open saucedemo.com<br>2. Enter STANDARD_USER (uppercase) and the valid password<br>3. Click Login| User is not logged in and an error says username and password do not match |