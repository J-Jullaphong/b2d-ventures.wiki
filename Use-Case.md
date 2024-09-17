# Use Cases
---

## 1. Browse Businesses
**Use Case ID**: B2D_001  
**Actor**: Investor  

### Main Scenario:
1. Investor navigates to the search page.
2. System displays the search page.
3. Investor enters search criteria or applies filters.
4. System processes the search and displays matching businesses.
5. Investor browses the list of businesses.

### Alternative Scenario:
- No matching businesses found.

---

## 2. View Business Details
**Use Case ID**: B2D_002  
**Actor**: Investor  

### Main Scenario:
1. Investor browses the list of businesses.
2. Investor selects a business of interest.
3. System retrieves detailed information for the selected business.
4. System displays the detailed business information.
5. Investor reviews the business details.

### Alternative Scenario:
- Business details unavailable.

---

## 3. Invest in Business
**Use Case ID**: B2D_003  
**Actor**: Investor  

### Preconditions:
1. Investor is authenticated and viewing the business details.
2. Admin is authenticated and has access to the admin dashboard.

### Main Scenario:
1. Investor reviews the business details.
2. Investor decides to invest.
3. System displays the investment form and QR code for payment.
4. Investor enters the desired investment amount.
5. Investor completes payment via the QR code.
6. Investor fills in payment confirmation.
7. System acknowledges the submission.
8. Admin reviews the payment confirmation.
9. Admin approves the investment.
10. System records the investment transaction.

### Alternative Scenario:
- Admin rejects the investment.

---

## 4. View Portfolio
**Use Case ID**: B2D_004  
**Actor**: Investor  

### Main Scenario:
1. Investor navigates to the portfolio page.
2. System displays the portfolio with a list of investments and a pie chart representation.
3. Investor clicks on a specific investment to view detailed information about the business.
4. System displays the business details page.

### Alternative Scenario:
- No current investments.

---

## 5. Register as Investor
**Use Case ID**: B2D_005  
**Actor**: Investor  

### Main Scenario:
1. Investor navigates to the signup page.
2. System displays the signup page and form.
3. Investor completes the form, providing first name, last name, email, phone number, password, and financial statement.
4. Investor submits the form.
5. System confirms the successful submission of the signup request.

### Alternative Scenario:
- Investor submits an unsuccessful signup request.

---

## 6. Investor or Business Owner Login
**Use Case ID**: B2D_006  
**Actor**: Investor/Business Owner  

### Main Scenario:
1. Investor or Business Owner navigates to the login page.
2. System displays the login page and form.
3. Investor or Business Owner enters their email and password.
4. System validates the credentials.
5. System redirects the user to the home page upon successful validation.

### Alternative Scenario:
- Failed login.

---

## 7. Register as Business
**Use Case ID**: B2D_007  
**Actor**: Business Owner  

### Main Scenario:
1. Business Owner navigates to the signup page.
2. System displays the signup page and form.
3. Business Owner completes the form with details like business name, email, phone number, and required documents.
4. Business Owner submits the form.
5. System confirms the successful submission of the signup request.

### Alternative Scenario:
- Business Owner submits an unsuccessful signup request.

---

## 8. Add Business Details
**Use Case ID**: B2D_008  
**Actor**: Business Owner  

### Main Scenario:
1. Business Owner navigates to the create business details page.
2. System displays the form for entering comprehensive business information.
3. Business Owner completes the form with business name, description, category, images, videos, pitch, and team members.
4. Business Owner submits the form.
5. System stores and publishes the business details on the platform.

---

## 9. Create Fundraising
**Use Case ID**: B2D_009  
**Actor**: Business Owner  

### Main Scenario:
1. Business Owner navigates to the create fundraising page.
2. System displays a form for specifying the fundraising goal, duration, and investment terms.
3. Business Owner completes the form.
4. Business owner submits the fundraising campaign.
5. Admin reviews and approves the fundraising campaign.

### Alternative Scenario:
- Business Owner submits an unsuccessful fundraising.

---

## 10. Track Funding Progress
**Use Case ID**: B2D_010  
**Actor**: Business Owner  

### Main Scenario:
1. Business Owner navigates to the funding dashboard.
2. System displays a summary of funding details, including investor names and amounts.
3. Business Owner clicks on a specific investment to view detailed information.
4. System displays detailed investment information.

---

## 11. Admin Approval or Rejection of Signup Request
**Use Case ID**: B2D_011  
**Actor**: Admin  

### Main Scenario:
1. Admin navigates to the admin dashboard.
2. Admin selects the investor/business registration fields in the dashboard.
3. System displays the dashboard with a list of pending signup requests.
4. Admin reviews pending requests and associated documents.
5. Admin approves or rejects the signup request.

---

## 12. Admin Approval or Rejection of Investment Request
**Use Case ID**: B2D_012  
**Actor**: Admin  

### Main Scenario:
1. Admin navigates to the admin dashboard.
2. Admin selects the investment field in the dashboard.
3. System displays the dashboard with a list of pending investment requests.
4. Admin reviews pending requests and associated documents.
5. Admin approves or rejects the investment request.

---

## 13. Admin Approval or Rejection of Fundraising
**Use Case ID**: B2D_013  
**Actor**: Admin  

### Main Scenario:
1. Admin navigates to the admin dashboard.
2. Admin selects the fundraising field in the dashboard.
3. System displays the dashboard with a list of pending fundraising requests.
4. Admin reviews pending requests.
5. Admin approves or rejects the fundraising request.

---

© 2024 Unicornizer. All Rights Reserved.
