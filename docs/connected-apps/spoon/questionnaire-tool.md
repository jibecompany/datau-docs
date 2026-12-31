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

??? info "Install on mobile"
    To install it on a mobile device follow these steps:

    **Scan the QR code with your phone camera:**

    ![Questionnaire Tool QR code](../../assets/questionnaire-qr.png){ width="260" }

    **iOS:** Share button |↑| → "Add to Home Screen"

    **Android:** Menu button ⋮ → "Add to Home Screen" or "Install app"

1. Navigate to [https://forms.datau.jibe.cloud](https://forms.datau.jibe.cloud), or open it from
   the SPOON Dashboard or from the mobile app.
2. Log in with your DataU account.
3. The home screen shows **Welcome, [Name]!**. If the Questionnaire Tool is not linked to DataU yet,
   click **Connect Questionnaire Tool** to link it — you need to do this before you get started.
4. Once linked, the home screen lists your questionnaires.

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
  Newest release first. Copy a block for each new release, inside the "All versions" box; write the version heading
  as <h3 class="dx-release">vX.Y.Z</h3> (brand colour, and kept out of the right-hand table of contents).
  Keep the summary to one plain-language sentence;
  each bullet is under one of Features/Bug Fixes/Chores/Documentation/Refactors followed by what changed and why it matters.
-->

??? info "All versions"

    <h3 class="dx-release">v2.3.0</h3>

    Version 2.3.0 is a minor update for questionnaire autosave in the builder.

    **Features**

    - builder: autosave changes and remove the Save button
    - builder: start new questionnaires and questions with placeholder titles
    - builder: stop autosave and ask to reload when the questionnaire was changed elsewhere
    - admin: let researchers who are admins see the Data Descriptions page

    <h3 class="dx-release">v2.2.1</h3>

    Version 2.2.1 is a patch release fixing data-lake uploads.

    **Bug Fixes**

    - data lake: upload responses as soon as they are submitted
    - consent: ask for consent again when a question has no granted answer

    <h3 class="dx-release">v2.2.0</h3>

    Version 2.2.0 is a minor update introducing the single logout functionality.

    **Features**

    - auth: log out of all SPOON tools and DataU at once (single logout)

    <h3 class="dx-release">v2.1.0</h3>

    Version 2.1.0 is a minor update adding AI translation features.

    **Features**

    - translation: translate a questionnaire into another language with Make a copy
    - translation: translate a questionnaire's content by changing the app language
    - builder: customise the label of the "Other" option
    - viewer: collapse the consent card after permission is given
    - home: show formatted descriptions and coloured Owner/Collaborator labels on cards
    - builder: name empty options "Option 3", "Row 2" instead of leaving them blank
    - share: explain why a draft's link can't be copied yet

    **Bug Fixes**

    - preview: show placeholders for empty titles and descriptions
    - responses: show collaborators and admins only their own response
    - viewer: scroll wide scales inside their row on phones
    - export: disable Export CSV when there are no responses
    - builder: fix saving questionnaires with older photo questions

    <h3 class="dx-release">v2.0.0</h3>

    Version 2.0.0 is a major update changing the way data nodes are assigned to questions.

    **Features**

    - builder: assign each question's data node with AI, with a manual fallback
    - builder: turn each photo upload zone into its own question with its own consent
    - publish: publish a legal policy for each question
    - admin: add a Data Descriptions page to review, filter and export process descriptions

    <h3 class="dx-release">v1.1.0</h3>

    Version 1.1.0 lets respondents give consent for all of a questionnaire's data in one step.

    **Features**

    - consent: request permission for all of a questionnaire's data types in one batch
    - builder: lock a questionnaire's structure once it is published

    **Bug Fixes**

    - consent: keep the consent card visible until permission is granted
    - viewer: stop "Questionnaire not found" flashing while loading

    <h3 class="dx-release">v1.0.9</h3>

    **Features**

    - builder: reorder grid rows and headings by drag and drop
    - export: add a DataU id header row to the CSV export

    <h3 class="dx-release">v1.0.7</h3>

    **Features**

    - connect: connect to DataU in the same tab and return to the questionnaire
    - app: always serve the latest version to returning users

    <h3 class="dx-release">v1.0.4</h3>

    **Features**

    - builder: add photo upload questions with type and size limits
    - builder: choose the question type first and offer only matching data types (v1.0.5)

    <h3 class="dx-release">v1.0.3</h3>

    **Features**

    - builder: add multiple-choice grid questions
    - viewer: show a progress bar
    - preview: make the builder preview interactive and widen the viewer

    <h3 class="dx-release">v1.0.2</h3>

    **Features**

    - data lake: anonymise responses with the Personal Data Analyser (PDA) before upload

    <h3 class="dx-release">v1.0.0</h3>

    First stable release.

    <h3 class="dx-release">v0.0.28</h3>

    **Bug Fixes**

    - builder: fix the delete dialog not loading the questionnaire

    <h3 class="dx-release">v0.0.27</h3>

    **Bug Fixes**

    - responses: show a questionnaire's responses only to its owner, collaborators and admins

    <h3 class="dx-release">v0.0.26</h3>

    **Features**

    - builder: add labels to intermediate scale points

    <h3 class="dx-release">v0.0.25</h3>

    **Refactors**

    - app: split questionnaire management from the respondent flow and remove reactstrap

    <h3 class="dx-release">v0.0.24</h3>

    **Chores**

    - app: remove the service worker so returning users no longer get an old version

    <h3 class="dx-release">v0.0.23</h3>

    **Bug Fixes**

    - builder: fix saving question images

    <h3 class="dx-release">v0.0.22</h3>

    **Features**

    - responses: keep responses when shared data is removed, and show why an answer has no data
    - consent: keep an audit of permissions

    <h3 class="dx-release">v0.0.21</h3>

    **Features**

    - api: add an integration API for other services

    <h3 class="dx-release">v0.0.20</h3>

    **Features**

    - consent: ask for consent before a questionnaire is submitted
    - viewer: fill in answers automatically from data already shared
    - app: new icon and name for the mobile home-screen shortcut

    <h3 class="dx-release">v0.0.19</h3>

    **Features**

    - export: add data id descriptions to the CSV header and show dates in local time

    <h3 class="dx-release">v0.0.18</h3>

    **Features**

    - home: show the published status on questionnaire cards

    **Bug Fixes**

    - builder: stop a copy inheriting the original's data id and published status

    <h3 class="dx-release">v0.0.17</h3>

    **Features**

    - app: add Slovenian

    <h3 class="dx-release">v0.0.16</h3>

    **Features**

    - data lake: send responses to the Spoon Data Lake, tokenising personal data

    <h3 class="dx-release">v0.0.15</h3>

    **Features**

    - home: show researchers the questionnaires they responded to
    - home: show a role badge on questionnaire cards
    - admin: approve suggested data types

    <h3 class="dx-release">v0.0.14</h3>

    **Features**

    - builder: suggest new data types for approval

    <h3 class="dx-release">v0.0.13</h3>

    **Features**

    - builder: pick a data id from a searchable list with collapsible groups

    <h3 class="dx-release">v0.0.12</h3>

    **Features**

    - builder: add an "Other" option with free text to multiple choice and checkbox questions

    <h3 class="dx-release">v0.0.11</h3>

    **Features**

    - viewer: let researchers respond to questionnaires they don't own

    <h3 class="dx-release">v0.0.10</h3>

    **Features**

    - builder: group data ids by category in the selector

    <h3 class="dx-release">v0.0.9</h3>

    **Features**

    - home: add more information to the home page, for signed-in and signed-out visitors
    - app: show the language switcher before sign-in

    <h3 class="dx-release">v0.0.8</h3>

    **Documentation**

    - docs: replace the placeholder Terms & Conditions

    <h3 class="dx-release">v0.0.7</h3>

    **Features**

    - consent: retry the permission flow when it was abandoned in DashboardU

    <h3 class="dx-release">v0.0.6</h3>

    **Chores**

    - app: build app links from the environment's domain

    <h3 class="dx-release">v0.0.5</h3>

    **Features**

    - viewer: keep headers visible while scrolling
    - viewer: validate each answer when it is given

    <h3 class="dx-release">v0.0.4</h3>

    **Features**

    - responses: save responses only after permission is approved
    - builder: cleaner question builder layout
    - builder: allow collaborators to be edited at any time
    - app: add the EU logo to the footer

    **Bug Fixes**

    - builder: fix editing a copy of a published questionnaire
    - responses: fix responses for citizens

    <h3 class="dx-release">v0.0.3</h3>

    **Features**

    - data: register data types created by questionnaires in the DataU data graph

    **Bug Fixes**

    - builder: fix publishing and deleting questions

    <h3 class="dx-release">v0.0.2</h3>

    **Bug Fixes**

    - auth: tie the DataU connection link to the signed-in user, so no one else can use it

    **Chores**

    - app: also publish the Docker image with the latest tag

    <h3 class="dx-release">v0.0.1</h3>

    First release.

    **Features**

    - builder: create questionnaires with text, multiple choice, checkbox, dropdown, ranking and rating questions
    - builder: add images to questions
    - builder: publish and delete questionnaires
    - builder: invite collaborators; only owners can delete
    - home: show questionnaires by user role
    - auth: sign in with DataU
