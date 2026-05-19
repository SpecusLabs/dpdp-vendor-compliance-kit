# Annotated DPA Reference — What Each Clause Should Say

> **DISCLAIMER — READ BEFORE USING THIS DOCUMENT**
>
> This document is a **review reference**, not a draft template. It is designed to help you understand what each clause in a vendor's DPA should cover and what language to look for. It is **not** a complete or legally binding Data Processing Agreement.
>
> Do not use this document as a DPA to send to vendors. Do not represent it as a legal document. For actual DPA drafting, engage a qualified legal professional familiar with the Digital Personal Data Protection Act, 2023.
>
> This document is for educational purposes only and does not constitute legal advice.

---

## How to use this document

When a vendor sends you their DPA, use this document as a reading companion. For each clause in the vendor's DPA, find the corresponding section here to understand: what the clause should say, what adequate language looks like, and what weak or missing language looks like.

---

## Clause 1 — Definitions

**What it should do:** Define the key terms used throughout the DPA so there is no ambiguity about what each party is obligated to do.

**Look for these defined terms:**
- "Data Fiduciary" or equivalent (referring to your organisation)
- "Data Processor" or equivalent (referring to the vendor)
- "Personal Data" — should align with the DPDP Act definition (any data about an individual who is identifiable)
- "Processing" — should broadly cover collection, storage, use, sharing, deletion, and all other operations
- "Data Principal" — the individual whose data is processed
- "Data Breach" — should match Section 2(l) of the DPDP Act: unauthorised access, disclosure, loss, or destruction of personal data

**What adequate language looks like:**
> "Personal Data means any data about an individual who is identifiable by or in relation to such data, as defined under the Digital Personal Data Protection Act, 2023."

**What weak language looks like:**
> "Personal Data means data that directly identifies an individual."

(The weak version excludes indirectly identifying data — IP addresses, device IDs, combinations of data — which are still personal data under the DPDP Act.)

**DPDP Act reference:** Section 2(i), 2(j), 2(k), 2(l), 2(t), 2(x)

---

## Clause 2 — Scope and Nature of Processing

**What it should do:** Precisely define what data the vendor will process, for what purpose, for how long, and for whose benefit.

**Look for:**
- The specific categories of personal data (not just "customer data")
- The specific purpose(s) of processing (not just "to provide services")
- The specific operations the vendor is authorised to perform (collect, store, use, disclose, delete)
- The approximate number or scale of Data Principals affected
- The duration of the processing (tied to the service agreement)

**What adequate language looks like:**
> "The Processor shall process the following categories of Personal Data: customer names, email addresses, phone numbers, and delivery addresses. The purpose of processing is limited to order fulfilment and delivery tracking for the Controller's customers. No other processing is authorised."

**What weak language looks like:**
> "Processor may process Personal Data as necessary to provide the Services."

(The weak version is so vague that it could be used to justify almost any processing.)

**DPDP Act reference:** Section 4, Section 8(1), Section 8(3)

---

## Clause 3 — Processor Obligations

**What it should do:** List what the vendor must do (and not do) with the data.

**Look for these obligations:**

*3a. Process only on instruction*
The vendor must only process data as instructed by you, except where required to do so by law (in which case they must notify you).

> "The Processor shall process Personal Data only on the written instructions of the Controller, unless required to do so by applicable law, in which case the Processor shall notify the Controller prior to such processing unless prohibited by law."

*3b. Confidentiality*
People who access the data must be bound by confidentiality obligations.

> "The Processor shall ensure that all personnel with access to Personal Data are subject to appropriate confidentiality obligations."

*3c. Security*
The vendor must implement appropriate technical and organisational security measures.

> "The Processor shall implement appropriate technical and organisational measures to ensure a level of security appropriate to the risk, including encryption of Personal Data in transit (TLS 1.2 or higher) and at rest (AES-256 or equivalent)."

*3d. Sub-processors*
The vendor must only engage sub-processors with your consent and must impose equivalent obligations on them.

*3e. Assistance with rights requests*
The vendor must help you respond to Data Principal rights requests.

*3f. Assistance with breaches*
The vendor must help you respond to breaches and report to the Board.

*3g. Deletion or return upon termination*
At the end of the agreement, data must be deleted or returned.

*3h. Audit cooperation*
The vendor must cooperate with audits of their data protection practices.

**DPDP Act reference:** Section 8(1), 8(2), 8(3), 8(4), 8(7)

---

## Clause 4 — Security Measures

**What it should do:** Describe the specific security measures the vendor will implement.

**Look for:**
- Encryption in transit (minimum TLS 1.2)
- Encryption at rest (minimum AES-256)
- Access controls (least privilege, role-based access)
- Regular security testing (penetration testing, vulnerability scanning)
- Employee security training
- Incident response procedures
- Physical security for data centres (if applicable)

**What adequate language looks like:**
> "The Processor shall implement and maintain the following security measures: (a) encryption of all Personal Data in transit using TLS 1.2 or higher; (b) encryption of all Personal Data at rest using AES-256 or equivalent; (c) access controls limiting access to Personal Data to authorised personnel on a need-to-know basis; (d) annual penetration testing by an independent third party; (e) mandatory data protection training for all personnel with access to Personal Data."

**What weak language looks like:**
> "Processor will use commercially reasonable security measures."

(Commercially reasonable is undefined, uncheckable, and provides no baseline for you to verify.)

**DPDP Act reference:** Section 8(4)

---

## Clause 5 — Data Breach Notification

**What it should do:** Obligate the vendor to notify you rapidly if a breach occurs, and specify what information they will provide.

**Look for:**
- A specific notification timeframe — ideally 24–72 hours
- What triggers the obligation (becoming "aware" of the breach, not "confirming" it)
- What information must be included (nature, categories, approximate numbers, steps taken)
- Obligation to cooperate with your breach response
- Obligation to assist with notifying the Data Protection Board and Data Principals

**What adequate language looks like:**
> "In the event of a Personal Data Breach affecting data processed under this Agreement, the Processor shall: (a) notify the Controller without undue delay and within 72 hours of becoming aware of the breach; (b) include in the notification: the nature of the breach, the categories and approximate number of Personal Data records affected, the categories and approximate number of Data Principals affected, the likely consequences of the breach, and the measures taken or proposed to address the breach; (c) cooperate fully with the Controller in investigating and remediating the breach; (d) assist the Controller in notifying the Data Protection Board of India and affected Data Principals as required under the Digital Personal Data Protection Act, 2023."

**What weak language looks like:**
> "Processor will notify Controller of any confirmed data breaches in a timely manner."

("Confirmed" means they may investigate for weeks before telling you. "Timely" is undefined.)

**DPDP Act reference:** Section 8(7)

---

## Clause 6 — Sub-processors

**What it should do:** Control who else can process your data and ensure equivalent protections apply throughout the chain.

**Look for:**
- A list of current sub-processors (either in the DPA or as an appendix)
- Requirement to notify you before adding or changing sub-processors
- Your right to object to new sub-processors
- Obligation to impose equivalent data protection terms on sub-processors
- Vendor's liability for sub-processor acts

**What adequate language looks like:**
> "The Processor shall not engage any sub-processor without the prior written consent of the Controller. The Processor shall maintain a list of sub-processors (annexed hereto as Schedule [X]) and shall update the Controller at least 30 days in advance of adding or replacing any sub-processor. The Controller may object to any new sub-processor within 14 days of notification. Where consent is given, the Processor shall impose data protection obligations on the sub-processor that are at least equivalent to those in this Agreement. The Processor shall remain fully liable for the acts and omissions of its sub-processors."

**What weak language looks like:**
> "Processor may use sub-processors. Sub-processors are responsible for their own compliance with applicable data protection laws."

(This completely removes your visibility into the sub-processor chain and the vendor's accountability for it.)

**DPDP Act reference:** Section 8(1), 8(2)

---

## Clause 7 — Data Principal Rights

**What it should do:** Ensure the vendor helps you fulfil your obligations when Data Principals exercise their rights.

**Look for:**
- Obligation to assist with access requests (retrieving specific individual's data)
- Obligation to assist with correction requests
- Obligation to process erasure requests within a specified timeframe
- Obligation to support consent withdrawal (stopping processing)
- A clear process and timeline for each type of rights request

**What adequate language looks like:**
> "The Processor shall, taking into account the nature of the processing, assist the Controller in fulfilling its obligations to respond to Data Principal rights requests under the Digital Personal Data Protection Act, 2023, including requests for access, correction, and erasure. The Processor shall action erasure requests within 14 days of written instruction from the Controller. The Processor shall provide all Personal Data held relating to a specific Data Principal within 72 hours of a written access request from the Controller."

**What weak language looks like:**
> "Processor will use best efforts to assist with data subject requests."

("Best efforts" is not a commitment. "Assist" does not mean "complete.")

**DPDP Act reference:** Section 11

---

## Clause 8 — Data Retention and Deletion

**What it should do:** Set specific limits on how long data is kept and what happens to it at the end.

**Look for:**
- Specific retention periods for each category of data (not "as long as necessary")
- Automatic deletion at the end of the retention period
- Deletion or return of all data upon contract termination, within a specified timeframe
- Deletion certificate available upon request
- Backup deletion timeline
- Confirmation that deletion extends to all sub-processors

**What adequate language looks like:**
> "The Processor shall not retain Personal Data for longer than [specify period] after the purpose for which it was collected is fulfilled. Upon termination or expiry of this Agreement, the Processor shall, within 30 days, delete all Personal Data processed under this Agreement from all systems, including backups, and provide the Controller with a written deletion certificate confirming that all data has been permanently deleted. The Processor shall ensure that equivalent deletion is carried out by all sub-processors within the same timeframe."

**What weak language looks like:**
> "We will delete your data within a reasonable time after contract termination."

("Reasonable time" is undefined. No mention of backups, sub-processors, or certificates.)

**DPDP Act reference:** Section 8(5)

---

## Clause 9 — Cross-Border Data Transfers

**What it should do:** Disclose where data is going and ensure it is protected in transit and at rest in foreign jurisdictions.

**Look for:**
- Disclosure of all countries where data will be stored or processed
- Safeguards for any transfer outside India (standard contractual clauses, adequacy decisions, binding corporate rules)
- Notification obligation if storage locations change
- Compliance with Section 16 of the DPDP Act (and any country restrictions notified by the Government)

**What adequate language looks like:**
> "The Processor confirms that Personal Data processed under this Agreement is stored in: [list countries/regions]. The Processor shall not transfer Personal Data to any additional country without 30 days' prior written notice to the Controller and the Controller's written consent. All transfers outside India shall be governed by appropriate safeguards to ensure protection equivalent to the Digital Personal Data Protection Act, 2023."

**DPDP Act reference:** Section 16

---

## Clause 10 — Audit Rights

**What it should do:** Give you the right to verify that the vendor is complying with the DPA.

**Look for:**
- Right to audit the vendor's data protection practices (directly or through a third party)
- Process for requesting an audit (notice period, scope, frequency)
- Obligation to cooperate with audits
- Obligation to provide documentation and evidence of compliance
- Alternative: right to receive audit reports (e.g., SOC 2 reports) in lieu of direct audit

**What adequate language looks like:**
> "Upon reasonable written notice of not less than 14 days, the Controller may audit the Processor's data protection practices, or appoint a qualified third-party auditor to do so, no more than once per year. The Processor shall cooperate fully with any such audit and provide all information reasonably requested. Alternatively, the Processor may provide the Controller with its most recent third-party audit report (e.g., SOC 2 Type II) in satisfaction of this obligation."

**What weak language looks like:**
> "Processor may provide documentation upon request."

("May" is discretionary. No audit right.)

---

## Clause 11 — Governing Law and Compliance

**What it should do:** Establish that the DPA is governed by Indian law and that both parties commit to DPDP Act compliance.

**Look for:**
- Indian governing law for the DPA (or at minimum for the data protection provisions)
- Explicit commitment to comply with the Digital Personal Data Protection Act, 2023
- Agreement to amend the DPA as needed when Rules are notified

**What adequate language looks like:**
> "This Agreement shall be governed by and construed in accordance with the laws of India. Both parties agree to comply with the Digital Personal Data Protection Act, 2023, and any Rules notified thereunder. The parties shall, within 60 days of notification of any Rules that impose additional obligations on either party, negotiate in good faith to amend this Agreement accordingly."

---

*DPDP Act basis: § 4, § 6, § 8(1)–(7), § 11, § 16*

*Specus Labs · CC BY 4.0*

*This annotated reference is not a legal document and does not constitute legal advice. Do not use this as a DPA. Engage a qualified legal professional for all DPA drafting and review.*
