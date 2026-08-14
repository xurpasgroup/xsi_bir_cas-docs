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

### BIR Books of Accounts / Audit

Generate BIR-compliant Books of Accounts and Audit reports, including:

* Sales Journal
* Purchase Journal
* Cash Receipts Journal
* Cash Disbursements Journal
* Inventory Book
* General Journal
* General Ledger
* Audit Trail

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
* CAS-compliant Audit Trail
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
bench build --app xsi_bir_cas
bench --site <site_name> migrate
```

### Build Application Assets

After installing the application, run:

```bash
bench build --app xsi_bir_cas
```

XSI BIR CAS includes client-side JavaScript that is loaded through Frappe's asset bundling system. Frappe compiles these JavaScript source files into browser-ready asset bundles during `bench build`.

Installing the application or running `bench migrate` does not guarantee that these bundled assets have been rebuilt. If `bench build` is not performed after installing or updating a version containing JavaScript changes, users may continue to receive an older version of the application's JavaScript or the required bundle may not be available.

For this reason, `bench build --app xsi_bir_cas` should be performed whenever the application is:

* installed on a new Frappe Bench;
* updated from the Git repository; or
* deployed with changes to its JavaScript or other bundled frontend assets.

After building the application, users may need to perform a hard refresh of their browser to clear previously cached assets.

---

## Updating the Application

When updating an existing installation, the recommended deployment sequence is:

```bash
cd ~/frappe-bench

git -C apps/xsi_bir_cas pull

bench build --app xsi_bir_cas

bench --site <site_name> migrate

bench restart
```

If the update includes Python package dependency changes, additional dependency installation may be required depending on the release.

### Sales Invoice Approval Workflow

XSI BIR CAS includes the **Sales Invoice Approval** workflow. The workflow may be enabled or disabled by the administrator depending on the organization's accounting procedures.

After running:

```bash
bench --site <site_name> migrate
```

verify that the **Sales Invoice Approval** workflow has retained its previous **Active/Inactive** setting.

Navigate to:

**Workflow → Sales Invoice Approval**

and check the **Is Active** setting.

For an existing installation, the workflow should remain in the state selected by the site administrator:

* If the workflow was **Active** before the update, verify that it remains **Active**.
* If the workflow was **Inactive** before the update, verify that it remains **Inactive**.

This check is important because application fixtures may include the Sales Invoice Approval workflow definition. Fixture synchronization occurs during migration, and changes to the application's fixture configuration may affect values stored in the site's Workflow record.

Do not enable the workflow automatically unless the organization intends to use the XSI BIR CAS Sales Invoice approval process.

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
6. If the organization will use the included Sales Invoice approval process, open **Sales Invoice Approval** under **Workflow** and enable **Is Active**.

The workflow may be left inactive for organizations that use a different Sales Invoice approval process.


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

## Support

For bug reports, feature requests, or questions regarding the application, please open an issue in this repository.

---

## License

Copyright © 2026 Xurpas Software Inc. All rights reserved.

This software is **proprietary and confidential**.

No part of this software, including its source code, documentation, designs, or related materials, may be reproduced, distributed, copied, modified, sublicensed, transmitted, disclosed, or otherwise used without the prior written permission of Xurpas Software Inc.

Unauthorized copying, distribution, modification, or use of this software is strictly prohibited.
