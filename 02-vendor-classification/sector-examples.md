# Vendor Classification — Sector Examples

**Pre-classified vendor lists for three sectors. Use these as a starting point for your own vendor register.**

These classifications are based on typical data flows and access patterns. Your specific implementation may differ — adjust scores based on what data you actually share with each vendor.

---

## Sector 1 — D2C E-Commerce

*Typical data flows: customer PII for order fulfilment, payment processing, marketing, and customer support.*

| Vendor | Category | Typical Data Handled | Default Tier | Why |
|--------|----------|---------------------|-------------|-----|
| ShipRocket | Logistics | Customer name, phone, delivery address, order ID | Tier 2 | High volume, contact PII, full access to delivery data |
| Delhivery | Logistics | Customer name, phone, delivery address, order ID | Tier 2 | Same as above |
| Ecom Express | Logistics | Customer name, phone, delivery address, order ID | Tier 2 | Same as above |
| Razorpay | Payment Gateway | Payment details, UPI, bank data, transaction history | Tier 1 | Financial data, high volume, breach = direct financial harm |
| PayU | Payment Gateway | Payment details, card data, bank data | Tier 1 | Same as Razorpay |
| Cashfree | Payment Gateway | Payment details, UPI, bank data | Tier 1 | Same as above |
| Zoho CRM | CRM | Customer names, email, phone, purchase history | Tier 2 | Full CRM access, high volume, contact PII |
| HubSpot | CRM | Customer names, email, phone, purchase history | Tier 2 | Same as Zoho |
| Klaviyo | Email Marketing | Email addresses, purchase history, behavioural data | Tier 2 | Marketing profiling on customer data |
| Mailchimp | Email Marketing | Email addresses, names, purchase history | Tier 2 | Same as Klaviyo |
| Meta Ads (Facebook) | Advertising | Hashed customer data (custom audiences), behavioural data | Tier 2 | Cross-border transfer; profiling; children's data risk if product targets youth |
| Google Ads | Advertising | Hashed customer data, behavioural data | Tier 2 | Same as Meta |
| Shopify | E-Commerce Platform | Customer names, addresses, payment data, order history | Tier 1 | Full platform access to all customer data; servers outside India |
| WooCommerce (self-hosted) | E-Commerce Platform | Customer names, addresses, payment data | Tier 2 | Lower risk if self-hosted in India |
| Freshdesk | Customer Support | Customer names, email, support query content | Tier 2 | May include sensitive content in support tickets |
| Zendesk | Customer Support | Customer names, email, support query content | Tier 2 | Servers outside India by default |
| Google Analytics 4 | Analytics | IP addresses, device IDs, behavioural data | Tier 3 | Anonymised by default; cross-border transfer |
| AWS / Google Cloud / Azure | Cloud Hosting | All data stored on the platform | Tier 2–3 | Infrastructure-level; limited direct access but hosts everything |
| WhatsApp Business API | Messaging | Customer phone numbers, message content | Tier 2 | Meta-owned; cross-border; content may include sensitive data |

**Action priority for D2C businesses:**
1. Payment gateways (Razorpay, PayU, Cashfree) — Tier 1, immediate DPA
2. Logistics partners (ShipRocket, Delhivery) — Tier 2, DPA within 30 days
3. CRM and marketing tools (Zoho, HubSpot, Klaviyo) — Tier 2, DPA within 30 days
4. E-commerce platform (Shopify) — Tier 1 if used; review DPA addendum
5. Advertising platforms (Meta, Google) — Tier 2; review their standard terms and custom audience data usage policies

---

## Sector 2 — Labour Supply and Staffing

*Typical data flows: job applicant PII for recruitment, client company data sharing, statutory compliance with PF and ESIC.*

| Vendor / Party | Category | Typical Data Handled | Default Tier | Why |
|---------------|----------|---------------------|-------------|-----|
| Client Companies | Data Recipient | Applicant names, contact details, employment history, sometimes Aadhaar | Tier 1 | You share applicant data directly; they become a Data Processor (or joint Fiduciary) |
| PF Office (EPFO) | Government Agency | Employee PAN, Aadhaar, UAN, salary, bank details | Tier 1* | Sensitive financial and identity data; statutory requirement but still requires documentation |
| ESIC | Government Agency | Employee Aadhaar, health data, salary, family details | Tier 1* | Health data is highly sensitive; statutory but must be documented |
| State Labour Department | Government Agency | Employee personal details, wage data | Tier 2 | Statutory; document the data shared and legal basis |
| Background Verification Vendors (e.g. AuthBridge, Checkr) | Verification | Aadhaar, address, criminal record, education, employment history | Tier 1 | Highly sensitive; breach = serious harm to applicant |
| Job Portals (Naukri, LinkedIn, Indeed) | Sourcing | Applicant names, contact, employment history, resume data | Tier 2 | You receive data from them; reverse obligation — check their terms |
| ATS Platforms (Keka, Darwinbox, Zoho Recruit) | HRMS / ATS | Applicant names, contact, employment history, interview notes | Tier 2 | Full applicant database access |
| Payroll Vendors (Greytip, Razorpay Payroll, Keka) | Payroll | Employee PAN, Aadhaar, bank details, salary, attendance | Tier 1 | Financial and identity data; high sensitivity |
| WhatsApp / Telegram (for applicant communication) | Messaging | Applicant phone numbers, conversation content | Tier 3 | Document use; avoid sharing sensitive data via messaging apps |
| Google Forms / Typeform | Data Collection | Applicant names, contact, employment data | Tier 2–3 | Cross-border storage; assess what data is collected |
| Document Storage (Google Drive, Dropbox) | Storage | CVs, Aadhaar copies, PAN copies, offer letters | Tier 2 | Highly sensitive documents stored; cross-border if using international providers |

**Note on government agencies:** While PF and ESIC processing under statutory authority may qualify as "legitimate uses" under Section 7 of the DPDP Act, this does not eliminate your documentation obligation. You must still record: what data was shared, with whom, under which statutory provision, and when.

**Note on client companies:** When you share applicant data with a client company for them to conduct interviews and make hiring decisions, the client company may be acting as a joint Data Fiduciary or a Data Processor depending on the arrangement. This must be clarified in your contract with each client.

**Action priority for labour supply businesses:**
1. Background verification vendors — Tier 1, immediate DPA
2. Payroll vendors — Tier 1, immediate DPA
3. Client companies — Tier 1; establish data sharing agreements with each client
4. PF and ESIC — Document all data submissions with statutory basis
5. ATS platforms — Tier 2, DPA within 30 days

---

## Sector 3 — AI SaaS and Agency

*Typical data flows: client customer data processed through AI tools, client data stored for model training or fine-tuning, AI API calls containing personal data.*

| Vendor / Party | Category | Typical Data Handled | Default Tier | Why |
|---------------|----------|---------------------|-------------|-----|
| OpenAI (ChatGPT / API) | AI API | Client customer queries, conversation data, potentially PII in prompts | Tier 1 | Cross-border; training data risk; client's customer PII in prompts |
| Anthropic (Claude API) | AI API | Client customer data sent in API calls | Tier 1 | Cross-border; assess training data policy |
| Google (Gemini API) | AI API | Client customer data sent in API calls | Tier 1 | Cross-border; assess data retention and training policy |
| AWS Bedrock | AI Infrastructure | Client data processed through hosted models | Tier 1 | Cross-border (if US region); infrastructure-level access |
| Pinecone / Weaviate / Qdrant | Vector Database | Embeddings of client customer data | Tier 1 | Embeddings may be reversible; personal data risk |
| Supabase | Database | Client customer data stored for processing | Tier 2 | Cross-border if on international servers; full data access |
| Vercel / Railway | Hosting | Application data in transit | Tier 3 | Infrastructure; limited direct access |
| Twilio | Communications | Customer phone numbers, SMS content | Tier 2 | Cross-border; content may include OTPs, personal data |
| SendGrid / Postmark | Email | Customer email addresses, email content | Tier 2 | Cross-border; content may include personal data |
| Stripe | Payment | Client payment data (if you handle payments) | Tier 1 | Financial data; cross-border |
| Mixpanel / Amplitude | Analytics | User behavioural data, potentially PII | Tier 2 | Cross-border; profiling risk |
| Sentry | Error Monitoring | May capture PII in error logs and stack traces | Tier 2–3 | Often overlooked; may include personal data inadvertently |
| Client Companies (your clients) | Data Recipients / Joint Fiduciaries | You are a Data Processor to them | N/A | You carry DPDP obligations as a Data Processor to your clients |

**Critical note for AI SaaS founders:**

If you are an AI SaaS or AI agency, you occupy a dual position:
- You are a **Data Fiduciary** toward your own employees and contractors
- You are a **Data Processor** toward your clients, because you process their customers' data

This means your clients have the right to audit your DPDP compliance, request your DPA, and hold you accountable for how you handle their data. A client can ask: "What AI APIs do you send our customer data to? Do those APIs train on our data? Where is our data stored?"

You must be able to answer these questions. The vendor classification above helps you map your own sub-processor chain — which you will need to disclose to your clients.

**Action priority for AI SaaS businesses:**
1. AI APIs (OpenAI, Anthropic, Google) — Tier 1; review their API terms; confirm no training on your data; request DPA addendum
2. Vector databases — Tier 1; understand how embeddings are stored and whether they can be reversed
3. Your own clients — Create a DPA template for your clients to execute with you
4. Communication tools (Twilio, SendGrid) — Tier 2; review their data processing terms
5. Analytics tools (Mixpanel, Amplitude) — Tier 2; check whether PII is being captured

---

## Vendors common across all sectors

| Vendor | Category | Default Tier | Notes |
|--------|----------|-------------|-------|
| Google Workspace (Gmail, Drive, Docs) | Productivity | Tier 2 | All employee communication and documents; cross-border |
| Microsoft 365 | Productivity | Tier 2 | Same as Google Workspace |
| Slack | Team Communication | Tier 2–3 | Cross-border; conversations may contain personal data |
| Notion | Documentation | Tier 3 | Documents may contain personal data; assess content |
| Jira / Linear | Project Management | Tier 3 | Minimal PII typically; assess what is stored in tickets |
| Zoom / Google Meet | Video Conferencing | Tier 3 | Cross-border; recording/transcription creates data risk |
| 1Password / Bitwarden | Password Management | Tier 2 | Not personal data in the traditional sense but access credentials |

---

*All tier assignments are indicative and based on typical use cases. Your actual tier assignment must be based on the scoring rubric in `classification-framework.md` applied to your specific implementation.*

*DPDP Act basis: § 8(1), § 8(2)*
