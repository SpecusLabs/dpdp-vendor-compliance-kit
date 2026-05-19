# Vendor Risk Questionnaire — AI SaaS and Agency

**A focused questionnaire for AI-powered SaaS companies and digital agencies to send to AI API providers, model hosting platforms, vector database vendors, and other technical vendors who process client data.**

*Also includes a section for AI SaaS founders who need to understand their own obligations as a Data Processor to their clients.*

---

## Read this first — your dual position

If you are an AI SaaS company or digital agency, you sit in the middle of a data chain:

**Upstream (you are a Data Processor):** Your clients share their customers' data with you to power your product. You process it through your AI models and tools. Your client is the Data Fiduciary. You are their Data Processor. They have the right to audit your practices, request your DPA, and hold you accountable.

**Downstream (you are a Data Fiduciary):** You share your clients' data with AI APIs, cloud providers, vector databases, and other tools. These vendors are your Data Processors. You are responsible for their handling of the data.

This questionnaire covers the downstream direction — the vendors you use. For the upstream direction (what your clients should ask you), see the "Self-Assessment" section at the end of this document.

---

## When to use this questionnaire

Use this questionnaire for:
- AI API providers (OpenAI, Anthropic, Google Gemini, Cohere, Mistral)
- AI infrastructure providers (AWS Bedrock, Azure OpenAI, Google Vertex AI)
- Vector databases (Pinecone, Weaviate, Qdrant, Chroma)
- Model hosting platforms (Hugging Face, Replicate)
- Any cloud or SaaS vendor that receives client customer data as part of your product

---

## Vendor Details

**Your organisation name:** _______________

**Vendor name:** _______________

**Vendor contact name and email:** _______________

**Service provided by this vendor:** _______________

**Client data processed by this vendor:** _______________

**Date sent:** _______________  **Response due:** _______________

---

## Instructions for the Vendor

We are an AI SaaS company that processes our clients' customer data through your platform as part of our product. Under the Digital Personal Data Protection Act, 2023 (DPDP Act), we are required to assess how you handle this data.

Please answer all questions completely and return within [14/21/30] days.

---

## Part 1 — Data Processed

**1.** Please confirm which categories of our clients' customer data your service may process:

| Data Category | May Be Processed? | How? |
|--------------|------------------|------|
| Customer names | | |
| Contact details (email, phone) | | |
| Free-text content from conversations / messages | | |
| Behavioural and usage data | | |
| Transaction history | | |
| Account or profile information | | |
| Any personally identifiable information in prompts / inputs | | |
| Embeddings derived from personal data | | |

**2.** Are you able to confirm that you only process the data we send you for the purpose of providing the service to us, and for no other purpose?

_______________

---

## Part 2 — AI Model Training and Data Usage

*This is the most critical section for AI vendors.*

**3.** Is the data we send you (via API calls, file uploads, or any other mechanism) used to train, fine-tune, or improve your AI models?

_______________

**4.** Is model training using customer data opt-in (off by default) or opt-out (on by default)? What is the process to opt out?

_______________

**5.** Does your service use any customer data we send for purposes other than the specific API request — for example: benchmarking, evaluation datasets, safety research, or product improvement?

_______________

**6.** Are inputs and outputs from our API calls stored by you? If yes, for how long? In what form? Who can access them?

_______________

**7.** If we send a prompt that contains personal data (e.g., a customer's name or address appears in the prompt), is that data retained beyond the API call? Where is it stored?

_______________

**8.** Can you provide a written guarantee that data sent through the API will not be used to train models or for any purpose beyond completing the specific API request? Where is this stated in your documentation or terms?

_______________

---

## Part 3 — Embeddings and Vector Data

*Complete this section if the vendor provides vector database or embedding services.*

**9.** When we store embeddings derived from our clients' personal data in your vector database, do you consider these embeddings to be personal data?

_______________

**10.** What technical measures do you have in place to ensure embeddings cannot be reversed to recover the original personal data?

_______________

**11.** When we delete an embedding from your system, is it immediately removed from all storage locations including backups?

_______________

**12.** Who within your organisation can access the embeddings we store in your system?

_______________

---

## Part 4 — Data Storage and Location

*DPDP Act basis: Section 8(4), Section 16*

**13.** In which region(s) are API inputs and outputs stored (even temporarily)?

_______________

**14.** If data is processed or stored outside India, what safeguards are in place?

_______________

**15.** Do you offer region-specific deployments or data residency options that restrict processing to India? If yes, what is the configuration and cost?

_______________

**16.** What cloud infrastructure underpins your service? (AWS, GCP, Azure, own infrastructure) In which regions?

_______________

---

## Part 5 — Sub-processors

*DPDP Act basis: Section 8(1), Section 8(2)*

**17.** Do you use any sub-processors to deliver your service — for example, other AI APIs, cloud providers, or third-party tools?

| Sub-processor Name | Service | Data Shared | Location |
|-------------------|---------|-------------|----------|
| | | | |
| | | | |

**18.** Do you have Data Processing Agreements with each of your sub-processors?

_______________

**19.** Will you notify us before making changes to your sub-processors? How much notice will you provide?

_______________

---

## Part 6 — Data Retention and Deletion

*DPDP Act basis: Section 8(5)*

**20.** What is your standard retention period for data processed through your service (API inputs, outputs, logs, embeddings)?

_______________

**21.** How quickly can you delete all data associated with our account upon our request or upon contract termination?

_______________

**22.** Can you provide a deletion certificate confirming that all our data has been removed from your systems?

_______________

**23.** If our client's customer requests deletion of their data and we need to cascade that request to you, what is your process and timeline?

_______________

---

## Part 7 — Security

*DPDP Act basis: Section 8(4)*

**24.** What encryption standards do you apply to data in transit and at rest?

_______________

**25.** Do you hold any security certifications? (SOC 2 Type II, ISO 27001) Provide the most recent certification details and scope.

_______________

**26.** Do you conduct penetration testing? How often? Is the report available for our review under NDA?

_______________

**27.** What access controls limit which of your employees can access data we send through your service?

_______________

---

## Part 8 — Breach Notification

*DPDP Act basis: Section 8(7)*

**28.** If you experience a security incident involving data we processed through your service, within what timeframe will you notify us?

_______________

**29.** What information will you include in a breach notification?

_______________

**30.** Have you experienced any security incidents affecting customer data in the last three years?

_______________

---

## Part 9 — Contractual

*DPDP Act basis: Section 8(1), Section 8(3)*

**31.** Do you have a standard Data Processing Agreement, Data Processing Addendum, or equivalent?

_______________

**32.** Does your DPA or terms of service explicitly prohibit the use of our data for model training, benchmarking, or any purpose beyond completing our API requests?

_______________

**33.** Are you willing to execute a Data Processing Agreement under Indian law or negotiate terms acceptable to us?

_______________

**34.** Does your standard agreement include breach notification, sub-processor disclosure, and data deletion clauses?

_______________

---

## Self-Assessment — What Your Clients Should Ask You

*This section is for AI SaaS founders to assess their own readiness as a Data Processor to their clients.*

If your clients were to send you this questionnaire about your own practices, could you answer yes to all of the following?

**For your own product:**

- [ ] You have a written Data Processing Agreement template ready to offer clients
- [ ] You can clearly state which AI APIs you use and whether they train on client data
- [ ] You can confirm where client data is stored and in which countries
- [ ] You can state your retention period for client data and your deletion process
- [ ] You have a breach notification procedure and can commit to notifying clients within 72 hours
- [ ] You can support a client's Data Principal rights request (deletion, access, correction)
- [ ] You have disclosed all sub-processors to your clients or can do so on request
- [ ] You have opted out of model training for all AI APIs you use that process client data
- [ ] You have security measures in place and can document them

**If you answered No to any of these:** Use this kit to address the gaps before your clients ask you. A client in a regulated industry (banking, healthcare, legal) will ask all of these questions, and soon.

---

## Declaration

The vendor confirms that the information provided is accurate and that they will notify us within 72 hours of any material change to their AI training practices, sub-processors, or any breach affecting our data.

**Name:** _______________

**Title:** _______________

**Organisation:** _______________

**Date:** _______________

**Signature:** _______________

---

## Evaluation guide for AI SaaS companies

| Red flag | Severity | Action |
|----------|---------|--------|
| AI API trains on your client data by default, with no clear opt-out | Critical | Opt out immediately; if not possible, find an alternative vendor |
| API inputs are retained for more than the duration of the API call | High | Request data processing addendum restricting retention |
| Vendor cannot confirm where data is processed geographically | High | Do not proceed until confirmed; cross-border transfer obligation |
| Vector database considers embeddings "not personal data" | High | Assess legally; embeddings may be reversible; treat as personal data |
| Vendor has no DPA and will not negotiate | High | Escalate; consider alternative vendor |
| Deletion cannot be completed within 30 days of request | Moderate | Request SLA in DPA |
| Sub-processors are not disclosed | High | Request full list; this is a contractual obligation |
| No breach notification clause | High | Do not sign without this; it is a legal requirement |

---

*DPDP Act basis: § 4, § 8(1)–(7), § 11*

*For AI SaaS companies and digital agencies processing client customer data · Specus Labs · CC BY 4.0*

*This questionnaire is not legal advice.*
