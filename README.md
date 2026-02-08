# Third-Party Risk Assessment Program

**Focus: AI Use, Data Security, and Operational Risk**

---

## 1. Purpose

This Third-Party Risk Assessment Program evaluates the security, privacy, and operational risks introduced by third-party vendors, with specific attention to the use of artificial intelligence technologies. The objective is to ensure vendors do not introduce unacceptable risk to organizational data, systems, or business operations.

---

## 2. Vendor Overview and Risk Context

**Vendor Information**

* **Vendor Name:** [Vendor Name]
* **Service Provided:** [Brief description]
* **Business Criticality:** Low / Medium / High / Critical
* **Data Access Level:** None / Internal / Confidential / Regulated

The vendor provides services that may involve access to organizational systems or data. Risk exposure depends on service criticality, data sensitivity, and the extent to which AI technologies are used.

---

## 3. Company Security and Compliance

**Objective:** Evaluate the vendor’s overall security maturity, governance structure, and compliance posture.

### Assessment Questions

* Do you maintain a current **SOC 2 Type II report**, **ISO 27001 certification**, or equivalent independent audit?
* Do you have a **documented Information Security Program** approved by executive leadership?
* Have you experienced a **security incident or breach in the last 24 months**?

  If yes, provide:

  * Impact to customer data or services
  * Remediation actions taken
  * Business continuity outcomes and lessons learned

### Risk Considerations

* Lack of independent assurance increases inherent risk
* Unresolved or poorly managed incidents elevate residual risk

---

## 4. AI Usage and Governance

**Objective:** Understand how AI is used and governed within the vendor’s services.

### Assessment Questions

* Does the vendor use AI or machine learning in service delivery?
* Is customer data used to train AI models?
* Is AI processing performed internally, by cloud providers, or by third parties?
* Are AI decisions explainable, auditable, and subject to human oversight?

### Findings

* AI usage is **[Declared / Limited / Extensive]**
* Customer data is **[Not used / Anonymized / Used with explicit consent]** for model training
* Human review exists for AI-driven outputs
* AI systems do not independently trigger high-risk actions

AI increases efficiency but introduces risks related to data exposure, bias, and lack of transparency.

---

## 5. Data Protection and Privacy

**Objective:** Assess how vendor data handling practices protect confidentiality, integrity, and availability.

### Assessment Questions

* What categories of data will be **stored, processed, or transmitted**?
  ☐ None ☐ Internal ☐ PII ☐ PHI ☐ PCI ☐ Financial Reporting Data
* Is sensitive data **encrypted at rest and in transit**?
* Do you support **data retention controls** and **secure deletion upon contract termination**?
* Do you maintain a **privacy program aligned with applicable regulations** (GDPR, CCPA, HIPAA, etc.)?

### Findings

* Encryption and access controls are in place
* Logging and monitoring support incident detection
* No critical data protection gaps identified at time of review

Risk increases if sensitive data is processed by AI systems.

---

## 6. Identity and Access Management

**Objective:** Validate controls that restrict and monitor access to systems and data.

### Assessment Questions

* Do you enforce **multi-factor authentication (MFA)** for administrative and privileged access?
* Do you support **SSO integration** (SAML or OIDC) and **role-based access controls (RBAC)**?
* Do you perform **periodic access reviews** for privileged accounts?

### Risk Considerations

* Weak access controls increase risk of unauthorized access
* Over-permissioned AI platforms increase impact of compromise

---

## 7. Security Operations and Resilience

**Objective:** Evaluate the vendor’s ability to detect, respond to, and recover from incidents.

### Assessment Questions

* Do you maintain **centralized logging and monitoring** for security events?
* Do you have a documented **incident response plan** and defined **customer notification SLAs**?
* Do you maintain **Disaster Recovery (DR)** and **Business Continuity Plans (BCP)** with tested:

  * Recovery Time Objectives (RTO)
  * Recovery Point Objectives (RPO)

### AI-Specific Risks

* Detection of AI misuse or data leakage
* Readiness to respond to AI-related incidents or model compromise

---

## 8. Supply Chain and Sub-Vendor Risk

**Objective:** Identify and manage fourth-party and inherited risk.

### Assessment Questions

* Do you use **subprocessors or fourth parties**, including cloud or AI infrastructure providers?
* Do you assess these parties for security and compliance risk?
* Can you provide security assurance documentation for critical subprocessors?

### Findings

* Sub-vendors are generally reputable
* Security responsibilities are defined
* Visibility into downstream AI processing is limited

---

## 9. Overall Risk Evaluation

* **Inherent Risk Level:** [Low / Medium / High / Critical]
* **Residual Risk Level:** [Low / Medium / High / Critical]

This assessment reflects:

* Use of AI in service delivery
* Sensitivity of processed data
* Dependency on third and fourth parties
* Maturity of security and AI governance controls

---

## 10. Risk Treatment and Recommendations

To reduce identified risks, the following actions are recommended:

1. Obtain written confirmation regarding **AI data usage and training practices**
2. Include **AI-specific contractual clauses**, including audit rights and transparency requirements
3. Require **annual security and AI governance reviews**
4. Enforce **incident notification requirements** for AI-related data exposure
5. Reassess vendor risk upon **material AI capability changes**

---

## 11. Conclusion

Third-party risk management today extends beyond traditional security controls. AI introduces new risks related to data usage, decision transparency, and extended supply chains. This program ensures vendors meet baseline security expectations while addressing modern AI-driven risks through structured assessment, evidence-based review, and continuous monitoring.
