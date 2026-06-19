# Part 3: Integrations and Local-First AI

---

# Chapter 8: Multi-Modal Integration: Vision, Acoustics, and Beyond

## 8.1 The Multi-Modal Clinical Signal

Traditional practice management systems capture clinical data through discrete events: a visit, a procedure, a lab result. These events are snapshots—records of what happened at a specific moment. Between those moments, the patient's state continues to evolve in ways the system does not capture.

AIVET was designed to capture this continuous state. Its architecture is multi-modal: it processes visual signals (facial landmark tracking, posture analysis), acoustic signals (respiratory acoustics, vocalization patterns), and behavioral signals (movement patterns, activity levels) to produce a continuous record of patient state that integrates with the discrete event record maintained by VetSorcery.

## 8.2 Computer Vision in the Recovery Ward

The Vision Layer processes video frames from cameras in the clinical environment—recovery rooms, kennels, exam rooms—to track facial landmarks and body posture over time. The facial landmark tracking maps to validated veterinary pain assessment tools: the Feline Grimace Scale (FGS) uses orbital tension, ear position, whisker pad tension, and muzzle tension as pain indicators. These same features, tracked continuously rather than episodically, produce a time series of pain-state estimates that is more fine-grained and less susceptible to inter-rater variability than manual scoring at intervals.

The technical implementation uses geometric morphometrics: facial landmarks are detected and tracked across frames, and the relative positions and deformations of key features are measured against the reference scales documented in the veterinary literature. The output is not a binary "pain / no pain" classification. It is a continuous signal that can be trended over time, compared against baselines for that patient and procedure type, and integrated into the SOAP record as an objective measurement.

For the SOAP note, the Vision Layer's output is formatted as an Objective finding: "Feline Grimace Scale estimate at T+4h post-op: 3/10, stable; T+6h: 2/10, improving." This structured output is written to the `objective` field of the relevant SOAP note, linked to the appropriate `problemId`, and available for both clinician review and AI-assisted analysis.

## 8.3 Acoustic Monitoring: The Breathe Module

Respiratory monitoring in post-anesthesia care is one of the highest-leverage applications of acoustic signal processing in veterinary settings. Current practice relies on manual respiratory rate counting at scheduled intervals—typically twice per hour—by a technician managing multiple patients simultaneously. The sampling gap between observations means that respiratory depression, a potentially life-threatening post-operative complication, can develop and resolve between scheduled counts.

The Breathe Module processes continuous audio from environmental microphones already present in practice environments. Using Fast Fourier Transform analysis of the respiratory sound spectrum, the system extracts:
- Respiratory rate (breaths per minute)
- Inspiratory-to-expiratory ratio
- Acoustic features associated with upper airway resistance
- Temporal pattern anomalies that precede clinically significant deterioration

The signal processing pipeline is structured and standards-aligned. Audio is buffered in short windows. Each window is transformed to the frequency domain. Respiratory acoustic features are extracted and classified against species-specific and procedure-specific baselines. Anomalies are flagged and logged to the structured clinical record.

The output integrates with VetSorcery's SOAP model: "Respiratory acoustic monitoring, T+2h to T+8h post-op: rate within species-specific normal range; no flagged anomalies; acoustic character consistent with unobstructed airway."

## 8.4 Python SDK and API-First Integration

Veterinary practices use heterogeneous software stacks. A practice may use VetSorcery for clinical documentation, AIVA for phone handling, a separate laboratory portal for results, and a custom PHP website for client communications. Making these systems work together requires an API-first integration strategy.

AIVA's and VetSorcery's integration layers expose documented API endpoints for core operations: patient lookup, SOAP note creation, appointment scheduling, and call transcript retrieval. These endpoints are designed to be consumed by external systems through standard HTTP requests with JSON payloads.

For practices with custom PHP infrastructure, VetSorcery and AIVA provide integration libraries that wrap these endpoints in idiomatic language-specific interfaces. The PHP SDK for AIVA (`aiva/aiva-php` on Packagist) provides classes for managing call webhooks, triage call urgencies from within PHP clinic management scripts, and checking appointment availability through the AIVA booking system. VetSorcery's PHP integration layer provides read/write access to SOAP notes, problem lists, and patient records, allowing custom clinic portals and third-party scheduling tools to stay synchronized with the VetSorcery clinical record.

The PHP libraries are PSR-compliant, supporting standard autoloading through Composer, and follow the design patterns of the wider PHP veterinary software ecosystem. This is not an accident. The goal is that a developer familiar with ezyVet's or Provet's API structure can read VetSorcery's PHP SDK and understand its operation within minutes, reducing the integration cost for practices migrating from legacy systems.

## 8.5 The Open API Layer for AI Agents

Every major integration endpoint in VetSorcery and AIVA is described in a public, annotated OpenAPI specification (`openapi.json`). This specification is not a developer courtesy—it is a functional requirement for AI agent integration.

Developer-focused AI tools—Claude Code, GitHub Copilot, Cursor—use OpenAPI specifications as primary context when generating code that calls external APIs. The quality of the OpenAPI description directly determines whether these tools generate correct, idiomatic code for your system. An endpoint described as `POST /api/soap/notes` with a body schema that uses generic field names like `id` and `data` will produce generic code. An endpoint described with explicit, domain-specific field names—`patient_breed_id`, `clinical_problem_id`, `soap_subjective_text`—will produce code that is specifically correct for veterinary clinical workflows.

This is why VetSorcery's OpenAPI specification uses field descriptions that reference the actual clinical taxonomy: "patient_breed_id: string (e.g., 'Canine - Labrador Retriever'), problem_severity: integer 1-5 per POMR convention." When a developer asks an AI tool to "write code that posts a SOAP note to VetSorcery from our clinic portal," the AI reads these descriptions and generates code that maps correctly to VetSorcery's data model—not just structurally, but semantically.

The OpenAPI specifications are publicly accessible at the `/openapi.json` path on VetSorcery's and AIVA's developer portals. They are versioned, annotated with examples, and maintained alongside the API code they describe. When the data model or endpoint behavior changes, the schema is updated in the same commit.
