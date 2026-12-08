# Lab 7 — Mapping specification

Source: `sample-data/supplier_invoices_*.csv` (one row per invoice **line**, header fields repeated).
Target: the two FBDI files of the **Payables Standard Invoice Import** template, zipped together.

> **FBDI files are positional.** They have no header row, and Fusion reads each value by its column
> position. Download the 26A template (*File-Based Data Import for Oracle Financials Cloud →
> Payables Standard Invoice Import*, `ApStandardInvoiceImport.xlsm`) and confirm every position
> below against its `AP_INVOICES_INTERFACE` and `AP_INVOICE_LINES_INTERFACE` sheets. Trailing
> columns you don't populate can be left off.

## Variables (set once per file in an Assign action)

| Variable | XPath expression | Example |
|----------|------------------|---------|
| `RunId` | `xp20:format-dateTime(fn:current-dateTime(), '[D01][H01][m01]')` | `081430` |
| `ImportSet` | `concat('LAB07_', $RunId)` | `LAB07_081430` |
| `ZipName` | `concat('AP_INV_', $RunId, '.zip')` | `AP_INV_081430.zip` |

`INVOICE_ID` must be numeric and identical in the header and line files. Build it the same way
in both maps:

```xpath
concat($RunId, translate(InvoiceNumber, 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz-_/ ', ''))
```
`INV-24001` with RunId `081430` → `08143024001`. (In a real project, use a database sequence or
the source system's numeric key instead.)

## Header file — `ApInvoicesInterface.csv`

Loop: **For-Each source row where `LineNumber = 1`** (one header per invoice).
In the mapper: drag `row` onto the target repeating element, then add the filter
`[LineNumber = '1']` to the for-each.

| Pos | FBDI column | Source / rule | Sample |
|----:|-------------|---------------|--------|
| 1 | INVOICE_ID | expression above | 08143024001 |
| 2 | OPERATING_UNIT (Business Unit) | `dvm:lookupValue('LAB07_BU_MAP','SOURCE_COMPANY',CompanyCode,'FUSION_BU','UNMAPPED')` | US1 Business Unit |
| 3 | SOURCE | constant `OIC_LAB` (create it first — see README step 0) | OIC_LAB |
| 4 | INVOICE_NUM | `InvoiceNumber` | INV-24001 |
| 5 | INVOICE_AMOUNT | `InvoiceTotal` | 1500.00 |
| 6 | INVOICE_DATE | `translate(InvoiceDate,'-','/')` → `YYYY/MM/DD` | 2026/12/01 |
| 7 | VENDOR_NAME | `SupplierName` | Lee Supplies |
| 8 | VENDOR_NUM | `SupplierNumber` | 1252 |
| 9 | VENDOR_SITE_CODE | `SupplierSite` | LEE US1 |
| 10 | INVOICE_CURRENCY_CODE | `Currency` | USD |
| 11 | PAYMENT_CURRENCY_CODE | `Currency` | USD |
| 12 | DESCRIPTION | `Description` | Office supplies November |
| 13 | GROUP_ID (Import Set) | `$ImportSet` | LAB07_081430 |
| 14 | INVOICE_TYPE_LOOKUP_CODE | constant `STANDARD` | STANDARD |

## Line file — `ApInvoiceLinesInterface.csv`

Loop: **For-Each every source row.**

| Pos | FBDI column | Source / rule | Sample |
|----:|-------------|---------------|--------|
| 1 | INVOICE_ID | same expression as header | 08143024001 |
| 2 | LINE_NUMBER | `LineNumber` | 1 |
| 3 | LINE_TYPE_LOOKUP_CODE | constant `ITEM` | ITEM |
| 4 | AMOUNT | `LineAmount` | 1500.00 |
| 5 | QUANTITY_INVOICED | blank | |
| 6 | UNIT_PRICE | blank | |
| 7 | UNIT_OF_MEAS_LOOKUP_CODE | blank | |
| 8 | DESCRIPTION | `LineDescription` | Printer paper and toner |
| ? | DIST_CODE_CONCATENATED | `DistributionAccount` — **find this column's position in the template**, add empty columns up to it in your Stage File schema | 101.10.60526.121.000.000 |

`expected-output/` shows the result of these maps for the sample file (positions 1–14 and 1–8).

## Validation rules (used in Lab 9)

| Rule | XPath / approach | On failure |
|------|------------------|------------|
| Header total = sum of its lines | `InvoiceTotal = sum(../row[InvoiceNumber = current()/InvoiceNumber]/LineAmount)` | Throw New Fault `AP-001` |
| Company is mapped | lookup result `!= 'UNMAPPED'` | Throw New Fault `AP-002` |
| Date is ISO `YYYY-MM-DD` | `fn:matches(InvoiceDate, '^\d{4}-\d{2}-\d{2}$')` | Throw New Fault `AP-003` |

`sample-data/supplier_invoices_BAD_20261208.csv` breaks one rule per row.

## importBulkData request (ERP Cloud adapter)

| Target field | Value |
|--------------|-------|
| Document content | reference from the **Stage File Zip** action |
| File name | `$ZipName` |
| Content type | `zip` |
| Document account | `fin$/payables$/import$` (pre-filled when you pick the job) |
| Job name | pre-filled for *Import Payables Invoices* (ESS job `APXIIMPT`) |
| Parameter list | comma-separated, `#NULL` for empty values. Include Business Unit, Source (`OIC_LAB`) and Import Set (`$ImportSet`). Copy the exact order from the job parameters the wizard shows, or from a manual run of *Import Payables Invoices* in Fusion. |
| Callback | enabled (handled by `LAB07_AP_FBDI_CALLBACK`) |
