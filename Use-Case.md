# Use Case
### Use Case ID : B2D_001
- Use case name : Investor request sign up.
- Actor : Investor
- Main Scenario : Investor successful request sign up.
- Basic Flow
    1. Investor navigate to sign up page.
    2. System display sign up page and form.
    3. Investor fills out the form including first name, last name, email, phone number, password and financial statement.
    4. Investor submit the form.
    5. System notifies the investor that request sing up is successful.
- Alternative Scenario : Investor unsuccessful request sign up.
- Alternative Flow
    1. Investor navigate to sign up page.
    2. System display sign up page and form.
    3. Investor fills out the form with incorrect information.
    4. System indicate that investor enter incorrect information and can't submit the form.
***

### Use Case ID : B2D_002
- Use case name : Business Owner request sign up.
- Actor : Business Owner
- Main Scenario : Business Owner successful request sign up.
- Basic Flow
    1. Business Owner navigate to sign up page.
    2. System display sign up page and form.
    3. Business Owner fills out the form including name, email, phone number, password, business registration certificate, tax identification number, proof of address, financial statements, ownership documents, director identification, licenses and permits and bank account details.
    4. Business Owner submit the form.
    5. System notifies the business owner that request sing up is successful.
- Alternative Scenario : Business owner unsuccessful request sign up.
- Alternative Flow
    1. Business Owner navigate to sign up page.
    2. System display sign up page and form.
    3. Business Owner fills out the form with incorrect information.
    4. System indicate that business owner enter incorrect information and can't submit the form.

***

### Use Case ID : B2D_003
- Use case name : Investor or Business Owner login to application.
- Actor : Admin
- Main Scenario : Investor or Business Owner success to login.
- Basic Flow
    1. Investor or business owner navigate to login page.
    2. System display login page and form.
    3. Investor or business owner fills out the form with correct email and password.
    4. System validate the form.
    5. System redirect to home page.
- Alternative Scenario : Investor or Business Owner failed to login.
- Alternative Flow
    1. Investor or business owner navigate to login page.
    2. System display login page and form.
    3. Investor or business owner fills out the form with incorrect email or password.
    4. System validate the form.
    5. System notifies the investor or business owner about incorrect information.

### Use Case ID : B2D_004
- Use case name : Business Browsing 
- Actor : Investor
- Main Scenario : Investor can browse through businesses.
- Basic Flow
    1. Investor navigate to search page.
    2. System displays the search page.
    3. Investor inputs search criteria or filters.
    4. System process the search and filters.
    5. System displays matched businesses.
    6. Investor browses the list of business.
- Alternative Scenario : No matched businesses.
- Alternative Flow
    1. Investor navigate to search page.
    2. System displays the search page.
    3. Investor inputs search criteria or filters.
    4. System displays a message indicating no matched businesses.
    5. Investor adjust search criteria or filters.
    6. System repeats the search and displays result.

***

### Use Case ID : B2D_005
- Use case name : View Business Details 
- Actor : Investor
- Main Scenario : Investor can view the details of a business.
- Basic Flow
    1. Investor browses the list of businesses.
    2. Investor select a business they are interest in.
    3. System fetches detailed information about the selected business.
    4. System displays  detailed information of the selected business.
    5. Investor review the business details.
- Alternative Scenario : Unavailable detailed information of the business.
- Alternative Flow
    1. Investor browses the list of businesses.
    2. Investor select a business they are interest in.
    3. System fail to fetches detailed information about the selected business.
    4. System display an error message.
    
*** 

### Use Case ID : B2D_006
- Use case name : Invest in a business
- Actor : Investor
- Main Scenario : Investor can invest in a business.
- Basic Flow
    1. Investor review the detailed business they are interested in.
    2. Investor decides to invest in that business.
    3. System displays the investment form and QR code.
    4. Investor enters the desired investment amount.
    5. Investor makes the payment using the QR code.
    6. Investor uploads the payment confirmation.
    7. System acknowledges the submission.
    8. Admin retrieves the payment confirmation documents.
    9. Admin checks and approves the investment.
   10. System records the investment transaction in the database.
- Alternative Scenario : Admin rejects the investment. 
- Alternative Flow
    1. Investor review the detailed business they are interested in.
    2. Investor decides to invest in that business.
    3. System displays the investment form and QR code.
    4. Investor enters the desired investment amount.
    5. Investor makes the payment using the QR code.
    6. Investor uploads the payment confirmation.
    7. System acknowledges the submission.
    8. Admin retrieves the payment confirmation documents.
    9. Admin checks and rejects the investment.
   10. System notifies the investor about the rejected investment transaction.
- Preconditions
    1. Investor is already authenticated and on the business detail page.
    2. Admin is already authenticated and on the admin dashboard.
- Postconditions
    1. The investment transaction is recorded in the database.
    2. The investment is shown in the investor's portfolio.

*** 

### Use Case ID : B2D_007
- Use case name : Create Business Detail
- Actor : Business Owner
- Main Scenario : Business Owner create a business detail.
- Basic Flow
    1. Business Owner navigate to create business detail page.
    2. System displays a create business detail page and form to enter comprehensive business information.
    3. Business Owner fills out the form including business name, business description, business category, business image, business video, pitching and team member.
    4. Business Owner submits the complete business detail.
    5. System publishes the business details on the platform.
    6. System notifies business owner about the successful publication.
- Alternative Scenario : Business Owner submit incomplete or incorrect detail.
- Alternative Flow
    1. Business Owner navigate to create business detail page.
    2. System displays a create business detail page and form to enter comprehensive business information.
    3. Business Owner fills out incomplete or incorrect information.
    4. System notifies business owner about the issues that need correction

*** 

### Use Case ID : B2D_008
- Use case name : View Portfolio
- Actor : Investor
- Main Scenario : Investor can view their investment portfolio.
- Basic Flow
    1. Investor navigate to the portfolio page.
    2. System displays the portfolio page with a list of current investments and a pie chart.
    3. Investor clicks on a specific investment to view more detailed information.
    4. System displays the detailed information page.
- Alternative Scenario : No current investment.
- Alternative Flow
    1. Investor navigate to the portfolio page.
    2. System displays a message indicating no current investments.

***

### Use Case ID : B2D_009
- Use case name : Track Funding Progress.
- Actor : Business Owner
- Main Scenario : The business owner can track their funding progress.
- Basic Flow
    1. Business owner navigates to their funding dashboard.
    2. System displays the details of funding, including, investor names, investment amount, etc.
    3. Business Owner click on a specific investment to view more detailed information.
    4. System displays detailed information page.
- Alternative Scenario : No current investor.
- Alternative Flow
    1. Business owner navigates to their funding dashboard.
    2. System displays the progress with no investor.

***

### Use Case ID : B2D_010
- Use case name : Admin approve or reject  Sign-up Request.
- Actor : Admin
- Main Scenario : Admin approves or reject signup request
- Basic Flow
    1. Admin navigate to admin dashboard page.
    2. System display admin dashboard page and list of sign up pending request.
    3. Admin review pending request.
    4. Admin check the document and background information.
    5. Admin approves or rejects signup requests.
- Alternative Scenario : No pending request.
- Alternative Flow
    1. Admin navigate to admin dashboard page.
    2. System display no pending request.

***

### Use Case ID : B2D_011
- Use case name : Admin approve or reject Investment request.
- Actor : Admin
- Main Scenario : Admin approves or reject signup request
- Basic Flow
    1. Admin navigate to admin dashboard page.
    2. System display admin dashboard page and list of investment pending request.
    3. Admin review pending request.
    4. Admin check the document and background information.
    5. Admin approves or rejects investment request.
- Alternative Scenario : No pending request.
- Alternative Flow
    1. Admin navigate to admin dashboard page.
    2. System display no pending request.
