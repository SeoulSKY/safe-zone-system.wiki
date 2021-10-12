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

## 001: 

Description: User arranges MIB to be sent at a specified time

Pre-Conditions: 
- User has an account 
- User is currently logged out
- Device has an internet connection 

Test Data: 
- Valid receiver email address

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select a valid time to send a message
5. Press save to send

Expected Result:
- An email will be sent to the recipient email at the requested time 
- Message was not sent to spam or blocked by recipient email
- The email will contain the correct title and message

Post-Conditions:
- The scheduled message is sent and received by the recipient email
- The message is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 002: 

Description: User arranges MIB to be sent immediately

Pre-Conditions: 
- User has an account 
- User is currently logged out
- Device has an internet connection 

Test Data: 
- Valid receiver email address

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message immediately
5. Press save to send

Expected Result:
- An email will be sent to the recipient email at the requested time 
- Message was not sent to spam or blocked by recipient email
- The email will contain the correct title and message

Post-Conditions:
- The scheduled message is sent and received by the recipient email
- The message is now removed from the scheduled tab.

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
