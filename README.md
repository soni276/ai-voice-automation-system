# ai-voice-automation-system
AI Calling Automation System (VAPI + Twilio + Make.com + Google Sheets)

This project follows a fully automated calling workflow, from reading leads to updating call results automatically.
Below is the step-by-step process:

1️⃣ Lead Added to Google Sheet

All customer leads are stored in Google Sheets.

Each row contains: Name, Phone Number, Status.

New leads are marked as “Pending”.

Phone numbers are auto-formatted into E.164 format for calling.

2️⃣ Make.com Scenario Triggered

Make.com automation scenario is started manually or by scheduler.

This scenario controls the full calling workflow.

3️⃣ Make.com Fetches Pending Leads

Make.com reads Google Sheet.

It filters rows where Status = "Pending".

Each pending row is processed one by one.

4️⃣ Make.com Sends Outbound Call Request to VAPI

For each pending lead, Make.com makes an HTTP POST request to:

VAPI Outbound Call API


With the body:

{
  "assistantId": "<your-assistant-id>",
  "phoneNumberId": "<your-phone-number-id>",
  "customer": {
    "name": "Rahul",
    "number": "+919876543210"
  }
}


👉 This triggers the AI assistant to start the call.

5️⃣ VAPI Initiates Call Through Twilio

VAPI uses the connected Twilio phone number to call the customer.

The AI agent (Riley) speaks in natural Hinglish.

The agent can:

Schedule appointments

Confirm information

Handle queries

Respond politely

6️⃣ Call Ends → VAPI Returns Call Result

VAPI sends back the call status directly in Make.com:

Possible results:

completed

call_failed

no_answer

busy

call_dropped

7️⃣ Make.com Updates Google Sheet

Based on the result, Make.com updates the status:

Before	After
Pending	Called
Pending	Failed

This ensures every lead is tracked properly.

⭐ Summary of Workflow (One Line)

Google Sheet → Make.com → VAPI → Twilio → Customer → Call Result → Make.com → Sheet Updated

⭐ Short Diagram (for README)
[Google Sheet] 
      ↓
[Make.com – Fetch Pending Rows]
      ↓
[Make.com – Trigger VAPI API]
      ↓
[VAPI – AI Calling Agent]
      ↓
[Twilio – Real Phone Call]
      ↓
[Customer – Conversation]
      ↓
[Make.com – Update Sheet]

