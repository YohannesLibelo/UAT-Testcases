# User Manual
## Automated UAT Test Case Generation
### LandBank CRM – Claude Code MCP Browser Workflow

---

> **Document Information**
>
> | Field | Value |
> |---|---|
> | Document Title | Automated UAT Test Case Generation – User Manual |
> | Prepared By | Yohannes Libelo |
> | Date | 10/04/2026 |
> | Version | v2.0 |
> | Applies To | LandBank CRM – Individual Loan Application Journey |
> | Tool | Claude Code with Playwright MCP Browser |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Installation and Setup](#2-installation-and-setup)
3. [How the System Works](#3-how-the-system-works)
4. [First-Time Setup — Running the Discovery Session](#4-first-time-setup--running-the-discovery-session)
5. [Running the Command](#5-running-the-command)
6. [Understanding the Output](#6-understanding-the-output)
7. [Regenerating a Single Module](#7-regenerating-a-single-module)
8. [Using the Generated Test Cases for UAT](#8-using-the-generated-test-cases-for-uat)
9. [Setting Up on a New Project](#9-setting-up-on-a-new-project)
10. [Making the Command Available Globally](#10-making-the-command-available-globally)
11. [Troubleshooting](#11-troubleshooting)
12. [Glossary](#12-glossary)

---

## 1. Introduction

### What This System Does

This system uses **Claude Code** and the **Playwright MCP browser** to automatically navigate the LandBank CRM application, observe the real user interface screen by screen, and generate a complete set of **UAT-ready test cases** — without any manual copying, guessing, or document editing.

Instead of a business analyst manually clicking through the system and writing down what they see, Claude does the navigation and observation automatically, producing a structured test case document in your organisation's format.

### Why This Approach

| Traditional approach | This approach |
|---|---|
| BA manually navigates each screen | Claude navigates automatically using the MCP browser |
| Field names typed from memory or screenshots | Field names copied verbatim from the live DOM |
| Test cases become outdated when UI changes | Re-run the command to regenerate current test cases |
| Hours of writing per module | Minutes per module |
| Risk of incorrect labels or missed fields | Every label comes from a live browser snapshot |

### What It Produces

A Markdown document containing structured UAT test cases, one per workflow module, following this format per test case:

- **Test Case Information** — ID, category, date, created by, user type
- **Requirements Covered** — numbered list of what the test verifies
- **Test Purpose** — a paragraph describing what this test confirms end-to-end
- **Test Steps** — `# | Test Steps | Expected Results | Actual Results`
- **Pass / Fail Criteria** — summary checklist for the UAT lead

---

## 2. Installation and Setup

Follow these steps exactly to set up the system on a new machine.

### Step 1 — Install Node.js

Node.js is required to run Playwright and the MCP server.

1. Go to [https://nodejs.org](https://nodejs.org) and download the **LTS** version
2. Run the installer with default settings
3. Verify the installation by opening a terminal and running:
   ```
   node --version
   npm --version
   ```
   Both commands should return a version number (e.g. `v20.x.x` and `10.x.x`).

---

### Step 2 — Install Claude Code

Claude Code is the CLI tool that runs the commands and controls the browser.

1. Open a terminal and run:
   ```
   npm install -g @anthropic-ai/claude-code
   ```
2. Verify by running:
   ```
   claude --version
   ```
3. On first launch, run `claude` and follow the prompts to authenticate with your Anthropic account.

---

### Step 3 — Clone or Copy the Project

Clone the repository or copy the project folder to your machine. The project should contain:

```
land-bank-tests/
  .claude/
    commands/
      create-uat.md        ← the command file
    UAT-GENERATION-USER-MANUAL.md
    UAT-CREATION-MANUAL.md
  .mcp.json                ← Playwright MCP configuration
  package.json
  playwright.config.ts
  tests/
  ...
```

---

### Step 4 — Install Project Dependencies

Open a terminal in the project root folder and run:

```
npm install
```

This installs Playwright and all other project dependencies listed in `package.json`.

---

### Step 5 — Install Playwright Browsers

After installing dependencies, install the browser binaries that Playwright needs:

```
npx playwright install
```

This downloads Chromium, Firefox, and WebKit. The MCP browser uses **Microsoft Edge** for this project — if Edge is not already installed on your machine, install it from [https://www.microsoft.com/edge](https://www.microsoft.com/edge).

---

### Step 6 — Verify the `.mcp.json` File

The `.mcp.json` file in the project root tells Claude Code which MCP servers to use. Confirm it contains the following:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--browser", "msedge"]
    }
  }
}
```

This configures the Playwright MCP server to launch Microsoft Edge. If you prefer a different browser, replace `"msedge"` with `"chromium"` or `"firefox"`.

> **Note:** The `@playwright/mcp` package is fetched via `npx` on first use — no separate install step is needed for the MCP server itself.

---

### Step 7 — Verify Claude Code Picks Up the MCP Server

1. Open a terminal in the project root
2. Run `claude`
3. Once Claude Code starts, type `/mcp` and press Enter
4. You should see `playwright` listed as an available MCP server with status **connected**

If it is not listed, check that `.mcp.json` is in the project root (not inside a subfolder) and that Node.js can resolve `npx`.

---

### Step 8 — Confirm the Command File is Available

1. Inside the Claude Code session, type `/create-uat` and press Enter
2. Claude should begin the observation sequence (navigating to the LandBank CRM login page)
3. If you see "Unknown command", confirm the file exists at `.claude/commands/create-uat.md`

---

### Prerequisites Summary

| Requirement | How to Verify |
|---|---|
| Node.js installed | `node --version` returns a version number |
| Claude Code installed | `claude --version` returns a version number |
| Project dependencies installed | `npm install` completed without errors |
| Playwright browsers installed | `npx playwright install` completed |
| Microsoft Edge installed | Edge is available on the machine |
| `.mcp.json` present | File exists in project root with playwright entry |
| MCP server connected | `/mcp` inside Claude Code shows `playwright` as connected |
| Command file present | `.claude/commands/create-uat.md` exists |
| LandBank CRM access | Can log in at `https://landbankcrm-adminportal-qa.shesha.app/` as `fatima.abrahams@landbank.co.za` |

---

## 3. How the System Works

When you type `/create-uat`, the following sequence runs automatically:

```
Step 0 — Login
  Claude opens Edge and navigates to the LandBank CRM login page
  Logs out of any existing session first, then logs in fresh as the RM/CBA user
  Confirms the dashboard is visible before proceeding

Step 1–6 — Module Observation Loop
  For each module (Lead, Pre-Screening, Opportunity, Consent, Verification, Checklist):
    → Navigate to the relevant screen
    → Take a browser snapshot (reads the live page DOM)
    → Record field labels, button text, tab names, status values, error messages
    → Trigger key interactions (open modals, click buttons) to observe system responses
    → Record success messages, error messages, and state changes
    → Write observations to a draft file after each step (prevents data loss)

Step 7 — Document Generation
  Compile all observations into structured test case format
  Write Expected Results using exact UI text observed
  Write TBD in every Actual Results cell (filled by human testers during UAT)

Step 8 — Save Output
  Auto-detect the latest version number from existing files in .claude/
  Save the document as .claude/UAT-INDIVIDUAL-APPLICATION-TEST-CASES-V[N].md
  Report how many test cases were generated
```

**Nothing is guessed.** Every field name, button label, status value, and notification text in the output document comes from a live browser snapshot of the actual application.

### Known Behaviours the System Handles Automatically

The command file contains rules for UI behaviours discovered during live testing. These are followed automatically and do not require human intervention:

| Behaviour | Rule |
|---|---|
| Opportunity page is read-only by default | Always clicks Edit before filling any fields |
| Marital Status auto-populates as Married | Always overrides to Single to prevent spouse validation error |
| Some Client Info fields are not pre-filled from the lead | Fills all visible fields on Client Info tab, not just required ones |
| Products field uses an entity picker | Clicks field to open picker dialog, then double-clicks to select |
| Sources Of Income dropdown blocks Add button | Presses Escape to close the dropdown before clicking Add Loan Purpose |
| KYC Verification tab has no Submit button | Clicks Close after selecting Approve (not Submit) |
| Pre-Onboarding task only appears after Finalise Verification | Completes Step 5 fully before looking for the checklist task |

---

## 4. First-Time Setup — Running the Discovery Session

The command file cannot be complete before you have run through the system at least once. Dynamic forms, unexpected UI behaviours, and workflow dependencies can only be discovered by actually navigating the live application. This section explains the two-phase process used to build a reliable command file.

---

### Why You Cannot Write the Command File Upfront

The LandBank CRM uses dynamic forms — selecting one field reveals new fields, and some fields behave differently from standard HTML controls (Ant Design dropdowns, entity pickers, conditional sub-questions). You cannot know these behaviours until you encounter them. Examples discovered during the first live session:

| Discovered during live run | Rule added to command file |
|---|---|
| Marital Status auto-populates as Married from the ID lookup, which triggers a spouse email validation error | Always override Marital Status to Single |
| Sources Of Income dropdown overlay blocks the Add Loan Purpose button if not closed | Press Escape to close the dropdown before clicking Add |
| Products field is an entity picker, not a standard dropdown | Click to open picker dialog, then double-click to select |
| Some Client Info fields are not pre-filled from the lead data | Fill all visible fields, not just required ones |
| KYC Verification tab has no Submit button | Click Close after selecting Approve — not Submit |
| Pre-Onboarding Checklist task only appears after Finalise Verification Outcomes | Complete Step 5 fully before looking for the checklist task |

None of these could have been written into the command file without first running through the system and encountering them.

---

### Phase 1 — The Discovery Run

**Goal:** Run through the full workflow once, with you present, to surface all unknown behaviours.

**The command file at this stage** contains the minimum needed to start:
- The application URL and login credentials
- The sequence of steps to follow
- The output format for the test case document

**Your role during the discovery run:**
- Stay present and watch Claude navigate the system
- When Claude makes a wrong assumption or gets stuck, intervene immediately — tell Claude what the correct action is
- When a field behaves unexpectedly, explain the rule (e.g. "always select Single for Marital Status")
- When Claude completes a step correctly but you know it only works under specific conditions, call that out
- Note anything that surprised you — those are the rules that need to go into the command file

**You do not need to let Claude fail first.** If you know a step will fail before Claude attempts it, stop Claude and give the rule upfront.

---

### Phase 2 — Consolidating the Discoveries

After the discovery run is complete, tell Claude:

> *"Now that you have a clear picture of what needs updating, please rewrite the command file with everything learned from this live session."*

Claude will:
1. Review all the corrections, interventions, and observations from the session
2. Rewrite the command file with all discovered behaviours added as permanent rules under **Known UI Behaviours (Do Not Skip)**
3. Update any step instructions that were wrong or incomplete
4. Update the output format if needed

From this point, the command file is self-sufficient. The next run requires far less intervention and can be triggered by any team member, not just the person who ran the discovery session.

---

### The Two-Phase Cycle

```
Phase 1 — Discovery Run
  Minimal command file → Run /create-uat → Stay present
  Intervene at each unexpected behaviour → Note corrections and rules

                        ↓

Phase 2 — Consolidation
  "Rewrite the command file with everything learned"
  All discovered rules baked in as permanent Known UI Behaviours

                        ↓

Ongoing — Guided Runs
  Run /create-uat at any time → Minimal intervention needed
  Re-enter Phase 1 only when the application changes significantly
```

---

### When to Run Another Discovery Session

You do not need to repeat Phase 1 for every run. Only re-enter the discovery phase when:

| Event | Action |
|---|---|
| A new workflow step is added to the application | Add the new step to the command file, run a discovery session for that step only |
| A screen is significantly redesigned | Run a targeted discovery session for the affected module using `/create-uat [module]` |
| New validation rules or dynamic behaviours are introduced | Run the affected module, observe the behaviour, then consolidate |
| The command is being set up on a new application entirely | Start from Phase 1 with a fresh minimal command file |

---

## 5. Running the Command (Guided Runs)

### Full Run — All Modules

1. Open your terminal in the project directory
2. Launch Claude Code:
   ```
   claude
   ```
3. Type the command and press Enter:
   ```
   /create-uat
   ```
4. Claude will open the browser and begin the observation sequence.

5. **There is one point where human input is required:** After clicking **Request OTP** during Lead creation, Claude will pause and ask you to provide the OTP received by the test email address. Enter it in the Claude Code terminal when prompted. All other steps run without interruption.

6. When complete, Claude will confirm:
   - How many test cases were generated
   - The path to the output file
   - Any modules that could not be observed (e.g. no Inbox task available for that stage)

### What You Will See

While the command runs, Claude will describe each navigation step in the terminal:
- "Navigating to Leads list..."
- "Snapshot captured — observed fields in Add New Lead modal..."
- "Opening Pre-Screening questionnaire..."
- "Recording 7 questions..."

You do not need to interact with the browser during this process except to provide the OTP when prompted.

---

## 6. Understanding the Output

The generated file is saved at:
```
.claude/UAT-INDIVIDUAL-APPLICATION-TEST-CASES-V[N].md
```
The version number is auto-incremented each run (V4 → V5 → V6, etc.).

### File Structure

```
# LandBank CRM – UAT Test Cases: Individual Loan Application Journey
  → Header with module info, date, version, target environment

## Journey Overview
  → Summary table listing all 6 test cases and which user type they apply to

# TC-VN-001 – Create a Lead with OTP Consent
  → Test Case Information
  → Requirements Covered
  → Test Purpose
  → Test Steps
  → Pass / Fail Criteria

# TC-VN-002 – Pre-Screening Questionnaire and Lead Conversion
  ...

# TC-VN-003 – Capture Opportunity Details and Initiate Loan Application
  ...

# TC-VN-004 – Collect Applicant Consent (Electronic OTP or Manual Upload)
  ...

# TC-VN-005 – Review and Approve Verification Outcomes
  ...

# TC-VN-006 – Complete the Pre-Onboarding Checklist
  ...
```

### Test Case Information Table

Each test case opens with:

| Field | Value |
|---|---|
| Test Case ID | TC-VN-XXX |
| Created By | Yohannes Libelo |
| Category | [category] |
| Creation Date | [date generated] |
| Test Type | Functional Testing (UAT) |
| User Type | RM/CBA |

### Test Steps Table

Each test step row follows this format:

| # | Test Steps | Expected Results | Actual Results |
|---|---|---|---|
| 1 | The action the tester performs | What the system must do for this step to pass | TBD |

> **Actual Results** always contains **TBD** in the generated document. Human testers replace TBD with what actually happened during the UAT session.

### Reading the Pass / Fail Criteria

At the end of each test case is a summary table:

| Criterion | Pass Condition |
|---|---|
| [What the UAT lead checks] | [What the system must show or do for this to be a pass] |

The UAT lead uses this table to make the overall pass/fail decision for the test case after all steps are executed.

### Converting to Word

The output is a Markdown file. To convert it to a Word document:

1. Open the `.md` file in VS Code
2. Install the **Markdown PDF** or **Pandoc** extension
3. Export to `.docx`

Alternatively, paste the Markdown content into any Markdown-to-Word converter tool.

---

## 7. Regenerating a Single Module

When a specific screen in the application changes (new fields, renamed buttons, updated status labels), you do not need to regenerate the entire document. Use the module argument to target only the affected section:

| Command | What it regenerates |
|---|---|
| `/create-uat lead` | TC-001 – Create a Lead with OTP Consent |
| `/create-uat prescreening` | TC-002 – Pre-Screening Questionnaire |
| `/create-uat opportunity` | TC-003 – Opportunity + Initiate Loan Application |
| `/create-uat consent` | TC-004 – Collect Applicant Consent |
| `/create-uat verification` | TC-005 – Verification Outcomes |
| `/create-uat onboarding` | TC-006 – Pre-Onboarding Checklist |

### When to Regenerate

| Event | Action |
|---|---|
| A field is added or removed from a screen | Regenerate that module |
| A button or tab is renamed | Regenerate that module |
| A status label changes | Regenerate the affected module |
| A new step is added to the workflow | Add the new module to the command file, then run it |
| Before every UAT session | Run `/create-uat` to confirm all test cases reflect the current UI |
| After a system release or deployment | Re-run all modules |

---

## 8. Using the Generated Test Cases for UAT

### Preparing for a UAT Session

1. Run `/create-uat` to generate the latest test cases
2. Review the output file — confirm field names and button labels match the current UI
3. Convert the Markdown to Word if required by your organisation's UAT process
4. Distribute the document to UAT testers

### During UAT

Each tester works through the Test Steps table for their assigned test case:
1. Perform the action described in the **Test Steps** column
2. Observe what the system does
3. Replace **TBD** in the **Actual Results** column with what actually happened
4. Compare the Actual Results to the Expected Results
5. Mark the step as Pass or Fail

### After UAT

The UAT lead reviews the **Pass / Fail Criteria** table at the end of each test case and records the overall test case outcome (Pass / Fail / Blocked).

Blocked = the test case could not be executed, for example because a prerequisite step failed.

---

## 9. Setting Up on a New Project

To use this workflow on a different project or system:

### Step 1 — Copy the command file
Copy `.claude/commands/create-uat.md` into the new project at the same path:
```
new-project/.claude/commands/create-uat.md
```

### Step 2 — Create the `.mcp.json` file
Create a `.mcp.json` file in the new project root:
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--browser", "msedge"]
    }
  }
}
```
Replace `"msedge"` with `"chromium"` or `"firefox"` if preferred.

### Step 3 — Update the application URL
Open the command file and replace the LandBank URL with your target system's URL:
```
# Find:
Navigate to `https://landbankcrm-adminportal-qa.shesha.app/`

# Replace with:
Navigate to `https://[your-system-url]`
```

### Step 4 — Update the login credentials
```
# Find:
log in as `fatima.abrahams@landbank.co.za` / `123qwe`

# Replace with:
log in as `[uat-user@your-org.com]` / `[password]`
```

### Step 5 — Rewrite the module navigation instructions
The instructions in the command file describe how to navigate the LandBank CRM specifically (menu names, URL paths, button labels). Replace each module's navigation instructions with the equivalent steps for your system.

Keep the observation pattern the same:
1. Navigate to the screen
2. Take a snapshot
3. Record what you see
4. Trigger the key action
5. Record the response

### Step 6 — Update the output file path
In the command file, change the output file name to match your project:
```
# Find:
UAT-INDIVIDUAL-APPLICATION-TEST-CASES-V[N].md

# Replace with:
UAT-[YOUR-MODULE-NAME]-TEST-CASES-V[N].md
```

### Step 7 — Run and review
Type `/create-uat` in the new project and review the output to confirm the observations are accurate.

---

## 10. Making the Command Available Globally

By default, a command in `.claude/commands/` only works in that specific project folder. To make `/create-uat` available in every project on your machine:

### Windows
Copy the command file to:
```
C:\Users\[YourName]\.claude\commands\create-uat.md
```

### Mac / Linux
Copy the command file to:
```
~/.claude/commands/create-uat.md
```

Once placed there, `/create-uat` is available in every Claude Code session regardless of which project you have open.

### For Teams
To share commands across a team, maintain the command files in a shared repository and instruct team members to copy them to their global `~/.claude/commands/` folder. This ensures everyone uses the same version of the command.

---

## 11. Troubleshooting

### Edge is already running — browser fails to launch

**Symptom:** Command starts but immediately fails with a browser error or "Opening in existing browser session."

**Fix:** Close all Microsoft Edge windows completely, then re-run `/create-uat`.

### MCP server not connected

**Symptom:** Claude Code starts but `/mcp` shows playwright as disconnected or missing.

**Fix:**
1. Confirm `.mcp.json` exists in the project root (not in a subfolder)
2. Confirm Node.js and `npx` are installed and accessible in your terminal
3. Try running `npx @playwright/mcp@latest --version` in your terminal to confirm the package resolves correctly
4. Restart Claude Code and check `/mcp` again

### Inbox has no tasks available for a module

**Symptom:** Claude reports "No [consent / verification / onboarding] task found in Inbox."

**Cause:** The Inbox only shows tasks that are currently in progress. If no application is at that workflow stage, Claude cannot observe that screen.

**Fix:** Ensure a test application has been progressed to the required stage before running the command, or run that module separately once an application reaches that stage using `/create-uat [module]`.

### Field names in the output don't match what testers see

**Symptom:** A tester reports that a button or field has a different label than what is in the test case.

**Cause:** The UI was updated after the test cases were generated.

**Fix:** Re-run `/create-uat [module]` for the affected module to regenerate that test case with the current UI.

### The command file is not found

**Symptom:** Typing `/create-uat` produces "Unknown command" or no response.

**Cause:** The command file is either missing or not in the correct folder.

**Fix:** Confirm the file exists at `.claude/commands/create-uat.md` within the project directory, or at the global path if you intended it to be a global command.

### Login fails during the command run

**Symptom:** Claude reports being unable to log in or the dashboard does not load.

**Cause:** Credentials in the command file may be incorrect or the environment may be unavailable.

**Fix:** Verify the credentials in `.claude/commands/create-uat.md` under Step 0 and confirm the target URL is accessible from your machine.

### OTP not received during Lead creation

**Symptom:** Claude pauses for the OTP but the email does not arrive.

**Cause:** The test email address used during Lead creation may not be a real inbox, or the OTP email was delayed or filtered.

**Fix:** Ensure the email address entered during Lead creation is a real inbox you can access. Check spam/junk folders. If still not received, create the lead again with a different email address.

---

## 12. Glossary

| Term | Definition |
|---|---|
| **MCP** | Model Context Protocol — the integration that allows Claude Code to control a real browser |
| **Playwright** | The browser automation framework used by the MCP browser tool |
| **Snapshot** | An accessibility-tree representation of a live web page — captures all text, labels, roles, and interactive elements |
| **Slash command** | A shortcut typed in the Claude Code terminal (e.g. `/create-uat`) that triggers a predefined set of instructions |
| **Module** | One section of the application workflow — maps to one test case |
| **UAT** | User Acceptance Testing — the process by which business users verify that a system meets requirements before sign-off |
| **Expected Results** | What the system is supposed to do in response to a test step — written from live observation |
| **Actual Results** | What the system actually did during the UAT session — filled in by the human tester (starts as TBD) |
| **Pass / Fail Criteria** | A summary checklist used by the UAT lead to determine the overall outcome of a test case |
| **Entity picker** | A UI input component that opens a search dialog to select a related record (e.g. selecting a product or a user) |
| **DOM** | Document Object Model — the internal structure of a web page that the browser snapshot reads |
| **Global command** | A slash command stored in `~/.claude/commands/` that is available in all Claude Code projects |
| **TBD** | To Be Determined — placeholder in the Actual Results column, replaced by the tester during UAT |
| **.mcp.json** | Configuration file in the project root that tells Claude Code which MCP servers (e.g. Playwright) to connect to |

---

*End of User Manual*
