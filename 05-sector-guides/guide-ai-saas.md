# DPDP Vendor Compliance Guide — AI SaaS and Agency

**A plain-English guide for AI-powered SaaS companies and digital agencies navigating their obligations under the Digital Personal Data Protection Act, 2023 — both as Data Processors to their clients and as Data Fiduciaries managing their own vendor chains.**

---

## The insight most AI founders are missing

If you build software that processes your clients' customer data — even if you never look at that data, even if it just passes through your product as an API input — you are a **Data Processor** under the Digital Personal Data Protection Act, 2023.

That means your clients have DPDP rights over how you handle their data. They can ask you for a Data Processing Agreement. They can audit your sub-processors. They can demand you delete their customers' data. They can hold you accountable if you send their data to an AI API that uses it for model training without consent.

This is not a future scenario. It is the current legal reality.

Here is the second insight: you are also a **Data Fiduciary** toward your own employees and contractors. And the AI APIs, databases, cloud providers, and tools you use to run your product are your **Data Processors**. You are responsible for their compliance with the DPDP Act just as your clients are responsible for yours.

This guide covers both directions.

---

## Part 1 — You as a Data Processor to your clients

### What your clients can ask you

If you process your clients' customer data as part of your product, any of your clients — now or in the near future, once they are DPDP-aware — can ask you:

1. **Do you have a Data Processing Agreement?**
2. **What AI APIs do you send our customer data to?**
3. **Do those AI APIs train on our data?**
4. **Where is our customers' data stored geographically?**
5. **How long do you retain it?**
6. **What happens if there is a breach?**
7. **Who are your sub-processors?**
8. **Can you delete a specific customer's data on our instruction?**

If you cannot answer all eight of these questions right now, you have a gap. And clients in regulated industries — fintech, healthcare, legal, banking — will ask all eight before signing or renewing a contract.

### What you need to have in place

**A Data Processing Agreement template.**
You need a standard DPA that you offer to clients, covering the key obligations: purpose limitation, data retention, deletion, breach notification, sub-processor disclosure, and Data Principal rights support. Engage a lawyer to draft this if you do not have one.

**A clear sub-processor disclosure.**
Your clients need to know that you use [e.g., OpenAI, AWS, Supabase] to process their data. They need to know where those providers are located and what their data protection practices are. Create a sub-processor list page in your documentation.

**An AI API data handling policy.**
Specifically for each AI API you use: do they train on your API inputs? Have you opted out? Can you confirm this in writing to clients? This is the question that will come up most often and has the most potential to create liability.

**A breach notification procedure.**
If you experience a breach involving a client's customer data, you must notify the client within a timeframe that allows them to notify the Data Protection Board and affected individuals. Your procedure should target 24–72 hours. Document it.

**A data deletion process.**
If a client asks you to delete all data associated with a specific customer (because that customer exercised their Right to Erasure with the client), you need to be able to action this. This means: knowing where that customer's data is stored across your stack, being able to query by customer ID, and having a deletion workflow.

---

### The AI training question — go fix this today

This deserves its own section because it is the most common and most serious compliance gap among AI SaaS companies.

Most AI APIs — OpenAI, Google, Anthropic, Cohere, and others — have two tiers of data usage:

**Default (API without explicit opt-out):** In some cases and some products, inputs may be used for safety monitoring, product improvement, or model evaluation. Review each provider's current terms carefully.

**API with data processing agreement / zero data retention:** Most major AI API providers offer a DPA or zero data retention option that prohibits the use of your inputs for training. This is typically available by default on paid API plans, or by executing their DPA.

**What you must do:**
1. For every AI API you use: find their current data processing terms
2. Confirm whether your API inputs are used for training — in any form
3. If yes: opt out, or execute their zero-data-retention DPA
4. Get this confirmation in writing (downloadable from their portal, or confirmed via email)
5. Keep this documentation and update it annually, because API terms change

If you cannot confirm that your AI APIs do not train on your clients' customer data, you cannot represent to your clients that their customers' data is protected from unauthorised use.

---

## Part 2 — You as a Data Fiduciary managing your vendors

As a Data Fiduciary, you are responsible for the data protection practices of every vendor you use that processes personal data on your behalf.

For an AI SaaS company, your vendor chain typically looks like this:

```
Your clients' customers → Your product → [AI API] → [Vector DB] → [Cloud DB] → [Hosting]
                                       → [Analytics] → [Error monitoring] → [Comms tools]
```

Every box in that chain is a Data Processor you are responsible for.

### Your highest-risk vendors

**AI APIs (OpenAI, Anthropic, Google, etc.)**
Tier 1. Personal data from your clients' customers passes through these APIs as prompt content. Training data risk. Cross-border transfer. These must have DPAs. Action immediately.

**Vector databases (Pinecone, Weaviate, Qdrant)**
Tier 1. Embeddings derived from personal data may be stored permanently. There is ongoing technical and legal debate about whether embeddings are personal data — treat them as if they are. Ensure you can delete embeddings by customer ID. Ensure the vendor has a DPA.

**Your primary database (Supabase, PostgreSQL on AWS, etc.)**
Tier 2. All your clients' customer data sits here. Ensure: encryption at rest and in transit, access controls, regular backups with defined retention periods, and a DPA with your database provider.

**Error monitoring (Sentry, Datadog)**
Tier 2–3. This is frequently overlooked. Error logs often contain personal data that appears incidentally — a customer's name in an error message, an email address in a stack trace. Review what is captured. Configure scrubbing rules to prevent PII from appearing in error logs.

**Communications (Twilio, SendGrid, Postmark)**
Tier 2. Customer phone numbers and email addresses flow through these for OTPs, notifications, and transactional emails. These vendors store message logs. Review retention periods and DPA.

**Analytics (Mixpanel, Amplitude, PostHog)**
Tier 2. If user-level analytics capture personal data (user ID linked to name or email), this is personal data processing. Review what you track, whether it is identifiable, and obtain appropriate DPAs.

### Sending the questionnaire

Use `03-vendor-risk-questionnaire/questionnaire-ai-saas.md` for your AI and technical vendors. It covers:
- Whether they use your data for model training
- Where data is geographically stored
- Sub-processors they use
- Deletion and retention policies
- Breach notification timelines

Send it to your top Tier 1 vendors first. Most major SaaS vendors have compliance teams who can respond — and most already have DPAs you can execute.

---

## Part 3 — The self-assessment

Before your clients ask you these questions, ask them yourself.

**Can you answer yes to all of the following?**

**On your AI vendor chain:**
- [ ] I know which AI APIs I use and whether they train on my API inputs
- [ ] I have opted out of model training (or have zero data retention DPAs) for every AI API I use
- [ ] I can confirm where my AI API processes data geographically
- [ ] I have DPAs with all Tier 1 AI vendors

**On data storage:**
- [ ] I know in which countries my clients' customer data is stored
- [ ] I have DPAs with my database providers
- [ ] I have encryption at rest and in transit for all personal data I store

**On breach response:**
- [ ] I have a documented breach response procedure
- [ ] I can notify a client within 72 hours of becoming aware of a breach affecting their data
- [ ] I know what information to include in a breach notification

**On Data Principal rights:**
- [ ] I can delete all data for a specific customer on a client's instruction
- [ ] I know which systems hold customer data and can query by customer ID
- [ ] I can complete an erasure request within a reasonable timeframe (target: 7 days)

**On contractual readiness:**
- [ ] I have a DPA template I can offer clients
- [ ] My DPA covers: purpose limitation, retention, deletion, breach notification, sub-processors, and Data Principal rights support
- [ ] I have a published sub-processor list

**Count your No answers.** Each one is a gap to address before a client or the Data Protection Board asks.

---

## Part 4 — What to tell clients today

If a client asks you about your DPDP compliance before you have finished addressing every gap, here is how to handle it honestly:

**Do:**
- Acknowledge their question seriously
- Share what you have done (DPAs executed, opt-outs confirmed, policies in place)
- Be honest about what you are working on and your timeline
- Offer to share your current DPA, sub-processor list, or security documentation

**Do not:**
- Claim full compliance if you are not there yet
- Avoid the question
- Say "we comply with all applicable laws" without specifics
- Let a client sign a contract without making clear you are a Data Processor and you carry DPDP obligations

The clients who are asking these questions are usually doing so because they have their own compliance requirements. They will respect honesty and active progress more than vague assurances.

---

## The Mohit scenario — when you don't think DPDP applies to you

There is a common founder belief in the AI SaaS space: "I'm just the software layer. The data belongs to my client. DPDP is their problem, not mine."

This belief is incorrect.

The DPDP Act does not exempt Data Processors from obligation. Section 8(3) is explicit: "The Data Processor shall process personal data only in accordance with the contract with the Data Fiduciary and in accordance with the DPDP Act."

You are bound by the Act. If you process personal data through AI APIs that train on it without consent, that is a violation. If you store client customer data without a DPA with your client, that is a violation. If you experience a breach and fail to notify your client promptly, that is a violation.

More practically: your clients who are large businesses, BFSI companies, healthcare organisations, or government-facing entities are going to start requiring DPDP compliance from their vendors. Compliance is becoming a qualification criterion, not a nice-to-have. Getting ready now is a competitive advantage.

---

## Your 30-day action plan

| Week | Action |
|------|--------|
| Week 1 | Audit every AI API you use. Confirm training policy. Opt out or execute ZDR DPAs. |
| Week 1 | Map all data flows using `vendor-register-template.csv`. Classify vendors. |
| Week 2 | Send `questionnaire-ai-saas.md` to all Tier 1 vendors. |
| Week 2 | Review error monitoring tool — configure PII scrubbing if not in place. |
| Week 3 | Engage a lawyer to draft your standard client DPA template. |
| Week 3 | Create sub-processor list for inclusion in your documentation. |
| Week 4 | Build a basic deletion workflow — can you delete all data for a customer ID? |
| Week 4 | Document your breach notification procedure. |
| Ongoing | Review vendor DPAs annually. Update sub-processor list when tools change. |

---

*DPDP Act basis: § 4, § 8(1)–(7), § 11, § 16*

*Built for AI SaaS companies and digital agencies by Specus Labs · CC BY 4.0*

*This guide is not legal advice. Engage a qualified legal professional for DPA drafting, compliance assessment, and client agreement review.*

*→ [Specus Labs DPDP Platform](https://dpdp-platform-specuslabs.up.railway.app) — automate your vendor tracking, consent management, and compliance records*
