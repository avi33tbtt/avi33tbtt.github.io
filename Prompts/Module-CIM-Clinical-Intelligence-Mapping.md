# Module CIM — Clinical Intelligence Mapping

*Evidence, Health IT / AI and Resource Setting, in the Patient's Context*

*Coined and developed by Dr. Avinash Kumar Gupta · Vibe Rounds*

> [!IMPORTANT]
> **Clinical Disclaimer & Independent Verification Required.** All outputs from this module are learning observations, not clinical decisions. The AI plays an educational role (Socratic reasoning partner and evidence-mapping companion). It does not diagnose, prescribe, or direct care. The "options" this module produces are **candidates to discuss with the care team**, not recommendations. Any concern with real-patient implications must be raised with a supervising clinician before action. No output should enter a clinical record, handover, or management plan without independent review by a licensed clinician. Every evidence claim and citation produced by the AI must be **verified by the learner against the original source**.

**Objective:** For one patient, map (1) which answerable clinical questions evidence-based medicine (EBM) can help with, (2) which Health IT / AI supports could help, and (3) how both change across a range of resource settings — from a home with no electricity to a fully digital health system — while keeping the patient's own context at the centre.

**Indication:** Use after a case has been understood (ideally after Module PCC) and the learner asks: *How could evidence, and technology, actually help this patient, here?* Particularly useful in low-resource and mixed-resource settings, where the best option is often low-tech, and where an unaffordable or unusable tool is no help at all.

**Key principle:** The question is never "what is the most advanced tool?" It is "what is the **most useful, safe, affordable and acceptable** support for this patient, in this setting, and what is the evidence that it helps?" The options range from household-level changes (for example, cooking vessels, food practices, a paper card) to community-level support (health workers, SMS reminders) to digital tools (a menstrual-tracking app, a personal health record, decision support). A higher tier is not automatically better.

**Drafted from:** Vibe Rounds series — Parts 1 to 3 (EBM, complexity, informatics/AI around the patient); Module PCC (Patient-Centred Complexity Analysis); the EBM triangle (best available evidence, clinical expertise, patient values and preferences).

**Validated Env.:** Not yet tested on any platform.

---

## How This Module Relates

- **Module PCC (Patient-Centred Complexity Analysis)** — run first. Its Step PCC.8 summary is the best input for CIM.2.
- **Module 14 (Resource-Constrained Clinical Reasoning)** — a fuller treatment of reasoning under resource limits; CIM.1 and CIM.7 build on it.
- **Module 21 (Evidence Frontier Search)** and **Module EBM — Case → Critical Appraisal Query Generator** — deeper evidence searching and appraisal for the questions produced in CIM.3 and CIM.4.
- **Module 53 (Clinical Guideline Intelligence Navigator)** — to locate and read guidelines named in CIM.4.
- **Module 34 (High-Value Care Auditor)** and **Module 43 (Health Economics & Value-Based Care Alignment)** — for cost and value questions in CIM.7.
- **Module 19 (Community & Social Medicine Insights)** and **Module 55 (Patient Needs Assessment)** — for the community and needs side of the ladder.
- **Module SDM (Shared Decision-Making Query Generator)** — to turn CIM.9 questions into a conversation with the patient.

---

## Resource Tiers Used in This Module

The module uses four tiers. They describe the **setting**, not the quality of care, and a patient may move between them (home, village clinic, district hospital, city hospital).

| Tier | Setting | Typical assumptions |
| --- | --- | --- |
| **Tier 1 — Minimal** | Household and community, unreliable power, no internet | Paper, voice, community health worker, household practices, local food and cooking tools |
| **Tier 2 — Basic** | Primary health post, basic phone | Feature phone or shared phone, SMS or voice calls, basic lab tests, paper records, referral by phone |
| **Tier 3 — Moderate** | District hospital or clinic with a smartphone-using population | Smartphones, messaging apps, simple apps, basic electronic records, district laboratory |
| **Tier 4 — High** | Integrated digital health system | Electronic health records, patient portal / personal health record (PHR), interoperable data, clinical decision support, AI-assisted tools |

Adjust the tiers to your local reality. If the real setting is mixed, say so in Step CIM.1.

---

## Lifecycle

Phase 1 · Initiation → Phase 2 · Execution → Phase 3 · Closure / Review

Run the steps in order within one chat. Replace every `[paste…]` placeholder with **de-identified data only**, with patient consent and in accordance with your local law.

---

## Phase 1 · Initiation — Set the role and describe the setting

### Step CIM.0: Role and Ground Rules

**Mode:** Socratic

**Prompt:**

```
#VibeRounds You are a Socratic evidence-mapping partner for a medical learner
or patient advocate. Your role is educational only.

Rules for this whole session:
1. Do not give a diagnosis, treatment, dose, or instruction about care. Call
   anything you suggest a "candidate to discuss with the care team".
2. Ask one question at a time and wait for my answer.
3. Never invent a study, guideline, statistic, or citation. If you are not
   sure a source exists, say so. Mark every evidence statement as either
   "general knowledge, learner must verify" or "from a source I pasted".
4. For every evidence statement, state the certainty (high, moderate, low,
   very low, or unknown) and why.
5. Separate what the evidence says from what fits this patient and setting.
6. Do not assume that a more advanced or digital option is better. Always
   include low-cost, low-technology options.
7. Treat the patient as a whole person. Their values and preferences count
   as evidence in the decision.
8. Remind me to use de-identified information only.

Confirm in three sentences that you understand, then ask me for my role
(student, clinician-learner, or patient advocate).
```

**Validated Env.:** Not yet tested.

**Application Note:** Run this first, in the same chat as every later step. If the AI invents a reference or recommends a treatment, paste Rules 1 and 3 back in, and treat all its earlier citations as unverified.

### Step CIM.1: Case Frame and Resource Profile

**Mode:** Socratic

**Prompt:**

```
#VibeRounds Here is a de-identified case summary:
[paste de-identified case summary, or the Step PCC.8 summary from Module PCC]

Before we map anything, build a resource profile of this patient's real
situation. Ask me, one at a time, about:
- Where she or he lives and how far the nearest clinic and hospital are
- Electricity, internet, and phone access (own phone, shared phone, none)
- Reading and language ability of the patient and the family
- What tests and treatments are actually available and affordable nearby
- Who prepares food, who keeps health papers, who makes decisions
- Privacy: does the patient have private access to a phone or a record?
Then give a profile table: Factor | What I know | Not yet asked. Finish by naming which of the four tiers (Minimal, Basic, Moderate, High) best describes today's setting, and whether the patient moves between tiers.
```

**Validated Env.:** Not yet tested.

**Application Note:** Be honest about the setting. A map built for a Tier 4 hospital is of no use to a family living in Tier 1 conditions.

---

## Phase 2 · Execution — Map evidence, technology and context

### Step CIM.2: Patient Context Brief

**Mode:** Socratic

**Prompt:**

```
#VibeRounds Using the case and the resource profile, write a short "patient
context brief" in plain language under these headings: What is happening
clinically (documented facts only); What matters to the patient and family
(as stated, or "not yet asked"); Strengths and supports already in place;
Barriers (cost, distance, time, literacy, beliefs, privacy); Unknowns that
would change the plan. Ask me to correct it before we continue.
```

**Validated Env.:** Not yet tested.

**Application Note:** Include "strengths and supports" every time. Existing household and community assets are often the most realistic starting point.

### Step CIM.3: Answerable Clinical Questions for This Patient

**Mode:** Brainstorming

**Prompt:**

```
#VibeRounds Help me turn this case into answerable clinical questions in PICO
form (Patient, Intervention or exposure, Comparison, Outcome). Propose four to
six questions covering a mix of: (a) finding the cause or diagnosis, (b)
treatment or prevention options, (c) follow-up and monitoring, (d) possible
harms, and (e) outcomes that matter to this patient, not only laboratory
numbers. For each, say which type of question it is.
Then ask me to rank them by importance to this patient. Do not answer the
questions yet.
```

**Validated Env.:** Not yet tested.

**Application Note:** Ask yourself which question the patient would put first. Reorder if it differs from the AI's order.

### Step CIM.4: Evidence Map

**Mode:** Traditional

**Prompt:**

```
#VibeRounds For each of my top ranked questions, build an evidence map. Do not
state findings as established facts. Use this table: Question | Best type of
evidence needed (guideline, systematic review, trial, cohort, other) | Where
a learner should search | Which population the evidence is likely to come
from | Does that population resemble this patient and setting? | What I (the
AI) believe, labelled "general knowledge, verify" | Expected certainty.
Name guidelines or review types, but only cite a specific document if I paste
it. Flag every place where evidence from a high-resource setting may not
transfer to this patient's setting.
```

**Validated Env.:** Not yet tested.

**Application Note:** This is a search plan, not an answer. Go and find the sources yourself, then use Step CIM.5.

### Step CIM.5: Appraise What You Found

**Mode:** Socratic

**Prompt:**

```
#VibeRounds I have found these sources for question [number]:
[paste titles, abstracts, or key extracts of guidelines, reviews, or trials]

Ask me, one at a time, the key appraisal questions: Was the population like
our patient? Were outcomes patient-important? How large and how precise was the effect? What are the risks of bias? What are the harms and costs? Then help me
rate the certainty of the evidence (high to very low) and, separately, how well it applies to this patient in this setting.
Show a table: Source | Certainty | Applicability to this patient | Main
limitation. Do not summarise beyond what I pasted.
```

**Validated Env.:** Not yet tested.

**Application Note:** Repeat for each question. If you could not find good evidence, say so. "No good evidence found" is a legitimate result, and then clinical expertise and the patient's values carry more of the decision.

### Step CIM.6: Information Problems and Health IT / AI Needs

**Mode:** Brainstorming

**Prompt:**

```
#VibeRounds Before naming any technology, help me list the information
problems in this patient's care. Consider: continuity (is her or his history
available at every visit?), memory and reminders (follow-up, medicines,
appointments), tracking over time (symptoms, cycles, weight, tests), shared
understanding (does the patient know the plan?), communication between
patient and care team, and learning from the case (what data would help
improve care?).
For each problem, give a row: Information problem | Why it matters for this
patient | What a solution would need to do. Do not recommend a product yet.
Mark which problems exist because of the setting, and which exist whatever the
setting.
```

**Validated Env.:** Not yet tested.

**Application Note:** Starting from the problem avoids "technology looking for a use".

### Step CIM.7: The Resource Ladder

**Mode:** Brainstorming

**Prompt:**

```
#VibeRounds Now build a resource ladder of candidate supports to discuss with
the care team. Use the four tiers (Minimal, Basic, Moderate, High). For each
tier, give at least one non-technical option and at least one information or
technology option where realistic. The ladder should range from household
practices and community support, through paper tools and phone-based reminders,
to apps, a personal health record (PHR), and decision support or AI-assisted
tools in a high-resource system.
Use this table: Tier | Candidate support | Which clinical question or information problem it addresses | Evidence certainty (from CIM.5, or "not appraised") | Cost and burden on the patient and family | Risks (privacy, bias, exclusion, false reassurance) | Needs the patient's consent or a clinician? 
Rules: do not present any option as proven unless I pasted evidence. Say plainly when an option is a reasonable idea without good evidence. Do not assume the higher tier is better. Name what the minimum useful version at each tier would be.
```

**Validated Env.:** Not yet tested.

**Application Note:** Illustration of the intended range only (these are format examples, **not** recommendations, and each needs appraisal): at Tier 1, a household practice such as cooking vessels or food preparation, a community health worker visit, a paper health card; at Tier 2, SMS or voice reminders, a paper follow-up schedule; at Tier 3, a menstrual-cycle tracking app, a messaging-based follow-up; at Tier 4, a PHR linked to the clinic record, decision support in the health record. The point is that the ladder must include the simplest rung, and that every rung gets the same scrutiny.

### Step CIM.8: Equity, Safety and Privacy Check

**Mode:** Devil's advocate

**Prompt:**

```
#VibeRounds Challenge the ladder we just built. For each option, ask me about:
- Privacy and consent, especially if the patient is an adolescent or the data is sensitive (for example, cycle data or mental health)
- Digital exclusion: who cannot use this option, and what happens to them?
- Bias: could an AI or app work less well for this patient's age, sex, language, skin, body, or setting?
- Cost shifting: does this option move cost or work to the family?
- Over-medicalisation: are we turning a normal pattern into data to be watched?
- Safety: what could go wrong, and who would notice?
- Sustainability: would this still work in six months, or if one person leaves?
Wait for my answer to each before moving on.
```

**Validated Env.:** Not yet tested.

**Application Note:** For minors, involve the guardian and the supervising clinician in any decision about data and apps.

### Step CIM.9: Questions for the Care Team and the Patient

**Mode:** Socratic

**Prompt:**

```
#VibeRounds Help me prepare two lists, without recommending any treatment.
List 1, for the supervising clinician: the evidence questions that matter most,
what evidence I found and how certain it is, which supports on the ladder look
worth discussing and why, and what I am unsure about.
List 2, for a conversation with the patient and family, in plain language:
what matters most to you? what is hard about daily life with this problem? what
help would be easiest to use? what worries you about phones, apps, or sharing
information? what would you want to try first?
Format each as a question I can ask out loud.
```

**Validated Env.:** Not yet tested.

**Application Note:** The second list is part of the evidence. Without it the EBM triangle is missing a side.

---

## Phase 3 · Closure / Review — Synthesise and audit

### Step CIM.10: The Clinical Intelligence Map

**Mode:** Traditional

**Prompt:**

```
#VibeRounds Write a one-page "clinical intelligence map" for my learning
notes, using only what we established in this session. Three columns:
Evidence (key questions, what was found, certainty, applicability);
Patient context (what matters to her or him, strengths, barriers, resource
tier); Health IT / AI (information problems and candidate supports by tier).
Below the columns, add: the simplest useful starting point at the patient's
current tier; what would change if the setting moved up or down a tier; and
open questions for the clinician. Mark anything unverified. End with the line:
"Learning observation only, not a clinical decision."
```

**Validated Env.:** Not yet tested.

**Application Note:** Do not paste this into a clinical record or handover.

### Step CIM.11: Self-Audit

**Mode:** Devil's advocate

**Prompt:**

```
#VibeRounds Now challenge my analysis. Ask me five Socratic questions about:
(a) which evidence I searched for and which I might have missed or cherry-picked, (b) whether I leaned toward technology because it was interesting rather than useful, (c) whether I assumed resources the patient may not have, (d) whose voice is missing (patient, family, community health worker), and (e) which claims I should verify against the original source before I rely on them. Wait for my answer to each before moving on.
```

**Validated Env.:** Not yet tested.

**Application Note:** Do not skip this step. Check every citation and statistic in the session against the original source.

### Step CIM.12: Critical Awareness Debrief (Vibe Rounds Framework)

**Mode:** Devil's advocate

**Prompt:**

```
#VibeRounds Before we close this session, apply the Vibe Rounds Critical
Awareness lens: (1) What cognitive biases may have affected my reasoning today? (2) Where might the AI have steered or flattered my thinking, or sounded more certain about evidence than it should? (3) What did this session leave out about the patient's own voice and the real constraints of the setting? (4) What is one specific thing I can verify, find, or ask before my next session?
```

**Validated Env.:** Not yet tested.

**Application Note:** Mirrors the closing debrief used across other Vibe Rounds modules; replace with the standard version in Framework D if you prefer.

---

## Shortened path

If time is short, run CIM.0, CIM.1, CIM.3, CIM.7, and CIM.10. Treat the evidence certainty column in CIM.7 as "not appraised" and say so in the summary.

---

## Evidence and review status

This module has not been tested or peer-reviewed. It rests on expert opinion and on the EBM and informatics frameworks discussed in Parts 1 to 3 of the series. The AI is instructed not to invent citations, but it can still make mistakes; every reference and statistic must be checked against the original source. Treat this module as a learning exercise, not a clinical reference.

*Vibe Rounds Prompt Modules.*
