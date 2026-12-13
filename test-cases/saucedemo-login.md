# Saucedemo Login Page - Test Cases

**Application Under Test:** https://www.saucedemo.com
**Module:** Login
**Tested By:** Derya
**Date:** 2026-12-13

## Test Cases

| ID | Title | Preconditions | Steps | Test Data | Expected Result | Status |
|----|-------|---------------|-------|-----------|------------------|--------|
| TC-LOGIN-01 | Successful login with valid credentials | User is on the login page | 1. Enter username<br>2. Enter password<br>3. Click Login | Username: `standard_user`<br>Password: `secret_sauce` | User is redirected to `inventory.html` and the Products page is displayed | Pass |
| TC-LOGIN-02 | Login with invalid/non-existent username | User is on the login page | 1. Enter an invalid username<br>2. Enter any password<br>3. Click Login | Username: `standart_user` (typo)<br>Password: `secret_sauce` | Error message: "Epic sadface: Username and password do not match any user in this service" | Pass |
| TC-LOGIN-03 | Login with empty username and password | User is on the login page | 1. Leave both fields empty<br>2. Click Login | Username: empty<br>Password: empty | Error message: "Epic sadface: Username is required" | Pass |
| TC-LOGIN-04 | Login with a locked out user | User is on the login page | 1. Enter locked out username<br>2. Enter valid password<br>3. Click Login | Username: `locked_out_user`<br>Password: `secret_sauce` | Error message: "Epic sadface: Sorry, this user has been locked out." | Pass |
| TC-LOGIN-05 | Login with valid username and wrong password | User is on the login page | 1. Enter valid username<br>2. Enter wrong password<br>3. Click Login | Username: `standard_user`<br>Password: `wrong123` | Error message: "Epic sadface: Username and password do not match any user in this service" | Pass |
| TC-LOGIN-06 | Login with valid username and empty password | User is on the login page | 1. Enter valid username<br>2. Leave password empty<br>3. Click Login | Username: `standard_user`<br>Password: empty | Error message: "Epic sadface: Password is required" | Pass |
| TC-LOGIN-07 | Login with username in different letter case | User is on the login page | 1. Enter username with different case<br>2. Enter valid password<br>3. Click Login | Username: `Standard_User`<br>Password: `secret_sauce` | Login is rejected (username field is case-sensitive); standard error message is displayed | Pass |
| TC-LOGIN-08 | Login by pressing Enter instead of clicking Login | User is on the login page | 1. Enter valid username and password<br>2. Press Enter | Username: `standard_user`<br>Password: `secret_sauce` | User is successfully logged in, same as clicking the Login button | Pass |
| TC-LOGIN-09 | Login with leading/trailing whitespace in username | User is on the login page | 1. Enter username with leading/trailing spaces<br>2. Enter valid password<br>3. Click Login | Username: `" standard_user "`<br>Password: `secret_sauce` | Login is rejected; username is not trimmed; standard error message is displayed | Pass |
| TC-LOGIN-10 | SQL injection attempt in username field | User is on the login page | 1. Enter a SQL injection payload as username<br>2. Enter any password<br>3. Click Login | Username: `' OR '1'='1`<br>Password: `secret_sauce` | Login is rejected; no bypass occurs; standard error message is displayed | Pass |
| TC-LOGIN-11 | XSS attempt in username field | User is on the login page | 1. Enter a script tag as username<br>2. Enter any password<br>3. Click Login | Username: `<script>alert(1)</script>`<br>Password: `secret_sauce` | Script is not executed; input is treated as plain text; login is rejected | Pass |
| TC-LOGIN-12 | Login with a very long username string | User is on the login page | 1. Enter a very long string as username<br>2. Enter any password<br>3. Click Login | Username: long concatenated string (200+ characters)<br>Password: `secret_sauce` | Application does not crash; login is rejected with the standard error message | Pass |
| TC-LOGIN-13 | Login with username/password values swapped | User is on the login page | 1. Enter a valid credential value in the username field<br>2. Enter another valid credential value in the password field<br>3. Click Login | Username: `secret_sauce`<br>Password: `secret_sauce` / `problem_user` | Login is rejected; standard error message is displayed | Pass |
| TC-LOGIN-14 | Login with `problem_user` | User is on the login page | 1. Enter username<br>2. Enter valid password<br>3. Click Login | Username: `problem_user`<br>Password: `secret_sauce` | Login succeeds and redirects to the Products page, but product images are broken/identical (known visual defect) | Pass (defect observed) |
| TC-LOGIN-15 | Login with `performance_glitch_user` | User is on the login page | 1. Enter username<br>2. Enter valid password<br>3. Click Login | Username: `performance_glitch_user`<br>Password: `secret_sauce` | Login succeeds but with a noticeable delay before the Products page loads | Pass |
| TC-LOGIN-16 | Login with `error_user` | User is on the login page | 1. Enter username<br>2. Enter valid password<br>3. Click Login | Username: `error_user`<br>Password: `secret_sauce` | Login succeeds without issues on the login flow itself | Pass |
| TC-LOGIN-17 | Login with `visual_user` | User is on the login page | 1. Enter username<br>2. Enter valid password<br>3. Click Login | Username: `visual_user`<br>Password: `secret_sauce` | Login succeeds, but product prices/layout are displayed incorrectly (known visual defect) | Pass (defect observed) |
| TC-LOGIN-18 | Browser back navigation after successful login | User has successfully logged in | 1. Log in successfully<br>2. Click the browser's Back button | - | User is navigated back to the login page | Pass |

## Notes / Scope Observations

- No show/hide password toggle on the password field.
- No "Register" button on the login page.
- No "Forgot password" link.
- No CAPTCHA / "I'm not a robot" verification.
- No "Remember me" checkbox.

## Evidence (Screenshots)

| Test Case | Screenshot |
|-----------|------------|
| TC-LOGIN-01 (successful login) | [screenshots/successful-login.png](screenshots/successful-login.png) |
| TC-LOGIN-02 (invalid username) | [screenshots/invalid-username-error.png](screenshots/invalid-username-error.png) |
| TC-LOGIN-04 (locked out user) | [screenshots/locked-out-user-error.png](screenshots/locked-out-user-error.png) |

## Related Bug Reports

- [BUG-001: Product images are broken/identical for `problem_user`](../bug-reports/BUG-001-problem_user-broken-images.md) (TC-LOGIN-14)
- [BUG-002: Product prices/layout are incorrect for `visual_user`](../bug-reports/BUG-002-visual_user-wrong-prices.md) (TC-LOGIN-17)
