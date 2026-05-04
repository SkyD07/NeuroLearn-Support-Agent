# NeuroLearn Support Agent — Approved Initial Design v0

## Document purpose

This document records the design decisions that have been discussed and approved so far for **NeuroLearn Support Agent**. It is intentionally not written as if the app is already complete. It should be used as a starting design reference for development, implementation discussion, Kaggle writeup drafts, and future refinement.

The project is expected to change as implementation facts appear. Treat this document as the current approved direction, not a frozen final specification.

---

## 1. Project concept

**NeuroLearn Support Agent** is an AI-assisted learning support system for autistic learners and the people around them.

The system supports three user perspectives:

1. the learner;
2. the parent;
3. the teacher.

The system helps users record structured observations, select a possible learning barrier category, generate learner-facing support, and produce practical recommendations for parents and teachers.

The system is not a diagnostic tool. It does not diagnose autism, mental health conditions, learning disorders, disability status, or clinical needs. It supports educational decision-making by organizing human-provided input into educational support recommendations.

Suggested positioning:

> NeuroLearn Support Agent uses a learner-centered support profile to help parents, teachers, and learners describe learning situations, identify possible educational barriers, and generate practical support recommendations. The system does not diagnose; it supports inclusive learning design.

---

## 2. Approved ethical framing

The system should avoid deficit-focused or clinical wording.

### Use these terms

- support needs
- learning barriers
- environmental barriers
- access barriers
- learner preferences
- educational support profile
- root-cause hypothesis
- possible barrier
- suggested accommodation
- support recommendation

### Avoid these terms

- diagnose shortcomings
- diagnose autism
- determine the learner's condition
- identify what is wrong with the learner
- medical diagnosis
- clinical assessment
- disorder detection

### Approved safety wording

Use this type of sentence in the app, prompts, docs, and writeups:

> This system does not diagnose autism, mental health conditions, learning disorders, or disability status. It identifies possible learning barriers from available context and suggests educational accommodations for review by learners, parents, and educators.

---

## 3. Approved product direction

The system will be built as a **learning support system for autistic learners**, with support for parents and teachers.

The system should help with:

- understanding possible barriers in a learning situation;
- adapting learning material into more accessible forms;
- guiding the learner in a calm, structured way;
- helping parents understand possible home support actions;
- helping teachers understand possible classroom support actions;
- recording follow-up results so the support profile can improve over time.

The project should not be positioned as only an AI chatbot. It should be shown as a learner-centered support loop:

```text
Observation
→ selected learning barrier
→ support recommendation
→ learner guidance
→ parent/teacher guidance
→ follow-up result
→ updated LearnerSupportProfile
```

---

## 4. Approved first implementation strategy

For the initial build, the system should be deterministic and structured.

The first version should **not** spontaneously classify user input or decide barriers from free text. Instead, the user selects the learning barrier category from a fixed list.

This is approved because deterministic v0 is:

- safer;
- easier to test;
- easier to explain in a video demo;
- easier to validate with fixed schemas;
- easier to evolve into AI-assisted intake later.

### v0 behavior

```text
User selects role
→ user selects support purpose
→ user selects learning barrier category
→ user fills structured situation fields
→ AI generates learner/parent/teacher support output
→ user records follow-up result
→ support profile is updated
```

### Future behavior, not v0

Later versions may add:

```text
Free-text intake
→ AI suggests possible barrier category
→ human confirms or edits
→ AI generates support plan
```

And later still:

```text
AI uses overall pipeline state and profile history
→ suggests barrier hypotheses
→ asks clarifying questions
→ generates support plan with human review
```

---

## 5. Approved roles

The initial system should use exactly three contributor roles:

```text
learner
parent
teacher
```

No additional role subtypes are needed in v0. Do not split parent into mother/father/guardian. Do not split teacher into subject teacher, homeroom teacher, shadow teacher, support staff, therapist, etc.

This simplification is intentional to keep the logic simple but systematically accurate for initial development.

### Role usage

- **Learner** can self-report difficulty, preferences, and whether support helped.
- **Parent** can submit home observations and receive home support recommendations.
- **Teacher** can submit classroom observations and receive classroom support recommendations.

---

## 6. Approved data anchor

The approved anchor is:

```text
LearnerSupportProfile
```

The system should not be anchored primarily around parent, teacher, or temporary chat session.

The learner is the human subject of support, but the long-term database workspace should be represented by **LearnerSupportProfile**.

### Approved relationship principle

```text
Learner has one LearnerSupportProfile.
LearnerSupportProfile has many SupportSessions.
SupportSession has many observations, recommendations, and follow-up results.
Parents and teachers are contributors, not unique anchors.
```

### Why this was approved

This supports multi-source input around the same learner:

```text
Teacher observation
+ Parent observation
+ Learner self-report
+ AI-generated support result
+ Follow-up outcome
= updated LearnerSupportProfile
```

---

## 7. Approved high-level data model

### Learner

Represents the learner as a person or demo profile.

Suggested fields:

```text
id
display_name
age_range
grade_level
notes
created_at
updated_at
```

### LearnerSupportProfile

The long-term support workspace for one learner.

Suggested fields:

```text
id
learner_id unique
profile_summary
communication_preferences
learning_preferences
sensory_preferences
common_barriers
effective_supports
ineffective_supports
safety_notes
created_at
updated_at
```

### SupportSession

One specific support case, situation, lesson adaptation, or interaction.

Suggested fields:

```text
id
learner_support_profile_id
created_by_role: learner | parent | teacher
purpose
selected_barrier
session_title
status
created_at
updated_at
```

### SupportObservation

Structured input submitted by a learner, parent, or teacher.

Suggested fields:

```text
id
support_session_id
author_role: learner | parent | teacher
author_name optional
learning_task
observed_difficulty
what_was_tried
result
environment_notes
learner_response
created_at
```

### SupportRecommendation

AI-generated support result for the session.

Suggested fields:

```text
id
support_session_id
support_summary_json
learner_view_json
parent_view_json
teacher_view_json
adapted_lesson_json
follow_up_question_json
safety_note
created_at
```

### FollowUpResult

Stores whether the suggested support helped.

Suggested fields:

```text
id
support_session_id
responder_role: learner | parent | teacher
outcome: helped | partially_helped | did_not_help | not_tested
what_helped
what_did_not_help
next_note
created_at
```

---

## 8. Approved learning barrier classification v0

The system will use a fixed set of learning barrier classes.

Important: in v0, the user selects the barrier. The AI does not independently diagnose or decide the barrier.

Approved barrier classes:

| Code | Label | Short meaning |
|---|---|---|
| `CONCEPT_GAP` | Concept / prerequisite gap | The learner may not yet understand the academic concept or prerequisite skill. |
| `LANGUAGE_COMPREHENSION` | Language / instruction comprehension | Wording, vocabulary, hidden implication, or instruction style may block access. |
| `REPRESENTATION_MISMATCH` | Learning format mismatch | The learner may need information represented differently, such as visual, concrete, or stepwise format. |
| `EXECUTIVE_FUNCTION` | Planning / task initiation / sequencing | The learner may understand the task but struggle to start, plan, sequence, or finish. |
| `PREDICTABILITY_TRANSITION` | Predictability / transition barrier | Switching activities, uncertainty, or unexpected changes may block participation. |
| `SENSORY_REGULATION` | Sensory environment barrier | Noise, light, crowding, texture, movement demands, or screen load may reduce learning access. |
| `EMOTIONAL_REGULATION` | Anxiety / frustration / overload | Emotional state may block participation, especially after ambiguity, failure, sensory overload, or pressure. |
| `COMMUNICATION_ACCESS` | Response / communication access | The learner may know something but struggle to express an answer, need, or confusion in the expected format. |
| `SOCIAL_CONTEXT` | Social / classroom participation barrier | Group work, peer interaction, hidden rules, or social expectations may block learning access. |
| `ASSESSMENT_ACCESS` | Test / worksheet format barrier | The assessment may measure access difficulty instead of actual knowledge. |

The detailed reference basis for this taxonomy is documented separately in:

```text
docs/learning_barrier_classification_references.md
```

---

## 9. Approved barrier-to-support mapping

For v0, each selected barrier should map to fixed support directions before AI generation.

```text
CONCEPT_GAP
→ reteach prerequisite
→ simple explanation
→ worked example
→ short quiz

LANGUAGE_COMPREHENSION
→ simplify instruction
→ define difficult terms
→ use literal wording
→ confirm understanding

REPRESENTATION_MISMATCH
→ visual explanation
→ concrete example
→ story/example using learner interest
→ alternative format

EXECUTIVE_FUNCTION
→ break into steps
→ first-step prompt
→ checklist
→ timer or progress marker

PREDICTABILITY_TRANSITION
→ visual schedule
→ first-then plan
→ preview change
→ transition warning

SENSORY_REGULATION
→ reduce stimuli
→ offer break
→ adjust seating/environment
→ low-sensory mode

EMOTIONAL_REGULATION
→ reduce pressure
→ validate feeling
→ easier entry task
→ calm retry plan

COMMUNICATION_ACCESS
→ choice board
→ typed/visual response
→ “I need help” options
→ extra response time

SOCIAL_CONTEXT
→ role card
→ social narrative
→ group-task structure
→ teacher mediation note

ASSESSMENT_ACCESS
→ reduce ambiguity
→ alternative response mode
→ untimed version
→ separate knowledge from access difficulty
```

---

## 10. Approved v0 app stack

For the first build and video recording, use a simple Python app:

```text
Python
Streamlit
SQLite
local sample material files
Gemma 4 API through RunPod or compatible endpoint
```

Auth, middleware, and complex production architecture are explicitly excluded for v0.

### Why Python + Streamlit is approved for v0

It is good for:

- fast development;
- clear demo flow;
- easy video recording;
- simple forms and cards;
- local SQLite persistence;
- simple API call to RunPod/Gemma;
- easy reset/seed data for demos.

A JS/Next.js frontend can be considered later if a more polished production app is needed.

---

## 11. Approved v0 app flow

```text
1. Select or create LearnerSupportProfile
2. Choose role: learner, parent, or teacher
3. Choose support purpose
4. Select learning barrier category
5. Fill structured situation fields
6. Select sample lesson material or paste custom lesson
7. Generate AI support output
8. Show learner, parent, and teacher views
9. Save follow-up result
10. Update LearnerSupportProfile summary
```

### Supported purposes for v0

```text
understand_learning_difficulty
adapt_lesson
create_support_plan
review_previous_support
```

---

## 12. Approved v0 UI screens

### Profile dashboard

Show:

- learner name;
- age range;
- grade level;
- communication preferences;
- learning preferences;
- sensory preferences;
- common support needs/barriers;
- effective supports;
- ineffective supports;
- recent sessions.

### New support session

Input fields:

- role;
- purpose;
- selected barrier;
- learning task;
- observed difficulty;
- what was tried;
- result;
- environment notes;
- learner response.

### Lesson material

Options:

- choose sample material;
- paste custom lesson;
- continue without lesson material.

### Generated support

Use tabs or cards:

- Learner View;
- Parent View;
- Teacher View;
- Adapted Lesson;
- Follow-up.

### Follow-up

Input fields:

- outcome: helped, partially helped, did not help, not tested;
- what helped;
- what did not help;
- next note.

---

## 13. Approved AI output schema

The AI should return valid JSON only. The app should parse and display it.

```json
{
  "support_summary": {
    "selected_barrier": "EXECUTIVE_FUNCTION",
    "interpretation": "The learner may need support starting and sequencing the task.",
    "important_caution": "This is an educational support hypothesis, not a clinical diagnosis."
  },
  "learner_view": {
    "message": "Let's do only the first step first.",
    "steps": [
      "Look at question 1",
      "Find what the question asks",
      "Try one answer",
      "Choose: continue or ask for example"
    ],
    "choice_options": [
      "Show example",
      "Try one question",
      "Take short break"
    ]
  },
  "parent_view": {
    "plain_explanation": "The difficulty may be about starting a large task, not laziness.",
    "home_support": "Use a first-then plan: first one short question, then a preferred activity.",
    "avoid": "Avoid increasing pressure before checking whether the first step is clear."
  },
  "teacher_view": {
    "classroom_recommendation": "Break the worksheet into one-question chunks.",
    "environment_adjustment": "Provide a visual checklist and reduce verbal-only instruction.",
    "next_observation": "Check whether the learner starts when only the first step is shown."
  },
  "adapted_lesson": {
    "short_explanation": "...",
    "worked_example": "...",
    "mini_quiz": [
      {
        "question": "...",
        "answer": "...",
        "support_hint": "..."
      }
    ]
  },
  "follow_up_question": {
    "question": "Did the learner start after the task was broken into smaller steps?",
    "options": ["helped", "partially_helped", "did_not_help", "not_tested"]
  }
}
```

---

## 14. Approved prompt behavior

The generation prompt should instruct the model to:

- act as an educational support assistant for autistic learners;
- not diagnose autism or clinical conditions;
- use the selected barrier category instead of overriding it;
- generate educational accommodations;
- produce separate outputs for learner, parent, and teacher;
- mention uncertainty and missing information where appropriate;
- return valid JSON only;
- keep recommendations practical, respectful, and non-punitive.

Important prompt rule:

```text
The user has already selected the learning barrier category. Do not override it. You may mention uncertainty or missing information, but use the selected barrier as the main framing.
```

---

## 15. Approved RAG/material strategy for v0

For v0, do not build complex vector RAG yet.

Use a simple local material folder:

```text
neurolearn/data/sample_materials/
  grade5_math_fractions.md
  grade4_science_light.md
  grade3_reading_story.md
```

The app can let the user:

- choose one sample material;
- paste custom lesson text;
- generate support without lesson material.

Complex ingestion, embeddings, PDF parsing, vector DB, and full RAG pipelines are future work.

---

## 16. Approved demo scenario

Use this demo story for video recording:

```text
Learner: Ari
Grade: 5
Known profile:
- prefers visual steps
- sensitive to noise
- gets overwhelmed by long worksheets
- likes concrete examples

Teacher input:
Ari looked at a fraction worksheet but did not start.
The teacher repeated the instruction verbally.
Ari still did not start.
The classroom was noisy.

Selected barrier:
EXECUTIVE_FUNCTION

Lesson material:
Grade 5 fractions
```

Expected generated output should show:

- learner support with one-step guidance;
- teacher recommendation to break worksheet into one-question chunks;
- parent recommendation explaining this may be task-initiation support, not laziness;
- adapted fraction explanation;
- follow-up question;
- profile update after follow-up.

---

## 17. Approved out-of-scope items for v0

Do not build these in the first implementation:

- auth;
- middleware;
- payment;
- production user management;
- complex parent/teacher subroles;
- automatic medical diagnosis;
- automatic autism screening;
- AI-only barrier classification without human confirmation;
- complex vector RAG;
- full analytics dashboard;
- legal IEP/clinical documentation;
- emergency/crisis handling beyond a basic safety disclaimer.

---

## 18. Recommended development phases

### v0.1 — deterministic demo foundation

- Streamlit app;
- SQLite database;
- seed demo learner profile;
- barrier guide JSON;
- support session form;
- sample lesson selector;
- mock AI output fallback;
- RunPod/Gemma API client;
- recommendation display cards;
- follow-up save.

### v0.2 — helper descriptions

- add descriptions and examples for each barrier category;
- improve UI helper text;
- add clear category selection support.

### v0.3 — profile refinement

- update LearnerSupportProfile after follow-up;
- show effective and ineffective supports;
- summarize recent sessions.

### v0.4 — better material support

- improve sample lessons;
- add simple search over local materials;
- allow copied textbook excerpts.

### v1.0 — human-reviewed AI intake

- accept free-text situation intake;
- AI suggests barrier categories;
- user confirms or edits;
- generation proceeds after confirmation.

### v2.0 — pipeline-state reasoning

- AI uses profile history, previous follow-ups, and current context;
- AI proposes support hypotheses;
- AI asks clarifying questions when needed;
- human review remains required for sensitive classification decisions.

---

## 19. Recommended initial repo structure

```text
NeuroLearn Support Agent/
  README.md
  .env.example
  requirements.txt
  app.py

  docs/
    project_design_v0.md
    codex_initial_development_instructions.md
    learning_barrier_classification_references.md

  neurolearn/
    __init__.py
    db.py
    models.py
    seed.py

    services/
      __init__.py
      llm_service.py
      profile_service.py
      session_service.py
      rag_service.py
      prompt_service.py
      followup_service.py

    data/
      barrier_guides.json
      sample_materials/
        grade5_math_fractions.md
        grade4_science_light.md
        grade3_reading_story.md

  outputs/
    demo_exports/
```

---

## 20. Recommended Kaggle/writeup framing

Suggested paragraph:

> NeuroLearn Support Agent is a learner-centered AI support system for autistic learners, parents, and teachers. Instead of diagnosing learners, it uses a human-in-the-loop support profile where users select or confirm possible learning barriers and provide structured observations. The system then generates accessible learner guidance, parent explanations, and teacher recommendations. Its v0 design is intentionally deterministic for safety and explainability, while future versions can add AI-assisted intake and pipeline-state reasoning with human review.

---

## 21. Current approved summary

The approved direction is:

```text
Build a simple Streamlit + SQLite app.
Use LearnerSupportProfile as the central anchor.
Support only learner, parent, and teacher roles.
Use deterministic barrier selection in v0.
Generate learner/parent/teacher support outputs with Gemma 4.
Use local sample materials instead of complex RAG first.
Record follow-up results and update the profile over time.
Avoid diagnosis and clinical claims.
```
