# Oracle Integration Cloud (OIC Gen 3) — Hands-on Portfolio

Integrations I built while learning OIC Gen 3 from scratch, with a focus on Oracle Fusion Cloud
(ERP, SCM, HCM). Each lab is one OIC **Project**, exported and committed here with screenshots,
sample payloads and notes on what went wrong and how I fixed it.

## Labs

| # | Lab | OIC Project | Key skills | Status |
|---|-----|-------------|------------|--------|
| 1 | [Hello OIC](labs/lab01-hello-oic/) | `LAB01_HELLO_OIC` | REST trigger, mapper, activation, test console | ☐ |
| 2 | [Call a public API → CSV](labs/lab02-public-api-to-csv/) | `LAB02_PUBLIC_API` | Scheduled integration, For-Each, Stage File write | ☐ |
| 3 | [Database integration (ATP)](labs/lab03-atp-database/) | `LAB03_ATP_DB` | ATP adapter insert + polling | ☐ |
| 4 | [Read Fusion suppliers](labs/lab04-fusion-supplier-query/) | `LAB04_FUSION_QUERY` | ERP Cloud adapter, REST query, mapping | ☐ |
| 5 | [BIP report extract](labs/lab05-bip-extract/) | `LAB05_BIP_EXTRACT` | ExternalReportWSSService, base64 decode, File Server | ☐ |
| 6 | [Business event subscription](labs/lab06-business-event/) | `LAB06_PO_EVENT` | ERP business events, Notification | ☐ |
| 7 | [**FBDI AP invoice import**](labs/lab07-fbdi-ap-invoice-import/) | `LAB07_FBDI_AP_IMPORT` | Stage File, zip, importBulkData, callback | ☐ |
| 8 | [HDL worker load](labs/lab08-hdl-worker-load/) | `LAB08_HDL_LOAD` | HCM adapter, HDL .dat, status polling | ☐ |
| 9 | [Error-handling drill](labs/lab09-error-handling/) | (extends Lab 7) | Scope faults, error file, alerting, resubmit | ☐ |

## Projects (capstones)

| # | Project | Status |
|---|---------|--------|
| P1 | Supplier onboarding (form → approval → Fusion supplier) | ☐ |
| P2 | Bank statement automation (SFTP → Cash Management) | ☐ |
| P3 | AP invoice inbound API with validation and status | ☐ |
| P4 | PO outbound to vendors (event → BIP → JSON/EDI) | ☐ |
| P5 | HCM delta extract to third-party payroll (PGP) | ☐ |
| P6 | Integration monitoring dashboard (OIC REST APIs → ATP → VBCS/APEX) | ☐ |

## Repo layout

```
labs/<labNN-name>/
  README.md        what it does, design, steps, lessons learned
  export/          exported OIC project (.car) — no credentials inside
  sample-data/     input files and payloads used for testing
  screenshots/     canvas, mapper, activity stream, Fusion results
```

## Conventions

- Integration names: `SRC_TGT_OBJECT_DIRECTION`, for example `SFTP_ERP_APINVOICE_INB`.
- Versions: `01.00.0000`; bump the minor number for each change.
- Every integration sets a **business identifier** (tracking field) such as invoice number or file name.
- Every integration has a global fault handler that logs and notifies.

## Environment

- OIC Gen 3 (OCI), Fusion Cloud 26A test pod
- OCI Free Tier: Autonomous DB (ATP) for Lab 3 and P6

> Exports contain connection definitions but not passwords. Still check each export and
> README for hostnames, user names and pod URLs before pushing to a public repo.
