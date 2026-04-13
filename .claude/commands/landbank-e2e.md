# LandBank CRM End-to-End Workflow

Run the full LandBank CRM happy path from Lead creation to Onboarding Checklist completion using the Playwright MCP browser.

## Hardcoded Test Data
- **First Name:** Farhad
- **Last Name:** Hoomer
- **ID Number:** 7611185236087
- **Email:** yohanneslebelo@gmail.com
- **Mobile:** 0741234567
- **All country fields:** South Africa
- **Marital Status:** Single
- **Lead Channel:** Online Digital Channel
- **Loan Amount:** 500000
- **Province:** Gauteng
- **Pre-screening:** Yes Q1–Q3, No Q4–Q5, Yes Q6–Q7

---

## Instructions

Use the `mcp__playwright__browser_*` tools to execute every step below in sequence. Do NOT stop between steps unless explicitly told to. The only manual pause is at the OTP step.

---

### Step 1 — Login
1. Navigate to `https://landbankcrm-adminportal-landbankcrmdev.shesha.app`
2. Wait for the login page to load
3. Enter username: `fatima.abrahams@landbank.co.za`
4. Enter password: `123qwe`
5. Click Sign In and wait for the dashboard to load

---

### Step 2 — Create a New Lead
1. Click **Leads** in the sidebar
2. Click **+ New** or the create lead button
3. Fill in:
   - First Name: Farhad
   - Last Name: Hoomer
   - ID Number: 7611185236087
   - Mobile: 0741234567
   - Email: yohanneslebelo@gmail.com
   - Lead Channel: **Online Digital Channel** (NOT Landbank Branch)
   - Marital Status: Single
   - Fill all other required fields with plausible dummy data
4. Save the lead
5. Confirm the lead was created (lead number appears)

---

### Step 3 — Complete Pre-Screening Assessment
1. Open the newly created lead
2. Navigate to the pre-screening questionnaire
3. Answer:
   - Q1: Yes
   - Q2: Yes
   - Q3: Yes
   - Q4: No
   - Q5: No
   - Q6: Yes
   - Q7: Yes
4. Submit the pre-screening
5. When prompted to open the Opportunity, click **Yes / Open Opportunity**

---

### Step 4 — Fill Opportunity (Client Info, Loan Info, Farms)
1. On the Opportunity page, go to **Client Info** tab:
   - ID Number: 7611185236087
   - Title: Mr
   - First Name: Farhad
   - Last Name: Hoomer
   - Email: yohanneslebelo@gmail.com
   - Mobile: 0741234567
   - Preferred Communication: Email
   - Country of Residence: South Africa
   - Citizenship: South Africa
   - Country of Origin: South Africa
   - Marital Status: Single
   - Province: Gauteng
   - Fill any remaining required fields with plausible dummy data
2. Go to **Loan Info** tab:
   - Loan Amount: 500000
   - Add a Loan Purpose using the inline plus-circle button inside the Loan Purpose table row (NOT the top-level "Add Loan Purpose" button)
   - Fill other required fields with dummy data
3. Go to **Farms** tab:
   - Fill all required fields with dummy data (farm size, location, etc.)
4. Save/update the opportunity

---

### Step 5 — Initiate Loan Application
1. Click **+ Initiate Loan Application** button on the Opportunity page
2. Confirm the action if prompted
3. Note the Loan Application number (format: LA-YYYY-XXXXXX)

---

### Step 6 — Consent (OTP Pause)
1. The system will send a consent link to yohanneslebelo@gmail.com
2. Navigate to the Opportunities page and open Farhad Hoomer's opportunity
3. Find the consent link — it will be in the format:
   `https://landbankcrm-adminportal-landbankcrmdev.shesha.app/no-auth/LandBank.Crm/individual-application-consent?approvalGuid=...`
4. Navigate to the consent URL
5. Click **Request OTP**
6. **PAUSE HERE** — tell the user: "OTP has been sent to yohanneslebelo@gmail.com. Please enter the OTP on the consent page and tell me when done."
7. Wait for the user to confirm the OTP has been entered
8. Navigate to the Opportunity page and refresh
9. Check the **Main Applicant Consent** table — wait until Status shows **Completed**
10. If not yet Completed, refresh again and recheck

---

### Step 7 — Confirm Verification Outcomes (Inbox)
1. Navigate to **Inbox** from the sidebar
2. Find the item for LA2026/XXXX with action **"Confirm verification outcomes"** (the most recent one for Farhad Hoomer)
3. Open it
4. Click the **"Awaiting Review"** button to open the verification card
5. Go to **ID Verification** tab:
   - Set Review Decision to **Approve**
   - Click **Submit**
6. Go to **KYC Verification** tab:
   - Set Review Decision to **Approve**
   - Close the dialog
7. Confirm the verification card now shows **Completed**
8. Click **Finalise Verification Outcomes**
9. Confirm the workflow advances to the next step

---

### Step 8 — Complete Onboarding Checklist
1. The workflow will automatically load the **"Complete Onboarding Checklist"** task
2. Fill in the Pre-Onboarding Questions:
   - Years of Farming Experience: **6 to 10 Years**
   - Check ALL checkboxes (Water Use Rights, Business Plan Support, Equipment Access, Tax Clearance, Market Access, Financial Records, Mentor, Labor Laws Compliance)
3. Click **Submit**
4. Confirm success message: "Checklist saved successfully"

---

## Done
The full end-to-end workflow is complete. Report the following to the user:
- Lead number (LD-YYYY-XXXXXX)
- Application number (LA-YYYY-XXXXXX)
- Final opportunity status
