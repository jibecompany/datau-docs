# Spoon Data Lake

## Overview

The **SPOON Data Lake** is the
centralised data repository for the SPOON research programme. A Jibe-owned component and a key
deliverable of Work Package 2, DataLake v1.0 was completed in **March 2026**. It stores, organises,
and provides access to **anonymised datasets** collected through SPOON studies from questionnaire responses.

The Data Lake is designed for research teams who need to explore aggregated, anonymised results from
citizen-participation studies. It is the bridge between raw data collection (the Questionnaire Tool)
and downstream analysis — a clean, structured, privacy-safe environment for browsing study results.

All personally identifiable information is automatically anonymised before storage, preserving analytical value
while remaining GDPR-compliant.

## Getting started

??? info "Install on mobile"
    To install it on a mobile device follow these steps:

    **Scan the QR code with your phone camera:**

    ![Spoon Data Lake QR code](../../assets/data-lake-qr.png){ width="260" }

    **iOS:** Share button |↑| → "Add to Home Screen"

    **Android:** Menu button ⋮ → "Add to Home Screen" or "Install app"

1. Navigate to [https://lake.datau.jibe.cloud](https://lake.datau.jibe.cloud) or open it from the SPOON Dashboard or from the mobile app.
2. Click **Explore the lake** to go directly to the Datasets list, or **Log in** (top-right) to
   authenticate.

## Browsing datasets

The Datasets page lists all uploaded files in a sortable table with columns:

- **ID** — unique numeric identifier (e.g. 1001, 1002)
- **Name** — dataset name, typically including a study-code suffix (e.g. `Demographics_2104`)
- **Upload Date** — date and time the dataset was uploaded
- **Actions** — eye icon (**👁**) to open and view the dataset

Sort columns by clicking the column headers. Click the back arrow (**←**) to return to the datasets
list from a detail view.

!!! note "Figure 4.1 — Data Lake datasets list with sortable columns"
    ![Data Lake datasets list](../../assets/data-lake-datasets.png)

!!! note "Figure 4.2 — Dataset detail view showing anonymised Planning Persona data"
    ![Data Lake dataset detail view](../../assets/data-lake-detail.png)

## Anonymisation

!!! warning "Researchers never see real personal identifiers"
    Sensitive fields are automatically anonymised before storage. For example, an address field appears
    as `[ADDRESS_b36f7056]` — a unique but non-identifiable token. This ensures GDPR compliance while
    preserving data structure for research purposes.
