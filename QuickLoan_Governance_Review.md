# QuickLoan Mobile — Ethical Data Governance Review

**Prepared by:** Independent Data Governance Consultant
**Date:** 18 February 2026
**Client:** QuickLoan Mobile (Fintech, Ghana)

---

## Deliverable 1: Governance Review Card

| Section | Issue / Definition | Impact | Suggested Fix / Mitigation |
|---|---|---|---|
| **1. Data Quality Risk** | Customer records contain **incomplete and inconsistently formatted fields** (e.g., missing phone-number prefixes, mixed date formats, null income values). The Raw Data DB ("AllEvents") stores everything with no validation or standardization at ingestion. | Dirty data degrades the ML model's accuracy, leading to **wrongful loan denials or risky approvals**. Inconsistent records also make regulatory audits unreliable and time-consuming. | Implement a **schema-validation layer** at the API Gateway (Step 2) that enforces mandatory fields, standardized formats (ISO 8601 dates, E.164 phone numbers), and range checks before data reaches the Raw Data DB. Add automated **data-quality dashboards** that flag anomaly rates daily. |
| **2. Legal & Compliance Risk** | The app collects and processes personal data **without obtaining explicit, informed, and freely given consent** from users — a direct violation of **Ghana's Data Protection Act, 2012 (Act 843), Sections 17–20**. There is no mechanism to inform users of the purpose of collection, their right to access, correct, or delete data, or any third-party sharing. | QuickLoan faces **regulatory sanctions, fines, and reputational damage** from the Data Protection Commission. Users cannot exercise their data-subject rights, exposing the company to lawsuits and potential operating-license revocation. | Deploy a **Consent Management Platform (CMP)** within the mobile app that captures granular, purpose-specific consent before any data is transmitted. Maintain an auditable consent log. Appoint a **Data Protection Officer (DPO)** as required by Act 843, and publish a clear Privacy Notice. |
| **Data Classification** | The data collected (national ID numbers, financial/income data, GPS location, contacts, device logs) is classified as **Sensitive Personal Data** under Act 843. | Sensitive data requires the **highest level of protection** — encryption at rest and in transit, strict access controls, and explicit consent. Misclassification leads to under-protection and legal liability. | Apply a formal **four-tier data classification policy** (Public → Internal → Confidential → Sensitive). Tag every data field at ingestion with its classification level and enforce tier-specific access and retention rules automatically. |
| **3. Bias & Fairness Risk** | The ML LoanScore model auto-approves or denies loans based on features that may correlate with **protected demographic attributes** (e.g., GPS location as a proxy for ethnicity/income-region, contact-list size as a proxy for social class). Decisions are made with **no human-in-the-loop and no transparency logging**. | Certain demographic groups (e.g., rural applicants, women, ethnic minorities) may experience **systematically higher denial rates**, constituting algorithmic discrimination. This erodes customer trust and violates fairness principles under Act 843. | Introduce a **Fairness Audit Pipeline**: (1) log every model decision with input features and outcome; (2) compute disparity metrics (e.g., Demographic Parity, Equalized Odds) across protected groups monthly; (3) establish a threshold (e.g., 80 % rule) that triggers model retraining or human review when breached. Remove or re-engineer proxy features. |
| **Source of Bias** | **Proxy variables** — GPS coordinates and contact-list metadata — serve as indirect proxies for ethnicity, region, and socio-economic status. Training data may also reflect **historical lending biases** (under-representation of certain groups in approved-loan records). | The model learns and **amplifies existing societal inequalities**, turning a data pattern into an automated discriminatory practice. | Conduct a **feature-importance audit** to identify and mitigate proxy variables. Use bias-aware training techniques (re-sampling, adversarial de-biasing). Ensure training data is representative of all target demographics. |
| **4. Storytelling / Reporting Recommendation** | QuickLoan needs a transparent, stakeholder-facing metric that demonstrates whether its automated lending decisions are fair and ethical. | Without a visible fairness metric, regulators, investors, and customers **cannot verify** that QuickLoan operates responsibly. Lack of transparency invites regulatory scrutiny and public backlash. | Publish the metric in a quarterly **Ethical AI Transparency Report** shared with the Board, the Data Protection Commission, and (in summary form) with customers. |
| **Metric to Monitor** | **Approval Rate Parity Ratio (ARPR)** — Defined as the ratio of the loan-approval rate for the lowest-approved demographic group to the approval rate for the highest-approved demographic group. An ARPR of 1.0 = perfect parity; below 0.8 = significant disparity requiring immediate action. | | |
| **Visualization Type** | **Grouped Bar Chart** — One cluster per demographic group (e.g., region, gender), with bars showing approval rate and denial rate side-by-side. A horizontal reference line at 80 % of the highest group's rate marks the fairness threshold. | | |
| **Why It Matters** | Tracking the ARPR over time **makes algorithmic fairness measurable and accountable**, enabling QuickLoan to detect discrimination early, satisfy regulatory requirements under Act 843, and build public trust in automated lending. | | |

---

## Deliverable 2: Corrected Data Flow Diagram

The diagram below shows the corrected pipeline. **Six corrections** are annotated with numbered footnotes.

```mermaid
flowchart LR
    subgraph Collection
        A["1. User Mobile App ¹"]
    end

    subgraph Ingestion
        B["2. API Gateway + Consent Gate ²"]
    end

    subgraph Storage
        C["3. Raw Data DB\n(Classified & Retention-Tagged) ³"]
    end

    subgraph Processing
        D["5. Preprocessing Service\n(Validation & PII Handling) ⁴"]
    end

    subgraph Scoring
        E["6. LoanScore ML Model"]
    end

    subgraph Decision
        F["7. Decision Service\n(+ Audit Log) ⁵"]
    end

    subgraph Notification
        G["8. Customer Notification\n(SMS / Email)"]
    end

    subgraph Analytics
        H["9. Analytics DB\n(Masked / Anonymized) ⁶"]
    end

    subgraph External
        I["10. 3rd-Party Partner\n(Anonymized Only) ⁶"]
    end

    A -->|minimal, purpose-limited data| B
    B -->|consent verified & logged| C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    H --> I
```

### Annotations

| # | Correction | Rationale |
|---|---|---|
| **¹** | **Apply Data Minimization at Collection** — Restrict the mobile app to collect **only** data strictly necessary for a loan decision (name, national ID, income, employment, mobile-money history). **Remove** collection of the full contact list, continuous GPS tracking, and detailed device logs. | Aligns with the **Data Minimization principle** and Act 843 §18, which requires that personal data collected be adequate, relevant, and not excessive relative to the purpose. |
| **²** | **Implement a Consent Gate at the API Gateway** — Before any data passes to the Raw Data DB, the gateway must verify that the user has provided **explicit, informed consent** for each data-processing purpose. A consent receipt is logged immutably. | Ensures compliance with **Act 843 §17–20** (lawful processing requires consent). Creates an auditable trail for the Data Protection Commission. |
| **³** | **Add Data Classification & Retention Policies to the Raw Data DB** — Every record is tagged with a classification level (Sensitive / Confidential / Internal / Public) and an automated retention period (e.g., 7 years for financial records). Expired data is purged automatically. | Prevents indefinite storage of sensitive PII, reduces the attack surface, and satisfies the **storage limitation principle** under Act 843. |
| **⁴** | **Introduce Validation, Standardization & PII Handling in Preprocessing** — The preprocessing service must validate data formats, impute or flag missing values, and apply **tokenization or pseudonymization** to direct identifiers before the data reaches the ML model. | Improves **data quality** for model accuracy and reduces privacy risk by ensuring the ML model trains on de-identified features where possible. |
| **⁵** | **Enable Transparency & Audit Logging at the Decision Service** — Every auto-decision must be logged with: timestamp, applicant ID (pseudonymized), input features, model version, score, decision outcome, and reason codes. | Provides the **explainability** required for regulatory audits, customer dispute resolution, and ongoing bias monitoring. Supports the right to explanation implied by Act 843. |
| **⁶** | **Apply Data Masking / Anonymization for Analytics DB and 3rd-Party Sharing** — PII stored in the Analytics DB must be **masked or k-anonymized**. Data shared with third-party partners must be **fully anonymized** (no re-identification possible). | Protects customer privacy in downstream analytics, prevents PII leakage to external parties, and ensures compliance with Act 843's restrictions on **cross-border and third-party data transfers**. |

---

## Deliverable 3: Summary of Review Process (≈ 270 words)

My review of QuickLoan Mobile's data pipeline was structured around two foundational frameworks: the **Data Lifecycle** and **Data Classification**.

I began by mapping every stage of QuickLoan's data flow — from collection at the mobile app, through ingestion, storage, processing, scoring, and decision-making, to downstream analytics and third-party sharing — against the phases of a standard data lifecycle: *Collection → Storage → Processing → Usage → Sharing → Retention/Disposal*. At each phase, I asked three questions: *What data is here? Is there a legitimate, minimal need for it? What controls exist?* This lifecycle lens immediately exposed critical gaps: excessive collection at the source, no consent mechanism at ingestion, no classification or retention rules in storage, and no masking before sharing.

I then applied a **four-tier data classification model** (Public, Internal, Confidential, Sensitive) to every data element QuickLoan collects. National ID numbers, income data, and GPS coordinates clearly fall under "Sensitive Personal Data" as defined by Ghana's Data Protection Act (Act 843). This classification revealed that the entire pipeline was treating highly sensitive data with the same minimal safeguards as public information — a fundamental governance failure.

The **Approval Rate Parity Ratio (ARPR)** I proposed as the key reporting metric directly supports ethical and transparent governance. By comparing loan-approval rates across demographic groups and flagging any group whose rate falls below 80 % of the highest group's rate, the ARPR transforms an abstract concept — algorithmic fairness — into a concrete, measurable number. When visualized as a grouped bar chart and published quarterly, it gives regulators, executives, and customers a clear, honest signal of whether QuickLoan's automated decisions are equitable. This metric makes accountability not just a policy promise but a data-driven practice.
