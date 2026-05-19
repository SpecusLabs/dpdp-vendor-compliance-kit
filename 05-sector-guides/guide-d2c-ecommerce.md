# DPDP Vendor Compliance Guide — D2C E-Commerce

**A plain-English guide for D2C founders and operations leads navigating vendor compliance under the Digital Personal Data Protection Act, 2023.**

---

## The situation most D2C brands are in

You built a brand. You started selling. You connected tools — a logistics partner for fulfilment, a payment gateway for checkout, a CRM to manage customers, an email marketing tool for campaigns, a support tool for queries, maybe a Shopify store. Each tool does its job.

Here is what most founders have not thought about: every one of those tools has a copy of your customers' personal data. Names, phone numbers, addresses, payment details, purchase history, support conversations. And in most cases, there is no written agreement governing what those tools can do with that data.

Under the Digital Personal Data Protection Act, 2023, this is your liability. Not your vendor's. Yours. Because you are the **Data Fiduciary** — the business that decided to collect and use your customers' data. Your vendors are **Data Processors** — and you are responsible for their compliance.

This guide walks you through what to do about it.

---

## Step 1 — Map your customer data flows

Before you can protect data, you need to know where it goes.

For a typical D2C brand, customer personal data flows to all of the following:

**Order fulfilment:**
Customer name, phone number, delivery address, and order ID → Logistics partner (ShipRocket, Delhivery, Ecom Express)

**Payment processing:**
Customer payment method details, UPI ID or card data, transaction amount → Payment gateway (Razorpay, PayU, Cashfree)

**Customer management:**
Customer profiles including contact details, purchase history, support tickets → CRM (Zoho, HubSpot, Salesforce)

**Marketing:**
Customer email addresses, names, purchase history, behavioural data → Email marketing tool (Klaviyo, Mailchimp, WebEngage), and indirectly → Advertising platforms (Meta, Google)

**Customer support:**
Customer contact details, order details, query content → Support tool (Freshdesk, Zendesk, Intercom)

**Payments / checkout (if using Shopify or similar):**
Full customer profile including address, payment, order history → E-commerce platform

**Analytics:**
Anonymised or pseudonymised behavioural data → Google Analytics, Mixpanel, or similar

**Action:** Open a spreadsheet. List every tool you use. Write next to each one what customer data it receives. This is the start of your vendor register — use `02-vendor-classification/vendor-register-template.csv`.

---

## Step 2 — Understand your risk exposure by vendor type

Not all vendors carry equal risk. Here is how the risk breaks down for a typical D2C business:

**Highest risk — Payment gateways**
Razorpay, PayU, Cashfree, and similar gateways handle your customers' financial data. A breach here means direct financial harm to your customers. These vendors require immediate, formalised DPAs. Most major Indian payment gateways have DPAs — but you need to actually execute them, not just accept the standard terms.

**High risk — Logistics partners**
ShipRocket has every customer's name, phone number, and delivery address. This is highly sensitive in the context of physical harm — a bad actor with this data could locate a customer. At high order volumes, this data set is enormous. Most Indian logistics providers have minimal or no data processing agreements with their merchants.

**High risk — CRM and marketing tools**
Zoho, HubSpot, Klaviyo, and similar tools hold your entire customer database. They may also use your data for their own analytics, product improvement, or (in some cases) advertising. Review their terms carefully.

**Moderate risk — E-commerce platforms**
If you use Shopify, be aware that your customer data is stored on Shopify's servers outside India. Shopify has a Data Processing Addendum — use it. If you use WooCommerce self-hosted in India, your risk profile is lower.

**Moderate risk — Advertising platforms**
When you upload customer lists as custom audiences to Meta or Google, you are sharing personal data with platforms that operate largely outside your control. Review their custom audience terms carefully.

**Lower risk — Analytics tools**
If correctly configured, tools like Google Analytics 4 anonymise individual-level data. But review your configuration — many implementations still capture identifiable information.

---

## Step 3 — Prioritise your first actions

Given limited time, do these three things first:

**Priority 1 — Razorpay / your payment gateway**
Go to your Razorpay dashboard. Look for their Data Processing Agreement. If they provide one, sign it. If they don't have one in your current plan, contact their support and request one. Keep the signed document.

**Priority 2 — ShipRocket / your logistics partner**
Email your account manager and ask for their Data Processing Agreement or data protection addendum. If they don't have one, send them `03-vendor-risk-questionnaire/questionnaire-d2c-ecommerce.md` and request a written response. Their written response becomes your documented evidence of due diligence.

**Priority 3 — Your CRM**
Go to your CRM provider's website and look for their "Data Processing Agreement", "DPA", or "GDPR addendum." Most major CRM providers have these for all customers. Download it, review it against `04-dpa-checklist/dpa-checklist.md`, and execute it.

---

## Step 4 — The questions your vendors need to answer

At minimum, every Tier 1 and Tier 2 vendor handling customer data needs to answer:

1. **Where is our customers' data stored?** — Which country, which cloud provider
2. **How long do you keep it?** — After an order is fulfilled, after our contract ends
3. **What happens when we ask you to delete a customer's data?** — Can you do it? How fast?
4. **Do you share our customers' data with any third parties?** — For what purpose?
5. **What happens if you have a breach?** — How quickly will you tell us?
6. **Do you have a Data Processing Agreement?** — Can you provide it?

The full questionnaire is at `03-vendor-risk-questionnaire/questionnaire-d2c-ecommerce.md`.

---

## Step 5 — What a DPDP-compliant DPA looks like for a D2C business

For a D2C brand, the key clauses in your vendor DPAs are:

**Purpose limitation:** The vendor can only use your customer data to fulfil the service. ShipRocket can use the delivery address to deliver the order — not to run their own marketing or build their own customer profiles.

**Retention and deletion:** Once an order is fulfilled and the retention period has passed (e.g., 12 months), your customer's data should be deleted. Your DPA must specify this period.

**Consent withdrawal cascade:** If a customer asks you to delete their data (their right under Section 11 of the DPDP Act), you must be able to reach your vendor and ask them to delete it too. Your DPA must include a clause enabling this within a reasonable timeframe.

**Breach notification:** If ShipRocket or Razorpay has a breach involving your customers' data, they must tell you within 72 hours. You then have an obligation to notify the Data Protection Board of India and affected customers. Your DPA must include this.

**Sub-processors:** ShipRocket uses its own technology partners. Razorpay uses banking partners. Zoho uses AWS. Each of these is a sub-processor. Your DPA must require your vendor to disclose these and ensure they are bound by equivalent protections.

Review every DPA against `04-dpa-checklist/dpa-checklist.md` before you sign.

---

## The Shopify question

Shopify is a special case. If you use Shopify as your e-commerce platform, understand the following:

- Shopify stores your customers' data on servers outside India (primarily in the US and Canada)
- Shopify has a **Data Processing Addendum** (DPA) available to all merchants — you can find it at shopify.com/legal/dpa. You should execute this.
- Under the DPDP Act's cross-border transfer provisions (Section 16), once restrictions are notified, you may need to assess whether Shopify's data storage practices are compliant
- Shopify may also use merchant data for its own product improvement — review the addendum carefully

If this concerns you, consider: (a) switching to a self-hosted WooCommerce setup on Indian servers, (b) using an Indian e-commerce platform, or (c) executing Shopify's DPA and documenting the risk.

---

## The Meta and Google advertising question

When you run a custom audience campaign on Meta or Google — uploading your customer list to target them with ads — you are sharing personal data with those platforms.

Key things to know:
- Meta and Google have their own Data Processing Terms that apply to custom audiences
- These terms generally prohibit using the data for anything other than the specific ad campaign
- However, there is ongoing debate about how Meta uses customer data for broader profiling
- If your customers are likely to include minors (under 18), Section 9 of the DPDP Act applies and heightened restrictions on targeting apply

**What to do:** Review Meta's Custom Audience Terms of Service and Google's Customer Match policies. Ensure your privacy notice discloses that you share data with advertising platforms for retargeting. Provide customers with an opt-out mechanism for marketing data use.

---

## Common mistakes D2C brands make

**Mistake 1:** Assuming vendor compliance because the vendor is a large, reputable company.
ShipRocket and Razorpay are large companies. They are not necessarily DPDP compliant. Large size does not equal compliance.

**Mistake 2:** Treating the vendor's privacy policy as your DPA.
A vendor's privacy policy governs their relationship with their own users. It does not govern the processing they do on your behalf. You need a separate DPA for that.

**Mistake 3:** Not keeping records.
Send the questionnaire, get a response, file it. Sign the DPA, keep a copy. The Data Protection Board will ask for evidence of due diligence — email exchanges and signed documents are your evidence.

**Mistake 4:** Waiting for the Rules to be notified before acting.
The Act is law now. The Rules add detail, not obligation. Start now.

**Mistake 5:** Forgetting about WhatsApp and informal channels.
If your team shares customer order details, addresses, or complaints via WhatsApp groups or personal email, that is a data flow that needs governance. Personal devices and informal tools are not exempt from the DPDP Act.

---

## Your 30-day action plan

| Week | Action |
|------|--------|
| Week 1 | List all vendors in `vendor-register-template.csv`. Classify each using the framework. |
| Week 1 | Email payment gateway and logistics partner requesting DPA. |
| Week 2 | Send questionnaire to all Tier 1 and Tier 2 vendors. |
| Week 2 | Download and review DPAs for CRM and e-commerce platform. |
| Week 3 | Review all responses against the DPA checklist. Flag gaps. |
| Week 3 | Follow up with vendors who have not responded. |
| Week 4 | Escalate non-responsive or non-compliant vendors to legal. Sign compliant DPAs. |
| Ongoing | Record all actions in vendor register. Schedule 12-month review. |

---

*DPDP Act basis: § 4, § 6, § 8(1)–(7), § 9, § 11, § 16*

*Built for D2C e-commerce businesses by Specus Labs · CC BY 4.0*

*This guide is not legal advice. For compliance assessment and DPA drafting, engage a qualified legal professional.*

*→ [Specus Labs DPDP Platform](https://dpdp-platform-specuslabs.up.railway.app) — automate your vendor tracking and compliance records*
