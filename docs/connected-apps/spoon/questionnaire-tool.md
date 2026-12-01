# Questionnaire Tool

## Overview

The **Questionnaire Tool** referred to in WP2 documentation as the *Questionnaire Generator* — is the researcher-facing survey
platform of the SPOON toolset.

It lets research teams design, publish, and manage multi-format questionnaires that collect data on
citizens' food habits, shopping behaviours, dietary preferences, and attitudes toward food labels
and sustainability. Partners across the 16-partner SPOON consortium use this tool to build their
study instruments rather than building their own data-collection apps.

Questionnaires are distributed to citizen participants via a **shareable link**. Responses are
collected securely and linked to citizen DataU accounts, ensuring consent-based data handling
throughout. Collected data can be exported as CSV and uploaded to the Spoon Data Lake for anonymised
analysis.

## Getting started

1. Navigate to [https://forms.datau.jibe.cloud](https://forms.datau.jibe.cloud), or open it from
   the SPOON Dashboard.
2. Log in with your DataU account.
3. The home screen shows **Welcome, [Name]!**. If the Questionnaire Tool is not linked to DataU yet,
   click **Connect Questionnaire Tool** to link it — you need to do this before you get started.
4. Once linked, the home screen lists your questionnaires.

??? info "Install on mobile"
    To install it on a mobile device follow these steps:

    !!! info dx-fit "Scan the QR code with your phone camera"
        ![Questionnaire Tool QR code](../../assets/questionnaire-qr.png){ width="260" }

    **iOS:** Share button |↑| → "Add to Home Screen"

    **Android:** Menu button ⋮ → "Add to Home Screen" or "Install app"

## Citizen View
Citizens see only the questionnaires they have responded to. The view is **read-only** and shows no creation options.

!!! info "Figure 2.1a — Questionnaire Tool (citizen view) before it is connected to DataU"
    ![Questionnaire Tool connect prompt, web](../../assets/connect-forms-web_framed.png){ width="75%" }
    ![Questionnaire Tool connect prompt, mobile](../../assets/connect-forms-mobile_framed.png){ width="23%" }
    { .dx-pair-row }

!!! info "Figure 2.1b — Questionnaire Tool (citizen view) listing the questionnaires you have responded to"
    ![Questionnaire Tool, citizen view, web](../../assets/forms-user-web_framed.png){ width="75%" }
    ![Questionnaire Tool, citizen view, mobile](../../assets/forms-user-mobile_framed.png){ width="23%" }
    { .dx-pair-row }

## Researcher View
Researchers are able to create, share and view all the responses for a questionnaire

### Managing questionnaires

The home page lists all questionnaires. Each card displays:

- Title and description
- **Status** — Published or Draft
- **Role** — Owner or Collaborator
- Number of questions and number of responses collected

### Actions available per questionnaire

- **View** — view the questionnaire as a respondent
- **Edit** — edit your own questionnaires or the ones you are a collaborator on
- **Make a copy** — copy another questionnaire as a new starting point, translated in a language of your choice
- **Responses** — view all submissions and export as CSV

!!! info "Figure 2.2 — Questionnaire Tool home (researcher) showing questionnaire cards with status, questions count and responses"
    ![Questionnaire Tool home, researcher, web](../../assets/forms-researcher-web_framed.png){ width="75%" }
    ![Questionnaire Tool home, researcher, mobile](../../assets/forms-researcher-mobile_framed.png){ width="23%" }
    { .dx-pair-row }

### Building a questionnaire

Click **Create a new Questionnaire** to open the Questionnaire Builder. The builder provides a title
field (max 255 characters) and a description field under **Questionnaire Settings**, and a **Create a new
Question** button.

### Supported question types

- **Short text** — free-text single-line answer
- **Multiple choice** — radio buttons, one answer only
- **Checkbox** — checkboxes, select all that apply
- **Dropdown** — select from a fixed list of options
- **Ranking** — drag-and-drop ordering with a maximum selection limit
- **Rating** — rate with a 1-5 star option
- **Linear Scale** — numeric rating with custom number of points and labels
- **Multiple Choice grid** — multiple statements with a scale for each
- **Image upload** — respondents upload photos

### Saving and publishing

- **Preview** — see the respondent view at any time
- **Save** — save a draft without publishing
- **Publish** — publish the questionnaire - available after first saving
- **Share** — generate a shareable link for respondents - available after publishing

!!! info "Figure 2.3 — Questionnaire Builder with title, description fields and Create a new Question button"
    ![Questionnaire Builder](../../assets/forms-builder-web_framed.png)

### Viewing & exporting responses

Open **Responses** on any questionnaire to see all submissions. Each response shows:

- Response number and submission timestamp
- **Submitted by** (email address of respondent)
- All answers, including "No Response" for skipped questions

Click **Export CSV** (top-right) to download all responses as a spreadsheet for external analysis.

!!! info "Figure 2.4 — Responses page showing individual submissions with timestamp, respondent email and all answers"
    ![Questionnaire responses page](../../assets/forms-responses-web_framed.png)

## Sidebar

- **Connected Apps** — quick link back to the SPOON Dashboard
- **Documents → Terms & Conditions** — platform T&Cs PDF
- Your user profile: name, email, initials avatar

## Release notes

<!--
  Newest release first. Copy the block below for each new release (keep { .dx-release }
  on the version heading — it gives it the brand colour).
  Keep the summary to one plain-language sentence for citizens and researchers;
  each bullet is **Feature name:** followed by what changed and why it matters.
  Optional: add a framed screenshot in an !!! info box under the summary.
-->

### v2.2.0 — 2026-11-30 { .dx-release }

Version 2.2.0 is a minor update introducing the single logout functionality.

**What's new**

- **Single Logout:** Logging out in one of the apps (SPOON tools or DataU) logs the user out from the other apps too so
that a user is always logged in with the same account across all applications.

### v2.1.0 — 2026-11-25 { .dx-release }

One-sentence summary of what this release brings.

**What's new**

- **AI Translation of the questionnaire's content:** researchers can now translate an existing questionnaire in another
  language through 'Make a copy' process; viewers can translate the questionnaire's content by changing the application language.
- **Customizable 'Other' label:** researchers can now customize label for the 'Other' option

**Improvements**

Version 2.1.0 is a minor update adding AI translation features.

- **Collapsible consent card:** the consent card is now collapsed by default after giving permission.

**Bug fixes**

- **Preview shown empty fields when nothing is filling in for some titles/descriptions:** preview now shows the placeholder values instead when no value was provided


### v2.0.0 — 2026-11-23 { .dx-release }

Version 2.0.0 is a major update changing the way data nodes are assigned to questions.

**What's new**

- **Data Node AI Registration with manual fallback:** the data node behind a question is now automatically chosen by an
AI making researchers' life easier when designing questionnaires.
