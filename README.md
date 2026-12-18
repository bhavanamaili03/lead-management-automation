
# Lead Management Automation System

## Project Overview
This project automates customer enquiry management for a small business using Make.com.

It collects customer enquiries through Google Forms, stores the information in Google Sheets, creates CRM records, and sends automated email notifications using Gmail.

## Technologies Used
- Google Forms
- Google Sheets
- Make.com
- Gmail
- HTML

## Workflow Architecture

```text
Customer
   |
   v
Google Forms (https://docs.google.com/forms/d/e/1FAIpQLSdKBT6LhTNo5M25-7sh27laj6bf-lsbEWiO9XoAdmrvO8ONLg/viewform?usp=dialog)
   |
   v
Google Sheets (Form Responses)
   |
   v
Make.com Automation
   |
   +------> Google Sheets (CRM Leads)
   |
   +------> Gmail (Customer Acknowledgement)
   |
   +------> Gmail (Business Owner Notification)
```

## Features
- Automatically collects customer enquiries.
- Detects new form submissions.
- Stores customer details in a CRM spreadsheet.
- Sends acknowledgement emails to customers.
- Notifies the business owner about new enquiries.
- Uses HTML-formatted email templates.

## Implementation Steps

1. Created a Google Form to collect customer details.
2. Connected Google Forms to a Google Sheets response spreadsheet.
3. Created a separate CRM spreadsheet to manage leads.
4. Configured a Make.com scenario using Google Sheets and Gmail modules.
5. Mapped customer information between modules.
6. Created HTML email templates for customer and owner notifications.
7. Tested the automation using sample enquiries.

## Sample Customer Enquiry Fields
- Customer Name
- Email
- Phone Number
- Enquiry Type
- Message

## Expected Results
When a customer submits the enquiry form:
1. The enquiry is recorded in Google Sheets.
2. A new lead is created in the CRM spreadsheet.
3. The customer receives an automatic acknowledgement email.
4. The business owner receives a notification email.

## Learning Outcomes
- Understanding triggers and actions in Make.com.
- Working with Google Sheets modules.
- Mapping data between automation modules.
- Creating automated Gmail notifications.
- Using HTML to format email templates.
- Building practical no-code automation workflows.

## Future Improvements
- Prevent duplicate lead entries.
- Add lead status tracking.
- Categorize enquiries using routers and filters.
- Integrate AI to classify customer enquiries.
- Generate automated follow-up reminders.

## Author
Bhavana Maili

**Project Type:** Workflow Automation

