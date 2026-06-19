# Part 2: Engineering Clinical Reasoning

---

# Chapter 5: Moving Beyond Billing: The Problem-Oriented Medical Record (POMR)

## 5.1 The Billing-Shaped Form

Veterinary practice management systems have historically been designed around a single, deceptively simple requirement: generate a bill. Every field, every dropdown, every required validation in a legacy PMS traces back, directly or indirectly, to a line item on an invoice. This is the "billing-shaped form"—a data entry interface optimized for financial output rather than clinical reasoning.

The consequence is structural, not merely ergonomic. A clinician working inside a billing-shaped system is forced to translate associative, parallel, context-rich clinical reasoning into a linear sequence of code selections. The patient presented with acute vomiting, guarded abdomen, and elevated temperature does not fit neatly into a single problem code; the clinician is thinking about dehydration status, analgesic requirements, differential diagnoses, surgical options, and client communication simultaneously. The billing-shaped system asks for one code at a time, in a fixed order, with a charge attached.

This is not a failure of individual software vendors. It is a failure of architectural intent. When the primary data model of a clinical system is the invoice line, the clinical record becomes a dependent variable—a narrative justification generated after the financial decision has already been made.

VetSorcery was designed from the ground up to invert this relationship.

## 5.2 The POMR as System Architecture

The Problem-Oriented Medical Record is not a new concept. Larry Weed introduced it in the 1960s as a response to exactly this problem: the disconnection between the clinician's organized reasoning and the fragmented, source-oriented record that resulted from episodic documentation. In Weed's model, the patient record is organized around a **problem list**—a structured set of active health issues—and every subsequent finding, assessment, and plan is linked back to the relevant problem.

VetSorcery implements POMR not as a documentation convention but as a **first-class architectural primitive**.

### The Flat SOAP Model

The canonical clinical data structure in VetSorcery is defined in the system's data model specification:

```
clinics/{clinicId}/patients/{patientId}/soaps/{soapId}
```

Each SOAP note contains:
- `problemId`: a direct reference to the originating problem
- `subjective`: the client-reported history and presenting complaint
- `objective`: physical examination findings and measured data
- `assessment`: the clinician's synthesis and differential
- `plan`: the treatment plan, prescriptions, and follow-up
- `source`: whether the note was created manually or by the AI voice scribe
- `mutationId`: a unique idempotency key for every write

The critical design decision is the **flat collection** for SOAP notes. Previous designs attempted to nest SOAP entries under problem documents (`problems/{id}/soap_notes/{id}`). This nesting created query performance problems and, more importantly, created a false hierarchy: a SOAP note is not owned by a problem in the same way a comment is owned by a post. A single SOAP note often addresses multiple problems. A flat collection queried by `problemId` preserves both the linkage and the independence of the clinical record.

### Idempotency as a Clinical Requirement

Every write to the clinical domain in VetSorcery carries a `mutationId`. This is not a database optimization. It is a clinical safety feature.

Consider the AI voice scribe. When VetSorcery's ambient listening system generates a SOAP note from a clinical conversation, it writes that note to Firestore. If the network hiccups and the write is retried, the system must not create a duplicate SOAP entry. Without idempotency, the clinical record contains two nearly identical notes for the same encounter, and subsequent billing logic, problem list updates, and clinical reasoning built on top of that record become unreliable.

The `mutationId` solves this at the architectural level. Every retry carries the same identifier. The Clinical Command Processor—the single authoritative consumer of clinical intents—deduplicates writes before they reach the database. The result is a clinical record that is both append-only and deterministic: you can reconstruct every state change from the event log, and you can trust that each event represents a unique clinical decision.

## 5.3 The Clinical Command Store

VetSorcery's console does not mutate financial state directly. When a clinician documents a treatment plan in the SOAP form, that plan is written as a **command**—an immutable log entry representing intent, not state.

The flow is:
1. **SOAPForm** parses the `plan` field, extracting billable items via AI/NLP
2. The clinician reviews and confirms the parsed items (human-in-the-loop)
3. **SOAPForm** writes a command document to `exams/{id}/commands` with type `BILL_FROM_PLAN`
4. The **Clinical Command Processor**—a single authoritative consumer—reads pending commands and applies them to the financial state
5. The `BillFromChart` pane observes the resulting state projection and updates the invoice

This separation is not an engineering indulgence. It is the mechanism that makes VetSorcery's billing deterministic and auditable. Every financial mutation has a corresponding command document that records who decided what, when, and based on which clinical documentation. If a billing question arises—why was this procedure added to the invoice?—the answer is not buried in UI state or inferred from database mutations. It is explicitly recorded in the command log, linked to the SOAP note that generated it.

### The Event-Log + Projection Paradigm

VetSorcery operates as an **Event-Log + Projection** architecture, not a standard CRUD system.

- **Entities** are stateful objects: patients, problems, invoices
- **Events** are immutable clinical facts: SOAP notes, command intents
- **Projections** are dynamic views built from the event stream:
  - The POMR view projects SOAP notes grouped by `problemId`
  - The Billing view projects clinical plans translated into financial items

This architecture has profound implications for clinical data integrity. Because the event log is append-only and immutable, the clinical record is also append-only. You can never accidentally overwrite a SOAP note; you can only append a new note that corrects or supersedes it. The full history of clinical reasoning is preserved by design, not as a feature that must be explicitly enabled.

For veterinary practices, this is not merely a technical preference. Medical records are legal documents. An append-only, auditable event log is the strongest possible foundation for clinical record-keeping.

## 5.4 PHI Sovereignty and Multi-Tenant Isolation

Clinical data requires more than application-level access control. VetSorcery enforces data isolation at two layers simultaneously:

1. **Client-side scoping**: The `getClinicId()` fallback logic ensures that the UI loads the correct clinic context even in multi-tab or end-to-end testing scenarios. This prevents cross-tenant data leakage due to client-side state errors.

2. **Firestore security rules**: The `isClinicMember(clinicId)` rule prevents any cross-tenant read or write at the database layer. If a client is misconfigured or a request is forged, the database returns `Access Denied` rather than leaking data.

The system's security claim is deliberately strong: data isolation is **mathematically enforced** at the database layer. Client-side misconfiguration cannot result in data leakage because the database itself will reject the request. This is not a guarantee that can be made by most practice management systems, particularly those that rely on application-level filtering for tenant separation.

## 5.5 The Problem with "Billing-Shaped" Alternatives

The current market for veterinary practice management software is dominated by systems that inherited their data model from accounting software. Their problem lists, if they exist at all, are secondary interfaces—optional fields attached to visit records rather than the organizing principle of the clinical record.

The practical consequence is that veterinarians using these systems must reconstruct the clinical reasoning context each time they open a patient record. The problem list, if it exists, is out of date. The previous SOAP notes are buried in a chronological list with no organizational structure. The clinician is starting from scratch, every time, because the system has not preserved the problem-oriented structure that would allow them to pick up where they left off.

VetSorcery's Flat SOAP model, driven by the POMR, solves this by making the problem list the primary navigation structure for the clinical record. Every SOAP note is linked to a problem. Every problem links back to its SOAP history. The clinician opens a patient record and sees, immediately: what is going on with this patient, chronologically organized by clinical problem, with the most recent assessment and plan surfaced at the top.

This is not a UI preference. It is a redesign of how clinical memory is stored and retrieved.
