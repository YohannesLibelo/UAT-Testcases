# Create UAT Test Cases – LandBank CRM

Generate a UAT-ready test case document for the LandBank CRM Individual Loan Application journey by navigating the live application using the Playwright MCP browser, observing the real UI, and writing test cases based only on what is actually present in the system.

## Dynamic Form Rule
If a field selection changes the modal or reveals new fields:
- immediately take a new `browser_snapshot`
- do not rely on earlier assumptions
- continue only with fields currently visible in the live UI
- if **Request OTP** is clicked and an **OTP** field appears, pause and ask the user for the OTP before continuing

## Arguments

`$ARGUMENTS` — optional. Pass a module name to generate test cases for a specific step only. Valid values:
- `lead` — TC only for Create Lead
- `prescreening` — TC only for Pre-Screening
- `opportunity` — TC only for Opportunity + Initiate Loan Application
- `consent` — TC only for Consent
- `verification` — TC only for Verification Outcomes
- `onboarding` — TC only for Pre-Onboarding Checklist
- *(leave blank)* — generate all 6 test cases end-to-end

---

## Output

Save the generated document to a **new file** each run. Check which version already exists and increment:
- If `UAT-INDIVIDUAL-APPLICATION-TEST-CASES-V4.md` exists → save as `V5.md`
- If `V5.md` exists → save as `V6.md`, and so on.

---

## Document Format

The document must open with a header block and Journey Overview table, followed by one section per test case.

### Document Header (top of file)

```
# LandBank CRM – UAT Test Cases: Individual Loan Application Journey

> **Module:** CRM – Individual Loan Application (End-to-End)
> **Prepared by:** Yohannes Libelo
> **Date:** [today's date]
> **Version:** v0[N]
> **Target Environment:** LandBank CRM Admin Portal
> **Credentials:** RM/CBA user account with access to Leads, Opportunities, and Inbox

---

## Journey Overview

| Step | Test Case | User | Applies To |
|---|---|---|---|
| 1 | TC-VN-001 – Create a Lead with OTP Consent | RM/CBA | Individual |
| 2 | TC-VN-002 – Pre-Screening Questionnaire and Lead Conversion | RM/CBA | Individual |
| 3 | TC-VN-003 – Capture Opportunity Details and Initiate Loan Application | RM/CBA | Individual |
| 4 | TC-VN-004 – Collect Applicant Consent (Electronic OTP or Manual Upload) | Applicant / RM/CBA | Individual |
| 5 | TC-VN-005 – Review and Approve Verification Outcomes | RM/CBA | Individual |
| 6 | TC-VN-006 – Complete the Pre-Onboarding Checklist | RM/CBA | Individual |
```

### Per Test Case Structure

```
# TC-VN-XXX – [Name]

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-VN-XXX |
| Created By | Yohannes Libelo |
| Category | [category] |
| Creation Date | [today's date] |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |

## Requirements Covered

[Numbered list of what this test verifies, including the precondition as the last item]

## Test Purpose

[One paragraph describing what this test confirms end-to-end]

## Test Steps

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| N | [action] | [what the system should do] | TBD |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| [what to check] | [what counts as a pass] |
```

**Rules:**
- Do NOT copy from any existing file — observe the live app only
- Every field name, button label, tab name, and status value must come from a `browser_snapshot`
- "Actual Results" column always contains **TBD** — never left blank
- Use exact wording from the UI — do not paraphrase labels
- There is NO "What the System Shows" section — observations are incorporated directly into Requirements Covered, Test Steps, and Pass / Fail Criteria
- Test steps column headers are: **# | Test Steps | Expected Results | Actual Results** (not "Test Step / Expected Result / Actual Result")

---

## Human Intervention Points

Only two points in the entire flow require human input — pause and wait at each:

1. **OTP (Step 1):** After clicking **Request OTP**, stop and ask the user for the OTP code received by email. Do not continue until it is provided.
2. **Consent (Step 4):** If testing Method A (email OTP consent), the applicant must click the consent link and enter the OTP themselves. For UAT purposes, use **Method B (manual upload)** via the Inbox to avoid this dependency and keep the flow automated.

All other steps must be completed by the agent without pausing.

---

## Known UI Behaviours (Do Not Skip)

These were discovered during live end-to-end testing and must be followed to avoid errors:

### Opportunity Form (Step 3)
- **Always click Edit before filling any fields** — the Opportunity detail page is read-only by default.
- **All three tabs (Client Info, Loan Info, Farms) must be filled** before clicking **+ Initiate Loan Application**. Clicking it with any tab incomplete shows the error: `"Cannot initiate workflow Please Fill in all required fields on the Client Info and Loan Info Tabs"`.
- **Fill all Client Info fields, not just the required ones** — some fields are not auto-populated from the lead (e.g. Country Of Residence, Citizenship, Client Title, Province). Fill every visible field on the Client Info tab even if it appears optional, before moving to Loan Info or Farms.
- **Marital Status is required** on the Client Info tab — do not leave it blank and always select Single
- **Products field uses an entity picker** — click the field to open the picker dialog, then **double-click** the desired row to select it.
- **Sources Of Income is a dropdown** — after making a selection, **press Escape to close the dropdown** before clicking the + Add button in the Loan Purpose table. Failing to close it causes a timeout error as the dropdown overlay blocks pointer events.
- **Loan Purpose sub-dialog** ("Add Loan Purpose(s)") requires: Purpose (dropdown), Purpose Description (text), Amount (number). Save the dialog before proceeding.
- **Farm sub-dialog** ("Create a Farm") requires: Farm Name (text). Save the dialog before proceeding.
- After saving all tabs, click **Save** on the Opportunity before clicking **+ Initiate Loan Application**.

### Verification Outcomes (Step 5)
- The review dialog has **exactly 3 tabs**: **Overview**, **ID Verification**, **KYC Verification**. There is **no separate Compliance tab** — compliance status is shown as text on the Overview tab ("Compliance Verification: Completed").
- On the **ID Verification tab**: set **Review Decision** to **Approve**, then click **Submit** to record the decision.
- On the **KYC Verification tab**: set **Kyc Verification First Name Review Decision** to **Approve**. There is **no Submit button** on this tab — after selecting Approve, click **Close** to dismiss the dialog.
- After closing the dialog, click **Finalise Verification Outcomes** on the task page to advance the workflow.

### Pre-Onboarding Checklist (Step 6)
- This task **only appears in the Inbox after Step 5 is fully completed** (i.e. after clicking Finalise Verification Outcomes). If it is not in the Inbox, complete Step 5 first rather than skipping.
- Ticking **"Does this operation require Water Use Rights?"** dynamically reveals a sub-question: **"Support with applying for water rights required?"**.
- After clicking **Submit**, the page navigates automatically to the Opportunity details page. The Opportunity status changes to **Complete** and a **Pre-Onboarding Checklist** tab appears on the Opportunity record.

---

## Instructions

### Step 0 — Login
1. Navigate to `https://landbankcrm-adminportal-qa.shesha.app/`
2. Take a `browser_snapshot` to check the current page state
3. If already on the dashboard or a CRM page (sidebar visible), click the user avatar or profile menu and **log out** first — then log in fresh
4. On the login page, enter username `fatima.abrahams@landbank.co.za` and password `123qwe`, then click **Sign In**
5. Confirm the dashboard or sidebar is visible before proceeding — do not continue if login fails

---

### Step 1 — Observe & Input: Create Lead with OTP (TC-V3-001)
*(Skip if argument is set and does not include `lead`)*

1. **Navigate:** Go to `/dynamic/LandBank.Crm/LBLead-table` and click **+ New Lead**.

2. **Initial Snapshot:** Take a `browser_snapshot` of the **Add New Lead** modal before entering any data.

3. **Initial Selections:**
   - Set **Lead Channel** to `Landbank Branch` — take a `browser_snapshot`
   - Set **Client Type** to `Individual (Individual)` — take a `browser_snapshot`

4. **Dynamic UI Observation:** Record the exact fields now visible. Confirm these labels are present:
   - **Mobile Number**, **Email Address**, **ID Number**, **Upload Consent?**, **Request OTP**

5. **OTP Pre-Submission Data Entry:**
   - Populate **Mobile Number** with a valid SA mobile number (e.g. 0712345678)
   - Populate **Email Address** with the test email address
   - Populate **ID Number** with a valid SA ID number
   - Take a `browser_snapshot` before clicking **Request OTP**

6. **Request OTP:**
   - Click **Request OTP**
   - Take a `browser_snapshot`
   - Confirm an **OTP** input field and **Submit OTP** button appear

7. **⏸ HUMAN INTERVENTION — OTP Required:**
   - Stop here and ask the user: *"Please provide the OTP received by email."*
   - Do not continue until the OTP is provided
   - Enter the OTP into the **OTP** field and click **Submit OTP**
   - Take a `browser_snapshot`

8. **Post-OTP Dynamic UI Observation:**
   - Record all newly revealed fields. Confirm these are visible:
     - **Title**, **First Name**, **Last Name**, **Province**, **Preferred Communication**, **Description**

9. **Complete Remaining Fields:**
   - Select a **Title**, enter **First Name** and **Last Name**
   - Select **Province** and **Preferred Communication**
   - Optionally enter a **Description**
   - Take a `browser_snapshot` before saving

10. **Save Lead:**
    - Click **Save**
    - Record any success notification text exactly as displayed
    - Confirm the lead appears in the Leads table

11. **Open Lead Record:**
    - Click the lead row to open the lead detail page
    - Take a `browser_snapshot`
    - Confirm the **Initiate Pre-Screening** button is visible

12. **Document:** Write TC-V3-001 using only labels and values observed in `browser_snapshot` output.

---

### Step 2 — Observe & Input: Risk Pre-Screening & Conversion (TC-V3-002)
*(Skip if argument is set and does not include `prescreening`)*

1. **Initiate:** On the lead detail page, click **Initiate Pre-Screening**.
2. **Snapshot:** Take a `browser_snapshot` of the questionnaire. Record all 7 question labels exactly.
3. **Confirm Submit is disabled** before any answers are selected.
4. **Input (Pass Scenario):**
   - Select `No` for "Is the client blacklisted?" and "Is the client currently under debt review?"
   - Select `Yes` for all other 5 questions
5. **Confirmation:** Tick the confirmation checkbox — confirm the Submit button becomes enabled.
6. **Submit:** Click **Submit**.
7. **Post-Conversion Snapshot:** Take a `browser_snapshot` of the lead detail page.
   - Record the **Status** badge value (e.g. `CONVERTED`)
   - Record the **Assessment** value (e.g. `PASSED`)
   - Record the link labels for **Converted To Opportunity** and **Converted To Account**
8. **Transition:** Click the **Converted To Opportunity** link to open the Opportunity record.
9. **Document:** Write TC-V3-002.

---

### Step 3 — Observe & Input: Opportunity + Initiate Loan Application (TC-V3-003)
*(Skip if argument is set and does not include `opportunity`)*

1. **Navigate:** Go to `/dynamic/LandBank.Crm/LBOpportunity-table` and open any Opportunity in **Draft** status.
2. **Header Snapshot:** Take a `browser_snapshot` — record the header fields (Opportunity Owner, Application Type, Amount, status label) and all button labels exactly.

3. **Trigger the validation error first:**
   - Click **+ Initiate Loan Application** without editing anything
   - Take a `browser_snapshot`
   - Record the exact error message shown

4. **Click Edit** to enter edit mode — take a `browser_snapshot` of the tab list.

5. **Client Info tab:**
   - Take a `browser_snapshot` — record every field label
   - Fill in all required fields. **Marital Status is required** — set it (e.g. `Single`)
   - Take a `browser_snapshot` when complete

6. **Loan Info tab:**
   - Click the **Loan Info** tab — take a `browser_snapshot`
   - Record every field label
   - Select a **Product** using the entity picker: click the field, wait for the picker dialog to open, then **double-click** the desired product row to select it
   - Fill in **Application Details**, **Requested Amount**, **Existing Relationship with Bank**
   - Select **Sources Of Income** from the dropdown — then **press Escape to close the dropdown** before proceeding
   - Click the **+ Add** button in the Loan Purpose table
   - Take a `browser_snapshot` of the "Add Loan Purpose(s)" dialog — record the field labels (Purpose, Purpose Description, Amount)
   - Fill in the dialog fields and save
   - Take a `browser_snapshot` when Loan Info is complete

7. **Farms tab:**
   - Click the **Farms** tab — take a `browser_snapshot`
   - Click **+ Add** — take a `browser_snapshot` of the "Create a Farm" dialog
   - Record the field labels (Farm Name is required)
   - Enter a Farm Name and save the dialog

8. **Save:** Click **Save** on the Opportunity — confirm the save is successful.

9. **Initiate Loan Application:**
   - Click **+ Initiate Loan Application**
   - Take a `browser_snapshot`
   - Record the new Opportunity status (e.g. `VERIFICATION IN PROGRESS`)

10. **Document:** Write TC-V3-003.

---

### Step 4 — Observe & Input: Consent (TC-V3-004)
*(Skip if argument is set and does not include `consent`)*

> Use **Method B (Manual Upload)** via the Inbox — this avoids needing the applicant's email for the OTP consent link and keeps the flow fully within the agent's control.

1. **Navigate:** Go to `/dynamic/Shesha.Workflow/workflows-inbox`.
2. **Snapshot:** Take a `browser_snapshot` — record the task label and status for any **Upload Individual Consent** task.
3. **Open the task:** Click the search icon on the consent task row.
4. **Snapshot:** Take a `browser_snapshot` — record the section name, upload field label, and confirmation checkbox label exactly.
5. **Upload:** Attach a test document to the **Upload Signed Consent Document** field.
6. **Confirm:** Tick the confirmation checkbox (e.g. "I confirm that the manual consent is intentional").
7. **Submit:** Click **Submit**.
8. **Post-submission:** Take a `browser_snapshot` — record any status change or notification.
9. **Document:** Write TC-V3-004.

---

### Step 5 — Observe & Complete: Verification Outcomes (TC-V3-005)
*(Skip if argument is set and does not include `verification`)*

> **Important:** This step must be fully completed (including clicking **Finalise Verification Outcomes**) to generate the Pre-Onboarding Checklist task needed for Step 6.

1. **Navigate:** Go to `/dynamic/Shesha.Workflow/workflows-inbox`.
2. **Find** the task labelled **"Confirm verification outcomes"** — take a `browser_snapshot`. Record the task status.
3. **Open the task** — take a `browser_snapshot`. Record the section name and button label next to the applicant row.

4. **Open the Review dialog:**
   - Click the **Awaiting Review** button
   - Take a `browser_snapshot`
   - Record the **exact tab names** in the dialog (do not assume — record only what is visible)

5. **Overview tab:**
   - Click the **Overview** tab — take a `browser_snapshot`
   - Record all field labels and any alert text exactly

6. **ID Verification tab:**
   - Click the **ID Verification** tab — take a `browser_snapshot`
   - Record all field labels in the Review Decisions section
   - Set **Review Decision** to **Approve**
   - Click **Submit** to record the decision
   - Take a `browser_snapshot` after submitting

7. **KYC Verification tab:**
   - Click the **KYC Verification** tab — take a `browser_snapshot`
   - Record the exact field label for the review dropdown (e.g. "Kyc Verification First Name Review Decision")
   - Set the dropdown to **Approve**
   - **Note:** There is no Submit button on this tab — after selecting Approve, click **Close** to dismiss the dialog

8. **Finalise:**
   - Take a `browser_snapshot` of the task page
   - Record the button labels visible (e.g. "Finalise Verification Outcomes", "Flag As High Risk")
   - Click **Finalise Verification Outcomes**
   - Take a `browser_snapshot` — record the new page/task that loads

9. **Document:** Write TC-V3-005.

---

### Step 6 — Observe & Complete: Pre-Onboarding Checklist (TC-V3-006)
*(Skip if argument is set and does not include `onboarding`)*

> **Important:** This task only appears in the Inbox **after Step 5 (Finalise Verification Outcomes) is completed**. If it is not visible, go back and complete Step 5 first.

1. **Navigate:** Go to `/dynamic/Shesha.Workflow/workflows-inbox`.
2. **Find** the task labelled **"Complete Onboarding Checklist"** — take a `browser_snapshot`.
3. **Open the task** — take a `browser_snapshot` of the full Pre-Onboarding Questions section.

4. **Observe the dropdown:**
   - Click the **Years Of Farming Experience** dropdown
   - Take a `browser_snapshot`
   - Record all available options exactly

5. **Observe checkbox questions:**
   - Take a `browser_snapshot` of all checkbox questions — record every label in order

6. **Test conditional sub-question:**
   - Tick **"Does this operation require Water Use Rights?"**
   - Take a `browser_snapshot`
   - Record any sub-question that appears dynamically

7. **Complete the form:**
   - Select a value from **Years Of Farming Experience**
   - Tick all remaining checkbox questions

8. **Submit:**
   - Click **Submit**
   - Take a `browser_snapshot` immediately after clicking
   - Record the success notification text exactly as shown (if visible before redirect)
   - Record the page/status the system navigates to after submission

9. **Post-submission observation:**
   - Take a `browser_snapshot` of the Opportunity record
   - Record the new Opportunity status
   - Record any new tabs that appear on the Opportunity record

10. **Document:** Write TC-V3-006.

---

## Final Step — Write the Document

After completing all observations and workflow steps:

1. Compile all test cases into a single document using the format defined above
2. Open with the header block (Module, Prepared by, Date, Version, Target Environment, Credentials) and the Journey Overview table
3. Each test case must include: Test Case Information table → Requirements Covered → Test Purpose paragraph → Test Steps table → Pass / Fail Criteria table
4. Use **only** field names, button labels, and status values observed from `browser_snapshot` results — never guess or paraphrase
5. Every row in the "Actual Results" column must contain **TBD**
6. Determine the next version number by checking which files already exist in `.claude/` and incrementing accordingly
7. Save the document to `.claude/UAT-INDIVIDUAL-APPLICATION-TEST-CASES-V[N].md`
8. Report to the user:
   - How many test cases were generated
   - The output file path
   - Which steps were fully completed end-to-end vs. observation-only
   - Any screens that could not be observed and why
