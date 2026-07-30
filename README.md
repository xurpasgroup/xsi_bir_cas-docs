# XSI BIR CAS for ERPNext

XSI BIR CAS is an ERPNext extension that helps organizations in the Philippines implement a **Bureau of Internal Revenue (BIR) Computerized Accounting System (CAS)**. It provides BIR-compliant Books of Accounts, tax forms, configurable approval workflows, and supporting accounting features required for CAS implementations.

---

## Compatibility

The application is compatible with:

* ERPNext v15
* Frappe Framework v15
* HRMS v15

---

## Features

### BIR Accounting Submodule

After installation, the app adds a **BIR** submodule under the ERPNext **Accounting** module, providing centralized access to BIR reports, tax forms, configuration, and other CAS-related functionality.

![BIR Submodule under Accounting](docs/images/XSI_BIR_CAS_screenshot.png)

---

### BIR Books of Accounts

Generate BIR-compliant Books of Accounts reports, including:

* Sales Journal
* Purchase Journal
* Inventory Book
* General Journal
* General Ledger

---

### BIR Tax Forms

Generate PDF versions of the following BIR forms:

* BIR Form 2307
* BIR Form 0619-E
* BIR Form 0619-F
* BIR Form 1601-EQ
* BIR Form 1604-E
* BIR Form 1702-Q
* BIR Form 2550Q (Revised)
* BIR Form 1702-RT
* BIR Form 1600-PT-VAT
* BIR Form 2316 (Manual Entry)

---

### Sales Invoice Approval Workflow

The application includes a configurable **Preparer → Checker → Approver** workflow for Sales Invoices to support proper review, authorization, and segregation of duties.

The workflow consists of three levels of responsibility:

* **Preparer** – Creates and prepares the Sales Invoice before submitting it for review.
* **Checker** – Reviews the Sales Invoice for completeness and accuracy before endorsing it for approval.
* **Approver** – Performs the final review and approval before the Sales Invoice is submitted.

The workflow also supports electronic approval signatures and maintains a documented approval trail as part of the organization's internal accounting controls.

---

### CAS-Compliant Transaction Print Formats

The application includes CAS-compliant print formats for ERPNext transaction documents that satisfy Philippine BIR documentation requirements.

#### Sales Invoices

Sales Invoices may be printed using dedicated BIR-compliant formats based on the nature of the transaction:

* **Cash Invoice**
* **Charge Invoice**

The appropriate print format ensures that the document contains the information and control numbering required for CAS implementations.

#### Payment Entries

Payment Entries support BIR-compliant receipt formats for recording customer payments:

* **Acknowledgement Receipt**
* **Collection Receipt**

These print formats integrate with ERPNext Payment Entries and support CAS-compliant documentation for collections and official payment acknowledgements.

---

## Highlights

* BIR Books of Accounts
* BIR-compliant tax forms
* CAS-compliant Sales Invoice print formats
* CAS-compliant Payment Entry receipt formats
* Configurable Sales Invoice approval workflow
* Electronic approval signatures
* Centralized BIR configuration
* Philippine withholding tax support
* Native ERPNext v15 integration

---

## Installation

Install the application into your Frappe Bench:

```bash
bench get-app https://github.com/xurpasgroup/xsi_bir_cas.git
bench --site <site_name> install-app xsi_bir_cas
bench --site <site_name> migrate
```

---

## Configuration

After installation:

1. Complete the **BIR Settings**.
2. Configure company tax information.
3. Configure withholding tax accounts and tax templates.
4. Verify the fiscal year and Chart of Accounts configuration.
5. Configure the required users and assign the appropriate workflow roles:

   * Preparer
   * Checker
   * Approver

---

## Usage

Navigate to:

**Accounting → BIR**

to access:

* Books of Accounts reports
* BIR tax forms
* BIR configuration settings

Generate reports and forms by selecting the appropriate company and reporting period.

Sales Invoices can be processed through the configured **Preparer → Checker → Approver** workflow before final submission.

<!-- ---

## Screenshots

### BIR Workspace

*Add screenshot here*

### Sales Journal

*Add screenshot here*

### BIR Form 2307

*Add screenshot here*

### Sales Invoice Approval Workflow

*Add screenshot here* -->

---

## Disclaimer

This module assists in generating BIR reports and tax forms and implementing accounting controls required for a Computerized Accounting System (CAS). It does not replace professional accounting or tax advice. Users remain responsible for reviewing all generated reports, validating computed values, and ensuring compliance with current BIR regulations and issuances.

---

## For Inquiries

For product inquiries, demonstrations, licensing information, or technical assistance regarding **XSI BIR CAS**, please contact:

**Matthew Velmonte**
📧 Email: [matthew.velmonte@xurpas.com](mailto:matthew.velmonte@xurpas.com)
📱 Viber: +63 917 307 4863

We will be happy to assist you with product information, deployment options, implementation services, and licensing inquiries.

---

## License

Copyright © 2026 XSI.

This software is proprietary and confidential. All rights reserved.

No part of this software may be reproduced, distributed, modified, or transmitted in any form or by any means without the prior written permission of XSI.