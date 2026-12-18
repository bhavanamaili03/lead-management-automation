# Lead-management-automation
Automated lead management system using Make.com, Google Forms, Google Sheets and Gmail
## Project Overview
This project automates customer enquiry management for a small business using Make.com.
It collects customer enquiries through Google Forms, stores the information in Google Sheets, creates CRM records, and sends automated email notifications using Gmail.

Technologies Used
Google Forms
Google Sheets
Make.com
Gmail
HTML

Workflow Architecture
Customer
   |
   v
Google Forms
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

Features
Automatically collects customer enquiries.
Detects new form submissions.
Stores customer details in a CRM spreadsheet.
Sends acknowledgement emails to customers.
Notifies the business owner about new enquiries.
Uses HTML-formatted email templates.

Implementation Steps
Created a Google Form to collect customer details.
Connected Google Forms to a Google Sheets response spreadsheet.
Created a separate CRM spreadsheet to manage leads.
Configured a Make.com scenario using Google Sheets and Gmail modules.
Mapped customer information between modules.
Created HTML email templates for customer and owner notifications.
Tested the automation using sample enquiries.

Sample Customer Enquiry Fields
Customer Name
Email
Phone Number
Enquiry Type
Message

Expected Results
When a customer submits the enquiry form:
The enquiry is recorded in Google Sheets.
A new lead is created in the CRM spreadsheet.
The customer receives an automatic acknowledgement email.
The business owner receives a notification email.

Learning Outcomes
Understanding triggers and actions in Make.com.
Working with Google Sheets modules.
Mapping data between automation modules.
Creating automated Gmail notifications.
Using HTML to format email templates.
Building practical no-code automation workflows.

Future Improvements
Prevent duplicate lead entries.
Add lead status tracking.
Categorize enquiries using routers and filters.
Integrate AI to classify customer enquiries.
Generate automated follow-up reminders.

Author
Bhavana Maili
Project Type: Workflow Automation

