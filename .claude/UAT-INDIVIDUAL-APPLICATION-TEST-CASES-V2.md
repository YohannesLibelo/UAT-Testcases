# LandBank CRM – UAT Test Cases: Individual Loan Application Journey (V2)

> **Module:** CRM – Individual Loan Application (End-to-End)
> **Prepared by:** Claude (MCP Browser Observation)
> **Date:** 26/03/2026
> **Version:** v02
> **Target Environment:** LandBank CRM Admin Portal – `landbankcrm-adminportal-landbankcrmdev.shesha.app`
> **Credentials:** RM/CBA user account (e.g. fatima.abrahams@landbank.co.za)

---

## Journey Overview

| Step | Test Case ID | Description | Applies To |
|---|---|---|---|
| 1 | TC-V2-001 | Create a New Lead | Individual & Entity |
| 2 | TC-V2-002 | Run Pre-Screening Assessment on Lead | Individual & Entity |
| 3 | TC-V2-003 | Capture Opportunity Details and Initiate Loan Application (Individual) | Individual only |
| 4 | TC-V2-004 | Collect Applicant Consent via Email OTP | Individual only |
| 5 | TC-V2-005 | Review and Finalise Verification Outcomes | Individual & Entity |
| 6 | TC-V2-006 | Complete the Pre-Onboarding Checklist | Individual & Entity |

---

# TC-V2-001 – Create a New Lead

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-V2-001 |
| Observed By | MCP Browser Exploration |
| Category | Lead Management |
| Date | 26/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |
| Entry Point | Main menu → **Leads** → **New Lead** button |

## What the System Shows

On clicking **New Lead**, a modal dialog titled **"Add New Lead"** opens containing the following fields:

**Required fields (marked \*):**
- Lead Owner (entity picker, defaults to logged-in user)
- Lead Channel (dropdown)
- Title (dropdown)
- First Name (text input)
- Last Name (text input)
- Province (dropdown)
- Preferred Communication (dropdown)
- Client Type (dropdown — Individual or Entity/Close Corporation)
- Mobile Number (text input)
- Email Address (text input)

**Optional fields:**
- Description (text input)

**Actions:** Cancel | Save

## Requirements Covered

1. Verify the RM/CBA can access the **New Lead** button from the Leads list.
2. Verify the Add New Lead modal opens with all required fields.
3. Verify the system saves the lead and it appears in the **All Leads** list.
4. Verify the new lead shows **Lead Status = New** and **Pre-Screening Outcome = (empty)** on creation.
5. Verify the Leads list displays columns: Date Created, Client Type, First Name, Last Name, Lead Status, Pre-Screening Outcome, Email Address, Mobile Number, Province, Lead Source.

## Test Steps

| # | Test Step | Expected Result | Actual Result |
|---|---|---|---|
| 1 | Log in as RM/CBA and click **Leads** in the main sidebar menu. | The All Leads list opens showing existing records with columns: Date Created, Client Type, First Name, Last Name, Lead Status, Pre-Screening Outcome, Email Address, Mobile Number, Province, Lead Source. | |
| 2 | Click the **New Lead** button (top right of the list). | The **Add New Lead** modal dialog opens. All required fields are present and marked with *. | |
| 3 | In the **Lead Owner** field, confirm the logged-in user is pre-populated. | Lead Owner defaults to the currently logged-in RM/CBA. | |
| 4 | Select a value from the **Lead Channel** dropdown. | The selected channel is captured. | |
| 5 | Select a value from the **Title** dropdown. | Title is captured. | |
| 6 | Enter the applicant's **First Name**. | First name is captured. | |
| 7 | Enter the applicant's **Last Name**. | Last name is captured. | |
| 8 | Select a value from the **Province** dropdown. | Province is captured. | |
| 9 | Select a value from the **Preferred Communication** dropdown. | Preferred Communication is captured. | |
| 10 | Select a value from the **Client Type** dropdown. | Client Type is set to Individual. | |
| 11 | Enter the applicant's **Mobile Number**. | Mobile number is captured. | |
| 12 | Enter the applicant's **Email Address**. | Email address is captured. | |
| 13 | Click **Save**. | The modal closes. No error messages are shown. | |
| 14 | Locate the new record in the **All Leads** list. | A new lead record for the applicant is visible. **Lead Status = New**. **Pre-Screening Outcome** column is empty. | |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| New Lead button accessible | Button visible and clickable on the Leads list page |
| Modal opens with all fields | All required fields present and marked with * |
| Lead saved successfully | No error on Save; modal closes cleanly |
| Record appears in list | New lead visible in All Leads list |
| Initial status correct | Lead Status = New; Pre-Screening Outcome = empty |

---

# TC-V2-002 – Run Pre-Screening Assessment on Lead

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-V2-002 |
| Observed By | MCP Browser Exploration |
| Category | Pre-Screening |
| Date | 26/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |
| Entry Point | Leads list → open lead record → **Initiate Pre-Screening** |

## What the System Shows

The **Lead detail page** header (Application Summary) shows:
- **Status** | **Assessment** | **Lead Owner** | **Province** | **Region**

Tabs on the lead detail page: Details | Tasks | Notes

The pre-screening questionnaire presents **7 Yes/No questions** with a confirmation checkbox and Submit button.

**The 7 questions observed in the system:**
- Q1: Is the applicant a South African citizen?
- Q2: Is the farming land located in South Africa?
- Q3: Do the intended farming activities fall within the Land Bank mandate?
- Q4: Is the client blacklisted?
- Q5: Is the client currently under debt review?
- Q6: Is the client's current Country of Residence South Africa?
- Q7: Does the client currently have access to suitable land for farming activities?

## Requirements Covered

1. Verify the Lead detail page Application Summary header shows Status, Assessment, Lead Owner, Province, and Region.
2. Verify initial lead state shows Status = **New** and Assessment = **(empty)** before pre-screening.
3. Verify the pre-screening questionnaire presents exactly 7 Yes/No questions.
4. Verify a disqualifying answer immediately triggers a banner notification with the specific reason.
5. Verify a failed pre-screening sets Status = **Disqualified** and Assessment = **Failed** and does not create an Opportunity.
6. Verify the Submit button requires the confirmation checkbox to be ticked before submission is possible.
7. Verify a passing assessment triggers "Pre-assessment passed!" and "Opportunity created!" notifications.
8. Verify a passed assessment sets Status = **Converted** and Assessment = **Passed**.
9. Verify the auto-created Opportunity appears in the Opportunities list with Application Type = **Personal** and status = **Draft**.

---

### Scenario A – Disqualifying Answer (Assessment Fails)

| # | Test Step | Expected Result | Actual Result |
|---|---|---|---|
| A1 | Open a lead record with Status = New from the Leads list. | Lead detail page opens. Application Summary header shows: **Status = New**, **Assessment = (empty)**, Lead Owner, Province, and Region all populated. | |
| A2 | Click **Initiate Pre-Screening**. | The Pre-Screening Questionnaire dialog opens with 7 Yes/No questions. | |
| A3 | Answer Q1 – select **Yes**. | Q1 answer recorded. | |
| A4 | Answer Q2 – select **Yes**. | Q2 answer recorded. | |
| A5 | Answer Q3 – select **Yes**. | Q3 answer recorded. | |
| A6 | Answer Q4 "Is the client blacklisted?" – select **Yes** (disqualifying). | A banner notification immediately appears identifying the disqualification reason: **"Client is blacklisted."** | |
| A7 | Tick the confirmation checkbox and click **Submit**. | Questionnaire closes. Notification: **"Pre-assessment failed: Client is blacklisted."** No Opportunity is created. | |
| A8 | Check the Application Summary header on the Lead record. | Header updates to: **Status = Disqualified**, **Assessment = Failed**. | |
| A9 | Navigate to **Opportunities** and search for the applicant. | No Opportunity record exists for this applicant. | |

---

### Scenario B – All Questions Pass (Assessment Passes)

| # | Test Step | Expected Result | Actual Result |
|---|---|---|---|
| B1 | Open a lead record with Status = New from the Leads list. | Lead detail page opens. Application Summary header shows: **Status = New**, **Assessment = (empty)**, Lead Owner, Province, and Region all populated. | |
| B2 | Click **Initiate Pre-Screening**. | Pre-Screening Questionnaire dialog opens with 7 Yes/No questions. | |
| B3 | Answer Q1 – select **Yes**. | Q1 recorded. | |
| B4 | Answer Q2 – select **Yes**. | Q2 recorded. | |
| B5 | Answer Q3 – select **Yes**. | Q3 recorded. | |
| B6 | Answer Q4 "Is the client blacklisted?" – select **No**. | Q4 recorded. No disqualification banner appears. | |
| B7 | Answer Q5 "Is the client currently under debt review?" – select **No**. | Q5 recorded. | |
| B8 | Answer Q6 – select **Yes**. | Q6 recorded. | |
| B9 | Answer Q7 – select **Yes**. | Q7 recorded. | |
| B10 | Attempt to click **Submit** without ticking the confirmation checkbox. | Submit button remains **disabled**. Form cannot be submitted. | |
| B11 | Tick the confirmation checkbox **"I confirm the selected criteria are correct"**. | Submit button becomes active/enabled. | |
| B12 | Click **Submit**. | Two notifications appear: **"Pre-assessment passed!"** and **"Opportunity created!"** | |
| B13 | Check the Application Summary header on the Lead record. | Header updates to: **Status = Converted**, **Assessment = Passed**. | |
| B14 | Navigate to **Opportunities** from the main menu. | An Opportunity record for the applicant is visible. Application Type = **Personal**. Status flag = **Draft**. | |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Application Summary header present | Status, Assessment, Lead Owner, Province, Region all displayed on Lead detail page |
| Initial state correct | Status = New; Assessment = empty before pre-screening |
| 7 questions shown | Questionnaire presents exactly 7 Yes/No questions |
| Disqualification banner shown | Immediate banner with specific reason on disqualifying answer |
| Failed assessment outcome | Status = Disqualified; Assessment = Failed; no Opportunity created |
| Submit gated by confirmation checkbox | Submit disabled until checkbox ticked |
| Passing notifications shown | "Pre-assessment passed!" and "Opportunity created!" both displayed |
| Passed assessment outcome | Status = Converted; Assessment = Passed |
| Opportunity auto-created | Opportunity visible in list; Application Type = Personal; status = Draft |

---

# TC-V2-003 – Capture Opportunity Details and Initiate Loan Application (Individual)

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-V2-003 |
| Observed By | MCP Browser Exploration |
| Category | Loan Application |
| Date | 26/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |
| Precondition | TC-V2-002 Scenario B completed. Opportunity exists with status Draft. |

## What the System Shows

**Opportunity detail page header shows:**
- Applicant name | Status | Opportunity Owner | Application Type | Account | Amount
- Buttons: **+ Initiate Loan Application** | **Edit** | **Audit Log**
- Tabs: **Loan Application Details** | Tasks | Notes

**Client Info tab fields (observed):**
- Client ID Number, Title, Client Name, Client Surname
- Email Address, Mobile Number, Preferred Communication
- Country of Residence, Citizenship, Country of Origin
- Client Classification, Province, Provincial Office, Marital Status
- Main Applicant Consent table (Status, Applicant First Name, Applicant Last Name, Form of Approval, Date Signed)

**Loan Info tab fields (observed):**
- Products (entity picker – double-click to open product selector)
- Business Summary (text)
- Requested Amount
- Existing Relationship with Bank (dropdown)
- Sources of Income (entity picker)
- Loan Purpose (table with inline + button to add purposes)

**Farms tab:** Farm details (farm name, size, location, province, etc.)

**Initiation blocker observed in live testing:**
System shows "Cannot initiate workflow – Please Fill in all required fields" if Products, Business Summary, Existing Relationship with Bank, or Sources of Income are missing.

## Requirements Covered

1. Verify the Opportunity detail page shows the auto-generated Application Number (format: LA-YYYY/NNNN).
2. Verify the system blocks initiation when required fields are missing, showing a specific error.
3. Verify the RM/CBA can capture all required Client Info fields.
4. Verify the RM/CBA can select a Product using the entity picker in the Loan Info tab.
5. Verify the RM/CBA can add a Loan Purpose using the inline + button in the Loan Purpose table.
6. Verify the RM/CBA can add a Farm record in the Farms tab.
7. Verify clicking **+ Initiate Loan Application** successfully initiates the workflow when all required data is present.
8. Verify the **+ Initiate Loan Application** button is no longer available after successful initiation.

## Test Steps

| # | Test Step | Expected Result | Actual Result |
|---|---|---|---|
| 1 | Open the Opportunity record from the Opportunities list. | Opportunity detail page opens. Status = **Draft**. An Application Number (LA-YYYY/NNNN) is visible in the header or page. Buttons visible: **+ Initiate Loan Application**, **Edit**, **Audit Log**. | |
| 2 | Click **+ Initiate Loan Application** without entering any details. | System shows error: **"Cannot initiate workflow – Please Fill in all required fields"**. Status remains Draft. | |
| 3 | Click **Edit** to enter edit mode. | All sections become editable. | |
| 4 | On the **Client Info** tab, enter the applicant's **Client ID Number**. | ID number is captured in the Client ID Number field. | |
| 5 | Select **Title**, confirm **First Name**, **Last Name**, **Email Address**, **Mobile Number**. | All fields captured correctly. | |
| 6 | Set **Preferred Communication**, **Country of Residence**, **Citizenship**, **Country of Origin**, **Marital Status**. | All fields set correctly. | |
| 7 | Set **Province** and confirm **Provincial Office** populates. | Province set. Provincial Office field populates based on Province selection. | |
| 8 | Navigate to the **Loan Info** tab. | Loan Info tab opens with all fields editable. | |
| 9 | Select a **Product** using the entity picker (double-click to open picker, select product). | Product is selected and shown in the Products field. | |
| 10 | Enter a **Business Summary**. | Business summary captured. | |
| 11 | Enter the **Requested Amount**. | Amount of R 500,000 captured. | |
| 12 | Set **Existing Relationship with Bank**. | Value captured. | |
| 13 | Add a **Source of Income** using the entity picker. | Source of income added. | |
| 14 | Add a **Loan Purpose** using the inline **+** (plus-circle) button inside the Loan Purpose table row. | Loan Purpose entry is added to the table. | |
| 15 | Navigate to the **Farms** tab and click **Add a Farm**. | Farm capture form opens. | |
| 16 | Fill in all required farm fields and save the farm record. | Farm record saved and visible in the farms list. | |
| 17 | Click **Save** to save all Opportunity changes. | All changes saved. Success notification displayed. | |
| 18 | Click **+ Initiate Loan Application**. | System initiates the workflow. Success notification shown. Opportunity status changes from **Draft** to next workflow stage. | |
| 19 | Observe the **+ Initiate Loan Application** button. | The button is no longer active or visible on the page, confirming the workflow has been initiated. | |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Application number visible | LA-YYYY/NNNN format shown on Opportunity page |
| Initiation blocked without data | Error shown when required fields are missing |
| Client Info saved | All fields including ID Number saved without error |
| Product selectable via entity picker | Product captured after double-click entity picker interaction |
| Loan Purpose added via inline + | Loan Purpose entry appears in table |
| Farm added | Farm record visible after saving |
| Workflow initiated | Status changes from Draft; success notification shown |
| Initiate button disappears | Button no longer available after successful initiation |

---

# TC-V2-004 – Collect Applicant Consent via Email OTP

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-V2-004 |
| Observed By | MCP Browser Exploration + Live Run |
| Category | Consent |
| Date | 26/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | Applicant (Method A) / RM/CBA (Method B) |
| Precondition | TC-V2-003 completed. Loan application initiated. Status = **Upload Individual Consent: In Progress**. |

## What the System Shows

**Method A – Electronic Consent (self-service by applicant):**
- Applicant receives email from notifications@smartgov.co.za
- Subject: "Action Required: Provide Consent to Process Your Loan Application – Ref LA-YYYY/NNNN"
- Email contains a secure consent link, deadline (1 day), and contact details (support@landbank.co.za / 012 312 3500)
- Consent page header: "LAND AND AGRICULTURAL DEVELOPMENT BANK OF SOUTH AFRICA" / "CONSENT FORM FOR THIRD-PARTY VERIFICATION CHECKS"
- Consent page pre-fills: First Name, Last Name, ID Number, Email Address, Phone Number, Requested Amount

**Consent page sections observed:**
- Consent Declaration (8 verification checks listed)
- Terms and Conditions (6 terms)
- Electronic Signature Confirmation Statement (5 acknowledgement points)
- OTP Signature section with **Request OTP** button

**OTP email:** From notifications@smartgov.co.za, Subject: "One-Time-Pin", Body: "Your One-Time-Pin is XXXXXX"

**After successful OTP submission:**
- Confirmation dialog: Title "Submit Consent", message "By submitting this consent, you agree to all the terms and conditions outlined above. This action cannot be undone." Buttons: **Review Again** | **Submit**
- Success page: Green banner **"Consent provided successfully"**, message: "Thank you for providing consent. Your application is under review." Instruction: "You can now close this window."

**Method B – Manual Upload (RM/CBA):**
- Inbox task with status **Upload Individual Consent: In Progress**
- Section: **Main Applicant Consent Approval** with **Upload Signed Consent Document** upload field
- Confirmation checkbox: **"I confirm that the Manual is intentional"**

**Opportunity page – Main Applicant Consent table columns:**
Status | Applicant First Name | Applicant Last Name | Form of Approval | Date Signed

## Requirements Covered

1. Verify consent email is received with correct applicant name, loan reference, secure link, deadline, and contact details.
2. Verify the consent page pre-fills all applicant details from the application record.
3. Verify the consent page displays the Consent Declaration (8 checks), Terms and Conditions (6 terms), and Electronic Signature Confirmation Statement (5 points).
4. Verify the OTP is sent to the applicant's registered email and accepted on the consent page.
5. Verify the **Review Again** option allows the applicant to return to the consent form before final submission.
6. Verify successful consent shows the "Consent provided successfully" success page.
7. Verify the Main Applicant Consent table on the Opportunity page updates to Status = **Completed** after consent is given.
8. Verify Method B allows RM/CBA to upload a manually signed document from the Inbox.
9. Verify both methods advance the application status to **Confirm Verification Outcomes: In Progress**.

---

### Method A – Electronic Consent via Email OTP

| # | Test Step | Expected Result | Actual Result |
|---|---|---|---|
| A1 | Open the applicant's email inbox after the loan application is initiated. | Email from notifications@smartgov.co.za with subject: "Action Required: Provide Consent to Process Your Loan Application – Ref LA-YYYY/NNNN" is present. | |
| A2 | Open the email and verify applicant name, loan reference, and consent link. | Email is addressed to the correct applicant. Loan reference number is correct. A secure consent link is included. | |
| A3 | Verify the email shows deadline and contact details. | Deadline of 1 day is stated. support@landbank.co.za and 012 312 3500 are shown. | |
| A4 | Click the secure consent link. | The consent page opens without requiring login. Page headed: "LAND AND AGRICULTURAL DEVELOPMENT BANK OF SOUTH AFRICA – CONSENT FORM FOR THIRD-PARTY VERIFICATION CHECKS". | |
| A5 | Verify applicant details are pre-filled on the consent page. | First Name, Last Name, ID Number, Email Address, Phone Number, and Requested Amount all pre-filled from the application. | |
| A6 | Verify the **Consent Declaration** section lists 8 verification checks. | All 8 checks listed: Credit Bureau Check, Identity Verification (DHA), Criminal Record Check (SAPS), Employment and Income Verification, PEP Screening (FICA), Company Registration Verification (CIPC), Property and Title Deed Verification (Deeds Office), AML and Sanctions Screening. | |
| A7 | Verify the **Terms and Conditions** section shows 6 terms. | Six terms present covering consent duration, data use, legal obligations, right of access, consequence of refusal, and consent expiry. | |
| A8 | Verify the **Electronic Signature Confirmation Statement** shows 5 acknowledgement points. | Five points present confirming the applicant has read, understood, and agrees to the terms electronically. | |
| A9 | Click **Request OTP** in the OTP Signature section. | Green confirmation message: "The one-time-password (OTP) has been sent to your registered email inbox. Enter the code to proceed." | |
| A10 | Open the applicant's inbox and locate the OTP email. | Email from notifications@smartgov.co.za with subject "One-Time-Pin" arrives. Body contains: "Your One-Time-Pin is XXXXXX" (6-digit code). | |
| A11 | Enter the 6-digit OTP on the consent page and click **Submit OTP and Sign Consent**. | A confirmation dialog appears: Title "Submit Consent", message "By submitting this consent, you agree to all the terms and conditions outlined above. This action cannot be undone." Buttons: **Review Again** and **Submit**. | |
| A12 | Click **Review Again**. | Dialog closes. Consent page remains visible for re-review. | |
| A13 | Click **Submit OTP and Sign Consent** again, then click **Submit** in the dialog. | Success page shows green banner **"Consent provided successfully"**, message "Thank you for providing consent. Your application is under review." and "You can now close this window." | |
| A14 | As RM/CBA, navigate to the Opportunity record and check the **Main Applicant Consent** table. | Row shows: **Status = Completed**, Applicant First Name, Applicant Last Name, Form of Approval = **Electronic**, Date Signed populated. | |

---

### Method B – Manual Consent Document Upload (RM/CBA)

| # | Test Step | Expected Result | Actual Result |
|---|---|---|---|
| B1 | Log in as RM/CBA and open **Inbox** from the sidebar. | Inbox opens. Task for the applicant is listed with status **Upload Individual Consent: In Progress**. | |
| B2 | Open the task for the applicant (reference LA-YYYY/NNNN). | Task detail opens with the application form and a **Main Applicant Consent Approval** section at the bottom. | |
| B3 | Locate the **Upload Signed Consent Document** upload field and attach the signed document. | Document uploads and is shown in the upload field. | |
| B4 | Tick the confirmation checkbox **"I confirm that the Manual is intentional"**. | Checkbox is ticked. Save and Submit actions become available. | |
| B5 | Click **Save** then **Submit**. | Submission accepted. Application status changes from **Upload Individual Consent: In Progress** to **Confirm Verification Outcomes: In Progress**. | |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Consent email received | Email arrives with correct applicant name, reference, secure link, deadline, and contacts |
| Consent page pre-filled | All applicant details pre-populated on consent page |
| 8 consent checks listed | All 8 verification checks present in Consent Declaration |
| OTP sent and accepted | 6-digit OTP email arrives; OTP accepted on consent page |
| Review Again works | Dialog closes; consent page still visible after clicking Review Again |
| Consent confirmed | "Consent provided successfully" green banner shown |
| Consent table updated | Status = Completed; Form of Approval = Electronic; Date Signed populated |
| Manual upload accepted (Method B) | Document attaches; confirmation checkbox required before submission |
| Status advances (both methods) | Application moves to Confirm Verification Outcomes: In Progress |

---

# TC-V2-005 – Review and Finalise Verification Outcomes

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-V2-005 |
| Observed By | MCP Browser Exploration + Live Run |
| Category | Verification Review |
| Date | 26/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |
| Precondition | TC-V2-004 completed. Consent status = Completed. Application status = **Confirm Verification Outcomes: In Progress**. |

## What the System Shows

**Inbox task label:** "Confirm verification outcomes" with reference LA-YYYY/NNNN.

**Within the task:**
- **Awaiting Review** button next to the applicant name row.
- Clicking **Awaiting Review** opens a verification review dialog/card.

**Verification review dialog – 3 tabs observed:**
1. **ID Verification** tab: Verification details, **Review Decision** dropdown (Approve / Reject), **Reason** text field, **Submit** button.
2. **KYC Verification** tab: Verification details, **Review Decision** dropdown (Approve / Reject), optional **Reason** field.
3. **Compliance** tab: **PEP Status** (Passed/Failed), **Sanction Status** (Passed/Failed), **Overall Outcome** (Passed/Failed). Sanctions PDF download link (password-protected).

**Overall Outcome logic:** If either PEP Status or Sanction Status = Failed → Overall Outcome = Failed.

**After both ID Verification and KYC Verification are reviewed:**
- Verification card shows status = **Completed**.
- Button visible: **Finalise Verification Outcomes**.

**After clicking Finalise Verification Outcomes:**
- Application advances to the next stage: **Complete Onboarding Checklist**.

## Requirements Covered

1. Verify the Inbox shows the "Confirm verification outcomes" task with the correct application reference.
2. Verify the **Awaiting Review** button is visible next to the applicant name within the task.
3. Verify the verification review dialog opens with 3 tabs: ID Verification, KYC Verification, Compliance.
4. Verify Review Decision (Approve/Reject) and optional Reason field are available on ID Verification tab.
5. Verify clicking Submit on ID Verification tab records the decision and closes that review.
6. Verify Review Decision is available on KYC Verification tab.
7. Verify the Compliance tab shows PEP Status, Sanction Status, and Overall Outcome.
8. Verify Overall Outcome = Failed when either PEP or Sanction Status = Failed.
9. Verify the Sanctions PDF download requires a password to open.
10. Verify the **Finalise Verification Outcomes** button appears after all verifications are reviewed.
11. Verify clicking **Finalise Verification Outcomes** advances the application to **Complete Onboarding Checklist**.

## Test Steps

| # | Test Step | Expected Result | Actual Result |
|---|---|---|---|
| 1 | Log in as RM/CBA and open **Inbox** from the sidebar. | Inbox opens. Task "Confirm verification outcomes" for the applicant is listed with reference LA-YYYY/NNNN. | |
| 2 | Open the verification task for the applicant. | Task detail opens. An **Awaiting Review** button is visible next to the applicant's name in the verification row. | |
| 3 | Click the **Awaiting Review** button. | The verification review dialog opens showing 3 tabs: **ID Verification**, **KYC Verification**, **Compliance**. | |
| 4 | Open the **ID Verification** tab and review the displayed verification details. | ID Verification details are shown (source, result, etc.). **Review Decision** dropdown and optional **Reason** field are present. | |
| 5 | Set **Review Decision** on ID Verification tab to **Approve**. | Decision is selected. | |
| 6 | Click **Submit** on the ID Verification tab. | ID Verification review is submitted. Dialog or tab advances. | |
| 7 | Open the **KYC Verification** tab and review the details. | KYC Verification details shown. **Review Decision** dropdown present. | |
| 8 | Set **Review Decision** on KYC Verification tab to **Approve**. | Decision is selected. | |
| 9 | Close the KYC Verification dialog/tab. | Review recorded. Verification card shows status = **Completed**. | |
| 10 | Open the **Compliance** tab. | PEP Status, Sanction Status, and Overall Outcome are displayed (each showing Passed or Failed). Sanctions PDF download link is present. | |
| 11 | Verify the **Overall Outcome** logic: note the PEP Status and Sanction Status values and confirm Overall Outcome reflects them correctly. | If both Passed → Overall Outcome = Passed. If either Failed → Overall Outcome = Failed. | |
| 12 | Click the **Sanctions PDF** download link. | A password prompt appears before the PDF can be opened. | |
| 13 | Close the dialog and confirm the **Finalise Verification Outcomes** button is now visible. | Button is visible and enabled after all verifications have been reviewed. | |
| 14 | Click **Finalise Verification Outcomes**. | Application status advances. The task updates or closes. The workflow moves to the **Complete Onboarding Checklist** stage. | |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Task visible in Inbox | "Confirm verification outcomes" task shown with correct reference |
| Awaiting Review button present | Button visible next to applicant name in the task |
| 3-tab dialog opens | ID Verification, KYC Verification, and Compliance tabs all present |
| Review Decision available | Approve/Reject dropdown and Reason field on ID and KYC tabs |
| ID Verification submittable | Submit records decision on ID Verification tab |
| Compliance flags shown | PEP Status, Sanction Status, Overall Outcome all displayed |
| Overall Outcome logic correct | Overall = Failed when either PEP or Sanction fails |
| Sanctions PDF password-protected | Password prompt appears on PDF download |
| Finalise button appears | Button available after verifications reviewed and card = Completed |
| Status advances | Application moves to Complete Onboarding Checklist stage |

---

# TC-V2-006 – Complete the Pre-Onboarding Checklist

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-V2-006 |
| Observed By | MCP Browser Exploration + Live Run |
| Category | Pre-Onboarding |
| Date | 26/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |
| Precondition | TC-V2-005 completed. Application status = **Complete Onboarding Checklist**. |

## What the System Shows

**Inbox task label:** "Complete Onboarding Checklist" with reference LA-YYYY/NNNN.

**Pre-Onboarding Questions section observed in the system:**

- **Years of Farming Experience** — dropdown with options:
  - Up to 2 Years
  - 2 to 4 Years
  - 4 to 6 Years
  - 6 to 10 Years
  - More than 10 Years

- **8 checkbox questions (exact labels observed):**
  1. Does this operation require Water Use Rights?
  2. Business Plan Development Support required?
  3. Is there access to working Equipment and Mechanization?
  4. Does the client have a Valid Tax Clearance certificate?
  5. Does the client have access to established markets?
  6. Formal Financial Records or Statements maintained?
  7. Does the client have an actively engaged Mentor?
  8. Is the client Compliant with all applicable Labor Laws?

> **Note observed:** When "Does this operation require Water Use Rights?" is checked, an additional sub-question appears: **"Support with applying for water rights required?"**

**Actions:** **Submit** button at the bottom of the checklist.

**Success notification observed:** **"Checklist saved successfully."**

## Requirements Covered

1. Verify the Inbox shows the "Complete Onboarding Checklist" task when application status = Complete Onboarding Checklist.
2. Verify the checklist form presents the Years of Farming Experience dropdown with 5 options.
3. Verify the checklist form presents exactly 8 checkbox questions with the correct labels.
4. Verify that checking "Does this operation require Water Use Rights?" reveals a sub-question.
5. Verify the RM/CBA can select a value from the Years of Farming Experience dropdown.
6. Verify all 8 checkboxes can be independently checked.
7. Verify clicking **Submit** produces the success notification "Checklist saved successfully."
8. Verify the application advances to the next stage after submission.

## Test Steps

| # | Test Step | Expected Result | Actual Result |
|---|---|---|---|
| 1 | Log in as RM/CBA and open **Inbox** from the sidebar. | Inbox opens. Task "Complete Onboarding Checklist" is listed for the applicant with reference LA-YYYY/NNNN. | |
| 2 | Open the task for the applicant. | Task detail opens. The **Pre-Onboarding Checklist** form is visible with the Years of Farming Experience dropdown and 8 checkbox questions. | |
| 3 | Click the **Years of Farming Experience** dropdown and verify the available options. | 5 options listed: Up to 2 Years, 2 to 4 Years, 4 to 6 Years, 6 to 10 Years, More than 10 Years. | |
| 4 | Select a value from the **Years of Farming Experience** dropdown. | Selected value is shown in the dropdown field. | |
| 5 | Tick the checkbox for **"Does this operation require Water Use Rights?"**. | Checkbox is checked. A sub-question appears: **"Support with applying for water rights required?"** | |
| 6 | Tick the checkbox for **"Business Plan Development Support required?"**. | Checkbox is checked. | |
| 7 | Tick the checkbox for **"Is there access to working Equipment and Mechanization?"**. | Checkbox is checked. | |
| 8 | Tick the checkbox for **"Does the client have a Valid Tax Clearance certificate?"**. | Checkbox is checked. | |
| 9 | Tick the checkbox for **"Does the client have access to established markets?"**. | Checkbox is checked. | |
| 10 | Tick the checkbox for **"Formal Financial Records or Statements maintained?"**. | Checkbox is checked. | |
| 11 | Tick the checkbox for **"Does the client have an actively engaged Mentor?"**. | Checkbox is checked. | |
| 12 | Tick the checkbox for **"Is the client Compliant with all applicable Labor Laws?"**. | Checkbox is checked. | |
| 13 | Click **Submit**. | Success notification displays: **"Checklist saved successfully."** Application advances to the next workflow stage. The Inbox task is no longer active. | |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Task visible in Inbox | "Complete Onboarding Checklist" task shown with correct reference |
| Years of Farming Experience dropdown | Dropdown present with exactly 5 options |
| 8 checkbox questions present | All 8 checkboxes shown with correct labels as listed above |
| Water Use Rights sub-question | Sub-question "Support with applying for water rights required?" appears when Water Use Rights is checked |
| Dropdown value saved | Selected farming experience value persists |
| All checkboxes independently selectable | Each checkbox can be checked/unchecked independently |
| Success notification shown | "Checklist saved successfully." notification displayed on Submit |
| Application advances | Workflow moves to next stage; task removed from active Inbox |
