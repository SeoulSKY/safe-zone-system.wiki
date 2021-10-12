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

## 002: 

Description: User arranges MIB to be sent immediately

Pre-Conditions: 
- User has an account 
- User is currently logged out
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

## 003: 

Description: User arranges multiple mib to be sent at different times

Pre-Conditions: 
- User has an account 
- User is currently logged out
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

## 004: 

Description: User cancels MIB to be sent

Pre-Conditions: 
- User has an account 
- User is currently logged out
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

## 005: 

Description: The user arranges multiple MIB emails but only want to cancel a specific one

Pre-Conditions: 
- User has an account 
- User is currently logged out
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