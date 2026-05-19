# Glossary — Key Terms Under the DPDP Act, 2023

**Plain-English definitions of every term you will encounter in this kit and in the DPDP Act itself.**

Where a term has a specific legal definition in the Act, that definition is noted. The plain-English explanation follows.

---

## Consent

**Legal definition (Section 6):** A free, specific, informed, unconditional, and unambiguous indication of the Data Principal's wishes, given by a clear affirmative action.

**Plain English:** The person has actively said yes — by ticking a box, clicking a button, or signing a form — to a specific use of their data. Pre-ticked boxes don't count. Vague consent ("we may use your data for business purposes") doesn't count. Bundled consent ("by using this app you agree to everything") is legally risky.

**What this means for vendors:** If your vendor collects data directly from your users, they must also obtain valid consent for their own processing — or rely on the consent you obtained, within the exact purpose you disclosed.

---

## Data Breach (Personal Data Breach)

**Legal definition (Section 2(l)):** Any unauthorised processing of personal data or accidental disclosure, acquisition, sharing, use, alteration, destruction, or loss of access to personal data that compromises the confidentiality, integrity, or availability of personal data.

**Plain English:** Anytime personal data is accessed, shared, lost, or exposed without authorisation — whether by a hacker, a mistaken email, an unsecured database, or an internal error — that is a data breach.

**What this means for vendors:** Your vendor must notify you immediately when a breach occurs. Your DPA must include a specific breach notification clause with a timeframe (typically within 72 hours). You must then notify the Data Protection Board of India and affected Data Principals.

---

## Data Fiduciary

**Legal definition (Section 2(i)):** Any person who alone or in conjunction with other persons determines the purpose and means of processing of personal data.

**Plain English:** The business or organisation that decides why personal data is collected and what happens to it. If you run a D2C brand and collect customer addresses to fulfil orders — you are the Data Fiduciary. The responsibility for DPDP compliance sits with you, not with your vendors.

**In this kit:** When we refer to "you" or "your business," we are referring to you in your role as a Data Fiduciary.

---

## Data Principal

**Legal definition (Section 2(j)):** The individual to whom personal data relates.

**Plain English:** The actual person whose data is being collected and processed. Your customers, your employees, job applicants, subscribers, users — anyone whose name, phone number, email, address, or other personal information you hold.

**What this means for vendors:** Your Data Principals have rights under the DPDP Act (to access, correct, and delete their data). When they exercise those rights with you, your vendors must support you in fulfilling those requests.

---

## Data Processor

**Legal definition (Section 2(k)):** Any person who processes personal data on behalf of a Data Fiduciary.

**Plain English:** Any vendor, tool, platform, or contractor that handles personal data because you asked them to — not because they collected it themselves for their own purpose.

**Examples:**
- ShipRocket processes your customers' delivery addresses to fulfil orders → Data Processor
- Razorpay processes your customers' payment details to collect payment → Data Processor
- Zoho CRM stores your customer data to help you manage relationships → Data Processor
- A payroll vendor processes your employees' salary and PAN details → Data Processor
- An AI API processes your clients' customer queries to power your chatbot → Data Processor
- PF office receives employee data for statutory compliance → Data Processor (or exempt under legitimate uses)

**What this means:** Every Data Processor you use must be covered by a written contract that restricts their processing to the purpose you specified.

---

## Data Protection Board of India

**Plain English:** The regulatory body established under the DPDP Act to investigate complaints, adjudicate disputes, and impose penalties for non-compliance. As of June 2025, the Board has not yet been constituted — this will happen after the Rules are notified.

**What this means for vendors:** Once the Board is operational, a complaint from a Data Principal about how a vendor handled their data could result in an investigation of your organisation (as the Data Fiduciary). Having documented vendor agreements and questionnaire responses is your evidence of due diligence.

---

## Data Protection Impact Assessment (DPIA)

**Plain English:** A formal assessment of the privacy risks of a specific data processing activity, conducted before the processing begins. Required for Significant Data Fiduciaries under Section 10.

**What this means for vendors:** If you are a Significant Data Fiduciary, you may need to conduct a DPIA before onboarding certain high-risk vendors. Even if you are not a Significant Data Fiduciary, conducting a lighter-touch vendor risk assessment (which this kit helps you do) is good practice.

---

## Data Protection Officer (DPO)

**Plain English:** A designated person responsible for overseeing DPDP compliance within an organisation. Required for Significant Data Fiduciaries under Section 10. Must be based in India.

**What this means for vendors:** If you have a DPO, they should oversee the vendor classification and DPA review process. If you do not have a DPO, the founder or a designated compliance lead should own this process.

---

## Digital Personal Data Protection Act, 2023 (DPDP Act)

**Plain English:** The central legislation governing the collection, storage, processing, and transfer of personal data in India. Passed by Parliament in August 2023. Rules have not yet been notified as of June 2025.

**Note:** This kit references the Act. When the Rules are notified, some requirements (especially around timelines, formats, and specific procedures) will become clearer and this kit will be updated.

---

## Personal Data

**Legal definition (Section 2(t)):** Any data about an individual who is identifiable by or in relation to such data.

**Plain English:** Any information that can be used to identify a person — directly or indirectly. This includes:
- Names, phone numbers, email addresses, physical addresses
- Aadhaar numbers, PAN numbers, passport numbers, voter ID numbers
- Financial information (bank account details, payment card details, salary)
- Health and medical information
- Biometric data (fingerprints, facial recognition)
- Employment history, performance records
- Location data, IP addresses, device identifiers
- Any combination of data points that together identify a person

**What this means for vendors:** If your vendor receives any of the above from you, even in aggregate or pseudonymised form, they are processing personal data and your DPDP obligations apply.

---

## Processing

**Legal definition (Section 2(x)):** A wholly or partly automated operation or set of operations performed on digital personal data, including collection, recording, organisation, structuring, storage, adaptation, retrieval, use, alignment or combination, indexing, sharing, disclosure by transmission, dissemination, restriction, erasure, or destruction.

**Plain English:** Virtually anything you (or a vendor) does with personal data. Collecting it, storing it, reading it, sharing it, deleting it — all of this is "processing."

**What this means for vendors:** Even a vendor that only stores your data (without reading or using it) is still a Data Processor and must comply with the Act.

---

## Purpose Limitation

**Plain English (not a defined term, but a key principle):** Personal data must only be processed for the specific purpose for which it was collected and for which consent was obtained. It cannot be repurposed without fresh consent.

**What this means for vendors:** A vendor that you engaged for order fulfilment cannot use your customers' data for their own marketing. This must be explicitly prohibited in your DPA.

---

## Records of Processing Activities (RoPA)

**Plain English:** A documented record of all personal data processing activities within an organisation — what data is collected, from whom, for what purpose, how long it is kept, and who it is shared with.

**What this means for vendors:** Your vendor register (the CSV in this kit) is the starting point for your RoPA. Every vendor entry should include: what data they receive, for what purpose, and how long they retain it.

---

## Retention

**Plain English:** How long personal data is kept before it is deleted or anonymised.

**Legal basis (Section 8(5)):** A Data Fiduciary must not retain personal data beyond the period necessary for the specified purpose.

**What this means for vendors:** Your DPA must specify the maximum retention period for each category of data. When that period expires (or when the purpose is fulfilled), the vendor must delete the data and confirm deletion to you.

---

## Significant Data Fiduciary

**Legal definition (Section 10):** A Data Fiduciary notified by the Central Government based on: the volume and sensitivity of personal data processed, risk to Data Principals, potential impact on national security or public order, or other relevant factors.

**Plain English:** A higher-risk category of Data Fiduciary that faces additional obligations including DPO appointment, periodic audits, and Data Protection Impact Assessments. The Government has not yet published criteria for which organisations will be classified as Significant Data Fiduciaries.

---

## Sub-processor

**Plain English (not a defined term in the Act, but important in practice):** A vendor engaged by your Data Processor to help them process your data. For example, if ShipRocket uses AWS to store your customers' delivery data — AWS is a sub-processor.

**What this means for you:** Your DPA with your primary vendors should require them to disclose and get approval for any sub-processors they use. You need a chain of accountability — not just the first layer of vendors.

---

## Transfer of Personal Data Outside India

**Legal basis (Section 16):** The Central Government may restrict the transfer of personal data to certain countries or territories. Until such restrictions are notified, cross-border transfers are generally permitted subject to standard contractual protections.

**What this means for vendors:** If your vendor stores or processes your data on servers outside India (AWS US-East, Google Cloud EU, etc.), this may be subject to restrictions once the Rules are notified. Ask vendors where your data is stored.

---

*Digital Personal Data Protection Act, 2023 · For the complete Act text, refer to the official Ministry of Electronics and Information Technology publication.*

*This glossary is for educational purposes only and does not constitute legal advice.*
