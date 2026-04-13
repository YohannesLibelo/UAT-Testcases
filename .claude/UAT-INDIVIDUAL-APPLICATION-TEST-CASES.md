# LandBank CRM – UAT Test Cases: Individual Loan Application Journey

> **Module:** CRM – Individual Loan Application (End-to-End)
> **Prepared by:** Yohannes Libelo
> **Date:** 10/03/2026
> **Version:** v01
> **Target Environment:** LandBank CRM Admin Portal
> **Credentials:** RM/CBA user account with access to Leads, Opportunities, and Inbox

---

## Journey Overview

| Step | Test Case | User | Applies To |
|---|---|---|---|
| 1 | TC-IND-001 – Create a Lead | RM/CBA | Individual & Entity |
| 2 | TC-IND-002 – Convert Lead to Opportunity (Pre-Screening) | RM/CBA | Individual & Entity |
| 3 | TC-IND-003 – Capture Opportunity Details and Initiate Loan Application (Individual) | RM/CBA | Individual only |
| 4 | TC-IND-004 – Capture Opportunity Details and Initiate Loan Application (Entity) | RM/CBA | Entity only |
| 5 | TC-IND-005 – Collect Applicant Consent (Email OTP or Manual Upload) | Applicant / RM/CBA | Individual only |
| 5B | TC-IND-005B – Collect Director Resolutions (Email OTP or Manual Upload) *(Entity only)* | Directors / RM/CBA | Entity only |
| 5C | TC-IND-005C – Collect Entity Applicant Consent (Email OTP or Manual Upload) *(Entity only)* | Signatory / Spouses / RM/CBA | Entity only |
| 6 | TC-IND-006 – Review and Approve Verification Outcomes | RM/CBA | Individual & Entity |
| 7 | TC-IND-007 – Complete the Pre-Onboarding Checklist | RM/CBA | Individual & Entity |

---

# TC-IND-001 – Create a Lead

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-IND-001 |
| Created By | Yohannes Libelo |
| Category | Lead Management |
| Creation Date | 10/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |

## Requirements Covered

1. Verify an RM/CBA can record a new Individual applicant as a Lead in the system.
2. Verify all required personal and contact details can be captured on the Lead record.
3. Verify the system saves the Lead and makes it available for further processing.
4. Precondition: RM/CBA is logged in to the CRM. No existing lead record exists for the applicant.

## Test Purpose

This test confirms that the system allows an RM/CBA to capture a new Individual applicant as a Lead, with all relevant personal and contact details recorded correctly and the record visible in the Leads list for further action.

## Test Steps

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| 1 | Log in as RM/CBA and open the Leads section from the main menu. | The Leads list opens and displays existing lead records. | TBD |
| 2 | Click "New Lead" to open the lead capture form. | The Add New Lead form opens. | TBD |
| 3 | Select the applicant's title from the Title field. Select the appropriate title (e.g. Mr, Ms, Dr). | The selected title is captured. | TBD |
| 4 | Enter the applicant's first name. | First name is captured correctly. | TBD |
| 5 | Enter the applicant's last name. | Last name is captured correctly. | TBD |
| 6 | Enter the applicant's mobile number: the applicant's mobile number. | Mobile number is captured. | TBD |
| 7 | Enter the applicant's email address: **the applicant's registered email address**. | Email address is captured. | TBD |
| 8 | Select Client Type: **Individual**. | Individual is selected as the client type. | TBD |
| 9 | Select Province: **Gauteng**. | Gauteng is selected. | TBD |
| 10 | Select Preferred Communication: **Email**. | Email is selected as the preferred communication channel. | TBD |
| 11 | Select Lead Channel: **Cold Call**. | Cold Call is selected as the lead channel. | TBD |
| 12 | Submit the form by clicking OK. | The form closes without errors. | TBD |
| 13 | Locate the newly created lead record in the Leads list. | A new lead record for the applicant is visible in the Leads list. The Pre-Assessment Outcome column is empty, indicating no assessment has been done yet. | TBD |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Lead record created | Record for the applicant appears in the Leads list |
| All fields saved correctly | Name, mobile, email, client type, province, and lead channel reflect the entered values |
| No pre-assessment status | Pre-Assessment Outcome is empty on the new record |

---

# TC-IND-002 – Convert Lead to Opportunity (Pre-Screening)

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-IND-002 |
| Created By | Yohannes Libelo |
| Category | Pre-Screening |
| Creation Date | 10/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |

## Requirements Covered

1. Verify the RM/CBA can initiate a pre-screening assessment from the Lead record.
2. Verify the Pre-Screening Questionnaire presents all 7 eligibility questions.
3. Verify the Application Summary header on the Lead detail page displays Status, Assessment, Lead Owner, Province, and Region, and that these values reflect the current lead details.
4. Verify the Lead record initial state shows Status = **New** and Assessment = *(empty)* before any pre-screening is conducted.
5. Verify the system evaluates disqualifying answers immediately and displays a banner notification identifying the specific disqualification reason (e.g. "Client is blacklisted.").
6. Verify that a failed pre-screening sets Lead Status = **Disqualified** and Assessment = **Failed**, and prevents an Opportunity from being created.
7. Verify the system evaluates passing answers and determines a Pass outcome when all eligibility criteria are met.
8. Verify the Submit button remains disabled until the confirmation checkbox is ticked.
9. Verify the system automatically creates an Opportunity when the pre-screening assessment passes.
10. Verify a passed pre-screening sets Lead Status = **Converted** and Assessment = **Passed** on the Lead record.
11. Verify the Application Summary header updates to reflect the new Status and Assessment values after submission.
12. Verify the created Opportunity record is visible in the Opportunities list with Application Type = **Personal** and an initial status flag of **Draft**.
13. Precondition: Lead record for the applicant exists (TC-IND-001 completed). No pre-assessment has been conducted on this lead. Lead Status = New. Assessment = empty.

## Test Purpose

This test confirms that the pre-screening questionnaire correctly evaluates eligibility, that the Application Summary header on the Lead detail page reflects live lead data, that disqualifying answers immediately block Opportunity creation and set the lead to Disqualified/Failed, and that a fully passing assessment converts the lead and auto-generates an Opportunity showing a Draft status flag.

---

### Scenario A – Disqualifying Answer (Pre-Assessment Fails)

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| A1 | Open the lead record for the applicant from the Leads list. | The Lead detail page opens. The **Application Summary header** is visible at the top showing: **Status = New**, **Assessment = (empty)**, **Lead Owner**, **Province**, and **Region** all populated from the lead record. | TBD |
| A2 | Click "Initiate Pre-Screening" to begin the eligibility assessment. | The Pre-Screening Questionnaire dialog opens with 7 questions, each offering a Yes or No answer. | TBD |
| A3 | Answer Q1 "Is the applicant a South African citizen?" — select **Yes**. | Yes is selected for Q1. | TBD |
| A4 | Answer Q2 "Is the farming land located in South Africa?" — select **Yes**. | Yes is selected for Q2. | TBD |
| A5 | Answer Q3 "Do the intended farming activities fall within the Land Bank mandate?" — select **Yes**. | Yes is selected for Q3. | TBD |
| A6 | Answer Q4 "Is the client blacklisted?" — select **Yes** (disqualifying answer). | Yes is selected for Q4. A banner notification immediately appears at the top of the form stating **"Client is blacklisted."** | TBD |
| A7 | Tick the confirmation checkbox "I confirm the selected criteria are correct" and click Submit. | The questionnaire closes. A notification appears: **"Pre-assessment failed: Client is blacklisted."** No Opportunity is created. | TBD |
| A8 | Observe the Lead record and the Application Summary header after submission. | The Application Summary header updates to reflect: **Status = Disqualified** and **Assessment = Failed**. No Opportunity record is created for this applicant. | TBD |
| A9 | Open the Opportunities section and search for the applicant. | No Opportunity record exists for the applicant, confirming the failed pre-screening blocked Opportunity creation. | TBD |

> **Note:** The same disqualifying behaviour applies to any question answered with a failing response. For example, selecting **No** for "Is the applicant a South African citizen?" will display "Applicant is not a South African citizen." and result in Status = Disqualified / Assessment = Failed.

---

### Scenario B – All Questions Pass (Pre-Assessment Passes)

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| B1 | Open the lead record for the applicant from the Leads list (using a fresh lead with no prior assessment). | The Lead detail page opens. The **Application Summary header** is visible showing: **Status = New**, **Assessment = (empty)**, **Lead Owner**, **Province**, and **Region** populated from the lead record. | TBD |
| B2 | Click "Initiate Pre-Screening" to begin the eligibility assessment. | The Pre-Screening Questionnaire dialog opens with 7 questions, each offering a Yes or No answer. | TBD |
| B3 | Answer Q1 "Is the applicant a South African citizen?" — select **Yes**. | Yes is selected for Q1. | TBD |
| B4 | Answer Q2 "Is the farming land located in South Africa?" — select **Yes**. | Yes is selected for Q2. | TBD |
| B5 | Answer Q3 "Do the intended farming activities fall within the Land Bank mandate?" — select **Yes**. | Yes is selected for Q3. | TBD |
| B6 | Answer Q4 "Is the client blacklisted?" — select **No**. | No is selected for Q4. | TBD |
| B7 | Answer Q5 "Is the client currently under debt review?" — select **No**. | No is selected for Q5. | TBD |
| B8 | Answer Q6 "Is the client's current Country of Residence South Africa?" — select **Yes**. | Yes is selected for Q6. | TBD |
| B9 | Answer Q7 "Does the client currently have access to suitable land for farming activities?" — select **Yes**. | Yes is selected for Q7. | TBD |
| B10 | Attempt to submit without ticking the confirmation checkbox. | The Submit button remains disabled. The form cannot be submitted without the confirmation. | TBD |
| B11 | Tick the confirmation checkbox "I confirm the selected criteria are correct". | The checkbox is ticked and the Submit button becomes active. | TBD |
| B12 | Click Submit. | The questionnaire closes. Two notifications appear: **"Pre-assessment passed!"** and **"Opportunity created!"**. | TBD |
| B13 | Observe the Lead record and the Application Summary header after submission. | The Application Summary header updates to reflect: **Status = Converted** and **Assessment = Passed**. Lead Owner, Province, and Region remain correctly populated. | TBD |
| B14 | Open the Opportunities section from the main menu and search for the applicant. | An Opportunity record for the applicant is visible in the Opportunities list. The applicant's name (e.g. Yohannes Libelo) is shown with a **Draft** status flag. Application Type = **Personal**. | TBD |

---

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Application Summary header present on Lead | Header displays Status, Assessment, Lead Owner, Province, and Region populated from the lead record |
| Initial lead state | Status = New and Assessment = empty before any pre-screening |
| Disqualifying banner shown | Banner identifying the specific disqualification reason appears immediately upon selecting a failing answer |
| Pre-assessment fail notification | "Pre-assessment failed: [reason]" notification displayed after submitting a disqualifying assessment |
| Lead disqualified correctly | Lead Status = Disqualified and Assessment = Failed after a failed assessment |
| No Opportunity on failure | No Opportunity record created when pre-screening fails |
| Submit blocked without confirmation | Submit button disabled until confirmation checkbox ticked |
| Pre-assessment pass notifications | "Pre-assessment passed!" and "Opportunity created!" notifications displayed after a passing assessment |
| Lead converted correctly | Lead Status = Converted and Assessment = Passed after a passing assessment |
| Application Summary header updates | Header reflects the new Status and Assessment values after submission |
| Opportunity created with correct details | Opportunity visible in Opportunities list with applicant name, Application Type = Personal, and Draft status flag |

---

# TC-IND-003 – Capture Opportunity Details and Initiate Loan Application (Individual)

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-IND-003 |
| Created By | Yohannes Libelo |
| Category | Loan Application |
| Creation Date | 10/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |

## Requirements Covered

1. Verify the RM/CBA can open the Opportunity and view the auto-generated Loan Application Number.
2. Verify the system requires a valid SA Identity Number before the loan application workflow can be initiated.
3. Verify the RM/CBA can capture all required applicant details on the Client Info section.
4. Verify the RM/CBA can capture loan details on the Loan Info section.
5. Verify the RM/CBA can add a farm record to the application.
6. Verify the system successfully initiates the loan application workflow once all required information is captured.
7. Precondition: Opportunity for the applicant exists with status Draft (TC-IND-002 completed). A Loan Application Number (LA-YYYY-NNNNNN) has been auto-assigned by the system.

## Test Purpose

This test confirms that the RM/CBA can fully capture the individual applicant's details, loan requirements, and farm information, and that the system correctly initiates the loan application workflow once all mandatory information is in place.

## Test Steps

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| 1 | Open the Opportunity record for the applicant. | The Opportunity detail page opens showing status **Draft** and an auto-generated Loan Application Number (LA-YYYY-NNNNNN). | TBD |
| 2 | Attempt to initiate the loan application without capturing any details. | The system displays an error: "Cannot initiate workflow: SA Identity Number is required for personal applications." The status remains Draft. | TBD |
| 3 | Open the Client Info section for editing. | The Client Info section becomes editable. Fields for personal and contact details are available. | TBD |
| 4 | Enter the applicant's SA Identity Number: a valid SA Identity Number. | The identity number is captured in the Client ID Number field. | TBD |
| 5 | Confirm or update the applicant's first name. | First name is correctly reflected. | TBD |
| 6 | Confirm or update the applicant's last name. | Last name is correctly reflected. | TBD |
| 7 | Confirm or update the email address: **the applicant's registered email address**. | Email address is captured correctly. | TBD |
| 8 | Save the Client Info section. | Client details are saved. No error messages are shown. | TBD |
| 9 | Open the Loan Info section for editing. | The Loan Info section becomes editable with fields for product selection, business summary, requested amount, and existing bank relationship. | TBD |
| 10 | Select a product from the Products field. | A loan product is selected. | TBD |
| 11 | Enter a Business Summary describing the farming operation: **"Crop farming operation in Gauteng"**. | Business summary is captured. | TBD |
| 12 | Enter the Requested Amount: **R 500,000**. | Requested amount of R 500,000 is captured. | TBD |
| 13 | Indicate the applicant's existing relationship with the bank. | Existing relationship value is selected. | TBD |
| 14 | Save the Loan Info section. | Loan details are saved. No error messages are shown. | TBD |
| 15 | Open the Farms section and add a new farm record by clicking "Add a Farm". | The farm capture form opens. | TBD |
| 16 | Enter the required farm details (farm name, size, location, province) and save the farm record. | The farm record is saved and appears in the Added Farms list. | TBD |
| 17 | Click "Initiate Loan Application". | The system initiates the loan application workflow. A success notification is displayed. The Opportunity status updates from **Draft** to the next workflow stage. | TBD |
| 18 | Verify the Initiate Loan Application action is no longer available after initiation. | The "Initiate Loan Application" button is no longer active or visible, confirming the workflow has progressed. | TBD |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Error on missing SA ID | System blocks initiation and shows SA Identity Number error |
| Client details saved | All personal details saved without error |
| Loan details saved | Product, amount, business summary saved without error |
| Farm added | At least one farm record visible in Added Farms list |
| Workflow initiated | Status changes from Draft; initiation button no longer available |

---

# TC-IND-004 – Capture Opportunity Details and Initiate Loan Application (Entity)

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-IND-004 |
| Created By | Yohannes Libelo |
| Category | Loan Application |
| Creation Date | 10/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |

## Requirements Covered

1. Verify the RM/CBA can open an Entity Opportunity and view the auto-generated Loan Application Number.
2. Verify the RM/CBA can capture entity information including Entity Name, Company Registration Number, Years In Operation, Client Classification, BEEE Level, Registered Address, Province, Region, and Provincial Office.
3. Verify the RM/CBA can assign an Opportunity Owner from the system user list.
4. Verify that checking "Does the client have a resolution?" reveals an **Upload a Resolution** button, allowing the RM/CBA to attach the resolution document.
5. Verify the RM/CBA can add multiple directors, each with required personal, citizenship, and contact details.
6. Verify the system enforces that each director must have at least one contact method (email or mobile number) before the workflow can be initiated.
7. Verify the RM/CBA can add a signatory with the required identity and contact details.
8. Verify the system successfully initiates the loan application workflow once all entity, director, and signatory information is captured.
9. Precondition: Opportunity for the entity applicant exists with status Draft (TC-IND-002 completed with Client Type = Close Corporation/Entity). A Loan Application Number (LA-YYYY-NNNNNN) has been auto-assigned by the system.

## Test Purpose

This test confirms that the RM/CBA can fully capture all required entity-level details — including entity information, directors, and signatories — and that the system correctly initiates the loan application workflow for a Close Corporation (Entity) applicant. It also verifies that checking the resolution checkbox triggers the resolution upload capability, and that all directors must have at least one contact method before the workflow can proceed.

## Test Steps

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| 1 | Open the Opportunity record for the entity applicant. | The Opportunity detail page opens showing Application Type **Entity**, status **Draft**, and an auto-generated Loan Application Number (LA-YYYY-NNNNNN). | TBD |
| 2 | Click **Edit** to enter edit mode. | The form becomes editable. The Opportunity Owner field and all Client Info fields are now active. | TBD |
| 3 | In the **Opportunity Owner** field, search for and select the assigned RM/CBA (e.g. Fatima Abrahams). | The selected user is shown as Opportunity Owner in the record header. | TBD |
| 4 | In the **Client Info** tab, locate the **Entity Information** section. Confirm or enter the **Entity Name** pre-populated from the lead. | Entity Name is present and correct. | TBD |
| 5 | Enter the **Company Registration Number**, **Years In Operation**, **Contact Person Name**, **Contact Person Surname**, **Contact Person Email Address**, **Contact Person Mobile Number**, and **Preferred Communication**. | All contact person and entity fields are captured correctly. | TBD |
| 6 | On the right column, select **Client Classification**, **BEEE Level**, enter **Registered Address**, and select **Province**, **Region**, and **Provincial Office**. | All classification and address fields are captured. | TBD |
| 7 | Check the **"Does the client have a resolution?"** checkbox. | The checkbox is ticked. An **Upload a Resolution** button appears on the form. | TBD |
| 8 | Click **Upload a Resolution** and attach the entity's resolution document. | The resolution document is uploaded and associated with the loan application record. | TBD |
| 9 | Click **Add Director** to open the Create Director dialog for the first director. | The Create Director dialog opens with fields for personal details, citizenship, country of residence, country of origin, and marital status. | TBD |
| 10 | Enter the first director's details: First Name, Last Name, SA Identity Number, Email Address, Mobile Number, Citizenship = South Africa, Country of Residence = South Africa, Country of Origin = South Africa, Marital Status. | All fields are captured. | TBD |
| 11 | Click **Save Director**. | The dialog closes and the first director appears in the Directors table. A success notification "Director added successfully." is displayed. | TBD |
| 12 | Repeat steps 9–11 for each additional director, entering their full details including at least one contact method (email or mobile) per director. | All directors appear in the Directors table with correct names, ID numbers, email addresses, and mobile numbers. | TBD |
| 13 | Click **Add Signatory** to open the Create Signatory dialog. | The Create Signatory dialog opens with fields for First Name, Last Name, SA Identity Number, Email Address, and Mobile Number. | TBD |
| 14 | Enter the signatory's First Name, Last Name, SA Identity Number, Email Address, and Mobile Number. | Signatory details are captured. | TBD |
| 15 | Click **Save Signatory**. | The dialog closes. A success notification "Signatory added successfully." is displayed. The signatory appears in the Signatories table. | TBD |
| 16 | Click **Save** to save all changes to the opportunity. | All changes are saved. A success notification "Data saved successfully!" is displayed. | TBD |
| 17 | Attempt to initiate the loan application with a director that has no email and no mobile number. | The system displays an error: "Cannot initiate workflow: Director [N] must have at least one contact method (email address or mobile number)." The status remains Draft. | TBD |
| 18 | Ensure all directors have at least one contact method, then click **Initiate Loan Application**. | The system initiates the loan application workflow. A success notification is displayed. The Opportunity status updates from **Draft** to the next workflow stage. | TBD |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Entity details saved | Entity Name, Registration Number, contact person fields, classification, and address all saved without error |
| Opportunity Owner assigned | Selected RM/CBA shown as Opportunity Owner on the record |
| Resolution upload triggered | "Upload a Resolution" button appears when "Does the client have a resolution?" is checked |
| Resolution document uploaded | Resolution document is attached to the record successfully |
| Directors added | All directors appear in the Directors table with correct names, ID numbers, and contact details |
| Signatories added | Signatory appears in the Signatories table with correct details |
| Contact method enforced | System blocks initiation if any director is missing both email and mobile |
| Workflow initiated | Status changes from Draft after initiation; "Initiate Loan Application" button no longer available |

---

# TC-IND-005 – Collect Applicant Consent (Email OTP or Manual Upload)

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-IND-005 |
| Created By | Yohannes Libelo |
| Category | Consent |
| Creation Date | 10/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | Applicant (Method A) / RM/CBA (Method B) |

## Requirements Covered

1. Verify consent can be collected electronically via a secure email link and OTP signature (Method A – self-service by applicant).
2. Verify consent can alternatively be collected by the RM/CBA uploading a physically signed consent document (Method B – RM-assisted).
3. Verify the consent email contains the correct applicant name, loan reference, list of verification checks, and a secure link with a deadline.
4. Verify the consent page displays all applicant details, the Consent Declaration (8 checks), Terms and Conditions (6 terms), and the Electronic Signature Confirmation Statement (5 points).
5. Verify the OTP mechanism allows the applicant to verify their identity before signing electronically.
6. Verify the RM/CBA can upload a signed consent document from the Inbox via the Main Applicant Consent Approval section.
7. Verify that both methods advance the application status to **Confirm Verification Outcomes: In Progress**.
8. Precondition: Loan application has been initiated (TC-IND-003 or TC-IND-004 completed). Application status is **Upload Individual Consent: In Progress**.

## Test Purpose

This test confirms that consent can be collected through either of two methods — electronically by the applicant via email OTP, or manually by the RM/CBA uploading a signed consent document — and that both methods correctly advance the application workflow to the verification stage.

---

### Method A – Electronic Consent via Email OTP *(completed by the applicant)*

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| A1 | Open the applicant's email inbox and locate the consent request email. | An email from notifications@smartgov.co.za is present with subject: "Action Required: Provide Consent to Process Your Loan Application – Ref LA-YYYY-NNNNNN". | TBD |
| A2 | Open the email and verify the applicant name and loan reference. | The email is addressed to the applicant and references the correct loan application number. | TBD |
| A3 | Verify the email lists the verification checks requiring consent and includes a deadline and contact details. | The email lists: Identity verification (KYC), Credit bureau checks, Regulatory and compliance validations, and Other due diligence assessments. Deadline of 1 day and contact details (support@landbank.co.za / 012 312 3500) are shown. | TBD |
| A4 | Click the secure consent link provided in the email. | The consent page opens without requiring a login. Headed "LAND AND AGRICULTURAL DEVELOPMENT BANK OF SOUTH AFRICA" with sub-heading "CONSENT FORM FOR THIRD-PARTY VERIFICATION CHECKS". | TBD |
| A5 | Verify the applicant's details are pre-filled on the consent page. | First Name, Last Name, ID Number, Email Address, Phone Number, and Requested Amount are all pre-filled from the application record. | TBD |
| A6 | Review the Consent Declaration section and confirm all 8 verification checks are listed. | The following 8 checks are listed: Credit Bureau Check, Identity Verification (DHA), Criminal Record Check (SAPS), Employment and Income Verification, PEP Screening (FICA), Company Registration Verification (CIPC), Property and Title Deed Verification (Deeds Office), AML and Sanctions Screening. | TBD |
| A7 | Review the Terms and Conditions section. | Six terms are listed covering consent duration, data use, legal obligations (NCA, FICA, POPIA), right of access, consequence of refusal, and consent expiry. | TBD |
| A8 | Review the Electronic Signature Confirmation Statement. | Five acknowledgement points confirm the applicant has read and understood the form, agrees to grant consent, and that the electronic signature carries the same legal force as a handwritten signature. | TBD |
| A9 | Click **"Request OTP"** in the OTP Signature section. | A green confirmation message appears: "The one-time-password (OTP) has been sent to your registered email inbox. Enter the code to proceed." | TBD |
| A10 | Open the applicant's inbox and locate the OTP email. | A new email from notifications@smartgov.co.za arrives with subject "One-Time-Pin". The email body contains "Your One-Time-Pin is XXXXXX" (6-digit code). | TBD |
| A11 | Return to the consent page, enter the 6-digit OTP, and click **"Submit OTP and Sign Consent"**. | A confirmation dialog appears with title "Submit Consent", message "By submitting this consent, you agree to all the terms and conditions outlined above. This action cannot be undone." and buttons **"Review Again"** and **"Submit"**. | TBD |
| A12 | Click **"Review Again"** to verify the option works. | The dialog closes and the consent page remains visible for re-review. | TBD |
| A13 | Click **"Submit OTP and Sign Consent"** again and then click **"Submit"** in the confirmation dialog. | The page shows a green banner **"Consent provided successfully"**, message "Thank you for providing consent. Your application is under review." and instruction "You can now close this window." | TBD |

---

### Method B – Manual Consent via Document Upload *(completed by the RM/CBA)*

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| B1 | Log in as RM/CBA and open the **Inbox** from the main menu. | The Inbox opens. The consent task for the applicant is listed with status **Upload Individual Consent: In Progress**. | TBD |
| B2 | Open the consent task for the applicant (reference LA-YYYY-NNNNNN). | The task detail opens showing the application form. | TBD |
| B3 | Scroll to the bottom of the form to locate the **Main Applicant Consent Approval** section. | The section is visible with an **Upload Signed Consent Document** upload field. | TBD |
| B4 | Click **Press to Upload**, select the physically signed consent document, and attach it. | The document file is uploaded and displayed in the upload field. | TBD |
| B5 | Tick the confirmation checkbox **"I confirm that the Manual is intentional"**. | The checkbox is ticked. Save and Submit actions become available. | TBD |
| B6 | Click **Save** then click **Submit**. | The submission is accepted. Application status updates from **Upload Individual Consent: In Progress** to **Confirm Verification Outcomes: In Progress**. | TBD |

---

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Consent email received (Method A) | Email arrives with correct applicant name, loan reference, and secure consent link |
| Consent page content complete (Method A) | 8 verification checks, 6 terms, and 5-point e-signature statement all present and pre-filled |
| OTP delivered and accepted (Method A) | 6-digit OTP email arrives; OTP accepted on consent page |
| Electronic consent confirmed (Method A) | Success screen shows "Consent provided successfully" |
| Consent task accessible in Inbox (Method B) | Task with status Upload Individual Consent: In Progress appears in RM/CBA Inbox |
| Document upload accepted (Method B) | Signed consent document attaches without error |
| Manual confirmation required (Method B) | Submission blocked until "I confirm that the Manual is intentional" is ticked |
| Status advances (both methods) | Application status changes to Confirm Verification Outcomes: In Progress |

---

# TC-IND-005B – Collect Director Resolutions (Email OTP or Manual Upload) *(Entity only)*

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-IND-005B |
| Created By | Yohannes Libelo |
| Category | Resolution |
| Creation Date | 10/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | Directors (Method A) / RM/CBA (Method B) |

## Requirements Covered

1. Verify that after an Entity loan application is initiated (TC-IND-004), the application status is set to **Upload Resolution: In Progress**.
2. Verify the system sends a resolution signing email to every director listed on the application.
3. Verify the resolution email contains the correct director name, company name, loan reference, two bullet points describing the resolution purpose, a deadline, and a secure "Review and Sign Resolution" link.
4. Verify the resolution page displays Company Details, Application Details, the Resolution statement, a Directors table, a Nominated Signatories table, a resolution expiry date, and an Electronic Signature Confirmation Statement with 5 acknowledgement points.
5. Verify the OTP mechanism allows each director to verify their identity before signing the resolution electronically.
6. Verify the List of Required Approvals table in the Inbox task shows each director with status **Notification Sent** and that the status updates to **Completed** after each director signs.
7. Verify the RM/CBA can manually upload a signed resolution document on behalf of a director from the Inbox task (Method B).
8. Verify that once all directors have signed (or had resolutions uploaded on their behalf), the overall application status advances from **Upload Resolution: In Progress** to **Upload Entity Consent: In Progress**.
9. Precondition: Entity loan application has been initiated (TC-IND-004 completed). Application status is **Upload Resolution: In Progress**. All directors have been assigned valid email addresses.

## Test Purpose

This test confirms that the system correctly dispatches resolution signing requests to all directors on an entity application, that each director can sign electronically via OTP through the secure resolution page, and that the RM/CBA can upload a signed resolution manually as an override. It also verifies that the application status advances to the consent stage only after all directors have completed their signatures.

---

### Method A – Electronic Resolution Signing via Email OTP *(completed by each director)*

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| A1 | Open the director's email inbox (e.g. for IAN HOUVET) and locate the resolution request email. | An email from notifications@smartgov.co.za is present with subject: "Action Required: Company Resolution Needed for Loan Application – Ref LA-YYYY-NNNNNN". | TBD |
| A2 | Open the email and verify the director's name, company name, and loan reference are correct. | The email is addressed to the director by name (e.g. "Dear IAN HOUVET") and references the correct loan application number and company. | TBD |
| A3 | Verify the email body contains the two resolution purpose bullet points. | The email lists: (1) "Nominates one or more signatories to represent the company in all matters related to this loan application" and (2) "Authorises the nominated signatories to act on behalf of the company". | TBD |
| A4 | Verify the email contains a deadline and contact details. | The email states the deadline in days (e.g. "within 1 days by DD Month YYYY") and includes support@landbank.co.za and 012 312 3500. | TBD |
| A5 | Click the **"Review and Sign Resolution"** secure link in the email. | The resolution page opens without requiring a login. The page is headed **"LAND BANK / COMPANY RESOLUTION"** with the date and reference number displayed. | TBD |
| A6 | Verify the **Company Details** section on the resolution page. | Company Name, Registration Number, and Organisation Type are displayed and match the application record. | TBD |
| A7 | Verify the **Application Details** section on the resolution page. | Application Number (LA-YYYY-NNNNNN), Application Date, and Requested Amount are displayed and correct. | TBD |
| A8 | Verify the **Resolution** statement section. | Two resolution points are shown: (1) "The company applies for a loan facility from Land Bank." and (2) "The following persons are nominated as signatories to represent the company in this application." | TBD |
| A9 | Verify the **Directors** table lists all directors on the application. | The Directors table shows columns No., Full Name, and ID Number with a row for each director added during TC-IND-004. | TBD |
| A10 | Verify the **Nominated Signatories** table lists all signatories on the application. | The Nominated Signatories table shows columns No., Full Name, and ID Number with a row for each signatory added during TC-IND-004. | TBD |
| A11 | Verify the resolution expiry date is displayed. | A "This resolution expires on: DD Month YYYY" message is shown, matching the 1-day deadline communicated in the email. | TBD |
| A12 | Expand the **Consent Declaration** section and review the **Electronic Signature Confirmation Statement**. | Five acknowledgement points are displayed confirming: (1) the director has read and understood the resolution, (2) the information is correct to their knowledge, (3) they are signing in their capacity as a Director and/or Nominated Signatory, (4) the electronic signature has the same legal force as a handwritten signature, and (5) they formally approve and adopt the resolution. | TBD |
| A13 | Click **"Request OTP"** in the OTP Signature section. | A confirmation message appears indicating the OTP has been sent to the director's registered email. | TBD |
| A14 | Open the director's inbox and locate the OTP email. | A new email from notifications@smartgov.co.za arrives with subject "One-Time-Pin". The email body contains "Your One-Time-Pin is XXXXXX" (6-digit code). | TBD |
| A15 | Return to the resolution page, enter the 6-digit OTP, and click **"Submit OTP and Sign Resolution"**. | A confirmation dialog appears with title "Submit Resolution", message confirming the action cannot be undone, and buttons **"Review Again"** and **"Submit"**. | TBD |
| A16 | Click **"Review Again"** to verify the option works. | The dialog closes and the resolution page remains visible for re-review. | TBD |
| A17 | Click **"Submit OTP and Sign Resolution"** again and then click **"Submit"** in the confirmation dialog. | The page shows a success banner confirming the resolution has been signed. | TBD |
| A18 | Log in as RM/CBA, open the Inbox, and open the resolution task for the application. | The **List of Required Approvals** table is visible. The director who just signed now shows status **Completed**. All other directors who have not yet signed still show status **Notification Sent**. | TBD |
| A19 | Repeat steps A1–A17 for each remaining director until all directors have signed. | Each director's status in the List of Required Approvals table updates to **Completed** after signing. | TBD |
| A20 | After the final director signs, observe the overall application status. | The application status updates from **Upload Resolution: In Progress** to **Upload Entity Consent: In Progress**. | TBD |

---

### Method B – Manual Resolution Upload *(completed by the RM/CBA on behalf of a director)*

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| B1 | Log in as RM/CBA and open the **Inbox** from the main menu. | The Inbox opens. The resolution task for the application is listed with status **Upload Resolution: In Progress**. | TBD |
| B2 | Open the resolution task for the application (reference LA-YYYY-NNNNNN). | The task detail opens. The **List of Required Approvals** table is visible showing each director with their current signature status. | TBD |
| B3 | Locate a director row in the List of Required Approvals table that shows status **Notification Sent**. | The director row is visible with a manual upload or override action available. | TBD |
| B4 | Use the manual override option for that director, select the physically signed resolution document, and attach it. | The signed resolution document is uploaded and associated with that director's record. | TBD |
| B5 | Confirm the manual upload action. | The director's status in the List of Required Approvals table updates to **Completed**. A success notification is displayed. | TBD |
| B6 | Repeat steps B3–B5 for any remaining directors who require a manual upload. | All directors processed via manual upload show status **Completed** in the table. | TBD |
| B7 | Once all directors show **Completed**, observe the overall application status. | The application status updates from **Upload Resolution: In Progress** to **Upload Entity Consent: In Progress**. | TBD |

---

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Application status on initiation | Status is Upload Resolution: In Progress after TC-IND-004 workflow is initiated |
| Resolution email received (Method A) | Email arrives for each director with correct director name, company name, loan reference, two purpose bullet points, deadline, and secure link |
| Resolution page content complete (Method A) | Company Details, Application Details, Resolution statement, Directors table, Nominated Signatories table, expiry date, and 5-point Electronic Signature Confirmation Statement all present |
| OTP delivered and accepted (Method A) | 6-digit OTP email arrives; OTP accepted on resolution page |
| Resolution signed successfully (Method A) | Success confirmation displayed after OTP submission |
| Director status updates (both methods) | Director status changes from Notification Sent to Completed in the List of Required Approvals table after signing |
| Manual upload accepted (Method B) | Signed resolution document attaches without error; director status updates to Completed |
| Status advances on all directors completing | Application status changes from Upload Resolution: In Progress to Upload Entity Consent: In Progress only after all directors show Completed |

---

# TC-IND-006 – Review and Approve Verification Outcomes

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-IND-006 |
| Created By | Yohannes Libelo |
| Category | Verification Review |
| Creation Date | 10/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |

## Requirements Covered

1. Verify the RM/CBA can access the verification review task from the Inbox when the status is **Confirm Verification Outcomes: In Progress**.
2. Verify the "Awaiting Review" button is visible next to the applicant's name and opens the verification review dialog.
3. Verify the dialog presents three tabs: ID Verification, KYC Verification, and Compliance.
4. Verify the RM/CBA can review ID Verification and KYC Verification results and set a Review Decision of Approve or Reject, with an optional Reason.
5. Verify the Compliance tab displays PEP Status, Sanction Status, and an Overall Outcome, each showing Passed or Failed.
6. Verify the system derives the Overall Outcome as Failed if either PEP Status or Sanction Status fails.
7. Verify a Sanctions PDF is available to download from the Compliance tab and is password-protected.
8. Verify that submitting the review advances the application status to **Complete Onboarding Checklist**.
9. Precondition: Consent has been submitted (TC-IND-005 completed via either method). Application status is **Confirm Verification Outcomes: In Progress**.

## Test Purpose

This test confirms that the RM/CBA can access the verification review dialog from the Inbox, review ID, KYC, and Compliance results across the three tabs, record approval or rejection decisions, and that submitting the review correctly advances the application to the pre-onboarding stage.

## Test Steps

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| 1 | Log in as RM/CBA and open the **Inbox** from the main menu. | The Inbox opens. The application task is shown with status **Confirm Verification Outcomes: In Progress**. | TBD |
| 2 | Open the application task for the applicant (reference LA-YYYY-NNNNNN). | The task detail opens showing applicant details and an **Awaiting Review** button next to the applicant's name. | TBD |
| 3 | Click the **Awaiting Review** button next to the applicant's name. | The verification review dialog opens with three tabs: **ID Verification**, **KYC Verification**, and **Compliance**. | TBD |
| 4 | Open the **ID Verification** tab and review the results displayed. | ID Verification details are shown including the verification source and result. | TBD |
| 5 | In the **Review Decision** dropdown on the ID Verification tab, select **Approve** (or **Reject** if appropriate). | The selected decision is captured. | TBD |
| 6 | Optionally enter a **Reason** in the Reason field next to the Review Decision dropdown. | Reason text is accepted. | TBD |
| 7 | Open the **KYC Verification** tab and review the results displayed. | KYC Verification details are shown. | TBD |
| 8 | In the **Review Decision** dropdown on the KYC Verification tab, select **Approve** (or **Reject** if appropriate). Optionally enter a Reason. | The decision is captured for KYC Verification. | TBD |
| 9 | Open the **Compliance** tab and review the displayed information. | The Compliance tab shows: **PEP Status** (Passed/Failed), **Sanction Status** (Passed/Failed), and **Overall Outcome** (Passed/Failed). Compliance verification details are also displayed. | TBD |
| 10 | Verify the **Overall Outcome** logic: if either PEP Status or Sanction Status shows **Failed**, confirm the Overall Outcome also shows **Failed**. | Overall Outcome reflects the combined result of PEP and Sanction checks. A failure in either results in a Failed overall outcome. | TBD |
| 11 | Locate the **Sanctions PDF** link on the Compliance tab and click to download it. | A password prompt appears. Enter the required password to open the Sanctions and PEP details document. The PDF opens successfully. | TBD |
| 12 | Close the PDF viewer and return to the verification review dialog. | The dialog remains open with all tabs and decisions intact. | TBD |
| 13 | Once satisfied with the review, click **Submit** in the verification review dialog. | The dialog closes. The application status updates from **Confirm Verification Outcomes: In Progress** to **Complete Onboarding Checklist**. | TBD |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Awaiting Review button visible | Button is shown next to the applicant's name in the Inbox task |
| Dialog opens with 3 tabs | ID Verification, KYC Verification, and Compliance tabs all present |
| Review decisions available | Approve/Reject dropdown and Reason field available on ID and KYC tabs |
| Compliance flags displayed | PEP Status, Sanction Status, and Overall Outcome all shown on Compliance tab |
| Overall Outcome logic correct | Overall Outcome = Failed when PEP or Sanctions fails |
| Sanctions PDF downloadable | PDF link present; password prompt appears on click |
| Status advances | Application status changes to Complete Onboarding Checklist after submission |

---

# TC-IND-007 – Complete the Pre-Onboarding Checklist

## Test Case Information

| Field | Value |
|---|---|
| Test Case ID | TC-IND-007 |
| Created By | Yohannes Libelo |
| Category | Pre-Onboarding |
| Creation Date | 10/03/2026 |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |

## Requirements Covered

1. Verify the Pre-Onboarding Checklist form appears at the bottom of the Inbox task when the application status is **Complete Onboarding Checklist**.
2. Verify the checklist presents all 9 required pre-onboarding questions.
3. Verify that "Years of Farming Experience" is captured via a dropdown selector.
4. Verify that all remaining 8 questions are captured via checkboxes.
5. Verify the RM/CBA can submit the completed checklist.
6. Verify that submitting the checklist advances the application to the next stage and the Inbox task closes.
7. Precondition: Verification outcomes have been reviewed and submitted (TC-IND-006 completed). Application status is **Complete Onboarding Checklist**.

## Test Purpose

This test confirms that the RM/CBA can access and complete the pre-onboarding checklist from the Inbox task, respond to all 9 questions using the correct input types (dropdown for farming experience, checkboxes for the remaining items), and that submitting the checklist completes the pre-onboarding stage of the loan application process.

## Test Steps

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| 1 | Log in as RM/CBA and open the **Inbox** from the main menu. | The Inbox opens. The application task is shown with status **Complete Onboarding Checklist**. | TBD |
| 2 | Open the application task for the applicant (reference LA-YYYY-NNNNNN). | The task detail opens. The **Pre-Onboarding Checklist** form is visible at the bottom of the page. | TBD |
| 3 | Locate the **Years of Farming Experience** field and select the applicable value from the dropdown. | The selected number of years is captured. | TBD |
| 4 | Review and tick the checkbox for **"Does the client require Business Plan Development Support?"** as applicable. | Checkbox state is recorded. | TBD |
| 5 | Review and tick the checkbox for **"Does the client have access to working Equipment and Mechanization?"** as applicable. | Checkbox state is recorded. | TBD |
| 6 | Review and tick the checkbox for **"Does the client have access to established markets?"** as applicable. | Checkbox state is recorded. | TBD |
| 7 | Review and tick the checkbox for **"Does the client have an identified and actively engaged Mentor?"** as applicable. | Checkbox state is recorded. | TBD |
| 8 | Review and tick the checkbox for **"Does this operation require Water Use Rights?"** as applicable. | Checkbox state is recorded. | TBD |
| 9 | Review and tick the checkbox for **"Does the client have a Valid Tax Clearance certificate?"** as applicable. | Checkbox state is recorded. | TBD |
| 10 | Review and tick the checkbox for **"Does the client maintain Formal Financial Records or Statements?"** as applicable. | Checkbox state is recorded. | TBD |
| 11 | Review and tick the checkbox for **"Is the client Compliant with all applicable Labor Laws?"** as applicable. | Checkbox state is recorded. | TBD |
| 12 | Click **Submit** to submit the completed pre-onboarding checklist. | The checklist is submitted. A success notification confirms completion. The Inbox task closes or advances. The application progresses to the next stage. | TBD |
| 13 | Close the window / dialog as prompted. | The task is no longer in the active Inbox queue. The pre-onboarding stage is marked as complete on the loan application record. | TBD |

## Pass / Fail Criteria

| Criterion | Pass Condition |
|---|---|
| Checklist visible in Inbox task | Pre-Onboarding Checklist form appears at the bottom of the task when status = Complete Onboarding Checklist |
| All 9 questions present | Years of Farming Experience (dropdown) + 8 checkbox questions all displayed |
| Dropdown input accepted | Years of Farming Experience value saved from dropdown selection |
| Checkbox inputs accepted | All 8 checkbox questions accept and retain selected values |
| Submission accepted | Success notification shown after Submit is clicked |
| Application advances | Application progresses to the next stage; Inbox task no longer active |
