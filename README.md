# qa-portfolio

Manual testing portfolio: test cases, bug reports and test plans for public demo applications.

## Test Cases

| Feature | Description | Links |
|---------|--------------|-------|
| Saucedemo Login | Manual test cases for the [saucedemo.com](https://www.saucedemo.com) login page, covering valid/invalid credentials, field validation, locked-out user, case sensitivity, SQL injection/XSS attempts, special test users (`problem_user`, `performance_glitch_user`, `error_user`, `visual_user`), and usability observations. | [English](test-cases/saucedemo-login.md) · [Türkçe](test-cases/saucedemo-login.tr.md) |

## Bug Reports

| ID | Title | Severity |
|----|-------|----------|
| BUG-001 | [Product images are broken/identical for `problem_user`](bug-reports/BUG-001-problem_user-broken-images.md) | Major |
| BUG-002 | [Product prices/layout are incorrect for `visual_user`](bug-reports/BUG-002-visual_user-wrong-prices.md) | Major |
