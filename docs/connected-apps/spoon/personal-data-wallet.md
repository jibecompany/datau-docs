# Personal Data Wallet

## Overview

The **Personal Data Wallet** is the citizen-facing data-control layer of the DataU platform.
It empowers you to take ownership of your personal data by storing it in a structured, categorised wallet that you fully control.

The wallet implements GDPR-rooted controls — **access, rectification, erasure, and portability** —
giving you genuine data sovereignty rather than passive participation. Rather than having data
collected in the background, you actively choose which data items to add, categorise each item, and
give **explicit consent** each time an item is saved and made available for sharing with a research
organisation or application.

The wallet covers a comprehensive range of food-related and sociodemographic data types — from basic
identity (name, age, address) to detailed food-behaviour attributes (planning persona, shopping
habits, food-label attitudes, dietary preferences, sustainability factors).

You can connect the wallet to the SPOON Dashboard and other apps, and at any point review what data
you have shared and with whom via [DashboardU](../../data-subjects/dashboardu.md).

## Getting started

??? info "Install on mobile"
    To install it on a mobile device follow these steps:

    **Scan the QR code with your phone camera:**

    ![Personal Data Wallet QR code](../../assets/wallet-qr.png){ width="260" }

    **iOS:** Share button |↑| → "Add to Home Screen"

    **Android:** Menu button ⋮ → "Add to Home Screen" or "Install app"


1. Navigate to [https://wallet.datau.jibe.cloud](https://wallet.datau.jibe.cloud), or open it from
   the SPOON Dashboard or from the mobile app.
2. Log in with your DataU account.
3. The home screen shows **Welcome, [Name]!**. If your wallet is not linked to DataU yet, click
   **Connect My Wallet** to link it — you need to do this before adding data.
4. Once linked, the home screen lists your data items by category. If no items exist yet, click
   **+ Create a new Data Item** to add your first one.


!!! info "Figure 3.1a — Home screen before the wallet is connected to DataU"
    ![Wallet home screen before connecting, web](../../assets/wallet-connect-web_framed.png){ width="75%" }
    ![Wallet home screen before connecting, mobile](../../assets/wallet-connect-mobile_framed.png){ width="23%" }
    { .dx-pair-row }

!!! info "Figure 3.1b — Home screen listing your data items by category"
    ![Wallet home screen with data items, web](../../assets/wallet-items-web_framed.png){ width="75%" }
    ![Wallet home screen with data items, mobile](../../assets/wallet-items-mobile_framed.png){ width="23%" }
    { .dx-pair-row }

## Creating a data item

Click **+ Create a new Data Item** to open the creation form with three fields:

- **Title** — select the type of data from a dropdown list.
- **Category** — classify the data: `IDENTITY`, `CONTACT`, `FINANCIAL`, `HEALTH`, or `MISC`.
- **Value** — enter the actual data value in the text area.

!!! info "Figure 3.2 — Create a new Data Item form with Title, Category, and Value fields"
    ![Create a new Data Item form, web](../../assets/wallet-create-web_framed.png){ width="75%" }
    ![Create a new Data Item form, mobile](../../assets/wallet-create-mobile_framed.png){ width="23%" }
    { .dx-pair-row }

!!! warning "Consent is mandatory"
    Click **Save** and you will be redirected to DataU to give consent for sharing this data item.
    This consent step is **mandatory** and ensures you explicitly authorise any use of your data.
    Click **Back** to cancel without saving.

## Sidebar

- **Connected Apps** — quick link back to the SPOON Dashboard
- **Documents → Terms & Conditions** — platform T&Cs PDF
- Your user profile: name, email, initials avatar, and **⋯** menu for account options
