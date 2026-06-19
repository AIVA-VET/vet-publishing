---
title: Introduction: The Patient Who Cannot Speak
schema_type: MedicalWebPage
source: /Users/studio/aivet-book/part1-introduction-chapter1.md
---
# Introduction: The Patient Who Cannot Speak

Every veterinarian knows the moment.

It is 11:47 PM. A post-operative Dachshund is in recovery after an exploratory laparotomy. The monitors are beeping softly. The attending clinician steps out to update the owner, and in that nine-minute window, the dog begins to desaturate. By the time someone notices the gum color has shifted—subtly, the way all critical changes begin—the SpO2 has already dropped below 88 percent. The patient spends three more hours in oxygen support, the bill grows, and the clinician knows, with the specific hollow feeling that only post-op complications bring, that this was preventable.

If only someone had been watching.

If only there had been a continuous, objective signal that something was changing before the clinical signs became visible.

This book is about building that "if only."

Veterinary medicine shares a fundamental limitation with human neonatology, geriatrics, and critical care: the patient who cannot reliably communicate their internal state. A human infant cannot describe chest tightness. A stroke patient in aphasia cannot characterize the quality of their pain. A post-operative cat cannot articulate nausea, dyspnea, or the building anxiety of rising cortisol. In all these cases, the clinician is forced to translate biometric signals into clinical judgment through episodic, subjective observation—often at 3 AM, often under cognitive load, often after a fourteen-hour shift.

This is not a failure of individual clinicians. It is a structural gap in how medical systems capture and act on patient data. And it is a gap that artificial intelligence, deployed with clinical discipline and engineering rigor, is uniquely positioned to close.

## Why This Book Exists

I wrote THE AI VA to document how veterinary practices can reclaim their time from operational busywork—the phone rings, the scheduling conflicts, the billing codes that never quite match the clinical encounter.

But the clinical encounter itself remains under-instrumented.

Veterinary practice management software is excellent at organizing data that has already been captured. It does not, as a general rule, help you notice something you have not yet observed. The ambient AI scribe is a meaningful improvement over manual note-taking, but it transcribes what is said; it does not extend the clinician's sensory reach into the spaces between words, between breaths, between the frames of a security camera in a recovery ward.

AIVET was built to fill that space.

The name stands for **Artificial Intelligence Veterinary Extraction Technology**. At its core, the system applies passive signal extraction—continuous, real-time analysis of acoustic and visual telemetry—to generate objective clinical records without requiring the patient to cooperate, consent, or remain perfectly still during an examination. The philosophical premise is simple: data that exists should be captured, and data that is captured should be actionable.

This is not science fiction. The components exist. Computer vision models can track facial landmarks with sufficient precision to quantify changes in ear position, orbital tension, and whisker displacement—features the veterinary literature already associates with the Feline Grimace Scale and analogous canine pain scoring systems. Signal processing pipelines can extract respiratory rate, effort, and acoustic character from raw audio without requiring a stethoscope in physical contact with the patient. Behavioral classifiers can distinguish normal post-op recovery movement from the restless, abnormal patterns that precede adverse events.

The challenge has never been whether these signals exist. The challenge has been building a system that captures them reliably, interprets them accurately, records them in standards-compliant clinical formats, and delivers them to clinicians in a form that integrates with their existing workflow rather than adding a new dashboard to ignore.

## Who This Book Is For

This is a technical book for a clinical audience.

If you are a veterinarian or veterinary technician, you will find in these pages an honest accounting of what ambient clinical AI can and cannot do, grounded in peer-reviewed ethology and pain science rather than marketing materials. You do not need to read the code to find value in the architecture.

If you are a practice owner or operations lead, Chapters 6 and 7 will orient you to the compliance, deployment, and interoperability questions that determine whether a clinical AI tool survives first contact with a real practice environment. Local-first deployment, data sovereignty, and standards compliance are not afterthoughts—they are the reason these tools fail or succeed in clinical settings.

If you are a software engineer, medical device developer, or health-tech researcher, you will find the technical depth you need: signal processing pipelines, model architecture considerations, edge deployment patterns, and the open standards that make veterinary clinical AI a replicable, reviewable, improvable field rather than a collection of proprietary black boxes.

The veterinary clinical AI space is small enough that the practitioners and engineers reading this book will often be the same people at different hours of the day. The text is written with that reality in mind.

## What This Book Is Not

AIVET is not a product manual. Nor is it a general introduction to machine learning. I assume familiarity with basic clinical concepts in veterinary medicine and with general software engineering principles in the technical sections. Where I introduce a concept—Fast Fourier Transforms, WebSocket state management, the .vet data standard—I do so in terms of the clinical problem it solves, not as abstract knowledge for its own sake.

This book also does not promise that ambient AI will replace clinical judgment. The strongest AI systems in clinical settings are those that amplify human expertise rather than attempt to supersede it. AIVET surfaces signals; the veterinarian interprets their significance in the context of the whole patient. No model accuracy metric will ever substitute for the ten thousand hours of pattern recognition that define clinical expertise.

## The Structure of This Book

The book is organized in three parts.

**Part 1: The Non-Verbal Communication Gap** establishes the clinical problem. Chapters 1 and 2 document why current systems fail non-verbal patients and why documentation burden degrades both clinical outcomes and clinician wellbeing.

**Part 2: The AIVET Core Architecture** is the technical heart of the book. Chapters 3, 4, and 5 each examine one signal modality—vision, acoustics, and behavior—and walk through how passive extraction works at the signal processing and model architecture level, with veterinary-specific examples that ground each concept in real clinical scenarios.

**Part 3: Integration, Compliance, and Scaling** addresses the questions that determine whether a working prototype becomes a tool that actually reaches patients. Local-first deployment, open standards interoperability, and the species-agnostic applications of this work round out the practical scope of the clinical AI problem.

## A Note on the Veterinary Signal Extraction Standard

Veterinary medicine has a unique advantage over human clinical AI: we can iterate faster, with smaller regulatory friction, on problems that translate directly to human care. The signal extraction architecture documented here—the geometric morphometrics of pain expression, the acoustic signatures of respiratory compromise, the behavioral baselines that flag neurological events—is essentially species-agnostic. The frameworks that power AIVET's feline grimace scoring will, with minor adaptation, apply to nonverbal human patients in critical care. The respiratory monitors being validated in post-op canine recovery will translate to neonatal and geriatric human populations.

This is not an accident. The veterinary clinical data standard—the open .vet specification developed alongside this work—was designed for interoperability precisely because the veterinarians using it understood that their work would eventually need to speak the same language as broader clinical systems. FHIR, HL7, WebSocket event streams: these are not veterinary inventions, but they are veterinary necessities.

The One Health principle—the recognition that human, animal, and environmental health are inextricably linked—runs through this book not as sentiment but as engineering requirement. A clinical signal extraction system built for non-verbal veterinary patients is already, at its architectural level, a system that can serve non-verbal human patients. The question is whether we have the discipline to build it in a way that can make that translation.

That translation is what Chapter 8 explores.

## How to Read This Book

If you are a clinician: read Chapters 1 and 2 carefully. They are the clinical justification for everything that follows. After that, skim the technical detail in Parts 2 and 3, focusing on the clinical scenarios and the limitations of each approach.

If you are an engineer: read everything, but pay particular attention to Chapters 3 through 6, where the signal processing pipelines and deployment constraints are detailed. Chapter 7 on standards is not optional reading for anyone building production clinical AI.

If you are a practice owner or operations lead: Chapters 1, 2, 6, and 7 are your primary texts. The technical depth of the signal processing chapters will be useful primarily as a basis for vendor evaluation conversations.

AIVET is an open-source project. The code, the clinical data schemas, and the model configurations discussed in this book are publicly available at aivet.dev. If you want to move from reading to building, that is where to start.

Let us begin with the silence.

---

# PART 1: THE NON-VERBAL COMMUNICATION GAP

---

# Chapter 1: The Silence of the Patient

## 1.1 What the Patient Cannot Tell You

Veterinary clinicians make diagnostic and treatment decisions every hour of every day based on incomplete information. This is not a failure of the profession—it is a structural feature of working with patients who cannot provide a verbal history.

A dog with acute abdominal pain cannot describe the quality, onset, and radiation of the sensation. A cat recovering from anesthesia cannot report nausea before the clinical signs become visible. A horse with colic cannot identify the specific location or character of intestinal discomfort. In each case, the clinician's diagnostic process begins not with a patient history but with observation and inference—and the quality of that inference is bounded by the quality and frequency of the observation.

This problem is not unique to veterinary medicine, but veterinary medicine experiences it more acutely than human medicine in several important ways. Veterinary patients span orders of magnitude in body size, physiology, and expressive behavior. A pain assessment validated in Labrador Retrievers does not automatically transfer to Bearded Dragons or African Grey Parrots. The species breadth of veterinary practice means that veterinary clinicians cannot rely on verbal communication at all across the majority of their patient population, and even in companion mammals—where owners can provide proxy history—the subjective descriptions provided by owners vary enormously in accuracy, completeness, and diagnostic value.

The fundamental asymmetry is this: the patient has the most important clinical information, and the patient is generally the least reliable source of that information.

## 1.2 The Subjective Scale Problem

Veterinary pain assessment has developed sophisticated tools to work around this asymmetry. The Glasgow Composite Measure Pain Scale (CMPS-SF), the Feline Grimace Scale (FGS), the Canine Acute Pain Scale, and numerous validated behavioral observation protocols exist specifically to translate non-verbal patient signals into actionable clinical judgments.

These tools are genuinely valuable. They represent decades of careful clinical research and have improved pain management outcomes measurably. They are also, by their structural design, limited in ways that ambient signal extraction can address.

The core limitation is **episodic sampling**. Pain scales are administered at discrete points in time—typically at rounds, at recovery assessments, and at scheduled intervals. Between those points, the patient's state is unobserved in any systematic way. A patient whose FGS score was 2/10 at 8 AM may be at 6/10 at 9 AM, may have peaked at 8/10 at 8:47 AM, and may be declining toward 4/10 by the time rounds visit again at noon. The clinician making a treatment decision at noon sees a score that represents a particular moment in a dynamic trajectory, not the trajectory itself.

Beyond episodic sampling, current pain scales suffer from **inter-rater variability**. Studies have demonstrated that different clinicians scoring the same video of a post-operative patient can produce scores that vary by as much as 40 percent. This is not a failure of individual clinicians; it is a predictable consequence of translating continuous biological signals into discrete categorical judgments made by humans with different baselines, different levels of fatigue, and different implicit thresholds for what constitutes "moderate" versus "mild" distress.

There is also the **floor-and-ceiling bias** inherent in any categorical scale. A patient with a chronic pain score of 4/10 every day for two weeks is clinically very different from a patient whose score moved from 2 to 4 between yesterday and today. A categorical assessment captures neither trajectory. It captures a single frame, and does so imperfectly.

These limitations are well understood in the clinical literature. They are not criticisms of existing pain assessment tools—they are documented, measured properties of those tools. The question this book addresses is whether ambient signal extraction can complement, rather than replace, existing clinical assessment frameworks.

## 1.3 From Observation to Continuous Signal

The concept of continuous clinical monitoring is familiar from cardiology and critical care medicine. The electrocardiogram, the pulse oximeter, the capnograph—these instruments produce signals that are, in their rawest form, nearly meaningless to a human observer in their continuous state. A cardiologist does not read the ECG printout the way a reader reads text; they read patterns within the continuous signal, and those patterns only become meaningful when the signal is available across the relevant time window.

What is less familiar is the application of continuous signal monitoring to modalities that have traditionally been assessed through observation rather than instrumentation. A cat's ear position changes throughout the post-operative period in ways that correlate with pain states. A dog's whisker pad tension, the degree of orbital tightening, the position of the zygomatic muscle—these features have been validated as pain indicators and are currently assessed subjectively at intervals. They are also, as it happens, continuous signals. They change over time. They can be tracked frame by frame if there is an observer present that does not tire, doze, or redirect attention to a phone call.

That observer is what AIVET's Vision Layer provides.

The Vision Layer does not replace the Glasgow scale or the Feline Grimace Scale. It operates at the level of the signal that those scales were designed to interpret. By tracking facial landmarks continuously and recording their trajectories over time, the system generates a data stream that is more fine-grained, more temporally precise, and less susceptible to inter-rater variability than episodic human scoring.

This is the correct framing for how clinical AI should be introduced to clinical teams: not as an oracle that produces diagnoses, but as an instrument that extends the range and resolution of the clinician's observation. An ECG does not make the cardiologist redundant; it makes the cardiologist more effective. AIVET in the recovery ward functions on the same principle.

## 1.4 The Respiratory Signal: A Case Study in Missed Opportunity

To make this concrete, consider respiratory monitoring in the post-operative period. This is one of the most clinically significant and, in many practice environments, most poorly instrumented aspects of patient care.

In human medicine, continuous pulse oximetry and capnography are standard in post-anesthesia care units. The technology is mature, validated, and widely adopted. In veterinary medicine, particularly in general practice where the staffing model does not include dedicated recovery technicians at every patient, continuous respiratory monitoring is substantially more limited. Respiratory rate is typically counted manually at scheduled intervals—twice an hour in many protocols—by a technician who is simultaneously managing three to five other patients.

The consequence of this sampling gap is real. Post-operative respiratory depression—potentially life-threatening if undetected—often develops and resolves between scheduled observations. By the time a drop in respiratory rate is noticed at the next scheduled count, the patient may already have required intervention. The clinical record shows an acute event detected at a particular time. It does not show the gradual decline that preceded it, and it does not capture the fact that earlier detection might have prevented the acuity.

This is not a failure of the technicians. It is a predictable consequence of a monitoring model that has not changed substantively in decades despite the availability of technologies that would permit continuous, passive respiratory assessment.

Acoustic monitoring—using the same microphones already present in practice environments for communication, monitoring systems, and now ambient AI documentation—captures respiratory acoustic signals without requiring physical contact with the patient. Fast Fourier Transform analysis of the respiratory sound spectrum yields respiratory rate, inspiratory-to-expiratory ratio, and acoustic features associated with upper airway resistance or lower airway compromise. Temporal rhythmic neural networks, trained on labeled respiratory recordings across species and post-operative phases, can classify pattern anomalies that precede clinically significant deterioration.

The Breathe Module—documented in detail in Chapter 4—implements exactly this pipeline. It is not speculative. The signal processing is standard. The model architecture follows established patterns in time-series anomaly detection. The remaining challenge is clinical validation at scale, which requires precisely the kind of continuous, longitudinal recording that AIVET's architecture is designed to capture.

## 1.5 The Documentation Feedback Loop

The monitoring problem and the documentation problem are not separate problems. They are the same problem viewed from different angles.

When a clinician observes something clinically significant—a pain score of 5/10 that was 2/10 an hour ago, a respiratory pattern that has changed in character, a patient who is not moving normally in their kennel—that observation needs to become a record. It needs a timestamp, a severity assessment, a clinical context, and ideally a comparison to prior measurements. In the current workflow model, capturing that record competes with all the other tasks the clinician is trying to accomplish simultaneously: the next patient, the lab results that just came in, the phone call that needs answering, the client waiting in the lobby.

Documentation fatigue is not merely an ergonomic complaint. Studies in both human and veterinary medicine have demonstrated that documentation burden correlates with clinician burnout, with incomplete or delayed records, and with measurable compromises in clinical reasoning when cognitive resources are divided between patient interaction and data entry. The ambient AI scribe improves this equation by offloading the transcription task—but it transcribes what is spoken within earshot of the microphone. It does not capture the events that happen in the recovery ward when the clinician is not present.

This is where passive signal extraction closes the loop. The Vision Layer and Breathe Module generate structured clinical signals continuously. Those signals—objective, timestamped, quantifiable—feed into the clinical record without requiring the clinician to be present at the moment of observation. By the time the clinician reviews the patient at rounds, the record contains not just their own subjective observations and the technician's episodic scores, but also a continuous, objective signal trace showing exactly how the patient's facial expression and respiratory pattern have evolved since the last time anyone checked.

## 1.6 The Clinical Vision

I want to be direct about the scope of what this book proposes and what it does not.

AIVET is a clinical signal extraction framework. It captures data that is currently not being captured, translates that data into structured clinical information, and integrates that information into existing practice systems. It does not make diagnoses. It does not replace clinical judgment. It does not eliminate the need for human observation, clinical reasoning, or professional expertise.

What it does is give clinicians an additional sensory channel—one that runs continuously, does not fatigue, and produces signals that are directly comparable across time and across patients. In clinical domains where non-verbal patients routinely outnumber verbal ones, where episodic observation is structurally limited, and where documentation burden is actively degrading care delivery, this is not a marginal improvement. It is the next step in how clinical AI integrates into real practice environments.

The chapters that follow build this argument in technical detail. Chapter 2 examines the documentation burden problem and its consequences more closely, using VetSorcery's clinical workflow as a concrete example of how ambient AI and passive signal extraction can be integrated at the practice level. Chapters 3 through 5 walk through each signal modality in detail. Chapters 6 and 7 address deployment and compliance with the practical specificity that makes the difference between a research prototype and a tool that survives first contact with a real veterinary practice.

Chapter 8 closes the loop on the book's framing argument: that veterinary clinical AI, built with attention to species-agnostic architecture and open interoperability standards, is a prototype for clinical AI that will eventually benefit non-verbal human patients in critical care, pediatrics, and geriatric medicine.

The One Health lens is not an appendix to this work. It is the design constraint that makes the engineering coherent.

Let us examine the documentation problem more closely before moving to the signal modalities that address it.

---

# Chapter 2: The Documentation Burden

## 2.1 The Hidden Cost of Billing-Shaped Forms

The phrase "billing-shaped form" belongs to a veterinarian who has spent enough time in practice management systems to feel the shape of those forms in their bones. It describes the experience of having a clinical reasoning process—which is associative, parallel, context-rich, and sometimes nonlinear—forced through a data entry interface designed primarily to generate billable line items.

The billing-shaped form is where you enter the procedure code: 00100, 99214, something that fits into a standardized slot. It is where you document the drug dose, the route, the time. It is where you record the weight, the temperature, the heart rate. These are real clinical data, and they matter. But they are not the clinical reasoning that produced the treatment plan. They are its shadow—a standardized transcription of a unique event that rarely, in its structured form, tells the full story of what happened in the exam room.

The cost of this translation is not abstract. Veterinarians exit the profession at rates that have persisted as a structural crisis for more than a decade. Burnout, compassion fatigue, and economic stress—the reasons cited in survey after survey—share a common thread: the veterinary professional is asked to do highly skilled, emotionally demanding clinical work while simultaneously performing the data entry function that legacy practice management systems require.

Ambient AI documentation tools address part of this problem. VetSorcery's VetNotes, the ambient AI scribe, generates SOAP notes from the clinical conversation in real time, reducing the clinician's documentation burden from a post-encounter task to a review-and-confirm task. This is meaningful. It is also, however, only part of the documentation problem that AIVET was designed to address.

Because ambient AI scribes respond to spoken language, they capture clinical information that is within the conversational reach of the clinician. They do not automatically capture the clinical signals that exist outside that conversational space—the signals that, as Chapter 1 described, are generated by the patient continuously whether or not anyone is present to interpret them.

## 2.2 The Structured Data Gap

Here is a concrete example. A veterinarian is discussing surgical options with a client. The patient is in the procedure room. While the conversation is happening in the consultation room, something happens in recovery—kennel staff notice an unusual respiratory sound, or a technician doing a routine walk-through notices that the patient's posture is different from recovery patients with the same procedure yesterday morning.

This observation needs to enter the clinical record. It needs to be timestamped. It needs to be linked to the patient, to the procedure, and ideally to a comparison baseline that shows whether the observation represents deviation from expected recovery. It needs to be there when the clinician rounds in the morning, so that the morning assessment can build on the accumulated record rather than starting from a blank slate.

In most practice environments, what actually happens is this: the kennel staff member makes a mental note, or jots it on a paper whiteboard, or tells the next technician who comes through, who may or may not remember to mention it at rounds. The structured record captures what was documented at the formal assessment times; it does not capture the continuous observation that lanes between them. The consequence is that a clinically significant signal—one that would have been visible if it had been graphed over time—is lost, or captured only in narrative form that cannot be trended or compared.

This is the structured data gap. It is not a software bug. It is a structural consequence of sampling-based documentation models applied to continuous biological processes.

## 2.3 What Ambient Signal Extraction Changes

Returning to the recovery room example, imagine that an environmental microphone—one already present for ambient scribe purposes—is also running the Breathe Module pipeline. Throughout the night, the respiratory acoustic signal is captured, processed, and logged at minute-level granularity to a structured record. By morning, the clinician reviewing the patient can see not just a single respiratory rate measurement from rounds, but a twelve-hour signal trace: rate, effort, and acoustic character, with anomalies flagged.

Add to this the facial landmark tracking of the Vision Layer, operating from a camera already present in the recovery environment. Every few seconds, the patient's facial geometry is recorded and scored against validated pain indices. The resulting time series is also present in the record when the clinician opens the chart.

This is not more information for the sake of more information. It is the right information, available at the right resolution, at the right time. It does not require the clinician to stare at more screens. It populates the existing clinical record with structured data that was previously absent—data that, combined with the clinician's expertise, produces a more complete picture of the patient's trajectory than any episodic sampling model can achieve.

The documentation burden, properly understood, is not a time management problem. It is an information architecture problem. The clinician does not need more time; they need a system that captures the information that already exists without requiring them to be present and manually recording it at every moment it occurs.

## 2.4 From Monolithic Systems to Modular Signal Pipelines

Veterinary practice management systems—VetSorcery included, at its foundational layer—are monolithic in their data model. The patient record is a single structured object: a collection of discrete events (visits, procedures, medications administered, charges generated) linked to the patient and encounter. This model is necessary and appropriate for billing, for legal record-keeping, and for the longitudinal history that defines high-quality clinical care.

But it is not adequate for capturing continuous signals. A continuous signal is not an event; it is a trajectory. Recording it as a set of timestamped events within a visit record works—VetSorcery's .vet data standard supports it—but it requires that the signal be instrumented to produce those events. The microphone must run the Breathe Module. The camera must run the Vision Layer. The behavioral classifier must run on the motion stream. These are not features that emerge from a generic practice management system; they are modular signal pipelines that must be built, validated, and deployed alongside the clinical workflow.

The design philosophy of AIVET, from the beginning, has been modular. The Vision Layer, the Breathe Module, and the behavioral tracking system are independent signal processors that produce structured outputs conforming to the .vet standard. They can be deployed independently or together, in environments where connectivity is unreliable and local processing is necessary. They do not depend on a central cloud service to function. They do not require a repository shift or a workflow redesign to generate value for the practice.

This modularity is not an engineering convenience. It is a clinical requirement. Practices vary enormously in their infrastructure, their staffing model, and their clinical workflow. A signal extraction system that requires a specific hardware configuration, a proprietary data format, or a cloud dependency to function will not be adopted at the scale that would make its clinical value fully realizable. The system must be able to deliver value in its simplest deployment—a single microphone capturing respiratory data in recovery—without requiring the full stack to be in place.

That is the standard AIVET was built to meet.

## 2.5 Patient Confidence and the Clinical Record

There is a final, underappreciated dimension to the documentation problem that ambient signal extraction addresses: confidence.

A clinician who has round entries that include continuous objective signals goes into the next client conversation with a different quality of information than one whose rounds are based on episodic observation and anecdotal reporting from kennel staff. The objective signal does not eliminate uncertainty, but it changes the structure of that uncertainty. Instead of "I think the patient is stable, but I have not been in the recovery room since yesterday afternoon," the clinician has, at minimum, a signal trace showing twelve hours of stable respiratory patterns with no flagged anomalies.

The quality of clinical confidence is not just an internal matter. It is visible to clients. When a veterinarian can articulate, in concrete terms, what the monitoring data shows and how it informs the next step in treatment, the client's experience of the clinical encounter shifts. The veterinarian is not making a recommendation based on impression; they are making a recommendation based on instrumentation. The difference is not semantic. It is the difference between "I think your dog is recovering well" and "Here is the respiratory signal trace from the last twelve hours, showing a stable pattern within normal parameters for this procedure."

AIVET's value to practice owners runs through this confidence mechanism. Practices that can demonstrate objective, continuous monitoring to clients differentiate themselves in a market where quality of care perception is increasingly tied to technology adoption—without sacrificing the human clinical judgment that is the core of veterinary value.

The technical architecture that makes this possible—the signal pipelines, the structured data output, the .vet standard compliance, the VetSorcery integration—is the subject of the chapters that follow. But the clinical motivation is already present in this chapter: we are building tools that answer a question every veterinarian has asked, often at 2 AM, often without anyone else present to share the observation:

*"If only someone could have been watching."*

AIVET is that someone.

---

*End of Part 1*

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "MedicalWebPage",
  "name": "Introduction: The Patient Who Cannot Speak",
  "provider": {
    "@type": "Organization",
    "name": "VetSorcery",
    "url": "https://vetsorcery.com"
  },
  "description": "Clinical specification and logic guidelines for Introduction: The Patient Who Cannot Speak.",
  "specialty": "Veterinary Medicine",
  "about": {
    "@type": "Thing",
    "name": "Veterinary Clinical Informatics"
  }
}
</script>
