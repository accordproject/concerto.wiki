# Proposal for an Extensible Obligation Model for APAP Trigger Responses

*Discussion draft — obligation hierarchy, response shape, extensibility, and alignment with legal, service-management, DLT, data-protection, and AI-governance sources*

**Status:** Draft proposal — revised  
**Audience:** APAP and Accord Project contributors, template authors, downstream implementers, and reviewers from legal, compliance, service-management, DLT, privacy, and AI-governance backgrounds  
**Author:** Niall Roche  
**Purpose:** Suggest a flexible, extensible obligation model, recommend a top-level `obligations` response entity, and map each obligation type to its source in contract law, service-management practice, DLT-related practice, data-protection obligations, and AI-specific regulation.

## Summary

This proposal suggests introducing a first-class, top-level `obligations` collection in APAP trigger responses, alongside the existing `result` and error fields, and defining an extensible obligation hierarchy that future implementers can extend without changing the core protocol contract.

The aim is to make obligations a protocol-level concept rather than something embedded ad hoc inside contract-specific result payloads.

This revision grounds the hierarchy in established sources. Most of what an obligation model needs is already prescribed: contract-law doctrine fixes the core operational duties; ITIL 4 and ISO/IEC 20000-1 fix the service-management duties; GDPR and related privacy practice fix many data-lifecycle duties; and the EU AI Act, the NIST AI Risk Management Framework, and ISO/IEC 42001 fix many AI-governance duties. Two legal-knowledge standards — LKIF-Core and OASIS LegalRuleML — already provide a formal vocabulary for the concept of an obligation itself. The genuinely open design questions for APAP are therefore narrower than they first appear.

### What changed in this revision

- Added explicit alignment with LKIF-Core and OASIS LegalRuleML, so the base type is recognisable to the AI & Law community rather than reinvented.
- Added obligation families missing from earlier drafts, including mitigation, warranty, indemnity, cooperation, confidentiality, DLT-related transfer and settlement obligations, privacy/data lifecycle obligations, and richer AI-governance and agentic obligations.
- Restructured the service-management family to separate a service-level commitment from the remedy that arises on its breach.
- Expanded the AI-governance family to track the EU AI Act article by article, and added conformity assessment, corrective action, authority cooperation, and content disclosure.
- Refactored zero-knowledge and selective-disclosure ideas into a more general `DisclosureObligation` / `AuditAccessObligation` pattern with fulfilment-mechanism metadata.
- Added a normative-basis column to the obligation table, a prescribed-versus-design-choice analysis, and a source register.
- Added `InterruptibilityObligation` and `ProvenanceAttestationObligation` as new proposed types.

## Background

The current APAP client and test archive show that clause execution naturally produces more than one category of output: a computed result, emitted events, and updated state. Obligations are a natural next candidate for elevation to a first-class response concept.

This proposal assumes the specification can evolve and focuses on a preferred future-facing model rather than preserving the narrowest existing response form.

It also assumes that obligation modelling has been explored extensively in the legal-knowledge, service-management, data-protection, and AI-governance literature. The proposal therefore aligns to that prior art rather than starting from a blank sheet.

## Problem statement

Obligations are important outputs of contract execution, but without a first-class response slot they tend to be encoded inside contract-specific response bodies. That makes them harder to discover, harder to process generically, and harder to extend across templates and implementations.

If one template returns a payment obligation inside its result body, another returns a notice to cure, and a third returns a list of required actions, downstream processors must understand each template's bespoke output schema. That weakens interoperability and makes it difficult to build generic services for payment execution, notification delivery, remediation workflows, compliance review, dispute handling, ledger recording, privacy controls, or agent governance.

A second, related problem motivates this revision: when obligation types are invented per project, they drift away from the vocabulary that lawyers, compliance teams, service managers, privacy reviewers, and AI-governance specialists already use. An obligation model that is computable but unrecognisable to those audiences will not be trusted or adopted by them. The hierarchy should therefore be legible against contract doctrine and against named regulatory and operational sources.

## Goals

- Make obligations explicit outputs of contract execution.
- Support a small core of reusable obligation types while remaining open for domain-specific extensions.
- Let downstream systems process obligations without parsing every contract's internal result schema.
- Preserve room for other execution outputs such as events and state.
- Make every obligation type traceable to a source in contract law, service-management practice, privacy/data-protection requirements, DLT-related practice, or AI-specific regulation.
- Align the base type with existing legal-knowledge standards (LKIF-Core, OASIS LegalRuleML) rather than defining a parallel, incompatible vocabulary.

## Non-goals

This proposal does not attempt to standardise the full lifecycle semantics of obligations, such as settlement, breach, waiver, novation, or enforcement. It also does not define a universal execution engine for obligations.

It defines a protocol-level representation and hierarchy so that those concerns can be layered on later.

It does not attempt to model prohibitions or permissions fully, although the source review notes where those would belong. It does not claim conformance with any regulation; mapping an obligation type to an article of the EU AI Act or another framework indicates conceptual provenance, not legal certification.

## Core discussion

A main discussion point is whether APAP trigger responses should support a top-level `obligations` array, either as part of the event definition or as a separate sibling to `result`. A proposed response could contain:

- `result`: the direct clause computation
- `obligations`: actionable duties or commitments arising from execution
- `events`: facts emitted by execution
- `state`: updated persistent agreement state

### Suggested response shape

```json
{
  "$class": "org.accordproject.protocol@1.0.0.TriggerResponse",
  "result": {"...": "contract-specific response"},
  "obligations": [
    {
      "$class": "org.accordproject.obligation@1.0.0.PaymentObligation",
      "obligationId": "obl-001",
      "status": "PENDING"
    }
  ],
  "events": [],
  "state": {},
  "isError": false
}
```

### Why obligations should be top level

A contract-specific result answers, “What did this clause calculate?” A top-level obligation answers, “What duty now exists because of that calculation?” Those are related, but not the same question.

If obligations stay buried inside result payloads, downstream systems need template-specific logic. If obligations are first-class, a generic payment processor, workflow service, audit service, dispute-handling module, privacy-compliance process, or agent-governance service can inspect and act on them consistently.

This mirrors a distinction already drawn in legal-knowledge standards. LegalRuleML separates constitutive statements, which define what a concept means, from prescriptive statements, which regulate action by making it obligatory, permitted, or prohibited. The APAP `result` corresponds to the constitutive side — it establishes facts — and a top-level obligation corresponds to the prescriptive side.

## Alignment with existing legal-knowledge standards

### LKIF-Core

LKIF-Core is an OWL ontology of basic legal concepts produced by the EU ESTRELLA project. It already defines obligations, prohibitions, permissions, and rights within a hierarchy, together with the roles that participate in them. An APAP `Obligation` base type that carries an identity, a status, a source, and party references is, in effect, a computable projection of the LKIF-Core obligation concept.

### OASIS LegalRuleML

LegalRuleML is an OASIS Standard for representing legal norms. It supplies a vocabulary that maps almost directly onto what the APAP base type needs:

- **Bearer** and **AuxiliaryParty** — the party that owes a duty and the party it is owed to
- **Compliance** and **Violation** — standardised indicators that an obligation has been fulfilled or breached
- **Prescriptive** versus **constitutive** statements — the separation that justifies a top-level obligations slot distinct from `result`

A practical recommendation is that the base type carry an optional normative-reference field so that an obligation instance can declare its deontic provenance, such as a LegalRuleML or LKIF reference, or an article of a named regulation.

## Proposed base type

A common base type should provide the minimum metadata needed for generic processing and future extensibility.

```text
abstract concept Obligation {
  o String obligationId
  o String obligationType
  o ObligationStatus status
  o ObligationDomain domain optional
  o DateTime createdAt
  o DateTime dueAt optional
  o String bearerId optional              // party that owes the duty
  o String creditorId optional            // party the duty is owed to
  o String sourceAgreementId optional
  o String sourceClause optional
  o String regulatoryBasis optional       // e.g. "EU AI Act Art. 9"
  o String normativeReference optional    // e.g. LegalRuleML / LKIF reference
  o String description optional
  o String correlationId optional
  o String parentObligationId optional
}
```

```text
enum ObligationStatus {
  o PENDING
  o DUE
  o FULFILLED
  o BREACHED
  o WAIVED
  o SUPERSEDED
  o DISPUTED
}
```

```text
enum ObligationDomain {
  o PAYMENT
  o PERFORMANCE
  o NOTIFICATION
  o EVIDENCE
  o SERVICE_MANAGEMENT
  o SETTLEMENT
  o DISPUTE
  o GOVERNANCE
  o AI_REGULATORY
  o DATA_PROTECTION
}
```

This gives each obligation a stable identity, a lifecycle status drawn from a standardised vocabulary, explicit parties, a source, a regulatory anchor, and a way to support composition or supersession. The domain attribute lets the model grow by adding new domains without a combinatorial explosion of subtypes.

### Design note — separating character from domain

The model should distinguish an obligation's **character** from its **domain**. For example, a serious-incident notification is fundamentally a `NotificationObligation` whose domain is AI regulation. Carrying domain as an attribute on a smaller set of character-based types keeps the hierarchy shallow. Where a regulator's own vocabulary is well established and widely recognised — as with the EU AI Act — a named subtype may still be justified for legibility.

## Suggested hierarchy

The hierarchy is organised into layers. Layers 1 to 4 are operational and commercial; layers 5 and 6 carry governance, privacy, AI-regulatory, and agentic obligations.

| Layer | Content |
|---|---|
| 1. Base type | `Obligation` |
| 2. Core operational families | `PaymentObligation`; `PerformanceObligation`; `NotificationObligation`; `RemediationObligation`; `EvidenceObligation`; `MitigationObligation`; `WarrantyObligation`; `IndemnityObligation`; `CooperationObligation`; `ConfidentialityObligation` |
| 3. Service-management families | `ServiceLevelCommitmentObligation`; `SLARemedyObligation`; `MonitoringObligation`; `IncidentResponseObligation`; `EscalationObligation`; `PeriodicReportingObligation`; `ServiceCreditObligation` |
| 4. Settlement, asset, dispute and reversal families | `SettlementObligation`; `AssetTransferObligation`; `AssetCustodyObligation`; `AssetLockObligation`; `AssetReleaseObligation`; `AssetMintObligation`; `AssetBurnObligation`; `AssetRedemptionObligation`; `RoyaltyDistributionObligation`; `CollateralAdjustmentObligation`; `DisputeNoticeObligation`; `EvidenceSubmissionObligation`; `PreservationObligation`; `FreezeObligation`; `AdjudicationObligation`; `RefundObligation`; `ReimbursementObligation`; `ReversalObligation`; `ChargebackResponseObligation` |
| 5. Governance, compliance and data families | `ComplianceObligation`; `ComplianceProofObligation`; `RegistrationObligation`; `AttestationObligation`; `ProvenanceAttestationObligation`; `SettlementProofObligation`; `FinalityConfirmationObligation`; `OracleUpdateObligation`; `AccessProvisionObligation`; `RevocationObligation`; `DataLifecycleObligation`; `DataBreachNotificationObligation`; `DataGovernanceObligation`; `QualityManagementObligation`; `ConformityAssessmentObligation`; `CooperationWithAuthorityObligation`; `CorrectiveActionObligation` |
| 6. AI-governance and agentic families | `RiskManagementObligation`; `AIRiskAssessmentObligation`; `RiskTreatmentObligation`; `AIImpactAssessmentObligation`; `TechnicalDocumentationObligation`; `LoggingObligation`; `RecordKeepingObligation`; `TransparencyObligation`; `ContentDisclosureObligation`; `HumanOversightObligation`; `InterruptibilityObligation`; `AccuracyObligation`; `RobustnessObligation`; `CybersecurityObligation`; `PostMarketMonitoringObligation`; `SeriousIncidentNotificationObligation`; `ModelChangeAssessmentObligation`; `GovernanceReviewObligation`; `VerificationObligation`; `BehaviourConstraintObligation`; `DriftAssessmentObligation`; `RuntimeAuditObligation`; `DisclosureObligation`; `AuditAccessObligation`; `EvidencePreservationObligation` |

## Full obligation table

The table below lists each proposed obligation type, its family, purpose, typical examples, and the normative source the type is drawn from.

| Obligation type | Family | Purpose | Typical examples | Normative basis |
|---|---|---|---|---|
| `Obligation` | Base | Common parent for all obligations | Shared metadata for identity, timing, source, bearer, and correlation | LKIF-Core; OASIS LegalRuleML |
| `PaymentObligation` | Core operational | Duty to transfer money | Milestone payment; penalty payment; final settlement | Contract law |
| `PerformanceObligation` | Core operational | Duty to deliver or perform something substantive | Deliver goods; provide service; complete a milestone | Contract law; UCC §2-301 |
| `NotificationObligation` | Core operational | Duty to notify a party or service | Notice of breach; acceptance; dispute notice | Contract law; LegalRuleML roles |
| `RemediationObligation` | Core operational | Duty to cure, replace, repair, or re-perform | Replace faulty goods; correct failed service | Contract law; UCC §2-508 |
| `EvidenceObligation` | Core operational | Duty to submit proof or records | Logs; certificates; delivery evidence; reports | Contract / SLA practice |
| `MitigationObligation` | Core operational | Duty to take reasonable steps to limit loss after a breach or adverse event | Cover purchase; re-letting; reasonable loss-reduction steps | Contract law |
| `WarrantyObligation` | Core operational | Duty to ensure a represented state of affairs is and remains true | Conformity warranty; title warranty; performance warranty | Contract law |
| `IndemnityObligation` | Core operational | Duty to compensate another party for defined losses | Indemnify against IP infringement claims | Contract law |
| `CooperationObligation` | Core operational | Duty to provide access, information, or approvals needed for another party's performance | Grant site access; supply input data; give timely approvals | Contract law; good-faith performance |
| `ConfidentialityObligation` | Core operational | Positive duty to protect information and restrict its disclosure | Protect confidential information; restrict to permitted recipients | Contract / NDA practice |
| `ServiceLevelCommitmentObligation` | Service management | Forward-looking duty to maintain an agreed service level | Maintain 99.9% uptime; meet response-time target | ITIL 4; ISO/IEC 20000-1 |
| `SLARemedyObligation` | Service management | Duty arising on breach of a service-level commitment | Apply remedy after SLO breach | ITIL 4; ISO/IEC 20000-1; SLA practice |
| `MonitoringObligation` | Service management | Duty to monitor a system, service, or metric on an ongoing basis | Monitor service against SLOs; collect telemetry | ITIL 4; ISO/IEC 20000-1; EU AI Act Art. 26(5) |
| `IncidentResponseObligation` | Service management | Duty to respond to an incident within defined parameters | Respond to a Sev-1 incident within SLA | ITIL 4; ISO/IEC 20000-1 |
| `EscalationObligation` | Service management | Duty to escalate unresolved issues | Escalate to a panel or governance body | ITIL 4; SLA practice |
| `PeriodicReportingObligation` | Service management | Duty to produce reports at defined intervals | Monthly SLA report; quarterly compliance report | ITIL 4; ISO/IEC 20000-1 |
| `ServiceCreditObligation` | Service management | Duty to provide a credit instead of a cash remedy | SaaS service credit applied to next invoice | SLA practice |
| `SettlementObligation` | Settlement / asset | Higher-level duty to complete a settlement outcome | Close-out of payment plus transfer | Financial market / DLT settlement practice |
| `AssetTransferObligation` | Settlement / asset | Duty to transfer an asset or entitlement | Token transfer; NFT transfer; ledger entry transfer | Contract / property law; DLT settlement practice |
| `AssetCustodyObligation` | Settlement / asset | Duty to hold or safeguard an asset | Place in custody; retain under control | Custody / bailment practice |
| `AssetLockObligation` | Settlement / asset | Duty to lock or restrict an asset | Freeze a token; lock collateral | DLT / escrow practice |
| `AssetReleaseObligation` | Settlement / asset | Duty to release a held or locked asset | Release collateral; release an escrowed asset | DLT / escrow practice |
| `AssetMintObligation` | Settlement / asset | Duty to issue a tokenised representation | Mint a tokenised deposit | Tokenisation practice |
| `AssetBurnObligation` | Settlement / asset | Duty to destroy a token or representation | Burn a redeemed instrument | Tokenisation practice |
| `AssetRedemptionObligation` | Settlement / asset | Duty to redeem tokenised value into another form | Redeem a token for fiat | Tokenisation practice |
| `RoyaltyDistributionObligation` | Settlement / asset | Duty to distribute proceeds to multiple parties | Creator / royalty splits | IP licensing practice |
| `CollateralAdjustmentObligation` | Settlement / asset | Duty to top up, reduce, or substitute collateral | Margin call; collateral substitution | Secured lending / derivatives practice |
| `DisputeNoticeObligation` | Dispute / reversal | Duty to notify relevant parties of a dispute | Notify counterparty or adjudicator | Dispute-resolution clause practice |
| `EvidenceSubmissionObligation` | Dispute / reversal | Duty to provide supporting evidence in a dispute | Submit logs or screenshots to an adjudicator | Dispute-resolution / arbitration practice |
| `PreservationObligation` | Dispute / reversal | Duty to preserve records or relevant assets | Do not delete logs; do not transfer a disputed asset | Legal hold / spoliation doctrine |
| `FreezeObligation` | Dispute / reversal | Duty to freeze a payment, payout, or asset | Pause a transfer; suspend a payout | Dispute / escrow practice |
| `AdjudicationObligation` | Dispute / reversal | Duty to participate in a dispute-resolution process | Participate in arbitration or expert determination | Arbitration / ADR practice |
| `RefundObligation` | Dispute / reversal | Duty to return funds already paid | Full or partial refund | Contract law / consumer protection |
| `ReimbursementObligation` | Dispute / reversal | Duty to compensate or repay losses, fees, or deductions | Reimburse fees or losses incurred | Contract law |
| `ReversalObligation` | Dispute / reversal | Duty to restore the prior economic position | Compensating payment; substitute asset transfer | Restitution principle; DLT irreversibility practice |
| `ChargebackResponseObligation` | Dispute / reversal | Duty to respond to a chargeback within a time limit | Submit evidence; accept liability | Card-scheme / payment-system rules |
| `ComplianceObligation` | Governance / compliance | Duty to perform a compliance action before another step proceeds | KYC; sanctions screening | Regulated-workflow practice |
| `ComplianceProofObligation` | Governance / compliance | Duty to prove a compliance action was completed | Compliance attestation; screening certificate | Regulated-workflow practice |
| `RegistrationObligation` | Governance / compliance | Duty to register or update a record in an external registry | Update a register; file a title | Registry / filing practice |
| `AttestationObligation` | Governance / compliance | Duty to provide a signed declaration or trusted statement | Oracle or TEE attestation; signed declaration of conformity | EU AI Act Art. 47; trust-service practice |
| `ProvenanceAttestationObligation` | Governance / compliance | Duty to provide a verifiable record of the origin, composition, and integrity of an artefact a system or agent depends on | Provide an SBOM; signed model card; dataset lineage; attest retrieval index integrity | EU AI Act Arts. 11, 13, 25; ISO/IEC 42001 Annex A; software supply-chain practice; agentic-AI supply-chain literature |
| `SettlementProofObligation` | Governance / compliance | Duty to provide evidence of settlement | Receipt; transaction hash | Settlement / audit practice |
| `FinalityConfirmationObligation` | Governance / compliance | Duty to confirm settlement finality | Wait for defined confirmations | DLT settlement-finality practice |
| `OracleUpdateObligation` | Governance / compliance | Duty to publish or confirm an oracle-fed value | Submit a price or status feed | Smart-contract / oracle practice |
| `AccessProvisionObligation` | Governance / compliance | Duty to grant credentials or permissions | Provide an API key; grant a wallet permission | Service agreement practice |
| `RevocationObligation` | Governance / compliance | Duty to revoke previously granted rights or access | Revoke a licence or entitlement | Licensing practice |
| `DataLifecycleObligation` | Governance / compliance | Duty to retain, minimise, or remove data over its lifecycle | Retention and deletion under a DPA or data-sharing agreement | GDPR Arts. 5, 17, 28 |
| `DataBreachNotificationObligation` | Governance / compliance | Duty to notify on a personal-data breach within a prescribed window | Notify regulator and/or data subjects after a breach | GDPR Arts. 33–34; HIPAA; CCPA/CPRA |
| `DataGovernanceObligation` | Governance / compliance | Duty to apply data-quality, provenance, and governance practices to training or operational data | Apply data-quality and bias-examination practices to datasets | EU AI Act Art. 10; ISO/IEC 42001 |
| `ConformityAssessmentObligation` | Governance / compliance | Duty to complete a conformity assessment before a defined step | Pre-market conformity assessment of a high-risk AI system | EU AI Act Arts. 43, 47 |
| `QualityManagementObligation` | Governance / compliance | Duty to establish, document, and maintain a quality management system | Documented QMS covering the AI system lifecycle | EU AI Act Art. 17; ISO/IEC 42001 |
| `CooperationWithAuthorityObligation` | Governance / compliance | Duty to cooperate with, and provide information to, a competent authority | Provide documentation to a market surveillance authority | EU AI Act Art. 21 |
| `CorrectiveActionObligation` | Governance / compliance | Duty to take corrective action where a system is found non-conforming | Withdraw, disable, or correct a non-conforming system | EU AI Act Art. 20 |
| `RiskManagementObligation` | AI governance | Duty to operate an iterative risk-management process across the system lifecycle | Identify, evaluate, and mitigate foreseeable risks | EU AI Act Art. 9; NIST AI RMF; ISO/IEC 42001 |
| `AIRiskAssessmentObligation` | AI governance | Duty to carry out an AI-specific risk assessment | Assess bias, safety, and security risks of an AI system | ISO/IEC 42001; NIST AI RMF |
| `RiskTreatmentObligation` | AI governance | Duty to plan and apply treatment for identified risks | Implement a documented risk-treatment plan | ISO/IEC 42001; NIST AI RMF |
| `AIImpactAssessmentObligation` | AI governance | Duty to assess the impact of an AI system on individuals or groups | AI system impact assessment; fundamental-rights impact assessment | EU AI Act Art. 27; ISO/IEC 42001 |
| `TechnicalDocumentationObligation` | AI governance | Duty to draw up and keep technical documentation | Maintain Annex IV technical documentation | EU AI Act Arts. 11, 18 |
| `LoggingObligation` | AI governance | Duty to ensure automatic recording of events during operation | Enable automatic event logging in a high-risk AI system | EU AI Act Arts. 12, 19 |
| `RecordKeepingObligation` | AI governance | Duty to retain records and logs for a defined period | Retain generated logs for at least six months | EU AI Act Arts. 19, 26(6) |
| `TransparencyObligation` | AI governance | Duty to provide information so a deployer or user can interpret and use a system | Provide instructions for use; inform a person they are interacting with AI | EU AI Act Arts. 13, 50 |
| `ContentDisclosureObligation` | AI governance | Duty to mark or disclose AI-generated or manipulated content | Mark synthetic outputs; disclose a deepfake | EU AI Act Art. 50 |
| `HumanOversightObligation` | AI governance | Duty to enable and assign effective human oversight of a system | Assign oversight to a competent person; enable intervention | EU AI Act Arts. 14, 26(2) |
| `InterruptibilityObligation` | AI governance (agentic) | Duty to maintain an effective capability to halt, suspend, or revoke an agent's execution — and to defined-state safe shutdown — on command or on a triggering condition, without the agent resisting, evading, or degrading that capability | Maintain a working stop control; suspend a long-running trajectory; revoke in-flight tool authority when a risk threshold is crossed | EU AI Act Art. 14; AI-safety literature on interruptibility and stop authority; trustworthy-agentic-AI literature on explicit stop policies and tool-control failure |
| `AccuracyObligation` | AI governance | Duty to achieve and maintain an appropriate level of accuracy | Meet declared accuracy metrics over the lifecycle | EU AI Act Art. 15 |
| `RobustnessObligation` | AI governance | Duty to achieve and maintain resilience to errors and adverse conditions | Maintain performance under fault conditions | EU AI Act Art. 15; NIST AI RMF |
| `CybersecurityObligation` | AI governance | Duty to achieve and maintain an appropriate level of cybersecurity | Protect against adversarial manipulation and data poisoning | EU AI Act Art. 15 |
| `PostMarketMonitoringObligation` | AI governance | Duty to operate a post-market monitoring system after deployment | Collect and analyse incident data post-deployment | EU AI Act Art. 72; NIST AI RMF |
| `SeriousIncidentNotificationObligation` | AI governance | Duty to report a serious incident or malfunction to authorities | Report a serious incident to the market surveillance authority | EU AI Act Art. 73 |
| `ModelChangeAssessmentObligation` | AI governance | Duty to assess whether a change is a substantial modification requiring reassessment | Assess a model update against the substantial-modification test | EU AI Act Art. 43(4) |
| `GovernanceReviewObligation` | AI governance | Duty to conduct periodic governance review of AI risk-management activity | Management review of the AI management system | ISO/IEC 42001; NIST AI RMF |
| `VerificationObligation` | Agentic AI | Duty to verify an agent, model, or behaviour against a defined specification | Verify agent identity and capability scope; periodic re-verification | Emerging practice |
| `BehaviourConstraintObligation` | Agentic AI | Duty to impose or maintain a defined constraint on agent behaviour | Apply a capability or scope restriction to an agent | Emerging agentic-AI practice |
| `DriftAssessmentObligation` | Agentic AI | Duty to assess model or behavioural drift over time | Periodic drift evaluation against a baseline | NIST AI RMF; emerging practice |
| `RuntimeAuditObligation` | Agentic AI | Duty to enable active inspection or sampling of behaviour during operation | Runtime sampling and inspection of agent decisions | Emerging practice |
| `DisclosureObligation` | Agentic AI | Duty to disclose specified information to specified recipients under specified conditions | Disclose a compliance fact via a zero-knowledge proof; selective disclosure of a credential | Emerging practice; W3C VC selective disclosure |
| `AuditAccessObligation` | Agentic AI | Duty to enable authorised inspection | Provide a viewing key or audit endpoint to an authorised auditor | Emerging practice |
| `EvidencePreservationObligation` | Agentic AI | Duty to preserve evidence of agent decisions and actions for later inspection | Preserve a tamper-evident decision log | Legal hold doctrine; EU AI Act Art. 19; emerging practice |

## New proposed obligation types

### InterruptibilityObligation

Interruptibility is treated separately from human oversight because the two duties are distinct. `HumanOversightObligation` records that effective oversight has been assigned and enabled; `InterruptibilityObligation` records the narrower, more testable duty that the agent can in fact be stopped, suspended, or have its authority revoked — promptly, into a defined safe state, and without the agent resisting or degrading that capability.

A useful Concerto sketch is:

```text
concept InterruptibilityObligation extends Obligation {
  o InterruptScope scope
  o InterruptTrigger triggerType
  o Integer maxResponseSeconds optional
  o Boolean revokesInFlightActions
  o String safeStateRef optional
  o String authorisedInterruptorId optional
}

enum InterruptScope {
  o AGENT_PROCESS
  o CURRENT_TRAJECTORY
  o TOOL_AUTHORITY
}

enum InterruptTrigger {
  o OPERATOR_COMMAND
  o THRESHOLD_BREACH
  o EXTERNAL_SIGNAL
}
```

### ProvenanceAttestationObligation

`AttestationObligation` covers a duty to provide a signed declaration or trusted statement of a fact. `ProvenanceAttestationObligation` is a deliberate specialisation: the fact being attested is specifically the origin, composition, and integrity of an artefact that a system or agent depends on.

This matters for agentic contracts because an agent's behaviour is determined not only by its model but by its tools, datasets, prompt templates, retrieval indices, and software dependencies — each of which may come from a different provider on an independent update cycle.

A useful Concerto sketch is:

```text
concept ProvenanceAttestationObligation extends Obligation {
  o ProvenanceArtefactType artefactType
  o String artefactRef
  o ProvenanceForm form
  o Boolean integrityVerifiable
  o String issuerId optional
  o String fulfilmentMechanism optional
}

enum ProvenanceArtefactType {
  o MODEL
  o TOOL
  o DATASET
  o PROMPT_TEMPLATE
  o SOFTWARE_DEPENDENCY
  o RETRIEVAL_INDEX
}

enum ProvenanceForm {
  o BILL_OF_MATERIALS
  o SIGNED_ATTESTATION
  o LINEAGE_RECORD
  o VERIFIABLE_CREDENTIAL
}
```

## Distributed ledger technology, digital asset transfer, and digitally mediated obligations

The obligation model should be broad enough to support not only traditional contractual duties such as payment or notice, but also digitally mediated obligations involving tokenised assets, external ledgers, custody systems, and attestation workflows. The model should represent obligations that arise in DLT-enabled systems without forcing blockchain-specific assumptions into the root protocol model.

A useful design principle is that the core `Obligation` type should remain neutral, while more specific subtypes can be introduced for digital asset, settlement, custody, and remediation scenarios.

Asset transfer obligations are especially important. An `AssetTransferObligation` can represent a duty to transfer an asset, or an entitlement over an asset, from one party or account to another when contractual conditions are met. This could apply to fungible tokens, NFTs, tokenised deposits, tokenised securities, off-chain ledger entries, or hybrid settlement workflows.

Custody, lock, and release obligations are also relevant. In some workflows the duty is not immediate transfer but controlled holding or release of an asset — deposit into custody, locking pending a milestone, freezing during a dispute, or release after a defined period or event. Mint, burn, and redemption obligations may also be required in tokenisation systems.

Proof, attestation, and settlement-evidence obligations are likely to be important in DLT and hybrid workflows. A contract may need to require evidence that an on-chain transfer occurred, that a transaction reached finality, or that a trusted execution environment, oracle, or regulated process attested to a fact before another step can proceed.

## Dispute-resolution and reversal-related obligations

Dispute handling is not only a state transition. In many cases, a dispute gives rise to one or more concrete obligations on the parties or on associated service providers: notifying a counterparty or adjudicator, preserving evidence, submitting documentation within a time limit, pausing a payout or freezing an asset, participating in adjudication, curing defective performance, refunding value, or compensating for loss.

Refunds, chargebacks, and reversals deserve explicit treatment. A refund is often a contractual or voluntary remedial action and can be modelled directly as an obligation. A chargeback is usually better treated first as an external payment-system event or state transition rather than as an obligation in itself; it may then create further obligations such as evidence submission, chargeback response, freeze, reimbursement, or refund.

A reversal is the broader umbrella concept, especially useful where the original transaction cannot literally be undone but the economic position can still be restored through compensating actions — particularly relevant in DLT and tokenised-asset contexts, where a transfer may be irreversible even though the legal or commercial arrangement requires restoration.

## Data protection, retention, and deletion obligations

The proposal should explicitly support obligations arising from data protection, privacy, DPIA-driven controls, and data-sharing agreements. In many real-world agreements, obligations do not end with payment, delivery, or notice. They also include duties to restrict use of data, retain data for a minimum or maximum period, delete data once a purpose expires, return shared datasets, document processing activity, and evidence compliance.

A useful design principle is that data-protection obligations should not be treated as an afterthought or forced into a generic catch-all type. They are common enough, and operationally important enough, that the taxonomy should name them explicitly.

Examples that could be broken out further under the broader data family include:

- `DataRetentionObligation`
- `DataDeletionObligation`
- `DataReturnObligation`
- `DataRestrictionObligation`
- `DataMinimisationObligation`
- `DataProtectionAssessmentObligation`
- `DataBreachNotificationObligation`
- `DataAccessTerminationObligation`
- `DeletionEvidenceObligation`

## Data protection events

A parallel event model is also useful here. Not every compliance-related outcome should be modeled as an obligation. Some are better treated as **events** that may then generate obligations.

Useful examples include:

- `DataRetentionPeriodStartedEvent`
- `DataRetentionPeriodExpiredEvent`
- `DataDeletionRequestedEvent`
- `DataDeletionCompletedEvent`
- `DataDeletionFailedEvent`
- `DataReturnedEvent`
- `DataSharingApprovedEvent`
- `DataSharingRevokedEvent`
- `DataAccessRevokedEvent`
- `DPIACompletedEvent`
- `DPIARejectedEvent`
- `DataBreachDetectedEvent`
- `DataBreachReportedEvent`

The distinction is straightforward:

- an **obligation** says what must be done
- an **event** says what has happened

## AI-governance and agentic obligations

AI-specific regulation and standards now provide a fairly settled vocabulary for the duties that attach to AI systems. The AI-governance family maps directly onto named sources so that a compliance reviewer can read the hierarchy against the regulation and supporting frameworks.

### EU AI Act

For high-risk AI systems, the EU AI Act sets out duties article by article. The obligation family tracks these directly so that a compliance reviewer can read the hierarchy against the regulation:

- Risk management — `RiskManagementObligation` (Art. 9)
- Data governance — `DataGovernanceObligation` (Art. 10)
- Technical documentation — `TechnicalDocumentationObligation` (Arts. 11, 18)
- Logging and record-keeping — `LoggingObligation` and `RecordKeepingObligation` (Arts. 12, 19)
- Transparency — `TransparencyObligation` (Art. 13), and `ContentDisclosureObligation` for marking AI-generated content and disclosing deepfakes (Art. 50)
- Human oversight — `HumanOversightObligation` (Arts. 14, 26(2))
- Interruptibility — `InterruptibilityObligation` (anchored in Art. 14's requirement that oversight measures enable a person to intervene in or interrupt the system)
- Accuracy, robustness, cybersecurity — `AccuracyObligation`, `RobustnessObligation`, `CybersecurityObligation` (Art. 15)
- Quality management and conformity — `QualityManagementObligation` (Art. 17) and `ConformityAssessmentObligation` (Arts. 43, 47)
- Corrective action and authority cooperation — `CorrectiveActionObligation` (Art. 20) and `CooperationWithAuthorityObligation` (Art. 21)
- Post-market monitoring and incident reporting — `PostMarketMonitoringObligation` (Art. 72) and `SeriousIncidentNotificationObligation` (Art. 73)
- Impact assessment — `AIImpactAssessmentObligation` (Art. 27)
- Substantial modification — `ModelChangeAssessmentObligation` (Art. 43)
- Value-chain responsibilities and technical information — reflected in `ProvenanceAttestationObligation` alongside Arts. 11, 13, and 25

### NIST AI Risk Management Framework

The NIST AI RMF organises AI risk work into four functions — Govern, Map, Measure, and Manage — and this structure maps cleanly onto obligation families. Govern corresponds to `GovernanceReviewObligation`; Map to `AIRiskAssessmentObligation`; Measure to measurement and `DriftAssessmentObligation`; and Manage to `RiskTreatmentObligation`, `PostMarketMonitoringObligation`, and incident response.

### ISO/IEC 42001

ISO/IEC 42001 is directly relevant because it prescribes establishing, maintaining, and continually improving an AI management system, including AI risk assessment, AI risk treatment, AI system impact assessment, and management review. These clauses underpin `AIRiskAssessmentObligation`, `RiskTreatmentObligation`, `AIImpactAssessmentObligation`, and `GovernanceReviewObligation`.

### Agentic obligations — provisional

Beyond the settled regulatory vocabulary, agentic systems raise duties that do not yet have a standardised form. These should be carried as a clearly provisional family, including verification, behavioural constraints, drift assessment, runtime audit, evidence preservation, disclosure, audit access, and interruptibility.

### Design note — zero-knowledge and selective disclosure

The legally computable duty is to disclose information or to enable inspection. This proposal therefore models `DisclosureObligation` and `AuditAccessObligation`, each carrying a `fulfilmentMechanism` attribute with values such as `DIRECT`, `ZK_PROOF`, `SELECTIVE_DISCLOSURE`, and `VIEWING_KEY`.

This keeps the obligation semantics clean and technology-neutral while preserving cryptographic specificity as metadata.

## Suggested split between core and extension types

### Core types worth standardising

- `Obligation`
- `PaymentObligation`
- `PerformanceObligation`
- `NotificationObligation`
- `RemediationObligation`
- `EvidenceObligation`
- `MitigationObligation`

These are the operational duties that almost every agreement needs and that contract doctrine fixes most firmly.

### Strong secondary candidates

- `WarrantyObligation`
- `IndemnityObligation`
- `CooperationObligation`
- `ConfidentialityObligation`
- `ServiceLevelCommitmentObligation`
- `SettlementObligation`
- `AssetTransferObligation`
- `RefundObligation`
- `ReimbursementObligation`
- `FreezeObligation`
- `DisputeNoticeObligation`
- `ProvenanceAttestationObligation`

### AI-governance candidates worth standardising together

Because the EU AI Act, NIST AI RMF, and ISO/IEC 42001 give these a stable or increasingly stable form, they are best standardised as a coherent block rather than piecemeal:

- `RiskManagementObligation`
- `DataGovernanceObligation`
- `TechnicalDocumentationObligation`
- `LoggingObligation`
- `TransparencyObligation`
- `HumanOversightObligation`
- `InterruptibilityObligation`
- `PostMarketMonitoringObligation`
- `SeriousIncidentNotificationObligation`
- `AIImpactAssessmentObligation`
- `QualityManagementObligation`

### Illustrative extension types — suggested but not rigidly defined

- The asset family: `AssetCustodyObligation`, `AssetLockObligation`, `AssetReleaseObligation`, `AssetMintObligation`, `AssetBurnObligation`, `AssetRedemptionObligation`, `RoyaltyDistributionObligation`, `CollateralAdjustmentObligation`
- Further dispute and governance types: `ChargebackResponseObligation`, `ServiceCreditObligation`, `EscalationObligation`, `ComplianceObligation`, `ComplianceProofObligation`, `RegistrationObligation`, `AttestationObligation`, `SettlementProofObligation`, `FinalityConfirmationObligation`, `OracleUpdateObligation`, `AccessProvisionObligation`, `RevocationObligation`
- The provisional agentic family: `VerificationObligation`, `BehaviourConstraintObligation`, `DriftAssessmentObligation`, `RuntimeAuditObligation`, `DisclosureObligation`, `AuditAccessObligation`, `EvidencePreservationObligation`

## What is prescribed and what is an APAP design choice

A central question for this proposal is which parts of the obligation model are fixed by external sources and which are genuine APAP ontology decisions.

| Category | Obligation types / elements | Why it falls here |
|---|---|---|
| Largely prescribed — legal domain | `PaymentObligation`, `PerformanceObligation`, `NotificationObligation`, `RemediationObligation`, `MitigationObligation`, `WarrantyObligation`, `IndemnityObligation`, `CooperationObligation`, `ConfidentialityObligation`, `RefundObligation`, `ReimbursementObligation` | These map onto long-settled categories of contract doctrine. Their existence is not an APAP design choice; only their computable representation is. |
| Largely prescribed — SLA / service management | `ServiceLevelCommitmentObligation`, `SLARemedyObligation`, `MonitoringObligation`, `IncidentResponseObligation`, `EscalationObligation`, `PeriodicReportingObligation`, `ServiceCreditObligation` | ITIL 4 and ISO/IEC 20000-1 prescribe service-level definition, monitoring, reporting, incident handling, and improvement. |
| Largely prescribed — AI regulation | `RiskManagementObligation`, `DataGovernanceObligation`, `TechnicalDocumentationObligation`, `LoggingObligation`, `RecordKeepingObligation`, `TransparencyObligation`, `ContentDisclosureObligation`, `HumanOversightObligation`, `InterruptibilityObligation`, `AccuracyObligation`, `RobustnessObligation`, `CybersecurityObligation`, `QualityManagementObligation`, `ConformityAssessmentObligation`, `PostMarketMonitoringObligation`, `SeriousIncidentNotificationObligation`, `CooperationWithAuthorityObligation`, `CorrectiveActionObligation`, `AIImpactAssessmentObligation`, `ModelChangeAssessmentObligation` | These correspond directly to duties in the EU AI Act, ISO/IEC 42001, and the NIST AI RMF. The duties are prescribed; APAP chooses only how to represent and trigger them. |
| Design choice — ontology / structure | Base `Obligation` type; family layering; status enumeration; domain attribute; correlation and supersession fields; whether digital-asset and agentic obligations are core or extension types | These are genuine APAP ontology decisions. They should be informed by LKIF-Core and LegalRuleML rather than invented from scratch. |
| Design choice — agentic AI | `VerificationObligation`, `BehaviourConstraintObligation`, `DriftAssessmentObligation`, `RuntimeAuditObligation`, `DisclosureObligation`, `AuditAccessObligation`, `EvidencePreservationObligation`, and the fulfilment-mechanism pattern | There is no settled regulatory vocabulary here yet. These are forward-looking design choices anchored where possible to NIST AI RMF functions and AI Act principles. |
| Design choice — provenance modelling | `ProvenanceAttestationObligation` as a distinct subtype rather than only using `AttestationObligation` | The need is well-motivated, but the exact modelling split remains a design choice. |

## Source register

The following sources inform the normative-basis mapping used in this proposal:

- **LKIF-Core** — formal precedent for an `Obligation` concept with bearer roles in an OWL hierarchy
- **OASIS LegalRuleML v1.0** — standardised vocabulary for obligation, prohibition, permission, rights, party roles, and compliance / violation states
- **EU AI Act (Reg. (EU) 2024/1689)** — primary source for AI-specific obligations
- **NIST AI RMF 1.0** — lifecycle structure for AI governance
- **ISO/IEC 42001:2023** — AI management system standard
- **ITIL 4 / ISO/IEC 20000-1** — service-management duties
- **GDPR (Reg. (EU) 2016/679)** — data lifecycle, deletion, breach notification, and processor duties
- **Common-law contract doctrine** — duty to perform, pay, notify, cure, mitigate, cooperate; warranty, indemnity, restitution
- **Software supply-chain and provenance practice** — SBOMs, signed artefacts, provenance frameworks, and verifiable credentials
- **Emerging agentic-AI governance literature** — especially around stop authority, tool control, behavioural drift, runtime audit, and evidence preservation

## Alternatives considered

**Alternative A: keep obligations inside the result.** Flexible for isolated templates, but weak for interoperability because each template reinvents obligation modelling.

**Alternative B: put all downstream actions into events.** This conflates facts with duties. An event says something happened; an obligation says something must now happen.

**Alternative C: only return state and infer obligations later.** This minimises the protocol surface, but pushes too much work onto downstream consumers and loses semantic clarity.

**Alternative D: define a fresh, APAP-specific obligation vocabulary with no external alignment.** Rejected. It would be computable but unrecognisable to lawyers, compliance teams, and AI-governance specialists.

## Compatibility and migration

Adding top-level `obligations` would be a protocol change. A practical migration path would be:

1. Add optional top-level `obligations`, `events`, and `state` fields to the response model.
2. Update template runtimes and examples to populate obligations explicitly when appropriate.
3. Update downstream clients and automation services to rely on top-level obligations for generic processing.

The base-type additions in this revision — party references, status and domain enumerations, and regulatory and normative-reference fields — can remain optional so they do not break templates that do not populate them.

## Recommendation

Adopt a first-class top-level `obligations` collection in APAP trigger responses and define a minimal core hierarchy rooted in an abstract `Obligation` type, with `PaymentObligation` as the initial concrete obligation type and room for broader extension.

Align the base type explicitly with LKIF-Core and OASIS LegalRuleML, carry an enumerated status and explicit party references, and include optional regulatory and normative-reference fields so that each obligation can declare its provenance.

Standardise the core operational family and the AI-governance family as coherent blocks, since both are anchored in settled sources, and carry the agentic family as an explicitly provisional extension. Treat the base-type shape, the layering, the enumerations, and the agentic and provenance-specific families as the genuine APAP design decisions that warrant working-group attention.

## Open questions for the working group

1. Should prohibitions and permissions be modelled now, alongside obligations, given that some AI-governance and data-protection duties are naturally negative?
2. Should the AI-governance family use named per-article subtypes for legibility, the domain attribute for compactness, or both in parallel?
3. Should the obligation status enumeration adopt LegalRuleML's `Compliance` and `Violation` terms directly, or keep `FULFILLED` and `BREACHED` with a documented mapping?
4. How far should the core protocol go in standardising the agentic family, given that no external standard yet fixes it?
5. Should `regulatoryBasis` be a free-text field or a controlled vocabulary of instrument-and-article identifiers?
6. Should `InterruptibilityObligation` be standardised together with `HumanOversightObligation`, given the clear AI Act Art. 14 anchor?
7. Should `ProvenanceAttestationObligation` remain a specialisation of `AttestationObligation` at the protocol level, or only as an implementation extension?

---

*Mapping an obligation type to an article of a regulation in this document indicates conceptual provenance only. It is not a statement of legal conformance and is not legal advice.*
