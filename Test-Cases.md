## TestID: Title

Description: 

Pre-Conditions: 

Test Data: 

Steps to execute:

Expected Result:

Post-Conditions:

Actual Result:

Pass/Fail:

---
# Test cases for login
## 001: Log In Success

Description: Users logs into their account successfully

Pre-Conditions: 
- User has an account 
- User is currently logged out
- Device has an internet connection 

Test Data: 
- Valid user email address
- Valid user password

Steps to execute:
1. Open app/navigate to login page
2. Enter email address
3. Enter password
4. Click/tap Login Button

Expected Result:
- Login Success

Post-Conditions:
- User is now logged into their account

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 002: Log In Failure (Invalid password)

Description: User enters the wrong password and fails to log into their account

Pre-Conditions: 
- User has an account 
- User is currently logged out
- Device has an internet connection 

Test Data: 
- Valid user email address
- Invalid user password

Steps to execute:
1. Open app/navigate to login page
2. Enter email address
3. Enter password
4. Click/tap Login Button

Expected Result:
- Login Failure

Post-Conditions:
- User is given a message about why the login failed
- User remains on the login screen

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 003: Log In Failure (No account exists)

Description: User tries to login without having signed up

Pre-Conditions: 
- User doesn't have an account 
- User is currently logged out
- Device has an internet connection 

Test Data: 
- Invalid user email address
- Invalid user password

Steps to execute:
1. Open app/navigate to login page
2. Enter email address
3. Enter password
4. Click/tap Login Button

Expected Result:
- Login Failure

Post-Conditions:
- User is given a message about why the login failed
- User remains on the login screen

Actual Result:
- N/A

Pass/Fail:
- Fail

---
