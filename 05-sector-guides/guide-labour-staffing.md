# DPDP Vendor Compliance Guide — Labour Supply and Staffing

**A plain-English guide for staffing agencies, labour supply companies, and HR service providers navigating vendor and client data compliance under the Digital Personal Data Protection Act, 2023.**

---

## The situation most staffing companies are in

Every day, your business processes some of the most sensitive personal data that exists: Aadhaar numbers, PAN numbers, employment histories, salary details, bank account information, criminal record checks, and in some cases, health information.

You collect this data from job applicants who trust you to handle it professionally. You then share it — with client companies who want to hire, with government agencies for statutory compliance, with background verification vendors, with payroll processors.

The problem: in most cases, there is no written agreement governing any of these data flows. The data moves informally — over email, WhatsApp, shared folders. No retention policy. No deletion process. No audit trail.

Under the Digital Personal Data Protection Act, 2023, this is not sustainable. You are a **Data Fiduciary**. The applicants and employees whose data you hold are **Data Principals** with rights you must honour. And every party you share data with — client companies, government agencies, background checkers, payroll vendors — is either a **Data Processor** or a joint Data Fiduciary with its own set of obligations.

This guide helps you get it right.

---

## Step 1 — Understand what data you hold and where it goes

For a typical labour supply or staffing company, personal data flows like this:

**Incoming data (you receive from applicants and employees):**
- Contact details: name, phone, email, address
- Identity documents: Aadhaar, PAN, passport, voter ID
- Employment history: previous employers, roles, salary, dates
- Educational qualifications: certificates, mark sheets
- Financial data: bank account details for salary/payment
- Statutory compliance data: UAN for PF, ESIC number, NPS details
- Reference information: names and contacts of referees
- In some cases: health data (medical fitness certificates), criminal records (from background checks)

**Outgoing data flows (you share with others):**

| Recipient | What is shared | Why |
|-----------|---------------|-----|
| Client companies | CV, contact details, employment history, sometimes Aadhaar | For interview and hiring decisions |
| Background verification vendors | Aadhaar, PAN, address, employment history | For verification of applicant claims |
| PF (EPFO) | PAN, Aadhaar, UAN, bank details, salary | For PF enrollment and contributions |
| ESIC | Aadhaar, health details, salary, family information | For ESIC enrollment |
| State Labour Department | Employee wage data, personal details | For statutory compliance |
| Payroll processor | Bank details, PAN, salary, attendance data | For salary processing |
| ATS platform | Full applicant profiles | For tracking and workflow |

**Action:** Open `02-vendor-classification/vendor-register-template.csv` and map every one of these flows. This is your baseline.

---

## Step 2 — Understand your relationship with each data recipient

This is the part most staffing companies get wrong. The legal relationship between you and each data recipient is different, and the obligations that flow from that relationship are different.

**Client companies:**
When you share an applicant's CV and contact details with a client for an interview, the client becomes a data recipient. Depending on your arrangement:
- If the client uses the data only to assess and interview the specific applicant you referred — they may be a temporary Data Processor acting on your instructions
- If the client stores applicant data in their own systems for their own future hiring — they become a joint Data Fiduciary, with their own DPDP obligations

In either case, you need a **data sharing agreement** with each client that specifies: what data can be used, for what purpose, for how long, and what happens to it if the applicant is not hired.

**Background verification vendors:**
Clear Data Processor relationship. They process applicant data on your instruction. You need a DPA. They must only use the data for the specific verification report you requested — not to build their own candidate databases.

**Government agencies (PF, ESIC, Labour Department):**
Under Section 7 of the DPDP Act, processing for statutory compliance is a legitimate use that does not require consent. However, this does not eliminate your documentation obligation. You must still record: what data was shared, under which statutory provision, to which agency, and on what date. Keep copies of all submission acknowledgements.

**Payroll vendors:**
Clear Data Processor relationship. They handle some of the most sensitive data — bank details, salary, PAN. DPA required immediately. This is a Tier 1 vendor for every staffing company.

**ATS platforms:**
These platforms hold your entire applicant database. They need a DPA. Most major HRMS and ATS providers (Keka, Darwinbox, Zoho Recruit) have data processing addendums — request and execute them.

---

## Step 3 — The consent problem

Here is a challenge specific to labour supply and staffing: applicants consent to their data being used to find them a job. They do not necessarily consent to:
- Their data being passed to multiple client companies
- Their data being retained for years in your ATS
- Their data being shared with background verification vendors
- Their data being used by those vendors for their own databases

Under the DPDP Act, you must have a valid basis for each data sharing activity.

**What to do:**

1. Update your applicant consent form / registration form to include clear disclosure of: all parties you share data with, the purpose of each sharing, the retention period, and the applicant's right to withdraw consent and request deletion.

2. For background verification: obtain the applicant's explicit consent before initiating a background check. Many background check vendors have their own consent mechanisms — use them.

3. For client sharing: your consent disclosure should cover sharing with "client companies for assessment purposes" — but be careful not to share more than what is necessary for the specific role.

4. For PF and ESIC: this falls under legitimate use under Section 7 — you do not need consent, but you must disclose the sharing in your privacy notice.

---

## Step 4 — The client agreement gap

Most staffing companies have placement agreements with their clients. Almost none of those agreements contain data protection provisions.

This creates a significant liability. When you share an applicant's personal data with a client — and that client stores it on an insecure server, shares it with their own internal departments, or retains it indefinitely — you bear responsibility for that data under the DPDP Act.

**What to add to every client agreement:**

1. **Purpose limitation clause:** The client may use the applicant data only for assessing the specific candidate(s) referred for the specific role. They may not use the data for other purposes, including building their own talent databases, without the applicant's separate consent.

2. **Retention and deletion clause:** If the applicant is not selected, the client must delete the applicant's data within 30 days. If the applicant is placed, the client's own employment data handling obligations apply.

3. **Confidentiality clause:** The client must keep applicant data confidential and must not share it with internal departments or external parties without your consent.

4. **Breach notification clause:** If the client experiences a breach involving applicant data you shared with them, they must notify you within 72 hours.

5. **Compliance clause:** The client represents that they will handle the applicant data in accordance with the DPDP Act, 2023.

Use `03-vendor-risk-questionnaire/questionnaire-labour-staffing.md` to assess each client's current practices before sharing data with them.

---

## Step 5 — The government agency documentation gap

You cannot tell PF not to follow their statutory processes. You cannot impose a DPA on ESIC. Government agencies operating under statutory authority have their own data protection framework.

What you can and must do:

1. **Document the legal basis** for every government data submission. The legal basis is Section 7 of the DPDP Act (legitimate use for statutory compliance) plus the specific statute (EPF Act, ESI Act, Payment of Wages Act, etc.). Record this in your vendor register.

2. **Keep submission records.** Every time you submit data to PF or ESIC, keep a record of: date of submission, which employees, what data, submission reference number. This is your audit trail.

3. **Include government data sharing in your privacy notice.** Applicants and employees should know upfront that you are required by law to share certain data with PF, ESIC, and state labour authorities.

4. **Handle breach responses from government systems.** If you become aware (through news or direct notification) that a government system containing your employees' data has been breached, notify your affected employees and seek guidance from the Data Protection Board once it is operational.

---

## Step 6 — The deletion problem

This is the hardest part for staffing companies, and it needs to be addressed directly.

When a candidate who applied for a role three years ago requests deletion of their data, you may have their information in:
- Your ATS platform
- Email archives
- WhatsApp messages
- A shared Google Drive folder
- Your client's systems
- A background verification vendor's database
- Your PF submission records (statutory)
- Your own backup systems

You cannot delete from statutory records (PF, ESIC, Labour Department). But you can and must:
1. Delete from your ATS
2. Delete from email and Google Drive (within practical limits)
3. Instruct your background verification vendor to delete
4. Instruct your client to delete from their systems
5. Delete from your payroll vendor's records if the person was not placed

Build a data deletion procedure now. It does not have to be sophisticated — but it must exist.

**A simple deletion process:**
When a deletion request is received → Acknowledge within 3 days → Identify all systems where data is held → Instruct ATS, background vendor, and relevant client to delete → Confirm deletion from each system → Respond to the individual with confirmation → Record the request and outcome.

---

## The 6,000 applications per month reality

If you process thousands of applications per month, you are operating at a scale where manual compliance is not realistic. At this scale:

- Your ATS platform is your single most important vendor — ensure it can support bulk deletion requests, access requests, and data export
- You need standardised consent language included in every application form
- You need a data retention policy that automatically flags and deletes old applicant records
- You need written client agreements with every client before sharing applicant data
- You need documented background check procedures

Without these, a single complaint from a job applicant to the Data Protection Board (once it is operational) could trigger an investigation of your entire applicant database. At 6,000 applications per month, the potential scope of an investigation is significant.

---

## Your 30-day action plan

| Week | Action |
|------|--------|
| Week 1 | Map all data flows using `vendor-register-template.csv`. Classify each recipient. |
| Week 1 | Identify your payroll vendor and background verification vendor. Request DPAs immediately. |
| Week 2 | Review your applicant consent form. Update to disclose all data sharing. |
| Week 2 | Send `questionnaire-labour-staffing.md` to your top 3 client companies. |
| Week 3 | Draft a data sharing clause for inclusion in all future client agreements. |
| Week 3 | Create a simple deletion request procedure. Assign responsibility to a named person. |
| Week 4 | Ensure your ATS has a DPA. Review and execute. |
| Week 4 | Document your PF and ESIC data submissions with statutory basis. |
| Ongoing | Record all vendor responses. Review client agreements at renewal. |

---

*DPDP Act basis: § 4, § 6, § 7, § 8(1)–(7), § 11*

*Built for labour supply and staffing companies by Specus Labs · CC BY 4.0*

*This guide is not legal advice. Engage a qualified legal professional for DPA drafting, client agreement amendments, and compliance assessment.*

*→ [Specus Labs DPDP Platform](https://dpdp-platform-specuslabs.up.railway.app) — automate your vendor tracking and compliance records*
