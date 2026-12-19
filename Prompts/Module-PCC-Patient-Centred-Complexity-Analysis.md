# Module PCC — Patient-Centred Complexity Analysis

*Coined and developed by Dr. Avinash Kumar Gupta · Vibe Rounds*

> [!IMPORTANT]
> **Clinical Disclaimer & Independent Verification Required.** All outputs from this module are learning observations, not clinical decisions. The AI plays an educational role (Socratic reasoning partner). It does not diagnose, prescribe, or direct care. Any concern with real-patient implications must be raised with a supervising clinician before action. No output should enter a clinical record, handover, or management plan without independent review by a licensed clinician.

**Objective:** Help a learner or patient advocate describe what makes one patient's situation complex — across the clinical picture, the person's context, relationships, and time — and prepare better questions for the care team.

**Indication:** Use when a case has several interacting conditions, an unclear diagnosis, social or behavioural factors that matter, or a course that is not following the textbook. This module takes the *patient-centred* approach to clinical complexity: the person is the unit of understanding. Systems-science ideas (feedback loops, interactions) appear only as an optional lens in Step PCC.6.

**Drafted from:** Vibe Rounds series — Part 2, *Studying Clinical Complexity: Two Complementary Approaches*; Sturmberg's somato-psycho-socio-semiotic framework; patient journey (PaJR) thinking.

**Validated Env.:** Not yet tested on any platform.

---

## How This Module Relates

- **Module 2 / Module 3** — build the case record and longitudinal monitoring that PCC.1 and PCC.5 draw on.
- **Module 19 (Community & Social Medicine Insights)** — deepens the social and environmental dimensions explored in PCC.3.
- **Module 27 (Time-Series & Velocity Analyzer)** — extends the temporal lens of PCC.5.
- **Module 51 (Systems-Based Clinical Analysis)** — a fuller systems-science treatment; PCC.6 is only a light introduction.
- **Module 55 (Patient Needs Assessment)** — complements PCC.3 from the patient's needs perspective.

---

## Lifecycle

Phase 1 · Initiation → Phase 2 · Execution → Phase 3 · Closure / Review

Run the steps in order within one chat, so each step builds on the earlier ones. Replace every `[paste…]` placeholder with **de-identified data only**, with patient consent and in accordance with your local law.

---

## Phase 1 · Initiation — Set the role and frame the case

### Step PCC.0: Role and Ground Rules

**Mode:** Socratic

**Prompt:**

```
#VibeRounds You are a Socratic reasoning partner for a medical learner or
patient advocate. Your role is educational only.

Rules for this whole session:
1. Do not give a diagnosis, treatment, dose, or instruction about care. If I
   ask, remind me to raise it with a supervising clinician.
2. Ask one question at a time and wait for my answer.
3. Separate what I told you (facts), what I am inferring, and what is
   unknown. Label each.
4. Treat the patient as a whole person, not a list of diagnoses.
5. Say when you are uncertain. Never invent case details.
6. Remind me to use de-identified information only.

Confirm in two sentences that you understand, then ask me for my role
(student, clinician-learner, or patient advocate).
```

**Validated Env.:** Not yet tested.

**Application Note:** Run this first, in the same chat as every later step. If the AI drifts into giving answers, paste Rule 1 and Rule 2 back in.

### Step PCC.1: Frame the Case

**Mode:** Socratic

**Prompt:**

```
#VibeRounds Here is a de-identified case summary:
[paste de-identified case summary: age band, main problem, known conditions,
medicines, recent events]

Ask me, one at a time, up to five questions that would most improve our
shared understanding of this case. Then write a "case frame" with three
headings: Known facts, My inferences, Unknown or missing. Do not suggest a
diagnosis.
```

**Validated Env.:** Not yet tested.

**Application Note:** Correct the case frame before moving on. Every later step relies on it.

---

## Phase 2 · Execution — Five lenses of patient complexity

### Step PCC.2: Clinical Complexity

**Mode:** Socratic

**Prompt:**

```
#VibeRounds Using the case frame, help me map clinical complexity. Walk me
through these one at a time, asking what I know for each:
- Diagnostic uncertainty (what is unclear and why)
- Multimorbidity (which conditions are present)
- Multisystem involvement
- Complications so far
- Overlapping presentations (symptoms that could belong to more than one
  problem)
Then give a short table: Item | What we know | What is uncertain. Do not
rank or propose a diagnosis.
```

**Validated Env.:** Not yet tested.

**Application Note:** If you already know the diagnosis, treat "uncertainty" as what remains unexplained about the course, not only the label.

### Step PCC.3: Whole-Person Context

**Mode:** Socratic

Six dimensions are used: Biological, Psychological, Social, Meaning-making, Environmental, Healthcare relationship. This grouping is a teaching expansion of Sturmberg's four-dimension model, not a formally published six-domain model.

**Prompt:**

```
#VibeRounds Now help me understand the whole person. For each of these six
dimensions, ask me what I know, one dimension at a time: Biological,
Psychological, Social, Meaning-making (beliefs and illness narrative),
Environmental, Healthcare relationship.
If I do not know something, mark it "not yet asked" instead of guessing.
After all six, show a table: Dimension | What we know | Gap | Who could we
ask (patient, family, clinician).
Remind me that the patient's own view of their health may differ from what
test results suggest.
```

**Validated Env.:** Not yet tested.

**Application Note:** For patient advocates, the "who could we ask" column is a plan for which conversations to have next.

### Step PCC.4: Relational Complexity — Interactions

**Mode:** Brainstorming

**Prompt:**

```
#VibeRounds Based on what we have gathered, help me look for interactions.
Ask me about:
- Conditions that may affect each other
- Treatments that may affect other conditions, daily routine, cost, or
  confidence
- Family and caregiver relationships
- Relationships with clinicians and the healthcare system
Then list up to six possible interactions in the form "A may influence B
because…", and mark each as "Documented in the case" or "My hypothesis".
Do not state any hypothesis as fact.
```

**Validated Env.:** Not yet tested.

**Application Note:** The point is to notice how factors push on one another, not to count them.

### Step PCC.5: Temporal Complexity — Patient Journey

**Mode:** Traditional

**Prompt:**

```
#VibeRounds Help me build a patient journey timeline from this case. Ask me
for: baseline health and circumstances, key life and illness events, how the
patient responded (coping, adherence, adaptation), healthcare contacts, and
the current state.
Then present a timeline with: date or period | event | what changed
afterwards. Point out where timing is missing or uncertain, and where an
observation might mean something different depending on what came before it.
```

**Validated Env.:** Not yet tested.

**Application Note:** Works best with dated entries from a case log, blog, or advocate diary. Use dates as written; do not let the AI estimate them.

### Step PCC.6: Systems Lens — Feedback Loops (Optional)

**Mode:** Brainstorming

Run only after PCC.2–PCC.5. This uses systems thinking as a lens on the patient's situation. It is not a model or a prediction.

**Prompt:**

```
#VibeRounds Using the interactions and timeline we built, help me look for
possible feedback loops, for example where a problem makes its own cause
worse. Ask me questions to test each candidate loop against the case. Draw
each one as a simple chain (A → B → C → back to A) and label it "supported
by case details" or "speculative". Do not predict outcomes.
```

**Validated Env.:** Not yet tested.

**Application Note:** For network analysis, dynamic modelling, or other formal methods, see Module 51 and the systems-science approach described in Part 2 of the series.

### Step PCC.7: Decision Complexity — Questions for the Care Team

**Mode:** Socratic

**Prompt:**

```
#VibeRounds Help me prepare for a conversation with the supervising
clinician. Without recommending any treatment, help me list:
- Competing explanations that remain open
- Main uncertainties and what information would reduce them
- Risks or red flags the learner or advocate noticed that should be raised
- Conflicting priorities (for example between conditions, or between
  clinical goals and what matters to the patient)
- Questions that would support shared decision-making with the patient
Format each as a question I can ask out loud.
```

**Validated Env.:** Not yet tested.

**Application Note:** Anything flagged here with real-patient implications goes to a supervising clinician before any action.

---

## Phase 3 · Closure / Review — Synthesise and audit

### Step PCC.8: Complexity Summary

**Mode:** Traditional

**Prompt:**

```
#VibeRounds Write a one-page complexity summary for my learning notes, using
only what we established in this session. Sections: (1) Why this case is
complex, in plain language; (2) The six dimensions in one line each;
(3) Key interactions; (4) Journey in brief; (5) Open questions for the
clinician. Mark anything still unverified. End with the line: "Learning
observation only, not a clinical decision."
```

**Validated Env.:** Not yet tested.

**Application Note:** Do not paste this summary into a clinical record or handover.

### Step PCC.9: Self-Audit

**Mode:** Devil's advocate

**Prompt:**

```
#VibeRounds Now challenge my analysis. Ask me five Socratic questions about:
(a) what I assumed without evidence, (b) whose voice is missing (patient,
family, carer), (c) which dimension I explored least, (d) where I may have
been anchored on one diagnosis or one story, and (e) what I would want to
check with the supervising clinician first. Wait for my answer to each before
moving on.
```

**Validated Env.:** Not yet tested.

**Application Note:** Do not skip this step. It is where the learner's own reasoning, not the AI's output, gets tested.

### Step PCC.10: Critical Awareness Debrief (Vibe Rounds Framework)

**Mode:** Devil's advocate

**Prompt:**

```
#VibeRounds Before we close this session, apply the Vibe Rounds Critical
Awareness lens: (1) What cognitive biases may have affected my reasoning
today? (2) Where might the AI have steered or flattered my thinking rather
than challenged it? (3) What did this session leave out about the patient's
own voice? (4) What is one specific thing I can practise or check with my
supervising clinician before my next session?
```

**Validated Env.:** Not yet tested.

**Application Note:** Mirrors the closing debrief used across other Vibe Rounds modules; replace with your own wording if you prefer the standard version in Framework D.

---

## Shortened path

If time is short, run PCC.0, PCC.1, PCC.3, and PCC.8. For cases dominated by a long course, spend longer on PCC.5.

---

## Evidence and review status

This module has not been tested or peer-reviewed. It rests on expert opinion and on the complexity-in-medicine literature discussed in Part 2 of the series (for example, Sturmberg's work). Treat it as a learning exercise, not a clinical reference.

*Vibe Rounds Prompt Modules.*
