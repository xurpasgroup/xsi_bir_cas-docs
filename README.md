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

### BIR Tax Template Generator

XSI BIR CAS can automatically generate ERPNext tax configuration based on the application's **Alphanumeric Tax Code (ATC)** master data. This simplifies the setup of withholding taxes and helps ensure that tax templates used in transactions contain the ATC information required by BIR reports and DAT file generators.

The generator is available from **BIR Settings** and can create the required **Tax Categories** and corresponding tax templates for the selected company.

#### Generated Tax Categories

A **Tax Category** is automatically created for each applicable ATC using the same name as the ATC.

For example:

- `WC120` → Tax Category `WC120`
- `WC160` → Tax Category `WC160`

If the Tax Category already exists, the existing record is reused.

#### Generated Tax Templates

The generator can create:

- **Purchase Taxes and Charges Templates**
- **Sales Taxes and Charges Templates**

Each generated template is configured using information from the corresponding ATC, including:

- ATC
- Tax rate
- ATC description
- Applicable withholding tax account
- Tax Category

The generated tax rows store the ATC in `custom_atc`, allowing BIR reports and DAT generators to consistently identify the applicable withholding tax classification.

#### Withholding Tax Accounts

Before generating templates, configure the following accounts in **BIR Settings**:

- **Withholding Tax Payable Account** — used for withholding taxes on purchases
- **Withholding Tax Receivable Account** — used for withholding taxes on sales

The configured accounts must belong to the company selected in BIR Settings.

#### Existing Tax Configuration

The generator is designed to be non-destructive and can safely be run on sites with existing tax configuration.

If a Tax Category already exists, it is reused. If a tax template for the company is already associated with the corresponding Tax Category, template creation is skipped.

Existing templates are **not overwritten or modified**.

For example, if the site already contains a manually configured Purchase Taxes and Charges Template associated with Tax Category `WC160`, the generator will leave that template unchanged.

This allows the generator to be safely rerun when new ATCs are added without affecting previously configured tax templates.

---

### BIR DAT File Generators

Generate BIR-compatible DAT files for electronic submission and validation of withholding tax and related alphalist reports.

The application includes DAT file generators for:

- **Alphalist of Percentage Tax Withheld (1600-PT)**
- **Alphalist of Final Withholding VAT (1600-VT)**
- **Alphalist of Expanded Withholding Tax (1601-EQ)**
- **Alphalist of Final Withholding Tax (1601-FQ)**
- **Alphalist of Payees Subject to Expanded Withholding Tax (1604-E Schedule 3)**
- **Summary Alphalist of Withholding Taxes (SAWT)**

The DAT generators use accounting transactions recorded in ERPNext, including Purchase Invoices, Sales Invoices, and Payment Entries where applicable, to prepare the corresponding BIR submission data.

The **Summary Alphalist of Withholding Taxes (SAWT)** supports the preparation of withholding tax credit information from taxes withheld by customers and recorded against sales transactions.

---

### BIR Reconciliation of Listings for Enforcement (RELIEF)

Generate BIR RELIEF reports and corresponding DAT files for VAT reporting.

The application includes:

- **RELIEF Summary List of Purchases (SLP)**
- **RELIEF Summary List of Sales (SLS)**

#### Summary List of Purchases (SLP)

The SLP summarizes purchases by supplier and classifies transactions according to their BIR VAT treatment, including:

- VAT Exempt Purchases
- Zero-Rated Purchases
- VATable Services
- VATable Capital Goods
- VATable Other Goods
- Input Tax
- Purchases Subject to Final VAT Withholding

#### Summary List of Sales (SLS)

The SLS summarizes sales by customer and classifies transactions into:

- VAT Exempt Sales
- Zero-Rated Sales
- VATable Sales - Services
- VATable Sales - Capital Goods
- VATable Sales - Other Goods
- Output Tax

The RELIEF reports use the **BIR VAT Classification** configured on Item Tax Templates to distinguish VATable, Zero-Rated, and VAT Exempt transactions.

Transactions without the required BIR VAT classification are identified as **Unclassified** and must be corrected before the corresponding RELIEF DAT file can be generated.

---

### Sales / Purchase Invoice Approval Workflow

The application includes a configurable **Preparer → Checker → Approver** workflow for Sales / Purchase Invoices to support proper review, authorization, and segregation of duties.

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
* BIR DAT file generators
* BIR withholding tax Alphalists
* Summary Alphalist of Withholding Taxes (SAWT)
* BIR RELIEF Summary List of Purchases (SLP)
* BIR RELIEF Summary List of Sales (SLS)
* Configurable Sales / Purchase Invoice approval workflow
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

### Sales / Purchase Invoice Approval Workflow

XSI BIR CAS includes the **Sales Invoice Approval**  and **Purchase Invoice Approval** workflows. These workflows may be enabled or disabled by the administrator depending on the organization's accounting procedures.

After running:

```bash
bench --site <site_name> migrate
```

verify that the **Sales Invoice Approval** and **Purchase Invoice Approval** workflow have retained their previous **Active/Inactive** setting.

Navigate to:

**Workflow → Sales Invoice Approval**
**Workflow → Sales Purchase Approval**

and check the **Is Active** setting.

For an existing installation, the workflow should remain in the state selected by the site administrator:

* If the workflow was **Active** before the update, verify that it remains **Active**.
* If the workflow was **Inactive** before the update, verify that it remains **Inactive**.

This check is important because application fixtures may include the Sales / Purchase Invoice Approval workflow definitions. Fixture synchronization occurs during migration, and changes to the application's fixture configuration may affect values stored in the site's Workflow record.

Do not enable the workflow automatically unless the organization intends to use the XSI BIR CAS Sales / Purchase Invoice approval process.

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
6. If the organization will use the included Sales / Purchase Invoice approval process, open **Sales Invoice Approval** / **Purchase Invoice Approval** under **Workflow** and enable **Is Active**.

The workflow may be left inactive for organizations that use a different Invoice approval process.

### Item Tax Template Configuration for BIR VAT Reporting

The **RELIEF - Summary List of Purchases (SLP)** report uses the **Item Tax Template** assigned to each Purchase Invoice Item to determine the appropriate BIR VAT classification.

Before using the RELIEF reports and DAT File Generators, configure the Item Tax Templates used for purchases.

#### BIR VAT Classification

The application adds the **BIR VAT Classification** field to the ERPNext **Item Tax Template** doctype.

The BIR VAT Classification determines how Sales and Purchase Invoice Items are classified in BIR VAT reports and the **Reconciliation of Listings for Enforcement (RELIEF)** DAT file generators.

The supported classifications are:

- **VATable - Services** - VATable purchases of services.
- **VATable - Capital Goods** - VATable purchases of capital goods.
- **VATable - Other Goods** - VATable purchases of goods other than capital goods.
- **Zero Rated** - Transactions subject to 0% VAT.
- **VAT Exempt** - Transactions exempt from VAT.

For purchases, the specific VATable classification determines whether the amount is reported under **VATable Services**, **VATable Capital Goods**, or **VATable Other Goods** in the RELIEF Summary List of Purchases (SLP).

For sales, all three VATable classifications are reported as **VATable Sales** in the RELIEF Summary List of Sales (SLS).

Example:

| Item Tax Template | BIR VAT Classification | Tax Rate |
| --- | --- | ---: |
| Input VAT - Services 12% | VATable - Services | 12% |
| Input VAT - Capital Goods 12% | VATable - Capital Goods | 12% |
| Input VAT - Other Goods 12% | VATable - Other Goods | 12% |
| Zero Rated | Zero Rated | 0% |
| VAT Exempt | VAT Exempt | 0% |

The appropriate Item Tax Template should then be assigned to the applicable items or individual Sales/Purchase Invoice Items.

> **Important:** The RELIEF reports use the BIR VAT Classification rather than attempting to determine the VAT treatment from the tax rate alone. Missing or incorrect classifications may cause transactions to appear as **Unclassified**.

> **Important:** Zero Rated and VAT Exempt transactions must use their respective BIR VAT Classifications even though both may have a 0% tax rate.

#### Input VAT Account

For VATable purchase Item Tax Templates, configure the **Tax Rates** table with the appropriate Input VAT account.

The Account Name used for Input VAT must contain the text:

**`Input VAT`**

For example:

- `Input VAT`
- `Input VAT - CO`
- `11430 - Input VAT - CO`

The RELIEF Summary List of Purchases report uses the Input VAT account to identify and calculate the **Input Tax** associated with purchases.

> **Important:** If the VAT account name does not contain `Input VAT`, the tax amount may not be recognized as Input Tax by the RELIEF report.

#### Purchase Classification for RELIEF SLP

Purchase Invoice Items are reported according to their BIR VAT Classification:

| BIR VAT Classification | RELIEF SLP Category |
| --- | --- |
| VAT Exempt | Exempt Purchases |
| Zero Rated | Zero Rated Purchases |
| VATable - Services | VATable Services |
| VATable - Capital Goods | VATable Capital Goods |
| VATable - Other Goods | VATable Other Goods |

**Purchases Subject to Final VAT Withheld** are determined separately from the applicable withholding tax and **ATC** configured in the Purchase Taxes and Charges rows. They are not determined by the BIR VAT Classification.

This allows the VAT treatment and withholding tax treatment of a purchase to be configured independently.

#### Recommended Purchase Setup

For each company using BIR VAT and RELIEF purchase reporting:

1. Create or configure an **Input VAT** account in the Chart of Accounts.
2. Ensure the Account Name contains `Input VAT`.
3. Create the required purchase **Item Tax Templates**.
4. Configure the appropriate Input VAT account and rate in each template's **Tax Rates** table.
5. Set the appropriate **BIR VAT Classification** for each Item Tax Template.
6. Assign the appropriate Item Tax Template to items or Purchase Invoice Items.
7. For purchases subject to withholding tax, assign the appropriate Tax Category / Purchase Taxes and Charges Template containing the correct ATC.
8. Verify the classifications before generating the **RELIEF - Summary List of Purchases (SLP)** report or DAT file.

Incorrect or missing BIR VAT classifications may cause purchases to be reported under the wrong RELIEF category or appear as **Unclassified**.


### Output VAT Account Configuration for RELIEF Sales Reporting

The **RELIEF - Summary List of Sales (SLS)** report uses the tax rows of submitted Sales Invoices to determine the **Output Tax** associated with VATable sales.

To ensure that Output VAT is correctly recognized by the report, the Output VAT account used in **Sales Taxes and Charges** must be configured appropriately.

#### Output VAT Account

Create or configure the appropriate Output VAT account in the company's **Chart of Accounts**.

The Account Name used for Output VAT must contain the text:

**`Output VAT`**

For example:

- `Output VAT`
- `Output VAT - CO`
- `21420 - Output VAT - CO`

The RELIEF Summary List of Sales report uses the Sales Invoice tax rows associated with this account to calculate the **Output Tax** reported for each customer.

> **Important:** If the VAT account name does not contain `Output VAT`, the tax amount may not be recognized as Output Tax by the RELIEF report.

#### Item Tax Template Configuration

Sales Invoice Items must also use an **Item Tax Template** with the appropriate **BIR VAT Classification**.

The supported classifications are:

- **VATable - Services**
- **VATable - Capital Goods**
- **VATable - Other Goods**
- **Zero Rated**
- **VAT Exempt**

For RELIEF SLS purposes, all three VATable classifications are consolidated into **VATable Sales**:

| BIR VAT Classification | RELIEF SLS Category |
| --- | --- |
| VAT Exempt | VAT Exempt Sales |
| Zero Rated | Zero Rated Sales |
| VATable - Services | VATable Sales |
| VATable - Capital Goods | VATable Sales |
| VATable - Other Goods | VATable Sales |

This allows the same Item Tax Templates and BIR VAT Classifications to be used consistently across purchase and sales transactions while providing the additional breakdown required by RELIEF SLP.

The RELIEF SLS report uses the **BIR VAT Classification** rather than the tax rate alone when determining whether a sale is VATable, Zero Rated, or VAT Exempt.

> **Important:** Zero Rated and VAT Exempt transactions must be assigned the correct BIR VAT Classification even though both may have a 0% tax rate.

#### Recommended Sales Setup

For each company using RELIEF sales reporting:

1. Create or configure an **Output VAT** account in the Chart of Accounts.
2. Ensure the Account Name contains `Output VAT`.
3. Create the required sales **Item Tax Templates**.
4. Configure the appropriate Output VAT account and rate in each template's **Tax Rates** table.
5. Set the appropriate **BIR VAT Classification** for each Item Tax Template.
6. Assign the appropriate Item Tax Template to items or Sales Invoice Items.
7. Verify that VATable Sales Invoices generate a tax row using the configured Output VAT account.
8. Verify the **RELIEF - Summary List of Sales (SLS)** report before generating the corresponding DAT file.

Sales Invoice Items without a valid BIR VAT Classification will appear as **Unclassified** in the RELIEF SLS report. These transactions should be corrected before generating the BIR submission.

## Usage

Navigate to:

**Accounting → BIR**

to access:

* Books of Accounts reports
* BIR tax forms
* BIR DAT File Generators
* Withholding Tax Alphalists
* Summary Alphalist of Withholding Taxes (SAWT)
* RELIEF Summary List of Purchases (SLP)
* RELIEF Summary List of Sales (SLS)
* BIR configuration settings

Generate reports and forms by selecting the appropriate company and reporting period.

Sales / Purchase Invoices can be processed through the configured **Preparer → Checker → Approver** workflow before final submission.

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
