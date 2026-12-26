# AI-Automation-Portfolio
A collection of AI automation projects built using n8n, Zapier, APIs, and AI tools.
# AI Consultant Appointment Booking & Reminder System

An n8n workflow that receives consultation booking requests, checks Google Calendar for scheduling conflicts, creates confirmed appointments, logs bookings in Google Sheets, and sends confirmation and reminder emails.

## What this workflow does

1. Receives an appointment request through an n8n Webhook.
2. Checks Google Calendar for an existing event in the requested time slot.
3. If the slot is already booked, sends an email asking the client to choose another time.
4. If the slot is available, creates a Google Calendar event.
5. Sends an appointment confirmation email.
6. Adds the booking details to Google Sheets.
7. Waits until 24 hours before the appointment and sends a reminder.
8. Waits until 1 hour before the appointment and sends a final reminder.

## Tools and integrations

- n8n
- Webhooks
- Google Calendar
- Gmail
- Google Sheets
- Date and time handling (Asia/Karachi timezone)

## Setup — add your own details

This workflow export has had the original account connection references and resource identifiers removed. Before using it, add your own:

1. **Google Calendar credentials:** connect your Google account to every Google Calendar node.
2. **Google Calendar ID:** replace `YOUR_GOOGLE_CALENDAR_ID` in the calendar fields with your calendar's ID, or select your calendar in the node.
3. **Gmail credentials:** connect your own Gmail account to each Gmail node.
4. **Google Sheets credentials:** connect your Google account to the Google Sheets node.
5. **Google Sheet ID:** replace `YOUR_GOOGLE_SHEET_ID` with the ID of your own spreadsheet, or select your spreadsheet in the node.
6. **Spreadsheet columns:** create an `Appointments` sheet with these columns:

   `Booking ID`, `Client Name`, `Email`, `Phone`, `Meeting Type`, `Appointment Date`, `Appointment Time`, `Duration`, `Status`, `Reminder 24h`, `Reminder 1h`

7. **Webhook:** after importing and saving the workflow, copy the Test or Production webhook URL from the Webhook node and use it in your booking form or API request.
8. **Test first:** submit a test booking using an email address and calendar you control. Confirm that conflict checking, event creation, sheet logging, and reminder emails work as expected.

## Expected webhook request fields

Send a `POST` request with a JSON body containing:

```json
{
  "clientName": "Alex Morgan",
  "email": "alex@example.com",
  "phone": "+1 555 010 1234",
  "meetingType": "Business Consultation",
  "appointmentDate": "2027-01-15",
  "appointmentTime": "14:00",
  "duration": 30
}
```

Use sample data only when testing. Do not commit real customer names, email addresses, phone numbers, API keys, OAuth tokens, or private calendar/spreadsheet links to a public repository.

## Important notes

- The workflow is exported as **inactive**. Activate it only after connecting and testing your own accounts.
- The timezone in the date/time expressions is set to `Asia/Karachi`. Change it if your intended business operates in another timezone.
- Reminder emails depend on the n8n workflow execution remaining available and the Wait nodes resuming successfully.
- This repository contains a workflow template, not your live Google/Gmail connections. Each user must configure their own credentials and resources.
