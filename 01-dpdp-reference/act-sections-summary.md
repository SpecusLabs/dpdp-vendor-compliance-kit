# DPDP Act — Section Reference for Vendor Relationships

**Plain-English summaries of the Digital Personal Data Protection Act, 2023 sections that govern how you manage vendors who process personal data on your behalf.**

This is not a complete summary of the Act — only the sections most directly relevant to vendor compliance. For a full reading of the Act, refer to the [official gazette notification](https://www.meity.gov.in/writereaddata/files/Digital%20Personal%20Data%20Protection%20Act%202023.pdf).

*This document is not legal advice.*

---

## Key terms before you read

**Data Fiduciary:** The business that decides why personal data is collected and how it is used. If you collect customer data, employee data, or job applicant data — you are the Data Fiduciary.

**Data Processor:** Any vendor, tool, platform, or contractor that processes personal data on behalf of a Data Fiduciary. ShipRocket, Razorpay, Zoho, a payroll vendor, an AI API — these are Data Processors.

**Data Principal:** The individual whose personal data is being processed. Your customers, employees, job applicants — they are Data Principals.

→ See `glossary.md` for full definitions of all key terms.

---

## Section 4 — Grounds for Processing Personal Data

**What it says:** Personal data can only be processed for a lawful purpose. The primary ground is consent given by the Data Principal. Other grounds include: processing for the performance of a contract, compliance with a legal obligation, medical emergencies, employment purposes, and public interest functions by the State.

**What it means for vendor relationships:**
- If your vendor is processing personal data, that processing must still be for a lawful purpose
- You cannot instruct a vendor to process data in a way that goes beyond the purpose for which your Data Principals gave consent
- If you collected customer data for order fulfilment, you cannot instruct your marketing vendor to use it for unrelated profiling without fresh consent

**Practical implication:** Your vendor's DPA must specify the exact purpose for which they are processing data — and that purpose must match the consent you obtained from your Data Principals.

---

## Section 5 — Notice

**What it says:** When collecting personal data, a Data Fiduciary must give the Data Principal a notice that clearly explains: what data is being collected, the purpose of processing, how they can withdraw consent, and how to exercise their rights.

**What it means for vendor relationships:**
- If a vendor collects data directly from your users (e.g., a checkout page powered by Razorpay, a form powered by Typeform), the notice obligation may partially fall on that vendor
- Your Privacy Policy must accurately reflect that certain vendors process data on your behalf
- You cannot share more data with a vendor than what your notice disclosed

**Practical implication:** Review your privacy notice to ensure it lists the categories of vendors you use and the types of data shared with them.

---

## Section 6 — Consent

**What it says:** Consent must be free, specific, informed, unconditional, and unambiguous. It must be given through a clear affirmative action (not pre-ticked boxes). A Data Principal can withdraw consent at any time. When consent is withdrawn, the Data Fiduciary must stop processing — and must ensure their Data Processors also stop.

**What it means for vendor relationships:**
- When a Data Principal withdraws consent with you, you must instruct your vendors to delete or return that data
- Your vendor's DPA must include a clause requiring them to act on consent withdrawal within a specified timeframe
- You need a mechanism to pass withdrawal instructions to each vendor

**Practical implication:** Ask every vendor: "If I notify you that a customer has withdrawn consent, how quickly will you delete their data? What is your process?" This must be documented in the DPA.

---

## Section 7 — Certain Legitimate Uses

**What it says:** Personal data can be processed without consent in specific circumstances: voluntary disclosure by the Data Principal, government functions, public interest, medical emergencies, and employment-related processing.

**What it means for vendor relationships:**
- If you process employee data for payroll, PF, ESIC, or statutory compliance — consent may not be required, but the processing must still be for the specified legitimate use only
- Government agencies (PF, ESIC, state labour departments) processing data in their official capacity may qualify under this section
- This does not give vendors a blanket exemption from DPDP obligations

**Practical implication:** Staffing and labour supply companies sharing data with government agencies should document the specific legitimate use basis for each data-sharing activity.

---

## Section 8 — General Obligations of Data Fiduciary

**This is the most important section for vendor management. Read it carefully.**

**What it says:**

*Section 8(1):* A Data Fiduciary shall, by contract, ensure that any Data Processor it engages processes personal data only for the purposes specified in the contract, and in accordance with the DPDP Act.

*Section 8(2):* The Data Fiduciary shall be responsible for the acts and omissions of its Data Processors to the extent the Data Fiduciary directed the processing.

*Section 8(3):* The Data Processor shall process personal data only in accordance with the contract with the Data Fiduciary and in accordance with the DPDP Act.

*Section 8(4):* The Data Fiduciary and Data Processor shall implement appropriate technical and organisational measures to ensure effective observance of the provisions of the Act and the Rules.

*Section 8(5):* The Data Fiduciary shall not retain personal data beyond the period necessary for the specified purpose.

*Section 8(6):* The Data Fiduciary shall ensure the accuracy and completeness of personal data that is likely to be used to make a decision affecting the Data Principal.

*Section 8(7):* In the event of a personal data breach, the Data Fiduciary shall give notice of such breach to the Board and each affected Data Principal, in such manner as may be prescribed.

**What it means for vendor relationships:**

Section 8(1) is the contract mandate — you must have a written contract with every Data Processor. A vendor that processes personal data without a written agreement is a Section 8(1) violation waiting to happen.

Section 8(2) is the accountability clause — if your vendor mishandles data, you are responsible to the extent you directed the processing. This is why your vendor agreements must be specific about what processing is permitted and what is not.

Section 8(5) is the retention obligation — you cannot keep data longer than necessary, and neither can your vendors. Your DPA must specify retention periods and deletion procedures.

Section 8(7) is the breach notification obligation — your vendors must contractually commit to notifying you of any breach immediately, so you can notify the Board and affected Data Principals.

**Practical implication:** Section 8 is the legal foundation for this entire kit. Every questionnaire question and every DPA checklist item traces back to this section.

---

## Section 9 — Processing of Personal Data of Children

**What it says:** Before processing personal data of a child (under 18), the Data Fiduciary must obtain verifiable consent from the parent or guardian. Processing that is harmful to a child is prohibited. Tracking, behavioural monitoring, or targeted advertising directed at children is prohibited.

**What it means for vendor relationships:**
- If you have any users or applicants who might be under 18, your vendors must also meet these heightened standards
- A vendor that runs advertising (e.g., Meta Ads, Google Ads) must not target children if your platform collects data from minors
- D2C brands with youth-oriented products need to specifically address this with their marketing and analytics vendors

**Practical implication:** Add a specific question in your vendor questionnaire about how the vendor handles data where the subject may be a child.

---

## Section 10 — Additional Obligations of Significant Data Fiduciary

**What it says:** The Central Government may designate certain Data Fiduciaries as "Significant Data Fiduciaries" based on volume of data processed, sensitivity of data, risk to Data Principals, or national security implications. Significant Data Fiduciaries have additional obligations: appointing a Data Protection Officer based in India, conducting periodic Data Protection Impact Assessments, and submitting to periodic audits.

**What it means for vendor relationships:**
- If you are (or become) a Significant Data Fiduciary, your vendor management obligations will be higher
- Your DPO will be responsible for overseeing vendor compliance as part of their role
- Most SMBs and early-stage startups will not immediately be classified as Significant Data Fiduciaries, but should monitor the Rules as they are notified

**Practical implication:** If you process data at scale (millions of records), flag this section for your legal counsel.

---

## Section 11 — Rights of Data Principal

**What it says:** Data Principals have the right to:
- Know what personal data is being processed about them (Right to Information)
- Correct or update inaccurate personal data (Right to Correction)
- Erase personal data that is no longer necessary (Right to Erasure)
- Nominate another person to exercise rights on their behalf (Right of Nomination)
- Withdraw consent

**What it means for vendor relationships:**
- When a Data Principal exercises their Right to Erasure with you, you must ensure your vendors also delete the data
- When a Data Principal requests information about what data you hold, you need to be able to retrieve data from your vendors to give a complete answer
- Your vendor's DPA must include clauses requiring them to support you in responding to Data Principal rights requests within the prescribed timeframe

**Practical implication:** Ask every vendor: "If a customer requests deletion of their data, how do you process that request? What is your timeline?" Document this in the DPA.

---

## Section 12 — Duties of Data Principal

**What it says:** Data Principals also have obligations: they must not provide false information, must not impersonate another person, and must exercise their rights responsibly.

**What it means for vendor relationships:**
- This section primarily governs the Data Principal's conduct, not yours
- It provides some protection to Data Fiduciaries and Data Processors against fraudulent data requests
- Minimal direct impact on vendor management

---

## Summary table

| Section | Subject | Vendor Relevance |
|---------|---------|-----------------|
| § 4 | Grounds for processing | Vendor must process only for lawful purpose you specified |
| § 5 | Notice | Your privacy notice must reflect vendor data sharing |
| § 6 | Consent | Consent withdrawal must cascade to vendors |
| § 7 | Legitimate uses | Basis for employee/government data sharing |
| § 8(1) | Contract mandate | **You must have a written contract with every Data Processor** |
| § 8(2) | Accountability | You are responsible for your vendors' acts |
| § 8(3) | Processor obligations | Vendor must process only per your contract |
| § 8(4) | Security measures | Both parties must implement technical/org safeguards |
| § 8(5) | Retention limits | Data must be deleted when no longer needed |
| § 8(7) | Breach notification | Vendor must notify you of breaches immediately |
| § 9 | Children's data | Extra obligations if users may be under 18 |
| § 10 | Significant Data Fiduciaries | Additional obligations for large-scale processors |
| § 11 | Data Principal rights | Vendor must support erasure, correction, access requests |

---

*Digital Personal Data Protection Act, 2023 · Ministry of Electronics and Information Technology, Government of India*

*This summary is for educational purposes only and does not constitute legal advice. For your specific compliance requirements, consult a qualified legal professional.*
