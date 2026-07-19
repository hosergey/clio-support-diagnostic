# Clio Support Diagnostic Tool

A hands-on API diagnostic project built on Clio's REST API, simulating real customer support scenarios that a technical support specialist would encounter at a legal tech company.

---

## Overview

This project demonstrates how a support specialist can use API tooling to diagnose integration issues at the source — rather than navigating through multiple UIs or escalating unnecessarily.

The work was done in three phases. First, getting hands-on with Clio's API and understanding how data is structured. Second, simulating real customer support tickets end to end. Third, intentionally breaking things to understand and document common error patterns.

---<img width="2438" height="1364" alt="china" src="https://github.com/user-attachments/assets/2c99b31f-bbb2-405f-8fc2-49b1dc2209f6" />


## The Setup

A developer sandbox was created in Clio with realistic law firm data to work with throughout the project.

**The firm:** Harrison & Cole LLP  
**The client:** James Miller  
**The matter:** Miller v. Pacific Insurance Co. — a personal injury claim  
**Billing:** Two time entries totalling 3.5 hours, generating two invoices  
**Integrations connected:** QuickBooks Online, Google Calendar  

Two invoices were created intentionally in different states — one approved, one left in draft — to simulate a real sync discrepancy.

---

## Tools Used

- Clio Manage — developer sandbox for practice management data
- Postman — API testing and diagnostic tool
- QuickBooks Online — accounting integration (trial account)
- Google Calendar — scheduling integration
- Clio REST API v4

---

## Phase 1 — API Exploration

Before building any support scenarios, the Clio API was explored endpoint by endpoint to understand what data is available and how it's structured. This is the equivalent of a new support specialist learning the product from the inside out.

A Postman environment called **Clio Production** was set up with reusable variables so no values were hardcoded into individual requests.

```
base_url         = https://ca.app.clio.com/api/v4
bill_id_approved = 8950419
bill_id_draft    = 8950434
matter_id        = 18283857
contact_id       = 22056222
```

---

**GET All Matters**

```
GET {{base_url}}/matters.json
```

Response:
```json
{
  "data": [
    {
      "id": 18283857,
      "display_number": "00001-Miller",
      "etag": "..."
    }
  ]
}
```

Confirmed the Miller matter exists in Clio and is in active status.

---

**GET All Contacts**

```
GET {{base_url}}/contacts.json
```

Response:
```json
{
  "data": [
    {
      "id": 22056219,
      "name": "Harrison & Cole LLP",
      "type": "Company"
    },
    {
      "id": 22056222,
      "name": "James Miller",
      "type": "Person"
    }
  ]
}
```

Confirmed both James Miller and Harrison & Cole LLP are correctly stored as contacts.

---

**GET All Bills**

```
GET {{base_url}}/bills.json
```

Response:
```json
{
  "data": [
    {
      "id": 8950419,
      "number": "1",
      "state": "awaiting_payment"
    },
    {
      "id": 8950434,
      "number": "2",
      "state": "draft"
    }
  ]
}
```

Retrieved an overview of all billing records showing both invoices and their current states.

---

**GET Bill by ID**

```
GET {{base_url}}/bills/{{bill_id_approved}}.json
```

Response:
```json
{
  "data": {
    "id": 8950419,
    "number": "1",
    "state": "awaiting_payment"
  }
}
```

Pulled a specific invoice by ID to inspect its state and details.

---

**GET All Time Entries**

```
GET {{base_url}}/activities.json?type=TimeEntry
```

Response:
```json
{
  "data": [
    { "id": 83747436 },
    { "id": 83747439 }
  ]
}
```

Confirmed both time entries are correctly recorded against the matter — 2.5 hours of legal research and 1 hour of client consultation.

---

**GET Calendar Entries**

```
GET {{base_url}}/calendar_entries.json
```

Response:
```json
{
  "data": [
    {
      "id": 12345678,
      "summary": "Miller v. Pacific Insurance — Court Hearing",
      "start": "2026-08-15T09:00:00"
    }
  ]
}
```

Confirmed the court date exists in Clio before investigating the calendar sync.

---

## Phase 2 — Support Scenarios

With a solid understanding of the API, two real customer support tickets were simulated from complaint to resolution.

---

### Scenario 1 — Invoice missing in QuickBooks

**The complaint**

A law firm calls saying they billed a client in Clio but the invoice isn't appearing in QuickBooks. They've checked QuickBooks multiple times and nothing is showing up.

**The diagnostic approach**

Rather than digging through QuickBooks settings, the first step is to hit the Clio API directly and check the state of the bills in question.

```
GET {{base_url}}/bills/{{bill_id_approved}}.json → 200 OK — state: awaiting_payment
GET {{base_url}}/bills/{{bill_id_draft}}.json    → 200 OK — state: draft
```

The answer is immediate. Bill #1 is approved and synced. Bill #2 is in draft state.

**The root cause**

Clio only syncs approved bills to QuickBooks. A bill in draft state has never been formally approved, so it never triggers a sync — it simply doesn't exist from QuickBooks' perspective.

**The resolution**

The customer was instructed to go to Bills in Clio, find the draft invoice, and approve it. The sync fired automatically within minutes and the invoice appeared in QuickBooks under Sales → Invoices.

**Verified**

Bill #1 ($875 CAD) was visible in QuickBooks. Bill #2 ($375 CAD) was absent — and appeared only after being approved in Clio.

---

### Scenario 2 — Court date missing from Google Calendar

**The complaint**

A lawyer added a court date in Clio but it's not showing up in their Google Calendar. They're worried they'll miss the hearing.

**The diagnostic approach**

Before investigating the Google Calendar side, confirm the entry actually exists in Clio.

```
GET {{base_url}}/calendar_entries.json → 200 OK — 1 entry found
```

The court date exists in Clio. The problem is on the sync side, not the data side. That distinction matters — it tells you exactly where to look next.

**The root cause**

The Google Calendar integration was connected to the account but calendar sync had not been enabled in settings. The integration was installed but essentially switched off.

**The resolution**

Settings → Contact and Calendar Sync → enable calendar sync. The court date appeared in Google Calendar immediately after the setting was turned on.

---

## Phase 3 — Error Scenarios

After the support scenarios, a series of intentional errors were triggered to understand what Clio's API returns when things go wrong — and how to translate those errors into plain language for a non-technical customer.

---

**Missing required field — 422 RecordInvalid**

```
POST {{base_url}}/contacts.json
Body: { "data": { "type": "Person", "email": "broken@example.com" } }
```

Response:
```json
{
  "error": {
    "type": "RecordInvalid",
    "message": "At least one of first name or last name must be provided"
  }
}
```

In a real support context this happens when a third-party integration sends incomplete contact data — for example a web intake form that isn't mapping all required fields. The fix is to check the field mapping in the integration settings and ensure first or last name is being passed through correctly.

---

**Invalid authentication token — 401 Unauthorized**

```
GET {{base_url}}/matters.json
Authorization: Bearer faketoken123invalidkey  ← intentionally invalid token
```

Response:
```json
{
  "error": "invalid_token",
  "error_description": "The access token provided is expired, revoked, malformed or invalid for other reasons."
}
```

One of the most common integration issues customers call about. A customer connects a third-party app to Clio — a CRM, a billing tool, an automation like Zapier. Everything works fine until they regenerate their Clio API token or it expires automatically. The integration keeps using the old token which is now invalid and silently stops working. From the customer's side it just "broke" with no obvious reason.

Hitting the API immediately returns a 401 — which tells you instantly it's an authentication issue, not a data problem or a sync failure. The fix is straightforward: go to Clio settings, copy the current API token, update it in the integration's connection settings. Ticket closed in two minutes.

---

**Record not found — 404 NotFoundError**

```
GET {{base_url}}/matters/999999999.json
```

Response:
```json
{
  "error": {
    "type": "NotFoundError",
    "message": "Not Found"
  }
}
```

In a real support context this happens when an integration references a matter that was deleted or when old IDs are being used after a data migration. The fix is to verify the matter still exists in Clio — check the recovery bin if it was recently deleted — and update the integration to reference the correct ID.

---

**Malformed request — 400 Bad Request**

```
POST {{base_url}}/contacts.json
Body: { "data": { "first_name": "Test", "last_name": "User"   ← missing closing brackets
```

Response:
```json
{
  "error": "Invalid parameter error"
}
```

In a real support context this usually happens after an integration update that introduced a formatting bug. The integration appears to be working but requests are silently failing. The fix is to check the integration provider's release notes for recent changes and report the issue to them directly.

---

## Key Takeaway

In both support scenarios, the root cause was identifiable through a single API call — before touching QuickBooks, before touching Google Calendar, before escalating. The data layer is always the fastest place to start. Postman gives a support specialist direct visibility into what's actually happening between systems, in plain JSON, without needing to reproduce the issue through a UI.
