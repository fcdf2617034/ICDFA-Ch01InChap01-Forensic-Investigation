# ICDFA Forensic Investigation — `Ch01InChap01.dd`

**Analyst:** Kenneth Ukata  
**Environment:** Ubuntu Linux VM (`icdfa-nslab-client-v1`), Autopsy `4.22.1`, The Sleuth Kit `4.12.1`, LibreOffice `24.2.7.2`  
**Evidence Image:** `Ch01InChap01.dd` (Authorised ICDFA lab training disk image — preserved read-only and excluded from this repository)

---

## 📌 Overview
This repository documents the step-by-step digital forensic examination of the training disk image `Ch01InChap01.dd` in the ICDFA laboratory. The workflow covers evidence preservation and baseline hashing, structured GUI analysis in **Autopsy**, low-level file system and metadata inspection with **The Sleuth Kit**, recovery and hash verification of `Income.xls` (`INCOME.XLS`), local spreadsheet conversion, and full documentation of errors and corrective actions across all **16 required evidence items**.

---

## 🔐 Evidence Integrity & Chain of Custody
* **Image Size:** `1.5M` (`ls -lh`) / `1,474,560` bytes (`2,880` sectors × `512` bytes via `img_stat`)
* **Baseline MD5:** `a117773bcf1fc88ec0ab8e0a349fbbcb`
* **Baseline SHA-256:** `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122`
* **Handling Rule:** The original `Ch01InChap01.dd` file was never modified and is intentionally omitted from this repository.

---

## 🧪 Methodology & Key Findings

### 1. Part A — Autopsy (`ICDFA_Ch01InChap01`)
* Created case `ICDFA_Ch01InChap01` and added `Ch01InChap01.dd` as a disk image data source.
* Reviewed deleted files under **File Views -> Deleted Files** (`File System (8)`, `All (10)`).
* Executed keyword searches (`income` matched `Income.xls` with preview snippets including `January Cash Flow` and `<<Income>>`; `invoice`, `salary`, and `confidential` returned `0` results).
* Bookmarked relevant items (`Bookmark (18)`) and generated an Autopsy HTML report.

### 2. Part B — The Sleuth Kit & `INCOME.XLS` Recovery
* **`img_stat` & `fsstat`:** Identified a `1,474,560`-byte raw image formatted with **FAT12** (`0` sectors before file system, total range `0–2879`, `512`-byte sectors and clusters, data area `19–2879`).
* **`fls` & `grep`:** Enumerated file system entries and deleted (`*`) files (`Billing Letter.doc`, `confirmation.txt`, `letter1.txt`, `Regrets.doc`), locating `Income.xls` at metadata/directory entry **`13`**.
* **`istat`:** Confirmed entry `13` (`INCOME.XLS`) is `Allocated`, `13,824` bytes, with `WAT` timestamps (`2005-12-09`) and contiguous sectors **`285–311`** (`27` sectors × `512` bytes = `13,824` bytes).
* **`icat`, `blkcat` & Hash Verification:** Extracted `INCOME_icat.xls` (`13,824` bytes, SHA-256 `8d7cd7204d3dae161a8fa879e184865b3bc4a57a4e688abd522a9ff03f62252d`), documented the `blkcat ... 285-311` vs. count syntax (`blkcat ... 285 27`), and verified file properties.
* **Local Inspection & Conversion:** Identified `INCOME_icat.xls` via `file` as a Microsoft Excel (`CDFV2`) workbook authored by **Amelia Phillips** and converted it to CSV via **LibreOffice**, revealing the **January Cash Flow** ledger (`Grand Total: 3,945`).

---

## 🛠️ Troubleshooting & Lessons Learned
* **Autopsy Linux Ingest Modules:** Disabled/bypassed Windows-only modules (`Android Analyzer (aLEAPP)`, `iOS Analyzer (iLEAPP)`, `YARA Analyzer`) that fail to start on Ubuntu Linux.
* **Unpartitioned Image Offsets:** Omitted `-o <OFFSET>` after confirming no partition table / `0` sectors before the `FAT12` file system, and avoided literal `<OFFSET>` shell redirection errors.
* **`blkcat` Syntax:** Used starting sector and sector count (`285 27`) rather than a hyphenated range (`285-311`), which `blkcat` rejects as an invalid block address.

---

## 📂 Repository Contents
* `report/` — Final PDF forensic report (`Forensic_Report_Ch01InChap01_Kenneth_Ukata.pdf`) and chain-of-custody worksheet.
* `tsk_output/` — Saved outputs from `img_stat`, `fsstat`, `fls`, `istat`, and hash checks.
* `recovered_files/` — Recovered spreadsheet (`INCOME_icat.xls`) and converted CSV (`INCOME_icat.csv`).
* `screenshots/` — Investigation screenshots supporting Autopsy and Sleuth Kit steps.
```[cite: 2, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 25, 26, 27, 29, 30, 31, 32, 33, 34, 35, 36]

<FollowUp label="Want a short message you can send to your colleague along with the repo link?" query="Write a short message I can send to my colleague with my GitHub repository link for the Ch01InChap01.dd forensic assignment."/>
