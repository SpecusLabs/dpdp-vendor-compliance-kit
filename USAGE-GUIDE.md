# Usage Guide — Start Here

**You don't need to be a lawyer or a compliance professional to use this kit. This guide tells you exactly what to do, in order.**

---

## Before you start — one question

> Does your business share personal data with any external party?

Personal data means: names, phone numbers, email addresses, Aadhaar numbers, PAN numbers, addresses, payment details, health information, employment history, biometric data, or any information that can identify a person.

External party means: any vendor, tool, agency, contractor, platform, or government body that is not your own organisation.

**If yes — this kit applies to you. Keep reading.**

---

## The three-step workflow

### Step 1 · Classify your vendors
*Time required: 30–60 minutes*

Before you send any questionnaire or review any agreement, you need a clear list of who has your data.

**What to do:**
1. Open `02-vendor-classification/vendor-register-template.csv`
2. List every external party that receives or processes personal data from your business
3. Use `02-vendor-classification/classification-framework.md` to assign each vendor a risk tier (Tier 1, 2, or 3)
4. If you're unsure where to start, check `02-vendor-classification/sector-examples.md` — it has pre-filled examples for D2C, labour supply, and AI SaaS businesses

**What you get:** A complete vendor inventory with risk tiers. This is your starting point for everything else.

**DPDP Act basis:** Section 8(1) — A Data Fiduciary shall ensure that any Data Processor it engages processes personal data only for the purposes for which it has been engaged.

---

### Step 2 · Send the questionnaire
*Time required: 1 hour to send · 2–5 days to receive responses*

Once you know your Tier 1 and Tier 2 vendors, send them a formal questionnaire. This gives you documented evidence that you performed due diligence — which matters if the Data Protection Board ever investigates your organisation.

**What to do:**
1. Go to `03-vendor-risk-questionnaire/`
2. Pick the file that matches your sector:
   - D2C e-commerce → `questionnaire-d2c-ecommerce.md`
   - Labour supply / staffing → `questionnaire-labour-staffing.md`
   - AI or SaaS → `questionnaire-ai-saas.md`
   - All sectors / not sure → `questionnaire-master.md`
3. Send it to your vendor as an email attachment or a Google Form (copy-paste the questions)
4. Keep all responses on file — you will need them for your Records of Processing Activities

**Who to send it to:** Your Tier 1 vendors (critical) and Tier 2 vendors (high risk) first. Tier 3 vendors can follow.

**DPDP Act basis:** Section 8(2) — The Data Fiduciary shall be responsible for the acts and omissions of its Data Processors.

---

### Step 3 · Review their DPA
*Time required: 1–2 hours per vendor*

A Data Processing Agreement (DPA) is the contract between you and your vendor that governs how they handle your data. Most Indian vendors either have no DPA or have one that does not meet DPDP requirements.

**What to do:**
1. Ask your vendor to share their standard DPA or Data Processing Addendum
2. Open `04-dpa-checklist/dpa-checklist.md` and check the agreement against every item
3. Read `04-dpa-checklist/dpa-red-flags.md` — if you see any of those clauses, escalate to legal before signing
4. Use `04-dpa-checklist/dpa-template-annotations.md` to understand what each clause in a DPA should say

**If the vendor has no DPA:** This is common among Indian vendors in 2025. Request one formally in writing. If they refuse or cannot provide one, treat them as a Tier 1 risk and escalate.

**DPDP Act basis:** Section 8(3) — The Data Processor shall process personal data only in accordance with the contract with the Data Fiduciary.

---

## Sector-specific paths

If you want a guided walk-through written for your type of business, skip directly to:

| Sector | File |
|--------|------|
| D2C e-commerce | `05-sector-guides/guide-d2c-ecommerce.md` |
| Labour supply / staffing | `05-sector-guides/guide-labour-staffing.md` |
| AI SaaS / agency | `05-sector-guides/guide-ai-saas.md` |

Each sector guide covers: who your vendors are, what data flows to them, which DPDP sections apply, and what to do first.

---

## What to do with your results

After completing Steps 1–3 for your Tier 1 vendors, you should have:

- [ ] A completed vendor register (CSV) with risk tiers assigned
- [ ] Questionnaire responses on file from all Tier 1 and Tier 2 vendors
- [ ] A DPA review completed for each Tier 1 vendor
- [ ] A list of gaps — vendors without agreements, or agreements that fail the checklist

**Next steps for the gaps:**
1. Vendors with no DPA → Request one formally. Give them 30 days to respond.
2. Vendors whose DPA fails the checklist → Flag specific gaps. Ask them to amend the agreement.
3. Vendors who cannot or will not provide a compliant DPA → Assess whether you can continue using them. Consider switching to a vendor that is compliant.
4. Engage a lawyer to finalise any DPA before you sign it.

---

## A note on timing

The DPDP Act, 2023 has been passed. The Rules have not yet been notified as of June 2025. This means the Act is law, but many implementation specifics (timelines, penalties, Board procedures) are still pending.

**What this means for you:** Start now. Businesses that begin vendor classification and DPA collection now will be significantly ahead when the Rules are notified and the Data Protection Board becomes operational. Compliance is not something you can do in a week once enforcement begins.

---

## Questions?

If you are an Indian business navigating DPDP compliance and need more than this kit provides, the Specus Labs platform automates much of this process — including vendor tracking, consent management, and Records of Processing Activities.

→ [specus labs platform](https://dpdp-platform-specuslabs.up.railway.app)

---

*This guide is not legal advice. Engage a qualified legal professional for your final compliance assessment.*
