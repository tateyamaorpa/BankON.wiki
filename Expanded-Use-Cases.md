# 1. Checkbook Order

Name: Rifah Anjum
ID: 2111328642

## Use case name: Order a check Book
## Actor: User
## Scenario:
1. The user will login into their online bank account using their username
and password.
2. The user will click on the section name “Accounts Services.”
3. There the user will find the option named “Checkbook”.
4. The system will show the user options for different checkbook types.
5. The user can select the type of checkbook they need.
6. After that the system will display the user’s account information and
registered addresses.
7. The user can confirm the address and click on the option “Next”.
8. The system will display a summary of the order that is the selected check
book type, delivery option and delivery charge.
9. The user must click the option “confirm” for confirming the order with
accurate details.
10. The user will receive an email confirmation with the order details.
## Precondition:
1. The user has a valid account registered.
2. The online bank account has the delivery option.
## Postcondition:
1. An order confirmation message is displayed to the user.
2. The order of the check book is logged in the bank’s system.
3. The bank initiates the process of printing and delivering the checkbook
to the user’s registered address.
## Exception:
1. Users are not able to login due to technical issues.
2. User address is outdated.
3. Checkbook delivery is option is not available in the user’s address.
4. Users face technical difficulties while placing the order.

# 2.Change Contact details

Name: Rifah Anjum
ID: 2111328642

## Use Case Name: Change contact details.
## Actor: User
## Scenario:
1. The user will login into their online bank account using their username
and password.
2. The user clicks on the option “Contact details” which will be listed under
“Account Services”.
3. User must click on “Edit” button for updating his contact information.
4. System will display a form for the user.
5. According to the user, they will update their contact information and
click on “Save” button.
6. System will validate all the given information.
## Precondition:
1. The user has a valid account registered.
2. Use country code to edit phone number.
3. Use valid address to update the new address.
## Postcondition:
1. Users will receive a confirmation email after saving all the new update
information.
2. The user’s updated contact details are reflected in their account
information within the online banking system.
3. The bank's data privacy and security protocols ensure that the updated
contact details are kept confidential and used only for authorized
purposes.
## Exception:
1. Users are not able to login due to technical issues.
2. No connection to database.
3. The website server is down.

# 3.Open a Bank Account
Name: Tasin Tayeba Khan
ID: 2031437642
## Use Case Name: Open a Bank Account
## Actor: User
## Description:
1. Select “Open a New Bank Account”
2. Input Full Name, PIN, address, date of birth, NID number.
3. System validates data and opens a new bank account with the given
details, assigns a unique account number and stores it in the database.
## Exception:
1. No database connection
2. System down
## Precondition:
1. User is signed in
2. URL of “New Bank Account” hyperlink page
## Postcondition:
1. Successful- Account created successfully.
2. Unsuccessful- Stay on the same page showing error message.
3. Exception- Stay on the same page if possible.
# 4.View Account Information

Name: Tasin Tayeba Khan
ID: 2031437642

## Use Case Name: View Account Information
## Actor: User
## Description:
1. Select “View Account Information”
2. Input account number and PIN
3. System validates data, loads the account data from the database, and
displays it on screen.
## Exception:
3. No database connection
4. System down
5. Invalid account number/PIN
## Precondition:
3. User is signed in.
4. URL of “New Bank Account” hyperlink page
5. Account under specific account number exists.
## Postcondition:
4. Successful- Display account information
5. Unsuccessful- Stay on the same page showing error message.
6. Exception- Stay on the same page if possible.

# 5.LOAN APPLICATION

Name:Tateyama Orpa
ID: 2014239042

## Use case name: Loan Application
## Actor: User
## Description:
1. User selects loan application.
2. System presents loan application form.
3. User fills out the form.
4. System validates the data.
5. User submits the loan application.
## Extension: If the user wants to withdraw the loan application, they can do so
by selecting a “Cancel Application” option
## Preconditions: 
The user must be logged into their online banking account
## Postconditions: 
The system acknowledges the submission and provides a
confirmation message.
# 6. CLOSING A BANK ACCOUNT

Name:Tateyama Orpa
ID: 2014239042

## # Use case name: Close bank account.
## Actor: User
## Description:
1. User selects the option “Close Account.”
2. System requests the user to provide specific details.
3. User provides information.
4. System validates the input data.
5. The user submits the account closure request.
## Preconditions:
1. The user must be logged into their online bank account.
2. The account to be closed should not have negative balances.
## Postcondition: 
The system acknowledges the closure request and provides a
confirmation message.


# 7. Account Activity Monitoring and Fraud Alerts

Name: Nayeema Islam
ID: 2031653642

## Use Case Name: Real-time Account Activity Monitoring and Fraud Alerts
## Actors:
• User (Customer)
• Banking System
• Fraud Detection System
## Description:
• The user logs into their banking account using a mobile app or website.
• The user navigates to the "Account Activity" or "Dashboard" section.
• The user selects the specific account they want to monitor (e.g., checking,
savings, credit).
• The banking system retrieves and displays real-time account activity
details, including transactions, balances, and recent activity.
• The user has the option to enable real-time alerts for the selected account.
• The user configures their alert preferences, such as transaction thresholds
or notification methods.
• The user confirms and saves their alert settings.
• The banking system continuously monitors the account's transactions.
• If a suspicious or potentially fraudulent transaction is detected:
• The banking system sends an alert to the user via their chosen notification
method (e.g., mobile app notification, email, SMS).
• The user reviews the alert and decides whether to confirm or deny the
suspicious activity.
• If the user confirms suspicious activity, the banking system takes
appropriate action, such as blocking the transaction and initiating an
investigation.
• The fraud detection system receives ongoing transaction data from the
banking system for analysis.
• The fraud detection system continuously analyzes transaction data and
patterns to detect potential fraud.
• If fraud is detected, the fraud detection system sends an alert to the
banking system and the user.
• The user can report fraudulent activity to the banking system.
• The banking system may involve legal authorities if necessary and
communicate the investigation's outcome to the user.
• The user can continue using their accounts for normal transactions.
## Preconditions:
• The user must be authenticated and logged into their banking account.
## Postconditions:
• The user receives real-time account activity information and fraud alerts.
• The banking system and fraud detection system respond to alerts
appropriately.
• Fraudulent activity is reported and investigated if necessary.
# 8. Verify Customer Identity for Payment

Name: Nayeema Islam
ID: 2031653642

## Use Case Name: Verify Customer Identity for Payment
## Actors:
Admin
Customer
## Description:
• The admin logs into the admin portal or system.
• The admin selects the "Verify Customer Identity" use case.
• The admin enters the customer's identifying information (e.g., name,
account number).
• The system retrieves the customer's associated bank account details from
the database.
• The admin compares the customer's provided information with the bank
account details:
• If the information matches:
• The admin confirms that the customer's identity is verified.
• The customer is allowed to use the service without any issues.
• If the information does not match:
• The admin denies access to the service, suspecting an identity mismatch
or potential fraud.
• The admin may initiate further verification or investigation.
• If the admin is unsure about the identity verification or encounters
discrepancies, they may choose to:
• Contact the customer directly for additional verification.
• Flag the account for a manual review or investigation.
## Preconditions:
• The admin must have access to the customer's payment and account
information.
• The customer must be registered with the service and have an associated
bank account.
## Postconditions:
• The admin confirms or denies the customer's identity.
• Access to the service is granted or denied based on the verification
outcome.
• Suspected fraudulent activities are reported for further investigation.

# 9. MAKE BILL PAYMENT 


Name:Rafifa Binte Jahir 
ID: 2014315042

## Use case name: 
  Bill Payment Application 
## Actor: 
  User
## Description:
1. User selects Bill Payment application.
2. System presents Bill Payment application form.
3. User fills out the form.
4. System validates the data.
5. User submits the Bill Payment application.
## Extension: 
 If the user wants to withdraw the Bill Payment application, they can do so by selecting a “Cancel Payment” option
## Exception:
*  No database connection
*  System down
*  Invalid account number/PIN
## Preconditions: 
The user must be logged into their online banking account.
## Postconditions: 
The system acknowledges the submission and provides a confirmation message.


# 10. TRANSACTION HISTORY 

Name:Rafifa Binte Jahir 
ID: 2014315042

## Use case name: 
  Payment History  
## Actor: 
  User
## Description:
1. User selects “Check Payment History”.
2. System processes Payment History request.
3. System validates data, loads the account data from the database, and
displays it on screen
## Extension: 
 If the user wants to go to the Home page, they can do so by selecting a “Home” option.
## Exception: 
 Stay on the same page if possible.
## Preconditions: 
* The user must be logged into their online banking account. 
* Account under specific account number exists.
## Postconditions: 
* Successful- Display account information
* Unsuccessful- Stay on the same page showing error message.




