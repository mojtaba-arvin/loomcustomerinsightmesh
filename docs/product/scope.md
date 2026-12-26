# Product scope and boundaries

## Scope statement

LoomCustomerInsightMesh explores textile-manufacturing B2B customer-revenue intelligence by unifying purchase, negotiation, complaint, quality, and interaction history to explain account health and support customer retention and growth decisions.

This document defines capability themes and boundaries to validate. It is not a CRM schema, account-scoring specification, or implementation plan.

## Included capability themes to validate

### Textile B2B account context

- Preserve the textile-manufacturing customer and account context.
- Relate customer purchase and order history to relevant commercial interactions.
- Account for negotiations and commercial terms where authorized.
- Make account history understandable across the relevant customer relationship.
- Validate which textile subsectors and account types have the strongest need.

### Complaint and quality evidence

- Relate customer complaints to relevant quality records and account context.
- Make recurring concerns and unresolved issues visible where evidence supports them.
- Preserve the source and time context of complaints and quality information.
- Distinguish a reported complaint from a confirmed quality finding.
- Avoid treating incomplete records as proof of product or service failure.

### Revenue and account-health context

- Organize account-level purchase and revenue history.
- Explain account-health context using available commercial and operational evidence.
- Make missing, stale, or conflicting evidence visible.
- Distinguish observed facts from interpretations and possible risk/opportunity signals.
- Avoid presenting an account-health indicator as objective truth or a guaranteed prediction.

### Retention and growth decision support

- Surface evidence that may warrant account-manager attention.
- Help teams prepare retention and growth discussions.
- Preserve the evidence behind any suggested focus area.
- Keep customer outreach, negotiation, pricing, and commercial commitments under human control.
- Avoid autonomously contacting customers or changing account terms.

### Evidence traceability

- Preserve source, time, account context, and relevant record relationships.
- Make explanations traceable to supporting purchase, negotiation, complaint, quality, and interaction information.
- Make data gaps and uncertainty visible.
- Preserve human corrections and account-team interpretation where relevant.

## Explicit exclusions and unresolved boundaries

- **Generic CRM replacement:** the concept is not a full CRM for all industries and sales workflows.
- **Unrestricted sales automation:** it does not autonomously contact customers, negotiate terms, or make commercial commitments.
- **Conversation-only intelligence:** it is not limited to analyzing sales calls or meetings.
- **Customer-success suite:** it is not a complete customer-success platform for every B2B industry.
- **Objective account-health truth:** account-health context is evidence-based and uncertain, not a universal or infallible score.
- **Guaranteed outcomes:** no retention improvement, revenue growth, churn prediction accuracy, or economic return is claimed.
- **Technology selection:** no account-health scoring method, model, provider, data model, CRM integration, or architecture is selected.

## Data rights, confidentiality, and security requirements to validate

- Confirm customer authorization and contractual rights for purchase, negotiation, complaint, quality, and interaction records.
- Protect commercially sensitive pricing, order, negotiation, quality, and account information.
- Define customer, account, tenant, and role boundaries.
- Minimize data collection and limit use to the agreed customer-intelligence purpose.
- Validate access, retention, deletion, correction, and audit requirements.
- Preserve traceability and authorization for cross-system account relationships.
- Handle missing, stale, malformed, or conflicting records explicitly.

These are requirements to investigate, not claims that a particular compliance posture or control has been implemented.

## Human commercial authority

- Account managers and commercial leaders remain responsible for interpreting account-health evidence.
- Customer outreach, retention offers, pricing, negotiation, and commercial commitments require appropriate human approval.
- A signal must not be presented as a confirmed customer intention or guaranteed churn prediction.
- Conflicting or incomplete evidence should remain visible to the reviewer.

## Open product boundary questions

The first textile subsector, customer profile, buyer, account workflow, source-data rights, account-health interpretation, and relationship to existing CRM/customer-success tools remain unresolved. Validate these with textile manufacturers before recording product decisions.
