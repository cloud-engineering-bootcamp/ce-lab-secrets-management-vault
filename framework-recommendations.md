# Compliance Framework Recommendations

## Scenario A: Medisync (HealthTech)

**Recommended framework(s):**
- HIPAA (Health Insurance Portability and Accountability Act)
- SOC 2 Type II
- HITRUST CSF (longer-term)

**Why these frameworks:**
Medisync stores Protected Health Information (PHI) — medical records, prescriptions, and appointment history — which makes HIPAA compliance a **legal requirement**, not optional. US-based hospitals and clinics will not sign Business Associate Agreements (BAAs) without demonstrated HIPAA controls. SOC 2 Type II is critical for the Series A raise and enterprise customer deals, as investors and hospital procurement teams use it as a proxy for operational security maturity. HITRUST CSF is the gold standard for health data and unifies HIPAA, NIST, and ISO controls, making it a valuable long-term target once the foundation is in place.

**Starting point:**
Start with **HIPAA** because it is legally mandatory — operating without it exposes the company to fines up to $1.9M per violation category per year. Implement the HIPAA Security Rule technical safeguards first (encryption at rest/transit, access controls, audit logging on RDS and S3), then use that work as a foundation for SOC 2. Many HIPAA controls map directly to SOC 2 Trust Service Criteria, so the effort compounds.

---

## Scenario B: Flowdock (B2B SaaS for EU)

**Recommended framework(s):**
- SOC 2 Type II
- ISO 27001
- GDPR (EU General Data Protection Regulation)

**Why these frameworks:**
European enterprise procurement teams — especially in France and Germany — treat **ISO 27001 certification** as a baseline vendor requirement; it is the most recognized security standard in the EU and will directly unblock sales deals. **GDPR compliance** is a legal obligation the moment Flowdock processes personal data of EU residents; failure to comply carries fines up to 4% of global annual revenue. SOC 2 Type II remains important for retaining US customers and demonstrates continuous compliance monitoring, complementing ISO 27001 well since both share overlapping control domains.

**Starting point:**
Start with **GDPR readiness** immediately, as it is a legal obligation that takes effect the moment EU data is processed — not something that can wait for a certification timeline. In parallel, pursue **ISO 27001** because closing EU enterprise deals depends on it and a 12–18 month certification process needs to start early. SOC 2 can leverage the ISO 27001 control work and be pursued concurrently or immediately after.

---

## Scenario C: Spendwise (Fintech, early stage)

**Recommended framework(s):**
- SOC 2 Type I (path to Type II)
- PCI DSS (if storing/transmitting card data)
- NIST Cybersecurity Framework (CSF) — as an internal baseline
- CIS AWS Foundations Benchmark — for immediate infrastructure hardening

**Why these frameworks:**
Spendwise processes payment data and integrates with banking APIs, making **PCI DSS** relevant if any card data flows through their systems (even tokenized). With only 3 engineers and a 3-month runway, **NIST CSF** and **CIS Benchmarks** are the most practical starting points — they are free, well-documented, and map directly to AWS controls that can be implemented quickly. **SOC 2 Type I** is the minimum credibility signal needed for open banking API partners and any future enterprise customers; it is achievable in 3–6 months with proper documentation.

**Starting point:**
Start with the **CIS AWS Foundations Benchmark** this week — it is a free, actionable checklist that directly hardens their Lambda and DynamoDB environment with concrete AWS CLI/console steps. Use it to build the security baseline. Simultaneously, clarify with legal whether their open banking integrations trigger PCI DSS scope (if yes, that becomes the priority). Once the baseline is documented, use that evidence to pursue **SOC 2 Type I** which is a point-in-time snapshot and faster to achieve than Type II, giving them a compliance artifact to show banking partners.
