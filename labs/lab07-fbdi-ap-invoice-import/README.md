# Lab 7 — FBDI AP invoice import (SFTP → OIC → Fusion Payables)

**OIC Project:** `LAB07_FBDI_AP_IMPORT`

## Goal
A supplier-invoice CSV lands on the OIC File Server. OIC converts it into the Payables FBDI
format, zips it, and calls `importBulkData`. Fusion uploads the zip to UCM, loads the interface
tables and runs *Import Payables Invoices*. When the jobs finish, Fusion calls OIC back, and OIC
reports success or downloads the error log.

```
 SFTP /inbound/ap/*.csv
        │
        ▼
 LAB07_SFTP_ERP_APINVOICE_INB  (scheduled)
   list files → for each file:
     download → read CSV → write ApInvoicesInterface.csv
                         → write ApInvoiceLinesInterface.csv
     zip → ERP Cloud adapter: importBulkData → move file to /archive/ap
        │
        ▼
 Fusion: UCM upload → Load Interface File for Import → Import Payables Invoices (APXIIMPT)
        │  (callback when done)
        ▼
 LAB07_ERP_APINVOICE_CALLBACK  (ERP callback trigger)
   SUCCEEDED → email summary
   ERROR     → downloadESSJobExecutionDetails → write log to /error/ap → email
```

## Files in this folder
| Path | What it is |
|------|------------|
| `sample-data/supplier_invoices_20261208.csv` | Good input: 3 invoices, 4 lines |
| `sample-data/supplier_invoices_BAD_20261208.csv` | Broken input for Lab 9 |
| `expected-output/*.csv` | What OIC should generate for the good file |
| `mappings/mapping-spec.md` | Column-by-column mapping, XPath, validation rules, importBulkData fields |
| `mappings/lookup_LAB07_BU_MAP.csv` | Lookup to import into OIC |

> Supplier names, numbers, sites, business unit and account combination are **samples**.
> Replace them with values that exist in your Fusion pod.

---

## Step 0 — Fusion setup (about 15 minutes)
1. **Payables source:** *Setup and Maintenance → Manage Payables Lookups*, lookup type `SOURCE`,
   add code `OIC_LAB`. Invoices are imported only when the source exists.
2. **Integration user:** needs a role that can import AP invoices (for example *Accounts Payable
   Specialist* or *Manager*) and can upload to UCM / run ESS imports (for example *Integration
   Specialist*), with data access to your business unit.
3. **Pick test data:** two suppliers with active sites in your BU, and one valid distribution
   combination. Put them into the sample CSV.
4. **Dry run by hand once:** download the FBDI template, enter one invoice, generate the zip,
   load it through *Scheduled Processes → Load Interface File for Import*, then *Import Payables
   Invoices*. This shows you the exact parameter order you'll need later.

## Step 1 — Connections
| Connection | Adapter | Role | Notes |
|------------|---------|------|-------|
| `LAB_FILESERVER` | FTP | Invoke | OIC File Server host and port from *Settings → File Server*; SFTP; create folders `/inbound/ap`, `/archive/ap`, `/error/ap` |
| `LAB_FUSION_ERP` | Oracle ERP Cloud | Trigger and Invoke | Fusion pod URL; Username Password Token; test it. The same connection is used for the callback trigger. |

## Step 2 — Project, lookup, schema
1. *Projects → Create* `LAB07_FBDI_AP_IMPORT`. Add both connections to it.
2. *Lookups → Create* `LAB07_BU_MAP`. Domains: `SOURCE_COMPANY`, `FUSION_BU`. Import or type the CSV.
3. Keep the sample CSV handy; Stage File will build its schema from it.
4. For the FBDI files, make two schema samples by **adding a header row** to the expected-output
   files (`INVOICE_ID,OPERATING_UNIT,...`). In Stage File Write, set *Does the file have a header?*
   to tell it **not** to write the header. FBDI files must not have one.

## Step 3 — Main integration `LAB07_SFTP_ERP_APINVOICE_INB` (Scheduled)
1. **Schedule parameters:** `InDir=/inbound/ap`, `ArchiveDir=/archive/ap`, `ErrorDir=/error/ap`.
2. **FTP invoke `ListFiles`:** operation *List Files*, directory `$InDir`, pattern `*.csv`.
3. **For-Each** `file` over the list result. Inside, add a **Scope** `ProcessFile`:
   1. **Assign** `RunId`, `ImportSet`, `ZipName` (expressions in `mapping-spec.md`).
   2. **FTP invoke `DownloadFile`:** *Download File* to stage. Input: `file/filename`, `file/directory`.
   3. **Stage File `ReadInvoices`:** *Read Entire File*, reference from download, schema from the sample CSV (*header row: yes*).
   4. **Stage File `WriteHeader`:** *Write File*, directory `concat('/tmp/ap_', $RunId)`, file name
      **exactly** `ApInvoicesInterface.csv`, schema = header sample, *no header in output*. Map
      per spec, with the for-each filter `[LineNumber='1']`.
   5. **Stage File `WriteLines`:** same directory, file name **exactly** `ApInvoiceLinesInterface.csv`, map every row.
   6. **Stage File `ZipFbdi`:** *Zip Files*, directory `concat('/tmp/ap_', $RunId)`, file name `$ZipName`.
   7. **ERP Cloud invoke `ImportApInvoices`:** wizard → *Import Bulk Data into Oracle ERP Cloud* →
      choose *Import Payables Invoices*. Turn on **callback** (and optionally email notification).
      Map the fields per the importBulkData table in the spec.
   8. **FTP invoke `ArchiveFile`:** *Move File* to `$ArchiveDir`, adding the `RunId` to the file name.
4. **Scope fault handler (Default Handler):**
   move the file to `$ErrorDir`, then a **Notification** with file name, `$RunId` and
   `$ProcessFile/fault/reason`. Do not re-throw, so the loop goes on to the next file.
5. **Tracking:** primary = file name, secondary = `ImportSet`. Activate with tracing on *Audit*
   (use *Debug* only while testing).

## Step 4 — Callback integration `LAB07_ERP_APINVOICE_CALLBACK`
1. New App-Driven Orchestration. Trigger: `LAB_FUSION_ERP` → *Receive callback* / business event for
   bulk import completion → select *Import Payables Invoices*.
2. **Switch** on the summary status in the callback payload:
   - `SUCCEEDED` → Notification: "Import set X loaded", with the request IDs.
   - otherwise → ERP invoke *downloadESSJobExecutionDetails* (`requestId` = the import job's
     request ID, file type `log`) → Stage File *Unzip* → FTP write the log to `/error/ap` → Notification.
3. Tracking: request ID. Activate.

## Step 5 — Test
1. Upload `sample-data/supplier_invoices_20261208.csv` to `/inbound/ap` (WinSCP or `sftp`).
2. *Integrations → Run* `LAB07_SFTP_ERP_APINVOICE_INB` (submit now).
3. **Observability → Instances:** check that the instance completed, then open the activity stream.
   Download the staged files and compare them to `expected-output/` (your RunId will differ).
4. **Fusion → Scheduled Processes:** you should see *Load Interface File for Import* and then
   *Import Payables Invoices* run under the integration user.
5. Wait for the callback instance and its email.
6. **Fusion → Payables → Manage Invoices:** search by Source `OIC_LAB`. Three invoices should exist.
   Or call REST: `GET /fscmRestApi/resources/11.13.18.05/invoices?q=Source='OIC_LAB'`.

## Common errors
| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Load job errors with *file not found in zip* | Wrong CSV file names or extra folder inside the zip | Names must be exactly `ApInvoicesInterface.csv` / `ApInvoiceLinesInterface.csv`, at the zip root |
| Rows rejected for "invalid source" | `OIC_LAB` source not created | Step 0.1 |
| Values land in the wrong columns | Header row was written, or column positions are off | Turn off the header in Stage File Write; compare positions with the template |
| Invalid date | Date not `YYYY/MM/DD` | `translate(InvoiceDate,'-','/')` |
| Import succeeds but invoices are on hold or need revalidation | Missing or invalid distribution, or a supplier site not enabled for the BU | Map `DIST_CODE_CONCATENATED`; check site assignments |
| `importBulkData` fault: unauthorized | User lacks UCM/ESS privileges | Step 0.2 |
| Callback never arrives | Callback not enabled in the adapter, or the callback integration is not active | Enable it in the wizard; activate the callback integration *before* testing |
| Header INVOICE_ID ≠ line INVOICE_ID | `RunId` computed twice at different minutes | Compute it once in Assign, before both writes |

## Screenshots to capture
`canvas-main.png`, `canvas-callback.png`, `mapper-header.png`, `mapper-lines.png`,
`erp-adapter-wizard.png`, `observability-instance.png`, `fusion-scheduled-processes.png`,
`fusion-invoices.png`

## Interview questions this lab prepares you for
1. **What happens inside `importBulkData`?** It uploads the file to UCM, runs *Load Interface File for Import*, runs the import job, and calls back if configured.
2. **Why use a callback instead of polling?** Imports can take minutes. The callback avoids long-running instances and wasted polling calls.
3. **How do you link header and line rows?** Through a shared numeric `INVOICE_ID`, generated identically in both maps.
4. **How do you find out why an invoice was rejected?** Use `downloadESSJobExecutionDetails` for the ESS log and output, and the *Import Payables Invoices* report for rejection reasons.
5. **How do you handle a large file?** Read it in segments with Stage File, or split it into several zips or import sets. Never map the whole file in memory.

## What I learned
-
