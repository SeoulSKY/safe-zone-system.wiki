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
# Test Cases for the Login functionality
## 001: Log In Success

Description: Users logs into their account successfully

Pre-Conditions: 
- User has an account 
- User is currently logged in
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
- User is currently logged in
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
- User is currently logged in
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

# Test Cases for MIB email system (Still editing; Not done yet)
## 001: MIB scheduling error

Description: User arranges MIB to be sent at a specified time

Pre-Conditions: 
- User has an account 
- User is currently logged in
- Device has an internet connection 

Test Data: 
- Valid receiver email address
- Time selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select a valid time to send a message
5. Press save to send at the requested time

Expected Result:
- An email will be sent to the recipient email at the requested time 
- Message was not sent to the spam or blocked by recipient email
- The email will contain the correct title and message

Post-Conditions:
- The scheduled message is sent and received by the recipient email at the specified time
- When sent the message is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 002: MIB send error

Description: User arranges MIB to be sent immediately

Pre-Conditions: 
- User has an account 
- User is currently logged in
- Device has an internet connection 

Test Data: 
- Valid receiver email address
- Time selected to send message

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
- When sent the message is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 003: Multiple MIB scheduling error

Description: User arranges multiple MIB to be sent at different times

Pre-Conditions: 
- User has an account 
- User is currently logged in
- Device has an internet connection 

Test Data: 
- Valid receiver email address
- Multiple times selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message 
5. Press save to send at the requested time
6. Repeat the above steps multiple times as needed

Expected Result:
- Emails will be sent to the recipient email at the requested time 
- Message was not sent to the spam or blocked by recipient email
- The email will contain the correct titles and messages

Post-Conditions:
- The scheduled messages are sent and received by the recipient email
- When a message is sent the message is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 004: MIB cancellation error

Description: User cancels MIB to be sent

Pre-Conditions: 
- User has an account 
- User is currently logged in
- Device has an internet connection 
- User has already arranged a message to be sent at a specified time
- The specified time has not yet passed (There is still time until the message in bottle is arranged to be sent)

Test Data: 
- Valid receiver email address
- Time selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message 
5. Press save to send at the requested time
6. User navigates to scheduled tab
7. User clicks the cancel button and confirms to delete arranged message in bottle

Expected Result:
- Message will not be sent to the recipient email at the requested time 

Post-Conditions:
- The message is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 005: Deletion from multiple MIB scheduled error

Description: The user arranges multiple MIB emails but only want to cancel a specific one

Pre-Conditions: 
- User has an account 
- User is currently logged in
- Device has an internet connection 
- User has already arranged multiple messages to be sent at a specified time
- The specified time has not yet passed (There is still time until the messages are arranged to be sent)

Test Data: 
- Valid receiver email address
- Time selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message 
5. Press save to send at the requested time
6. Repeat the above steps multiple times as needed
7. User navigates to scheduled tab
8. User clicks the cancel button and confirms to delete a specific arranged message in bottle

Expected Result:
- The specified message will not be sent to the recipient email at the requested time 
- The other arranged messages will be sent unless they too get canceled

Post-Conditions:
- The message selected to delete is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---
## 006: Error handling invalid email

Description: The user tries to send an email to an invalid email recipient
Pre-Conditions: 
- User has an account 
- User is currently logged in
- Device had an internet connection when logging in to the app but has now gone offline

Test Data: 
- Valid receiver email address
- Time selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message 
5. Press save to send at the requested time
6. Repeat the above steps multiple times as needed
7. User navigates to scheduled tab
8. User clicks the cancel button and confirms to delete a specific arranged message in bottle

Expected Result:
- The specified message will not be sent to the recipient email at the requested time 
- The other arranged messages will be sent unless they too get canceled

Post-Conditions:
- The message selected to delete is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 007: Error handling empty body

Description: The user tries to send messages with an empty body
Pre-Conditions: 
- User has an account 
- User is currently logged in
- Device had an internet connection when logging in to the app but has now gone offline

Test Data: 
- Valid receiver email address
- Time selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message 
5. Press save to send at the requested time
6. Repeat the above steps multiple times as needed
7. User navigates to scheduled tab
8. User clicks the cancel button and confirms to delete a specific arranged message in bottle

Expected Result:
- The specified message will not be sent to the recipient email at the requested time 
- The other arranged messages will be sent unless they too get canceled

Post-Conditions:
- The message selected to delete is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 008: Error handling empty title

Description: The user tries to send MIB with an empty title
Pre-Conditions: 
- User has an account 
- User is currently logged out
- Device had an internet connection when logging in to the app but has now gone offline

Test Data: 
- Valid receiver email address
- Time selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message 
5. Press save to send at the requested time
6. Repeat the above steps multiple times as needed
7. User navigates to scheduled tab
8. User clicks the cancel button and confirms to delete a specific arranged message in bottle

Expected Result:
- The specified message will not be sent to the recipient email at the requested time 
- The other arranged messages will be sent unless they too get canceled

Post-Conditions:
- The message selected to delete is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 009: Error handling sending MIB while offline

Description: The user goes offline and tries to send a message in a bottle
Pre-Conditions: 
- User has an account 
- User is currently logged out
- Device had an internet connection when logging in to the app but has now gone offline

Test Data: 
- Valid receiver email address
- Time selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message 
5. Press save to send at the requested time
6. Repeat the above steps multiple times as needed
7. User navigates to scheduled tab
8. User clicks the cancel button and confirms to delete a specific arranged message in bottle

Expected Result:
- The specified message will not be sent to the recipient email at the requested time 
- The other arranged messages will be sent unless they too get canceled

Post-Conditions:
- The message selected to delete is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---

## 009: 

Description: The user tries to cancel scheduled mibs while offline
Pre-Conditions: 
- User has an account 
- User is currently logged out
- Device had an internet connection when logging in to the app but has now gone offline

Test Data: 
- Valid receiver email address
- Time selected to send message

Steps to execute:
1. Open app/navigate to MIB email page 
2. Enter the valid email address of the recipient
3. Select a valid Title with a message
4. Select time to send the message 
5. Press save to send at the requested time
6. Repeat the above steps multiple times as needed
7. User navigates to scheduled tab
8. User clicks the cancel button and confirms to delete a specific arranged message in bottle

Expected Result:
- The specified message will not be sent to the recipient email at the requested time 
- The other arranged messages will be sent unless they too get canceled

Post-Conditions:
- The message selected to delete is now removed from the scheduled tab

Actual Result:
- N/A

Pass/Fail:
- Fail

---
