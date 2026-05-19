# DPA Red Flags — Clauses That Signal Risk or Non-Compliance

**A reference list of clauses, phrases, and provisions in vendor agreements that should trigger caution, legal review, or rejection.**

When reviewing a vendor's DPA or service agreement, watch for these red flags. Each one is explained with why it matters under the DPDP Act.

---

> **How to use this document:** Read through your vendor's agreement and look for any language matching the patterns below. If you find a red flag, do not sign until you have consulted legal counsel or obtained a revised clause from the vendor.

---

## Category 1 — Data Use Red Flags

*These clauses allow the vendor to use your data in ways that go beyond the service they provide you.*

---

### Red Flag 1.1 — Blanket licence to use your data

**Language to watch for:**
- "You grant us a licence to use your data to improve our services"
- "We may use aggregated or anonymised versions of your data for product improvement"
- "By using our service, you authorise us to process your data for any lawful purpose"
- "We may use your data to train our models or improve our AI systems"

**Why it's a red flag:**
Under Section 8(3) of the DPDP Act, a Data Processor may only process personal data in accordance with the contract — for the specific purpose you instructed. A blanket licence is inconsistent with this requirement. Even "anonymised" or "aggregated" data clauses can be risky if the anonymisation is reversible.

**What to do:** Request removal of this clause. If the vendor insists on product improvement use, request: (a) opt-out mechanism, (b) explicit statement that no personal data is used in its identifiable form, (c) confirmation that your specific data is excluded from any training dataset.

---

### Red Flag 1.2 — AI model training without explicit opt-out

**Language to watch for:**
- "Your inputs may be used to improve our language models"
- "We use interactions with our platform to train and evaluate our AI systems"
- "Opt out of data training by contacting us at [email]" (buried deep in the terms)
- No mention of AI training at all, when the service uses AI

**Why it's a red flag:**
If personal data is in your inputs (customer queries, employee records, applicant profiles), using it for model training is likely unauthorised processing under Section 4 of the DPDP Act. You did not obtain consent from your Data Principals for their data to train an AI model.

**What to do:** Confirm opt-out status in writing before using the service. Request a DPA addendum that explicitly states: "Vendor will not use Client data or inputs for training, fine-tuning, or evaluating AI models."

---

### Red Flag 1.3 — Third-party data sharing without disclosure

**Language to watch for:**
- "We may share your data with our partners and affiliates"
- "We may share your information with third parties for business purposes"
- "Data may be shared with service providers as necessary to provide the service" (with no list of sub-processors)
- "We reserve the right to share anonymised data with third parties"

**Why it's a red flag:**
You cannot oversee your data if you do not know where it goes. Under Section 8(1) and 8(2), you are responsible for your vendor's sub-processors. If the vendor shares data with unnamed parties, your accountability chain is broken.

**What to do:** Request a full list of sub-processors. Request a contractual commitment that the vendor will notify you before adding new sub-processors and that sub-processors are bound by equivalent obligations.

---

## Category 2 — Retention and Deletion Red Flags

*These clauses allow the vendor to keep your data longer than necessary or make deletion difficult.*

---

### Red Flag 2.1 — Indefinite retention

**Language to watch for:**
- "We retain data as long as necessary for business purposes"
- "Data may be retained for as long as permitted by applicable law"
- "We retain data in accordance with our data retention policy" (with no specific period stated)
- No retention period stated at all

**Why it's a red flag:**
Section 8(5) of the DPDP Act requires personal data to be deleted once the purpose for which it was collected is fulfilled. "As long as necessary for business purposes" is not a defined period — it is an open-ended licence to keep your data indefinitely.

**What to do:** Request insertion of specific retention periods for each category of data. Reasonable periods: 90 days after contract termination for operational data; 12 months for backup data with automatic purge.

---

### Red Flag 2.2 — Backup exemption from deletion

**Language to watch for:**
- "Deletion from backups may take up to [12 months / 2 years / unspecified time]"
- "We are unable to guarantee deletion from all backup systems"
- "Data in archive systems is subject to our standard backup retention schedule"
- No mention of backups in the deletion clause

**Why it's a red flag:**
Backups containing personal data are still personal data. A vendor that cannot delete from backups within a reasonable timeframe creates ongoing risk — particularly if a backup is later restored following an incident.

**What to do:** Request a specific timeline for backup purging (typically 90 days from deletion request). If the vendor cannot commit to this, document the limitation in your risk register.

---

### Red Flag 2.3 — Deletion conditioned on payment or administrative steps

**Language to watch for:**
- "Data deletion requests are available on our enterprise plan"
- "Deletion certificate available upon request at [fee]"
- "Data deletion requires written request to our legal team with [documentation]"
- Deletion is mentioned but the process is designed to make it burdensome

**Why it's a red flag:**
Your ability to respond to Data Principal erasure requests under Section 11 depends on your vendors executing deletion promptly. A vendor that makes deletion difficult or costly is creating a compliance liability for you.

**What to do:** Clarify the deletion process and timeline before signing. Include in the DPA that deletion certificates are provided at no additional cost within a specified timeframe.

---

## Category 3 — Breach Notification Red Flags

*These clauses weaken or delay your ability to respond to a breach.*

---

### Red Flag 3.1 — No breach notification obligation

**Language to watch for:**
- No mention of breach notification in the DPA at all
- "We will notify affected users" (but not you, the Data Fiduciary)
- "We comply with applicable breach notification laws" (vague; does not commit to a specific timeline or obligation toward you)

**Why it's a red flag:**
Under Section 8(7), you must notify the Data Protection Board of India and affected Data Principals of a breach. You cannot do this if your vendor does not tell you a breach occurred. Absence of breach notification obligation means you could be in violation through no fault of your own.

**What to do:** This is a non-negotiable clause. Do not proceed without a specific commitment: vendor will notify you within 72 hours of becoming aware of any breach involving your data.

---

### Red Flag 3.2 — Breach notification period longer than 72 hours

**Language to watch for:**
- "We will notify you within 5 business days of a confirmed breach"
- "We will notify you as soon as reasonably practicable"
- "We will notify you after completing our internal investigation"
- "We will notify you within 30 days of becoming aware"

**Why it's a red flag:**
The DPDP Act requires the Data Fiduciary to notify the Board and Data Principals without undue delay after becoming aware of a breach. If your vendor takes 5 days to tell you, and you need 24 hours to notify the Board, your timeline will likely be considered unreasonable.

**What to do:** Request a 24–72 hour notification commitment. This is a standard requirement in global data protection frameworks (GDPR requires 72 hours) and most reputable vendors can accommodate this.

---

### Red Flag 3.3 — Vendor's liability is capped below the cost of a breach

**Language to watch for:**
- "Our total liability is limited to the fees paid in the last 30 days"
- "We are not liable for any indirect, consequential, or special damages"
- "Our liability is limited to [token amount, e.g., ₹10,000]"

**Why it's a red flag:**
If a vendor breach results in regulatory penalties, Data Principal claims, or remediation costs, a liability cap of one month's fees is meaningless. You bear the full risk while paying the vendor a capped exposure.

**What to do:** Negotiate a higher liability cap for data breaches specifically. If the vendor will not move, factor this into your risk assessment and ensure you have adequate cyber liability insurance.

---

## Category 4 — Sub-processor Red Flags

*These clauses leave you without visibility or control over who actually processes your data.*

---

### Red Flag 4.1 — General authorisation to use any sub-processor without notice

**Language to watch for:**
- "We may engage sub-processors at our discretion"
- "We may use third-party service providers to deliver our services"
- "You consent to the use of sub-processors by accepting these terms"
- No list of current sub-processors, and no notification mechanism

**Why it's a red flag:**
Under Section 8(1) and 8(2), you are responsible for your Data Processors — which means you are also responsible for their sub-processors if you have not set appropriate restrictions. A blanket consent to unnamed sub-processors means your data could be anywhere.

**What to do:** Request: (a) current list of sub-processors, (b) prior notice before adding new sub-processors, (c) right to object to new sub-processors.

---

### Red Flag 4.2 — Sub-processors not bound by equivalent obligations

**Language to watch for:**
- "We will use reasonable efforts to ensure sub-processors comply with applicable law"
- No clause requiring sub-processors to be bound by the same obligations as the vendor
- "Sub-processors are responsible for their own data protection compliance"

**Why it's a red flag:**
"Reasonable efforts" is not a binding obligation. If your data flows to a sub-processor with weaker protections than your DPA requires, the protections in your DPA are effectively meaningless at that layer.

**What to do:** Request language requiring the vendor to impose "at least equivalent" data protection obligations on all sub-processors in writing.

---

## Category 5 — Governing Law and Jurisdiction Red Flags

---

### Red Flag 5.1 — Foreign governing law with no Indian law carve-out

**Language to watch for:**
- "This agreement is governed by the laws of the State of California"
- "This agreement is governed by the laws of England and Wales"
- "Any disputes shall be resolved in [foreign jurisdiction] courts"
- No reference to Indian law or the DPDP Act

**Why it's a red flag:**
If your vendor agreement is governed by foreign law, enforcing your rights under the DPDP Act (an Indian law) against a foreign vendor becomes significantly more difficult. The Data Protection Board may also have limited enforcement reach over foreign entities without Indian law hooks.

**What to do:** Request addition of: (a) Indian law governing the data processing provisions, (b) explicit acknowledgement of DPDP Act obligations, (c) Indian jurisdiction for data protection disputes. Many global vendors accommodate this with a data processing addendum governed by local law.

---

### Red Flag 5.2 — No reference to the DPDP Act

**Language to watch for:**
- DPA references only GDPR, CCPA, or other non-Indian frameworks
- "We comply with applicable data protection laws" without specifying the DPDP Act
- Standard global terms with no India-specific provisions

**Why it's a red flag:**
A DPA that does not reference the DPDP Act will not necessarily cover all the obligations the Act imposes. Global templates are a starting point but need India-specific provisions to be compliant.

**What to do:** Request addition of explicit DPDP Act references, particularly for breach notification timelines, Data Principal rights, and retention periods. Many global SaaS vendors are now issuing India DPA addendums — ask if one is available.

---

## Category 6 — General Red Flags

---

### Red Flag 6.1 — No DPA at all

**What it looks like:** The vendor sends a service agreement or standard terms and conditions with no data processing provisions. Or they say "we don't have a DPA."

**Why it's a red flag:**
Section 8(1) of the DPDP Act is explicit: the relationship between a Data Fiduciary and a Data Processor must be governed by a contract. Processing personal data without a DPA is a direct violation.

**What to do:** Request a DPA formally in writing. Give them 30 days to provide one. Document the request. If they refuse, escalate to legal and consider whether continued use of this vendor is sustainable once the Data Protection Board is operational.

---

### Red Flag 6.2 — Vendor refuses to answer the questionnaire

**What it looks like:** The vendor dismisses the questionnaire, says it's unnecessary, or says "just trust us."

**Why it's a red flag:**
A vendor that will not be transparent about their data practices cannot be trusted with your Data Principals' personal data. Transparency is a baseline requirement.

**What to do:** Document the refusal. Treat the vendor as a Tier 1 risk regardless of their actual tier. Escalate to legal.

---

### Red Flag 6.3 — Changes to the agreement with no notice

**Language to watch for:**
- "We may update this agreement at any time. Continued use of our service constitutes acceptance."
- "We will notify you of changes by posting to our website"
- No requirement for your consent to material changes

**Why it's a red flag:**
If a vendor can unilaterally change the data processing terms — including adding new sub-processors, expanding data use, or reducing protections — you lose control of your compliance posture.

**What to do:** Request a clause requiring 30 days' written notice of material changes and your explicit consent for any change that affects data protection obligations.

---

*DPDP Act basis: § 4, § 8(1)–(7), § 11, § 16*

*Specus Labs · CC BY 4.0 · This document is not legal advice. If you identify red flags in a vendor agreement, consult a qualified legal professional before signing.*
