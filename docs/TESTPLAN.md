# COBOL Account Management System Test Plan

This test plan covers the business logic implemented in the COBOL application for student account management. Use this plan to validate the system with business stakeholders and as a basis for future unit and integration tests in Node.js.

| Test Case ID | Test Case Description | Pre-conditions | Test Steps | Expected Result | Actual Result | Status (Pass/Fail) | Comments |
|--------------|----------------------|----------------|------------|-----------------|--------------|--------------------|----------|
| TC01 | View account balance | Account exists with initial balance | 1. Start app<br>2. Select 'View Balance' | Current balance is displayed correctly |  |  |  |
| TC02 | Credit account with valid amount | Account exists, amount is positive and within allowed limits | 1. Start app<br>2. Select 'Credit Account'<br>3. Enter valid amount | Amount is credited, new balance is updated and displayed |  |  |  |
| TC03 | Credit account with invalid amount (negative or zero) | Account exists | 1. Start app<br>2. Select 'Credit Account'<br>3. Enter invalid amount | Error message shown, balance remains unchanged |  |  |  |
| TC04 | Debit account with valid amount (sufficient funds) | Account exists, balance >= debit amount | 1. Start app<br>2. Select 'Debit Account'<br>3. Enter valid amount | Amount is debited, new balance is updated and displayed |  |  |  |
| TC05 | Debit account with invalid amount (negative or zero) | Account exists | 1. Start app<br>2. Select 'Debit Account'<br>3. Enter invalid amount | Error message shown, balance remains unchanged |  |  |  |
| TC06 | Debit account with insufficient funds | Account exists, balance < debit amount | 1. Start app<br>2. Select 'Debit Account'<br>3. Enter amount greater than balance | Error message shown, balance remains unchanged |  |  |  |
| TC07 | Invalid menu selection | App is running | 1. Enter invalid menu choice (e.g., letter or out-of-range number) | Error message shown, menu is re-displayed |  |  |  |
| TC08 | Exit application | App is running | 1. Select 'Exit' from menu | Application exits gracefully with goodbye message |  |  |  |
| TC09 | Data integrity on update | Account exists, perform credit/debit | 1. Credit or debit account<br>2. View balance<br>3. Restart app<br>4. View balance | Updated balance persists across sessions (if persistent storage is implemented) |  |  |  |
| TC10 | Audit logging of updates | Account exists, perform credit/debit | 1. Credit or debit account | Update is logged for audit (if implemented) |  |  |  |

> Note: Actual Result, Status, and Comments should be filled during test execution.
