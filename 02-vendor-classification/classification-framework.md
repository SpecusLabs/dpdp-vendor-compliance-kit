# Vendor Classification Framework

**How to categorise every vendor that handles personal data, so you know where to focus your compliance effort first.**

Use this framework before sending any questionnaire. Your goal is to build a complete picture of your vendor landscape and assign a risk tier to each vendor. Start with Tier 1.

*DPDP Act basis: Section 8(1) — A Data Fiduciary shall, by contract, ensure that any Data Processor it engages processes personal data only for the purposes specified in the contract.*

---

## Why classification matters

Not all vendors carry the same risk. A vendor that processes Aadhaar numbers for 10,000 employees is a different risk category from a vendor that handles your internal team's project management data.

Classification lets you:
- Prioritise which vendors need a DPA immediately
- Decide how much detail to put in each questionnaire
- Identify which vendors need a formal audit versus a lighter-touch review
- Document your risk-based approach to compliance (evidence of due diligence)

---

## The classification criteria

Score each vendor on five criteria. Add up the scores. The total determines their tier.

---

### Criterion 1 — Type of personal data handled

| Data type | Score |
|-----------|-------|
| Sensitive personal data: Aadhaar, PAN, financial details, health data, biometric data, passwords | 4 |
| Contact and identity data: names, addresses, phone numbers, email addresses | 3 |
| Transactional data: order history, payment amounts (not card details), delivery records | 2 |
| Behavioural or device data: IP addresses, cookies, usage analytics, device IDs | 1 |
| No personal data — only aggregated or anonymised data | 0 |

*Note: A vendor handling multiple types should be scored on the highest category present.*

---

### Criterion 2 — Volume of individuals affected

| Volume | Score |
|--------|-------|
| More than 10,000 individuals | 4 |
| 1,000 to 10,000 individuals | 3 |
| 100 to 999 individuals | 2 |
| Fewer than 100 individuals | 1 |

---

### Criterion 3 — Nature of access to the data

| Nature of access | Score |
|-----------------|-------|
| Full access — vendor can read, modify, export, and delete data | 4 |
| Read access — vendor can read and use data but not modify or export | 3 |
| Partial access — vendor processes specific data fields only | 2 |
| Indirect access — vendor infrastructure hosts data but cannot read it (e.g., cloud hosting) | 1 |

---

### Criterion 4 — Cross-border data transfer

| Transfer | Score |
|---------|-------|
| Data transferred outside India and stored on foreign servers | 3 |
| Data processed outside India but stored in India | 2 |
| Data stored and processed in India only | 0 |

---

### Criterion 5 — Consequence of a breach

| Consequence | Score |
|------------|-------|
| A breach would directly harm individuals (financial loss, identity theft, physical safety risk) | 4 |
| A breach would cause significant reputational damage or regulatory penalty | 3 |
| A breach would cause moderate disruption but limited direct harm | 2 |
| A breach would have minimal impact beyond administrative inconvenience | 1 |

---

## Scoring and tier assignment

| Total score | Tier | Label | Action required |
|------------|------|-------|----------------|
| 15–19 | Tier 1 | Critical Risk | Immediate DPA required. Full questionnaire. Formal audit within 6 months. |
| 9–14 | Tier 2 | High Risk | DPA required within 30 days. Full questionnaire. Annual review. |
| 4–8 | Tier 3 | Moderate Risk | DPA recommended. Shortened questionnaire. Review when contract renews. |
| 0–3 | Tier 4 | Low Risk | Document vendor in register. No immediate DPA action required. |

---

## Tier definitions and obligations

### Tier 1 — Critical Risk (Score: 15–19)

These are vendors who, if they experienced a breach or misuse of data, could cause direct, serious harm to your Data Principals. They handle large volumes of sensitive data with broad access.

**Examples:**
- A payroll vendor handling salary, PAN, Aadhaar, and bank account details for all your employees
- A CRM platform storing complete customer profiles including contact, transaction, and support history
- A background verification company processing Aadhaar, address, and criminal record data for job applicants
- A payment gateway processing card and UPI details

**What to do:**
- [ ] Send the full vendor questionnaire immediately
- [ ] Request their existing DPA or ask them to execute yours
- [ ] Review DPA against the checklist in `04-dpa-checklist/dpa-checklist.md`
- [ ] Do not continue data sharing until a DPA is in place
- [ ] Document all communications in writing

---

### Tier 2 — High Risk (Score: 9–14)

These vendors handle significant personal data but either in lower volumes, with more limited access, or with lower sensitivity. The risk is real but more contained.

**Examples:**
- A logistics partner receiving customer names, phone numbers, and delivery addresses
- A marketing automation tool storing email addresses and purchase history
- A recruitment platform receiving job applications including employment history and education
- An e-KYC vendor processing PAN or Aadhaar for limited verification purposes

**What to do:**
- [ ] Send the full vendor questionnaire within 14 days
- [ ] Request a DPA within 30 days
- [ ] Review DPA against the checklist
- [ ] Add to your vendor register with all details populated
- [ ] Annual review of their compliance posture

---

### Tier 3 — Moderate Risk (Score: 4–8)

These vendors process some personal data but in limited scope. The immediate risk is lower, but they still require documentation.

**Examples:**
- A project management tool (Notion, Asana) where you store team contact information
- An email provider where employee email communications are stored
- A cloud storage provider hosting documents that may contain some personal data
- A customer support tool handling incoming queries that may include contact details

**What to do:**
- [ ] Document vendor in the register with basic details
- [ ] Request vendor's standard data processing addendum (most reputable SaaS vendors have these)
- [ ] Review at contract renewal
- [ ] Short questionnaire if you cannot obtain a DPA easily

---

### Tier 4 — Low Risk (Score: 0–3)

These vendors have minimal or no exposure to personal data. Document them, but no immediate DPA action is required.

**Examples:**
- An analytics tool processing only anonymised, aggregated website traffic data
- A design tool used for creating marketing materials with no personal data
- A video conferencing tool where meetings are not recorded or transcribed

**What to do:**
- [ ] Document in vendor register
- [ ] Confirm they do not process personal data (confirm in writing if in doubt)
- [ ] No questionnaire or DPA required immediately

---

## Special categories requiring automatic Tier 1 treatment

Regardless of scoring, the following types of vendors should always be treated as Tier 1:

1. **Any vendor handling Aadhaar or PAN data** — biometric and national ID data carries the highest sensitivity under Indian law
2. **Any vendor handling children's data** — heightened obligations under Section 9 of the DPDP Act
3. **Any vendor with the ability to delete your data** — irreversible actions require maximum oversight
4. **Any vendor in a country without adequate data protection laws** — cross-border risk compounds all other risks
5. **Any vendor providing AI or ML services on your data** — model training on personal data creates significant residual risk

---

## How to use this framework

**Step 1:** List every vendor that receives or processes personal data. Use `vendor-register-template.csv`.

**Step 2:** For each vendor, work through the five criteria and assign a score for each.

**Step 3:** Add up the scores. Assign the tier.

**Step 4:** Record the tier and the reasoning in your vendor register.

**Step 5:** Follow the action steps for each tier.

**Step 6:** Review all classifications annually, or when a vendor's scope of data processing changes significantly.

---

## Reassessment triggers

Reclassify a vendor immediately if any of the following occur:

- They suffer a data breach (even if your data was not affected)
- They are acquired by another company
- They change their sub-processors or their data storage location
- You expand the scope of data you share with them
- They introduce AI or machine learning features applied to your data
- Their privacy policy or terms of service change significantly
- You become aware of a regulatory action against them in any jurisdiction

---

*DPDP Act basis: § 8(1), § 8(2), § 8(4)*

*This framework is for risk assessment purposes only and does not constitute legal advice.*
