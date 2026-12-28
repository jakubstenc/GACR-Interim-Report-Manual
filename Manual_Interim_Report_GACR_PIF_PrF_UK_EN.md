# Practical Manual: Submitting a GAČR Interim (Progress) Report at the Faculty of Science, Charles University (Especially for PIF Outgoing)

*A practical, step-by-step guide based on the submission of the 1st Interim Report of a GAČR POSTDOC INDIVIDUAL FELLOWSHIP – OUTGOING project in January 2026.*

---

## Why Does This Manual Exist? {#sec-intro}

This manual was created as a practical supplement to the official Faculty guidelines (*Internal Guidelines for Submission of Progress Reports and Final Reports for GAČR*, prepared annually by Bc. Romana Hogenová from the Project Management Department). While the official guidelines concisely summarize the general GAČR requirements across all grant types at the Faculty, first-time Principal Investigators (PIs) working in the **GRIS** web application—especially those managing specific schemes such as **PIF Outgoing** or projects with a postponed start date—often encounter Czech accounting acronyms (**FÚUP, EO, RZP, UCTV**) and technical specifics in the GRIS tables where the connection between Charles University accounting outputs and GRIS fields is not immediately obvious.

The goal of this document is to provide PIs at the Faculty of Science, Charles University (PřF UK), with an illustrated, step-by-step walkthrough based on real statements, making report preparation easier for researchers while saving time for the Project Management Department (OPŘ) and the Accounting Department (EO) during review. Special thanks go to **Bc. Romana Hogenová** and **Mgr. Libuše Vaněčková** for their invaluable methodological guidance and patient support, which made this guide possible.

---

## Process & Document Flow Schematic: Who Provides What & Step-by-Step Workflow {#sec-schema}

The schematic below summarizes **which documents are required, who provides them at the Faculty, where they are uploaded**, and **how the steps in December and January connect** (click any document, contact, or workflow step in the interactive schematic or in the quick-jump table below to jump directly to its detailed description):

![Process & Document Flow Schematic for the GAČR Interim Report](assets_manual/crop_00_workflow_schema_EN.png)

### Quick-Jump Reference by Document & Workflow Step (Click to Jump to Details)

| Document / Workflow Step | Who Provides It (Contact) | Where It Goes & What to Do | Link to Detailed Description & Template |
| :--- | :--- | :--- | :--- |
| **[EO Budget Drawing Overview](#doc-rzp)**<br>*(iFIS statement `PRF_01_RZP`)* | **Accounting Dept. (EO)**<br>([Monika Kubečková →](#contact-eo)) | 1. **Upload to GRIS** (*Attachments* $\rightarrow$ `Bank account report`)<br>2. Primary source for total Drawn & FÚUP | [Sec. 3.1: Document Details →](#doc-rzp)<br>[Pitfall #2: Mapping to GRIS →](#pitfall-2)<br>[Pitfall #3: Rounding Rules →](#pitfall-3) |
| **[EO Itemized Analytical Account Statement](#doc-uctv)**<br>*(iFIS statement `PRF_01_UCTV`)* | **Accounting Dept. (EO)**<br>([Monika Kubečková →](#contact-eo)) | 1. **Upload to GRIS** (*Attachments* $\rightarrow$ `Bank account report`)<br>2. Used to split travel & living allowance items | [Sec. 3.2: Document Details →](#doc-uctv)<br>[Glossary: EO Statements →](#gloss-eo)<br>[Pitfall #2: Reading EO Statements →](#pitfall-2) |
| **[Payroll Summary](#doc-mzdove)** + **[Preliminary CIS/Verso Budget Overviews](#doc-cis)** | **Payroll Dept.** ([Markéta Hejná →](#contact-mzdove)) & **Secretariat** ([Contact →](#contact-sekretariat)) | 1. **Email Payroll Summary to OPŘ together with Draft PDF** ([Bc. R. Hogenová →](#contact-opr))<br>2. **Do not upload** CIS/Verso views to GRIS! | [Sec. 3.3: Payroll Summary →](#doc-mzdove)<br>[Sec. 3.4: CIS/Verso Overviews →](#doc-cis)<br>[Glossary: CIS / MIS / SLR →](#gloss-cis) |
| **[Data Management Plan (DMP)](#doc-dmp)** | Export as PDF from **FAIR Wizard**<br>([Support: Bc. J. Grulich / Mgr. L. Vaněčková →](#contact-dmp)) | 1. **Upload to GRIS** (*Attachments* $\rightarrow$ `Data Management Plan`)<br>2. Add 1 reference sentence on Page 6 in GRIS | [Sec. 3.5: DMP Details →](#doc-dmp)<br>[Glossary: DMP →](#gloss-dmp)<br>[Pitfall #5: DMP Text Template →](#pitfall-5) |
| **[Approval of Project Start-Date Postponement](#doc-odklad)** *(GAČR letter)* | PI Archive (GAČR approval letter from before project start) | 1. **Upload to GRIS** (*Attachments* $\rightarrow$ `Others`)<br>2. Cite in FÚUP & Personnel cost justifications | [Sec. 3.6: Document Details →](#doc-odklad)<br>[Pitfall #4: Postponed Start →](#pitfall-4)<br>[Pitfall #5: Text Templates →](#pitfall-5) |
| **Transferring Unspent Funds ([FÚUP](#gloss-fuup))** in GRIS Tables | Entered by the PI in GRIS on Pages 2, 3, and 6 | Enter into **`To Transf.`** (so `Refund = 0 K`). **Do not add** FÚUP to `Next Year -> Specified`! | [Glossary: FÚUP / To Transf. →](#gloss-fuup)<br>[Pitfall #1: FÚUP & Specified →](#pitfall-1) |
| **[Draft and Final Interim Report PDF from GRIS](#doc-dz)** | Generated in GRIS (*Draft* / **Convert to Final**) | 🚨 **Never rename the Final PDF file!** Email it to [Bc. Romana Hogenová (OPŘ) →](#contact-opr) for Data Mailbox dispatch. | [Sec. 3.7: Draft & Final PDF →](#doc-dz)<br>[Timeline (Steps 5 & 6) →](#step-5)<br>[Pre-Submission Checklist →](#sec-checklist) |

---

## 1. Glossary of Terms & Acronyms {#sec-glossary}

| Term / Acronym | What It Is Called in GRIS / in Practice | What It Means in Practice |
| :--- | :--- | :--- |
| <span id="gloss-dz"></span>**DZ / ZZ** | *Interim and Progress Report* / *Final Report* | **Dílčí zpráva** (annual progress report submitted in January) / **Závěrečná zpráva** (final report) ([see Sec. 3.7](#doc-dz)). |
| <span id="gloss-fuup"></span>**FÚUP / NÚUP** | **Unused Grant Funds (incl. earmarked fund and reserves)** | **Fond účelově určených prostředků** (*Earmarked Fund* / *Unspent Earmarked Funds*). The fund into which you transfer any grant money you did not spend by Dec 31, so that it does not have to be returned to GAČR and can be used in future years of the project ([see Pitfall #1](#pitfall-1)). |
| <span id="gloss-totransf"></span>**To Transf. (Převést)** | Column **To Transf.** in the *Unused Grant Funds* table | The amount of unspent funds (*Unused*) that you are transferring into FÚUP. **It must equal the *Unused* column**, otherwise the remaining balance falls into *Refund*. |
| <span id="gloss-refund"></span>**Refund (Vratka)** | Row/Column **Refund** | Funds returned to the Czech state budget. **Unless you intend to return unspent funds to GAČR, this must be `0 K`.** |
| <span id="gloss-specified"></span>**Specified (Upřesněný plán)** | Column **Specified** (*Next Year*) | Your budget for the **new subsidy allotment** for next year. **Important:** Do **not** add your unspent funds from this year (FÚUP) here! Its total must match the approved *Plan* for next year ([see Pitfall #1](#pitfall-1)). |
| **EO** | Ekonomické oddělení PřF UK (Accounting Dept., Albertov 6) | The Faculty Accounting Department that manages the **iFIS** accounting system and generates the official accounting statements required as mandatory report attachments for GAČR ([see Contact](#contact-eo)). |
| <span id="gloss-eo"></span>**EO Statements ("Sestavy z EO")** (`PRF_01_RZP` & `PRF_01_UCTV`) | Attachment type **Bank account report** in GRIS | Two official PDF statements generated from the iFIS accounting system (`DB: REAL2`):<br>1. **[EO Budget Drawing Overview](#doc-rzp)** (statement `PRF_01_RZP`, `10324/02432`) – shows your budget plan, actual spending, and remaining balance (FÚUP).<br>2. **[EO Itemized Analytical Account Statement](#doc-uctv)** (statement `PRF_01_UCTV`, `10124/02212`) – the mandatory *statement from the separate analytical account* listing every booked transaction. ([How to read them →](#pitfall-2)) |
| <span id="gloss-cis"></span>**CIS / MIS / SLR / Verso** | [Preliminary CIS/Verso Budget Overviews](#doc-cis) (`MIS_SLR`, `SLR`) | Reports that you can download yourself or obtain via your department secretariat from the CIS/Verso system (*Aktuální čerpání rozpočtu v Kč*, *Čerpání rozpočtu kumulovaně*). Useful for preliminary orientation and payroll verification, **but they do not replace the official iFIS accounting statements from EO** (`PRF_01_RZP` and `PRF_01_UCTV`) required by GAČR as mandatory GRIS attachments ([see Sec. 3.4](#doc-cis)). |
| <span id="gloss-dmp"></span>**DMP** | Attachment **Data Management Plan** in GRIS | [Data Management Plan](#doc-dmp) (mandatory attachment to the 1st Interim Report for all projects starting in 2025+). Created in the **FAIR Wizard** web app (`https://cuni.fair-wizard.com/wizard`) ([see Sec. 3.5](#doc-dmp)). |

---

## 2. Key Contacts at PřF UK {#sec-contacts}

1. <span id="contact-opr"></span>**Project Management Department (Oddělení projektového řízení – OPŘ) – Methodological Guidance, Review & Submission:**

   * **Bc. Romana Hogenová** (`romana.hogenova@natur.cuni.cz`, phone: +420 221 95 1164)
   * **GRIS Username:** `hogenova` *(added as `Project Editor` in case a PI needs assistance filling in the financial tables; actual report review is conducted via Draft PDFs sent by email)*.
   * Provides methodological guidance for the GAČR agenda at the Faculty, reviews Draft PDFs of interim and final reports emailed by PIs prior to finalization, and dispatches the finalized reports via the Faculty Data Mailbox (*Datová schránka / ISDS*) to GAČR.

2. <span id="contact-eo"></span>**Accounting Department (Ekonomické oddělení – EO) – Official Statements (`PRF_01_RZP` & `PRF_01_UCTV`) & FÚUP:**

   * **Monika Kubečková** (handles the GAČR agenda at EO; the iFIS export headers may also list **Lenka Sochůrková Chalupová**, `chalupol@natur.cuni.cz`).
   * **Tip when addressing emails:** Several faculty members share the surname Chalupová (email autocomplete may first suggest *RNDr. Dagmar Chalupová, Ph.D.* from the Department of Physical Geography and Geoecology). **Lenka Sochůrková Chalupová** at the Accounting Department (EO) has no academic title, which makes her easy to distinguish in the directory. When writing to EO, always verify that you are addressing **Monika Kubečková** or **Lenka Sochůrková Chalupová** (`chalupol@natur.cuni.cz`).

3. <span id="contact-mzdove"></span>**Payroll Department (Mzdové oddělení) – Payroll Summaries (*Rekapitulace mezd*):**

   * **Markéta Hejná** (or requested via your department secretariat).

4. <span id="contact-sekretariat"></span>**Your Department Secretariat:**

   * Your department secretariat can help you monitor your budget drawing throughout the year. When requesting documents for the interim report in January, it is helpful to specify explicitly that—in addition to standard CIS/Verso overviews used for internal reference—you need the **official accounting statements from EO ([EO Budget Drawing Overview `PRF_01_RZP`](#doc-rzp) and [EO Itemized Account Statement `PRF_01_UCTV`](#doc-uctv))** and the **[Payroll Summary](#doc-mzdove) from the Payroll Department** for GRIS, or you may request the EO statements directly from **Monika Kubečková**.

5. <span id="contact-dmp"></span>**Research Support Department / Faculty Data Stewards – Help with DMP:**

   * **Bc. Jiří Grulich** (`jiri.grulich@natur.cuni.cz`, `openscience@natur.cuni.cz`, phone: +420 221 95 1259) – Faculty DMP Coordinator / Data Steward for PřF UK.
   * **Mgr. Libuše Vaněčková** (`turjanic@natur.cuni.cz`) – Disciplinary Data Steward for the Biological Section.
   * Both provide outstanding methodological support and consultations when creating and exporting your **[Data Management Plan (DMP)](#doc-dmp)** in FAIR Wizard (`https://cuni.fair-wizard.com/wizard`).

---

## 3. Guide to Required Documents & Attachments (What Each Document Is, Who Provides It & Where It Goes) {#sec-documents}

During the preparation of an interim report, you will work with **7 types of documents**. To avoid any confusion between internal overviews used for faculty checks and mandatory attachments uploaded to GRIS, each document is detailed below:

### 3.1 EO Budget Drawing Overview *(Přehled čerpání rozpočtu – iFIS statement `PRF_01_RZP`)* {#doc-rzp}

* **What it is:** The official summary accounting statement exported from the Faculty's **iFIS accounting system (`DB: REAL2`, report `10324/02432`)**, showing the approved project budget, actual spending during the calendar year, and the closing unspent balance ([FÚUP](#gloss-fuup)) broken down into Material and Personnel costs.
* **Who provides it:** **Accounting Department (EO)** – [Monika Kubečková](#contact-eo) (either directly by email or via your [department secretariat](#contact-sekretariat); EO generates it after closing the books for the previous year, typically around January 12–14).
* **How to recognize it:** The filename starts with `PRF_01_RZP__10324_...pdf` and the top-right header displays `DB: REAL2` ([see annotated image in Pitfall #2](#pitfall-2)).
* **Where it goes & how to use it:**
  1. **Upload to GRIS as a mandatory attachment** (Page 7 *Attachments* $\rightarrow$ type **`Bank account report`**).
  2. **Use as the primary source for GRIS numerical tables** – the top summary line `19.1 Rozpočet celkem` determines your total `Drawn` and total `Unused / To Transf.` (FÚUP) when rounded to thousands of CZK ([see Pitfall #2](#pitfall-2) and [Pitfall #3](#pitfall-3)).

### 3.2 EO Itemized Analytical Account Statement *(Náběhy na akce – iFIS statement `PRF_01_UCTV`)* {#doc-uctv}

* **What it is:** The official itemized transaction ledger from the **iFIS accounting system (`DB: REAL2`, report `10124/02212`)**. In GAČR terminology, this is the mandatory *statement from the separate analytical account* (*výpis ze samostatného analytického účtu*).
* **Who provides it:** **Accounting Department (EO)** – [Monika Kubečková](#contact-eo) (sent together with `PRF_01_RZP`).
* **How to recognize it:** The filename starts with `PRF_01_UCTV__10124_...pdf` and contains a detailed table of individual accounting vouchers, account numbers (`5121302`, `5211302`, `5491308`, etc.), and transaction amounts ([see annotated image in Pitfall #2](#pitfall-2)).
* **Where it goes & how to use it:**
  1. **Upload to GRIS as the second mandatory accounting attachment** (Page 7 *Attachments* $\rightarrow$ type **`Bank account report`**).
  2. **Use to split combined accounting lines into GRIS categories** – specifically to separate conference travel (*Travel costs*) from travel to the host institution and back (*Travel expenses to the place of the internship and back*), and to verify the PIF living allowance (*Increased cost of living*) ([see Pitfall #2](#pitfall-2)).

### 3.3 Payroll Summary *(Mzdová rekapitulace – Recapitulation of Salaries and Deductions)* {#doc-mzdove}

* **What it is:** A summary of paid gross salaries, compulsory social security and health insurance deductions, social fund (SF) contributions, and actual worked FTEs for project team members over the reporting year.
* **Who provides it:** **Payroll Department** ([Markéta Hejná](#contact-mzdove)) or via your [department secretariat](#contact-sekretariat) (often exported as an `SLR` report).
* **Where it goes & how to use it:**
  1. **Email it to OPŘ ([Bc. Romana Hogenová](#contact-opr)) together with your [Draft Report PDF](#doc-dz)** for project review (to verify your personnel costs and actual worked FTEs)—do not send it again with the Final PDF.
  2. **Do not upload it to GRIS as an attachment.**

### 3.4 Preliminary Budget Overviews from CIS/Verso *(Orientační přehledy čerpání `MIS_SLR`)* {#doc-cis}

* **What it is:** Internal budget overviews (*Aktuální čerpání rozpočtu v Kč*, *Čerpání rozpočtu kumulovaně*) that you or your [department secretariat](#contact-sekretariat) can download at any time from the CIS/Verso portal.
* **Where it goes & important warning:**
  1. Use them **solely for preliminary orientation** and for filling out your initial GRIS *Draft* before January 10 while waiting for EO to close the books.
  2. ⚠️ **Never upload CIS/Verso overviews to GRIS in place of the official EO statements ([`PRF_01_RZP`](#doc-rzp) and [`PRF_01_UCTV`](#doc-uctv))!** They are not official iFIS (`DB: REAL2`) analytical account statements and are not accepted by GAČR.

### 3.5 Data Management Plan *(Plán správy dat – DMP)* {#doc-dmp}

* **What it is:** A structured document describing how research data in the project are collected, stored, and shared according to FAIR principles. It is a mandatory attachment to the 1st Interim Report for all projects starting in 2025 or later (and attached in subsequent years whenever updated).
* **How to obtain it:** Create it in the Charles University **FAIR Wizard** web application (`https://cuni.fair-wizard.com/wizard`) and export it as a **PDF**. Excellent methodological support and review before export are provided by the Faculty DMP Coordinator, [Bc. Jiří Grulich](#contact-dmp) (and for the Biological Section by Data Steward [Mgr. Libuše Vaněčková](#contact-dmp)).
* **Where it goes & how to use it:**
  1. **Upload to GRIS as a mandatory attachment** (Page 7 *Attachments* $\rightarrow$ type **`Data Management Plan`**).
  2. On Page 6 in GRIS (*Supplement data $\rightarrow$ Data Management Plan*), enter the short reference sentence: *"Summary DMP for project is attached to report."* ([see Pitfall #5](#pitfall-5)).

### 3.6 Approval of Project Start-Date Postponement *(Schválení změny termínu zahájení řešení projektu)* {#doc-odklad}

* **What it is:** The official approval letter (PDF) from GAČR granting a postponement of your project start date or fellowship departure (e.g., shifting the start from July 1 to September 1). **Applies only if you requested a start-date postponement.**
* **How to obtain it:** From your project archive (or via OPŘ, which processed the request prior to grant launch).
* **Where it goes & how to use it:**
  1. **Upload to GRIS** (Page 7 *Attachments* $\rightarrow$ type **`Others`**).
  2. Reference it in your Personnel cost and FÚUP text justifications to explain why 1st-year spending was lower than the original 6-month plan ([see Pitfall #4](#pitfall-4) and [Pitfall #5](#pitfall-5)).

### 3.7 Draft and Final Interim Report PDF Generated from GRIS {#doc-dz}

* **What it is:** The interim report PDF generated directly by the GRIS web application:
  * **Draft Report PDF (*Náhledové PDF*):** Bears a diagonal `Draft` watermark across each page. Used for OPŘ review: email it to [Bc. Romana Hogenová](#contact-opr) by the faculty deadline (approx. January 10) together with your [Payroll Summary](#doc-mzdove), and after updating figures to match final EO statements, email the updated *Draft PDF* again until she gives final approval.
  * **Final Report PDF (*Finální PDF*):** Generated **only after your Draft PDF has been approved** and all attachments have been uploaded, by clicking **`Convert to Final`** in GRIS. Bears a `Final` watermark and has an automatically assigned numeric filename in the format `<ID>_DZ.pdf` (e.g. `2536926_DZ.pdf`).
* **Where it goes & critical rule:**
  * Email the Final Report PDF to [Bc. Romana Hogenová (OPŘ)](#contact-opr), who will dispatch it via the Faculty Data Mailbox (ISDS) to GAČR.
  * 🚨 **CRITICAL RULE:** **Never rename the Final Report PDF (`<ID>_DZ.pdf`)** (do not add your name or grant number to the filename)! If the filename is altered, the GAČR system will fail to pair the Data Mailbox submission with your online GRIS form.

---

## 4. Timeline & Step-by-Step Workflow (December – January) {#sec-timeline}

| Timeframe | Action Items |
| :--- | :--- |
| <span id="step-1"></span>**Step 1: Mid-December** (approx. Dec 12–15) | GAČR opens the reporting form in **GRIS** (`http://www.gris.cz/`) and Bc. Romana Hogenová emails the internal faculty guidelines.<br>1. Log into GRIS.<br>2. Go to the **Users** tab of your project and add **`hogenova`** with the role **`Project Editor`** ([see OPŘ Contact](#contact-opr) – used in case you need direct help filling in the financials). |
| <span id="step-2"></span>**Step 2: Early January** (approx. Jan 2–8) | 1. Prepare your **[Data Management Plan (DMP)](#doc-dmp)** in FAIR Wizard (consulting Faculty DMP Coordinator [Bc. Jiří Grulich or Mgr. Libuše Vaněčková](#contact-dmp) for Biology if needed) and export it as a PDF.<br>2. Email your [department secretariat](#contact-sekretariat) or contact [EO (Monika Kubečková)](#contact-eo) and [Payroll (Markéta Hejná)](#contact-mzdove) to request the **[EO Budget Drawing Overview (`PRF_01_RZP`)](#doc-rzp), [EO Itemized Account Statement (`PRF_01_UCTV`)](#doc-uctv), and [Payroll Summary](#doc-mzdove)** for your project (state your GAČR Registration No. and Faculty Project Code / *Číslo akce*). *Note: EO closes the books and releases final FÚUP figures gradually, usually around Jan 12–14.* |
| <span id="step-3"></span>**Step 3: Faculty Deadline** (approx. **Jan 10**) | 1. Fill out the financial tables in GRIS (using [preliminary CIS/Verso overviews](#doc-cis) if EO has not released final statements yet) and write all text justifications ([see Text Templates](#pitfall-5)). Make sure FÚUP is entered in `To Transf.` ([see Pitfall #1](#pitfall-1)).<br>2. Generate the **[Draft Report PDF](#doc-dz)** in GRIS (it has a *Draft* watermark across the page).<br>3. Email the **Draft PDF together with the [Payroll Summary](#doc-mzdove)** (and budget drawing overview) to `romana.hogenova@natur.cuni.cz`, stating the amount and breakdown of your FÚUP (how much you are transferring in Material vs. Personnel costs). |
| <span id="step-4"></span>**Step 4: Fine-Tuning & Draft Approval** (approx. **Jan 12–14**) | 1. Once EO closes the accounts and you receive the final **[EO Budget Drawing Overview (`PRF_01_RZP`)](#doc-rzp)** and **[EO Itemized Account Statement (`PRF_01_UCTV`)](#doc-uctv)**, update your figures and sub-item rounding in GRIS so that total `Drawn` and total `Unused / To Transf.` (FÚUP) match the EO statement to the exact thousand CZK ([see Pitfall #3](#pitfall-3)).<br>2. Upload all mandatory attachments into GRIS (**Attachments** section—[see Sec. 3](#sec-documents) and [Checklist](#sec-checklist)).<br>3. **Important:** Bc. Romana Hogenová does not review reports directly inside GRIS (she only enters GRIS when a PI has trouble filling in the financials). Export the **updated Draft Report PDF** and email it to her—keep exchanging updated *Draft PDFs* by email **until she gives final approval**. |
| <span id="step-5"></span>**Step 5: Finalization & Submission to OPŘ** (by **Jan 14**) | 1. **Only after Bc. Romana Hogenová gives final approval on your Draft PDF**, click **Convert to Final** in GRIS and download the **[Final Report PDF](#doc-dz)** (marked with a *Final* watermark and named `<ID>_DZ.pdf`).<br>2. **CRITICAL RULE: NEVER RENAME THE FINAL PDF FILE (`<ID>_DZ.pdf`)!** If you change the filename, the GAČR system will fail to pair the Data Mailbox submission with your online GRIS form!<br>3. Email only the unrenamed Final PDF to Bc. Romana Hogenová *(do not resend the Payroll Summary—it was already sent with the Draft PDF for review)*. |
| <span id="step-6"></span>**Step 6: After Jan 15** (GAČR deadline is Jan 15) | OPŘ dispatches the report via the Faculty Data Mailbox (ISDS) to GAČR. You can check the **Project Versions** table in GRIS to verify that **`ISDS Reception Confirmed`** says **`Yes`**. |

---

## 5. Common Pitfalls in GRIS (And How to Handle Them Correctly) {#sec-pitfalls}

### Pitfall #1: Working with FÚUP – Why Unspent Funds Must Not Be Added to Next Year's *Specified* Column {#pitfall-1}

When filling out the report for the first time, it is natural to think: *"I saved 33,000 CZK on travel this year and want to spend it next year. So I will subtract 33 K from `Drawn` this year, and add 33 K to `Next Year -> Specified`."*

**WHAT HAPPENS IF YOU ADD FÚUP TO *SPECIFIED* (INCORRECT PROCEDURE):**

1. Your total budget for next year (*Next Year -> Specified*) increases from the approved `1,559 K` to `1,592 K` (exceeding your approved annual grant subsidy by 33k CZK).

2. GRIS immediately displays a warning:

   > *"Your requested changes in funding require an Amendment to the Contract/Authorization."*
3. Moreover, if you leave the **To Transf.** column in the *Unused Grant Funds* table at `0 K`, GRIS automatically places all of your unspent funds (`253 K`) into **Refund**—meaning the funds would be returned to the state budget.

**CORRECT PROCEDURE:**

* The **`Next Year -> Specified`** column in the tables represents **only the new subsidy allotment that GAČR will provide next year**. Its total **must remain identical to the approved `Next Year -> Plan`** (in our example `1,559 K`, i.e., `1,154 K` Material and `405 K` Personnel).
* **FÚUP (*Unused Grant Funds*) is tracked in a separate table outside next year's new subsidy columns.**
* Everything you did not spend this year (`Subsidy - Drawn = Unused`, in our example `779 K - 525 K = 254 K`) automatically appears in the **`Unused Grant Funds (incl. earmarked fund and reserves)`** table under the **`Unused`** column (`196 K` Material costs, `58 K` Personnel costs, Total `254 K`).
* Your task is to **enter those exact same numbers into the adjacent `To Transf.` column** (`196 K` Material costs, `58 K` Personnel costs) and also into the **`Distribution of costs according to participants`** table under **`Next Year -> To Transf.`** (`254 K`).
* As soon as you do that, **`Refund` drops to `0 K`** and `Next Year -> Specified` remains at the approved `1,559 K`.
* **Where do you indicate how the transferred FÚUP will be spent next year?** In **the narrative text justification fields** (*Specification and justification of drawing individual cost items in the following year* and *Unused funds - justification of formation and drawing plan for the following year* – [see Pitfall #5](#pitfall-5)). Do not add FÚUP to the numerical `Specified` column.

#### GRIS Table Comparison: Incorrect (Draft 1) vs. Correct (Final Report)

| GRIS Table Section | Incorrect (Draft 1) | Correct (Final Report) | Explanation |
| :--- | :---: | :---: | :--- |
| **Billing and plan: Previous Year -> Subsidy / Drawn** | `779 K` / `526 K` | `779 K` / `525 K` | Actual drawing `525,226.01 CZK` rounds to `525 K`. |
| **Billing and plan: Next Year -> Plan / Specified** | `1,559 K` / **`1,592 K`** ❌ | `1,559 K` / **`1,559 K`** ✅ | `Specified` cannot exceed `Plan`. Do not add FÚUP here. |
| **Unused Grant Funds: Material -> Unused / To Transf.** | `195 K` / **`0 K`** ❌ | `196 K` / **`196 K`** ✅ | You must fill in `To Transf.` to transfer funds into FÚUP. |
| **Unused Grant Funds: Personnel -> Unused / To Transf.** | `58 K` / **`0 K`** ❌ | `58 K` / **`58 K`** ✅ | Same for personnel costs. |
| **Unused Grant Funds: Refund** | **`253 K`** ❌ *(Returned!)* | **`0 K`** ✅ | `0 K` in `Refund` means all unspent funds are kept in FÚUP. |
| **Participants: Investigator -> Refund / Specified / To Transf.** | `253 K` / `1,592 K` / `0 K` ❌ | `0 K` / `1,559 K` / `254 K` ✅ | The bottom participant table must also have `254 K` in `To Transf.`. |

![GRIS Page 2 — WRONG (Initial Draft Error Before Faculty Review)](assets_manual/crop_03a_gris_fuup_wrong_EN.png)

![GRIS Page 2 — CORRECT (Final Approved Report)](assets_manual/crop_03b_gris_fuup_correct_EN.png)

---

### Pitfall #2: How to Read the EO Statements ([EO Budget Drawing Overview `PRF_01_RZP`](#doc-rzp) & [EO Itemized Account Statement `PRF_01_UCTV`](#doc-uctv)) and Map Them to GRIS for PIF Outgoing {#pitfall-2}

When you receive the official EO statements ([EO Budget Drawing Overview `PRF_01_RZP`](#doc-rzp) and [EO Itemized Analytical Account Statement `PRF_01_UCTV`](#doc-uctv)), keep in mind that **Charles University's accounting categories have different names from the PIF Outgoing rows in GRIS**.

Pay special attention to two items:

1. **Increased Cost of Living Abroad (*Increased cost of living*, e.g., 81,000 CZK/month for Spain):**

   * Charles University does not have a dedicated accounting line named "Increased cost of living". In `PRF_01_RZP`, it is recorded under line **`19.1.2.3 Náklady na ost. služby a nemat. nákl.`** (Other services and non-material costs—in our example `324,000.00 CZK` for 4 months). In the detailed transaction list `PRF_01_UCTV`, it is booked under account **`5491308 - HČ-ostatní náklady`** (*"práce mimo ČR"*, 3× 81,000 CZK) and/or **`5181308 - HČ-ostraha a bezpeč. služby`** (*"Předpis - zvýšené náklady"*, 1× 81,000 CZK).
   * **Important:** In GRIS (Page 4, *Breakdown of subsidy items -> Material costs*), do **not** enter this amount under *Other services costs and non-material costs*; instead, enter it in the dedicated **`Increased cost of living`** row (`324 K`), leaving *Other services costs and non-material costs* at `0 K`.
2. **Travel Costs (*Travel costs* vs. *Travel expenses to the place of the internship and back*):**

   * In CU accounting (`PRF_01_RZP` line `19.1.2.2 Cestovní náklady` / account `5121302 - HČ-cestovné zahraničí`), **all foreign trips are combined into a single line** (e.g., `55,656.01 CZK`).
   * In GRIS, however, conference/fieldwork travel (**`Travel costs`**) is reported separately from travel to the host institution and back (**`Travel expenses to the place of the internship and back`**). Split the total according to the individual travel orders listed in `PRF_01_UCTV`.

#### Mapping Table: EO Statement (`PRF_01_RZP` / `UCTV`) $\rightarrow$ GRIS Table (Page 4)

| Line in `PRF_01_RZP` (Account in `UCTV`) | Amount in RZP (2025) | Where It Goes in GRIS (*Breakdown of subsidy items*) | Amount in GRIS (`Drawn`) |
| :--- | :---: | :--- | :---: |
| **19.1.1 Výnosy** (`6915200 - GAČR`) | `-779,000.00 CZK` | **Total Provider project subsidy -> Financing** | `779 K` |
| **19.1.2.1 Materiální náklady** | `0.00 CZK` | **Material costs** | `0 K` |
| **19.1.2.2 Cestovní náklady** (`5121302`) | `55,656.01 CZK` | Split into:<br>1. **Travel costs** (conferences)<br>2. **Travel expenses to the place of the internship and back** | `22 K`<br>`24 K` |
| **19.1.2.3 Náklady na ost. služby a nemat. nákl.** (`5491308` + `5181308`) | `324,000.00 CZK` | **Increased cost of living** *(not Other services!)*<br>**Other services costs and non-material costs** | `324 K`<br>`0 K` |
| **19.1.2.4 Doplňkové (režijní) náklady** (`5491311`) | `10,000.00 CZK` | **Additional (overhead) costs** | `10 K` |
| *Subtotal Material Costs (19.1.2)* | *`389,656.01 CZK`* | **Material costs -> Total** *(adjusted to match total FÚUP rounding)* | **`380 K`** *(FÚUP `196 K`)* |
| **19.1.3.1 Mzdy ...** (`5211302`) | `100,558.00 CZK` | **Personnel costs (summary)** + **Salary/FTE** table | `100 K` |
| **19.1.3.4 Sociální a zdravotní poj. a SF** (`5241301` + `5241303` + `5491363`) | `35,012.00 CZK` *(33,988 + 1,024)* | **Social and health insurance and SF** | `45 K` *(aligned with Material to match total FÚUP)* |
| *Subtotal Personnel Costs (19.1.3)* | *`135,570.00 CZK`* | **Personnel costs -> Total** | **`145 K`** *(FÚUP `58 K`)* |
| **19.1 Rozpočet celkem (Drawn / Balance)** | **Drawn: `525,226.01 CZK`**<br>**Balance: `253,773.99 CZK`** | **Total Drawn: `525 K`**<br>**Total Unused / To Transf. (FÚUP): `254 K`** | **`525 K` / `254 K`** |

#### Annotated Visual Crops from the Official Statements & GRIS Report

![Official Accounting Statement #1: EO Budget Drawing Overview (PRF_01_RZP)](assets_manual/crop_01_ifis_rzp_EN.png)

![Official Accounting Statement #2: EO Itemized Analytical Account Statement (PRF_01_UCTV)](assets_manual/crop_02_ifis_uctv_EN.png)

![GRIS Page 4: Breakdown of subsidy items (Material, Personnel & FTE)](assets_manual/crop_04_gris_subsidy_items_EN.png)

---

### Pitfall #3: Rounding to Thousands of CZK and Matching the EO Statement {#pitfall-3}

In GRIS, all financial figures are entered in **whole thousands of CZK (`K`)**. If you round each sub-item independently (e.g., salary `100,558 CZK` $\rightarrow$ `101 K`, travel `24,344 CZK` $\rightarrow$ `25 K`), the sum of your rounded `Drawn` items in GRIS would become `527 K`, causing GRIS to calculate your `Unused` (FÚUP) as `252 K`.

During review, however, the report is checked against the **overall project balance (`19.1 Rozpočet celkem -> Zůstatek`)** on the official [EO Budget Drawing Overview (`PRF_01_RZP`)](#doc-rzp) (`253,773.99 CZK`), which rounds to **`254 K`** (and total drawn `525,226.01 CZK` rounds to **`525 K`**).

> **The Golden Rule of Rounding:**
>
> Always start from the top summary line of `PRF_01_RZP` (`19.1 Rozpočet celkem`):
>
> * **Čerpání celkem** (rounded to thousands of CZK) = what your total **`Drawn`** in GRIS must equal (`525 K`).
> * **Zůstatek** (rounded to thousands of CZK) = what your total **`Unused` / `To Transf.`** in GRIS must equal (`254 K`).
>
> Adjust the rounding of individual sub-items on Page 4 (`Salary`, `Travel costs`, `Travel expenses`) by 1k CZK up or down so that their sum equals the exact rounded total drawn (`525 K`) and the resulting FÚUP equals **`254 K`**. Also verify that the numbers in your text justifications on Pages 5 and 6 match the adjusted table numbers.

---

### Pitfall #4: Postponed Start of the Project/Internship (e.g. by 2 Months) & Year 1 Specifics {#pitfall-4}

If you requested a postponement of the project start date before launching the grant (e.g., from `July 1, 2025` to `September 1, 2025`), you received an official **[Approval of Project Start-Date Postponement](#doc-odklad)** letter from GAČR. This has four important implications for your 1st Interim Report:

1. **Do not check "significant deviation from the original project plan":**
   Leave that checkbox unchecked. An approved start-date shift is not a deviation from the scientific project plan.

2. **You do not write a scientific progress report (Part DC / Implementation analysis):**
   For projects after their 1st year of implementation (unless a major deviation occurred), GRIS does not require a scientific progress analysis. You only fill out the financial sections, justifications, DMP, and attachments.

3. **How to handle the unspent funds for the 2 postponed months in 2025:**
   Even though your project started on Sep 1, 2025 (running for 4 months in 2025 instead of 6), GAČR transferred the full 6-month subsidy (`779 K`) in 2025. You place the unspent 2 months of salary and increased living costs (`219 K` total) into **FÚUP (`To Transf.`)**. You will not spend them in 2026 (since 2026 already has a full 12-month budget), so at the end of 2026 you will roll them over in FÚUP again to **2027**, where they will cover the final 2 months of your stay abroad (July–August 2027).
4. **Attach the GAČR approval letter:**
   In the **Attachments** section of GRIS, upload the **[Approval of Project Start-Date Postponement](#doc-odklad)** PDF under attachment type **`Others`**.

---

### Pitfall #5: Sample Text Justification Templates for GRIS {#pitfall-5}

On Pages 5 and 6 of the GRIS report, you must provide English justifications for last year's spending, next year's plan, and the creation of FÚUP. Below are real formulations approved by the GAČR evaluation panel without remarks, which you can adapt as templates:

#### A) *Specification and justification of drawing individual cost items in the previous year* (Page 5)

* **Material costs:** `Not allocated.`
* **Travel costs:**

  > *Total cost: 22 thousand CZK. The cost of travel was lower than anticipated because the SCAPE conference was organised in Spain, which significantly reduced travel expenses. The unspent resources are requested to be transferred to the following year.*

* **Other services costs and non-material costs:** `Not allocated.`
* **Personnel cost:**

  > *Personnel costs: 145 thousand CZK*  
  > *Salary of the principal investigator: 100 thousand CZK (full-time contract: design of methods, data collection and analysis, interpretation of data and preparation of publications together with a foreign host)*  
  > *Social and health insurance and SF (45 thousand CZK): compulsory payroll deductions*  
  > *The personnel cost was lower than anticipated due to the change in the start of the internship abroad, which the GAČR committee approved.*

  *(Note: On Page 4 in the Salary/FTE table, remember to adjust your `Drawn` FTE to match the actual number of months—e.g. `0.33` FTE for 4 months instead of `0.50` FTE).*
* **Increased cost of living and Travel Expenses:**

  > *Total cost: 348 thousand CZK*  
  > *Increased cost of living for the Principal Investigator, according to the conversion rate for Spain: 324 thousand CZK and travel costs for the Principal Investigator to the fellowship location (Barcelona, Spain): 24 thousand CZK*

* **Justification for the cost transfers between items:**

  > *There were no cost shifts from the project proposal.*

![GRIS Page 5: Specification and Justification of Drawing — Previous Year](assets_manual/crop_05_gris_justifications_prev_EN.png)

#### B) *Specification and justification of drawing individual cost items in the following year* (Page 6)

* **Travel costs** *(Here in the narrative text, state the combined sum of next year's plan + transferred travel FÚUP, even though the numerical table on Page 4 keeps the original plan of 60 K in `Specified`)*:

  > *Total cost: 88 thousand CZK. Travel costs in the coming year will cover attendance at a minimum of two conferences: ECOFLOR and SCAPE. [...] The travel budget has been increased proportionally using the unspent resources transferred from the previous year.*

* **Personnel cost** *(Note: social/health insurance deductions for 2026 are budgeted at **34.8%**)*:

  > *Total cost: 405 thousand CZK, Salary of the principal investigator: 300 thousand CZK (full-time contract: [...]), Social and health insurance and SF (105 thousand CZK): compulsory payroll deductions*

* **Increased cost of living and Travel Expenses:**

  > *Increased cost of living for the Principal Investigator, according to the conversion rate for Spain: 972 thousand CZK. Travel costs for the Principal Investigator to the fellowship location (Barcelona, Spain): 25 thousand CZK.*

* **Unused funds - justification of formation and drawing plan for the following year (FÚUP Justification):**

  > *Total Unused funds: 254 thousand CZK.*  
  > *Part of the funds was not used due to the postponement of the start of the stay abroad (see the attached confirmation from GAČR). These resources will be used at the end of the stay to cover the end of the stay abroad (year 2027), corresponding to the time of the postponement (in total 219 thousand CZK).*  
  > *Part of the funds allocated for travel costs (22 thousand CZK) and travel expenses (6 thousand CZK) was not spent, and it is requested to be carried over to the following year. The lower travel costs are due to the organisation of the SCAPE conference in Spain, which significantly lowered the cost (normally it is organised in Scandinavian countries), and to the postponed start of the stay abroad, resulting in less travel between the place of stay and the Czech Republic. These funds will be spent in the following year.*

* **Data Management Plan – DMP** *(Bottom of Page 6 – Supplement data field)*:

  > *Summary DMP for project is attached to report.*

![GRIS Page 6: Following Year Plan, Unused Funds (FÚUP) Justification & DMP](assets_manual/crop_06_gris_justifications_next_EN.png)

---

## 6. Final Pre-Submission Checklist (Before Emailing the Final PDF to OPŘ) {#sec-checklist}

Before clicking **Convert to Final** in GRIS (once Bc. Romana Hogenová has approved your *Draft PDF*) and emailing the Final PDF to her, verify all 8 items below:

- [ ] **1. Editor in GRIS:** Is user `hogenova` added under the *Users* tab as *Project Editor*? ([see Step 1](#step-1))
- [ ] **2. Zero in *Refund*:** Does the **`Refund`** row/column in the tables on Pages 2 and 3 show **`0 K`**? ([see Pitfall #1](#pitfall-1))
- [ ] **3. *To Transf.* Filled In:** Does the **`To Transf.`** column in the *Unused Grant Funds* table equal the **`Unused`** column (for both Material and Personnel costs), and is the same amount entered in **`To Transf.`** in the *Distribution of costs according to participants* table? ([see Pitfall #1](#pitfall-1))
- [ ] **4. *Specified* Not Exceeded:** Does total **`Next Year -> Specified`** equal the approved **`Next Year -> Plan`** (i.e., you did not add FÚUP to next year's numerical budget table), and is the *Amendment to the Contract* warning absent? ([see Pitfall #1](#pitfall-1))
- [ ] **5. FÚUP Rounded to Match EO:** Does your total `Unused / To Transf.` (in thousands of CZK) match the rounded `19.1 Rozpočet celkem -> Zůstatek` line on the official **[EO Budget Drawing Overview (`PRF_01_RZP`)](#doc-rzp)**? And do the numbers in your text justifications on Pages 5–6 match the table on Page 4? ([see Pitfall #3](#pitfall-3))
- [ ] **6. Mandatory Attachments Uploaded in GRIS (Page 7 – *Attachments*):**
  - [ ] `Bank account report`: **[EO Budget Drawing Overview (`PRF_01_RZP`)](#doc-rzp)**
  - [ ] `Bank account report`: **[EO Itemized Analytical Account Statement (`PRF_01_UCTV`)](#doc-uctv)**
  - [ ] `Data Management Plan`: **[Data Management Plan (DMP PDF)](#doc-dmp)** (+ short reference note filled in *Supplement data -> Data Management Plan*)
  - [ ] `Others`: **[Approval of Project Start-Date Postponement (GAČR letter)](#doc-odklad)** *(if you postponed the project start date)*
- [ ] **7. Finalized in GRIS:** Does the generated **[Final Report PDF](#doc-dz)** have the **`Final`** watermark across the pages (not *Draft*)? ([see Step 5](#step-5))
- [ ] **8. UNRENAMED FILE:** Did you keep the exact original numeric filename generated by GRIS (`<ID>_DZ.pdf`) on your **[Final Report PDF](#doc-dz)**? **Never rename it!** ([see Sec. 3.7](#doc-dz))

![GRIS Page 7: Mandatory Attachments Table](assets_manual/crop_07_gris_attachments_EN.png)

---

## 7. Looking Ahead to Future Years (2nd & 3rd Interim Reports) {#sec-future}

1. **Tracking FÚUP History Across Years:** When reviewing subsequent interim reports, it is necessary to track the year-by-year history of your FÚUP: *how much FÚUP you created each year in each category (Material vs. Personnel), how much of it you spent in the following year (`Drawn` in the `Unused Grant Funds` table), and how much you are carrying over further*. We therefore recommend archiving all statements and reports from each reporting year in a structured folder (such as `2025_1_Prubezna_zprava/`).

2. **Scientific Progress Analysis (Part DC) & Publications:** Starting from the 2nd Interim Report, you will also fill out the scientific implementation analysis (**Part DC** – in English, recommended length ~4 A4 pages, font size 11 pt or larger) and report published outputs with GAČR project dedication and PřF UK affiliation. Moreover, for 4-year projects (such as PIF Outgoing), the **3rd Interim Report** requires demonstrating project results and attaching copies of publications similarly to a Final Report.
