# Clio Support Diagnostic Tool

A hands-on API diagnostic project built on Clio's REST API, simulating real customer support scenarios that a technical support specialist would encounter at a legal tech company.

---

**Live tool:** https://clio-diagnostic-client.vercel.app/

**Repos:**
- Frontend — https://github.com/hosergey/clio-diagnostic-client
- Backend — https://github.com/hosergey/clio-diagnostic-backend

---

## Overview

This project demonstrates how a support specialist can use API tooling to diagnose integration issues at the source — rather than navigating through multiple UIs or escalating unnecessarily.

The work was done in three phases. First, getting hands-on with Clio's API and understanding how data is structured. Second, simulating real customer support tickets end to end. Third, intentionally breaking things to understand and document common error patterns.

The project also includes a live billing diagnostic tool — a React frontend backed by an Express server — that allows any Clio user to paste their API token and a bill ID to instantly diagnose whether that bill will sync to QuickBooks and why.

---

## The Setup

A developer sandbox was created in Clio with realistic law firm data to work with throughout the project.

**The firm:** Harrison & Cole LLP  
**The client:** James Miller  
<img width="2304" height="428" alt="image" src="https://github.com/user-attachments/assets/902ddc61-9a0b-4dbd-9dac-295be766fdbb" />


**The matter:** Miller v. Pacific Insurance Co. — a personal injury claim
<img width="2303" height="306" alt="image" src="https://github.com/user-attachments/assets/1745c81b-d386-4f36-aa9f-4df8f0a44644" />


**Billing:** Two time entries totalling 3.5 hours, generating two invoices
<img width="2304" height="403" alt="image" src="https://github.com/user-attachments/assets/deca98aa-4a9b-4387-a087-5fe1b48d6fcb" />


**Integrations connected:** QuickBooks Online, Google Calendar  

Two invoices were created intentionally in different states — one approved, one left in draft — to simulate a real sync discrepancy.

---

## Tools Used

- Clio Manage — developer sandbox for practice management data
- Postman — API testing and diagnostic tool
- QuickBooks Online — accounting integration (trial account)
- Google Calendar — scheduling integration
- Clio REST API v4
- React — frontend diagnostic tool
- Express — backend API proxy

---

## Phase 1 — API Exploration

Before building any support scenarios, the Clio API was explored endpoint by endpoint to understand what data is available and how it's structured. This is the equivalent of a new support specialist learning the product from the inside out.

A Postman environment called **Clio** was set up with reusable variables so no values were hardcoded into individual requests.

```
base_url         = https://ca.app.clio.com/api/v4
bill_id_approved = 8950419
bill_id_draft    = 8950434
matter_id        = 18283857
contact_id       = 22056222
```
<img width="1636" height="438" alt="image" src="https://github.com/user-attachments/assets/af191e3d-957e-44b8-9751-3363eaf54616" />
<img width="280" alt="image" src="https://github.com/user-attachments/assets/be87fc09-0cef-44ee-9598-b96f90c9c41b" />


---

**GET All Matters**

```
GET {{base_url}}/matters.json
```

Response:
<img width="1637" height="386" alt="image" src="https://github.com/user-attachments/assets/b941a021-d401-49c6-8ebb-ac366350b2ae" />


Confirmed the Miller matter exists in Clio and is in active status.

---

**GET All Contacts**

```
GET {{base_url}}/contacts.json
```

Response:
<img width="1628" height="582" alt="image" src="https://github.com/user-attachments/assets/256a6ecb-314c-4161-b47f-1e4bdbe77885" />


Confirmed both James Miller and Harrison & Cole LLP are correctly stored as contacts.

---

**GET All Bills**

```
GET {{base_url}}/bills.json
```

Response:
<img width="1636" height="543" alt="image" src="https://github.com/user-attachments/assets/d8d6025e-ec7f-4af9-ba89-796666af24ef" />


Retrieved an overview of all billing records showing both invoices and their current states.

---

**GET Bill by ID**

```
GET {{base_url}}/bills/{{bill_id_approved}}.json
```

Response:
<img width="1639" height="381" alt="image" src="https://github.com/user-attachments/assets/341324df-ab21-4a84-8f37-b9375d8319f4" />


Pulled a specific invoice by ID to inspect its state and details.

---

**GET All Time Entries**

```
GET {{base_url}}/activities.json?type=TimeEntry
```

Response:
<img width="1636" height="557" alt="image" src="https://github.com/user-attachments/assets/096ba9de-faf1-4f3d-9a2e-ea63d13a8f16" />


Confirmed both time entries are correctly recorded against the matter — 2.5 hours of legal research and 1 hour of client consultation.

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
<p>
  <img src="https://github.com/user-attachments/assets/c3a8947e-3f2f-4aff-a172-275da65e053e" width="350" />
  <img src="https://github.com/user-attachments/assets/b385fce4-3457-4ed0-956d-8aa689aca004" width="350" />
</p>


The answer is immediate. Bill #1 is approved and synced. Bill #2 is in draft state.

**The root cause**

Clio only syncs approved bills to QuickBooks. A bill in draft state has never been formally approved, so it never triggers a sync — it simply doesn't exist from QuickBooks' perspective.

**The resolution**

The customer was instructed to go to Bills in Clio, find the draft invoice, and approve it. The sync fired automatically within minutes and the invoice appeared in QuickBooks under Sales → Invoices.

**Verified**

Bill #1 ($875 CAD) was visible in QuickBooks. Bill #2 ($375 CAD) was absent — and appeared only after being approved in Clio.

<img width="2559" height="1006" alt="image" src="https://github.com/user-attachments/assets/96a40adc-b5c0-4293-a0ba-4cd14ac8bd7a" />

---

### Scenario 2 — Court date missing from Google Calendar

**The complaint**

A lawyer added a court date in Clio but it's not showing up in their Google Calendar. They're worried they'll miss the hearing.

**The diagnostic approach**

Before investigating the Google Calendar side, confirm the entry actually exists in Clio.

```
GET {{base_url}}/calendar_entries.json → 200 OK — 1 entry found
```
<img width="600" alt="image" src="https://github.com/user-attachments/assets/42762781-7c23-441b-85e5-e15a3cac3464" />

The court date exists in Clio. The problem is on the sync side, not the data side. That distinction matters — it tells you exactly where to look next.

**The root cause**

The Google Calendar integration was connected to the account but calendar sync had not been enabled in settings. The integration was installed but essentially switched off.

**The resolution**

Settings → Contact and Calendar Sync → enable calendar sync. The court date appeared in Google Calendar immediately after the setting was turned on.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/d08a233e-54b5-41cf-b96f-73f434766aab" />

---

## Phase 3 — Error Scenarios

After the support scenarios, a series of intentional errors were triggered to understand what Clio's API returns when things go wrong — and how to translate those errors into plain language for a non-technical customer.

---

**Missing required field — 422 RecordInvalid**

```
POST {{base_url}}/contacts.json
```

Response:
<img width="600" alt="image" src="https://github.com/user-attachments/assets/65cf72ec-2bb2-4d70-b919-6536f647d183" />


In a real support context this happens when a third-party integration sends incomplete contact data — for example a web intake form that isn't mapping all required fields. The fix is to check the field mapping in the integration settings and ensure first or last name is being passed through correctly.

---

**Record not found — 404 NotFoundError**

```
GET {{base_url}}/matters/999999999.json
```

Response:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/7e2651c1-b96f-4e77-88e9-8f83672d4964" />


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

<img width="600" alt="image" src="https://github.com/user-attachments/assets/3c54d8fc-e5e7-4f6c-90f6-665974f6a442" />


In a real support context this usually happens after an integration update that introduced a formatting bug. The integration appears to be working but requests are silently failing. The fix is to check the integration provider's release notes for recent changes and report the issue to them directly.

---

## Phase 4 — Live Diagnostic Tool

The Postman work above informed the build of a live web-based diagnostic tool that replicates the QuickBooks bill sync scenario in a usable interface.

**How it works:**

Any Clio user can paste their API access token and a bill ID into the tool. The tool hits the Clio API through a secure Express backend, fetches the bill state, matter details, contacts, and time entries, and returns a clear verdict — whether the bill will sync to QuickBooks and why.

This was built specifically with Clio's high-volume billing cycles in mind. During payment week when support tickets spike, a tool like this lets a support rep diagnose a missing invoice in seconds without logging into QuickBooks at all.

**Try it:** https://clio-diagnostic-client.vercel.app/

---

## Key Takeaway

In both support scenarios, the root cause was identifiable through a single API call — before touching QuickBooks, before touching Google Calendar, before escalating. The data layer is always the fastest place to start. Postman gives a support specialist direct visibility into what's actually happening between systems, in plain JSON, without needing to reproduce the issue through a UI.
