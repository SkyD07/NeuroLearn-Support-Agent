# Codex Initial Development Instructions — NeuroLearn Support Agent

## Goal

Build the first runnable prototype of **NeuroLearn Support Agent** in the root folder:

```text
NeuroLearn Support Agent/
```

This is a demo-oriented v0 app for a Kaggle hackathon/video recording. Prioritize a clear deterministic workflow over production architecture.

Do not build auth, middleware, complex role management, production deployment, or complex vector RAG in this first pass.

---

## Read first

Before coding, read these docs:

```text
docs/project_design_v0.md
docs/learning_barrier_classification_references.md
```

Use `docs/project_design_v0.md` as the source of truth for approved design decisions.

---

## Required stack

Use:

```text
Python
Streamlit
SQLite
Pydantic or dataclasses for output validation
requests for LLM API calls
python-dotenv for env loading
```

Recommended dependencies:

```text
streamlit
pydantic
python-dotenv
requests
```

Use standard `sqlite3` unless SQLAlchemy is clearly beneficial. Keep the app easy to understand.

---

## Core design rules

1. The app must be centered on `LearnerSupportProfile`.
2. The only roles in v0 are `learner`, `parent`, and `teacher`.
3. The v0 flow is deterministic: the user selects the barrier category manually.
4. The AI must not diagnose autism, mental health conditions, learning disorders, or disability status.
5. The AI must not override the user-selected barrier category.
6. The AI should generate separate outputs for learner, parent, and teacher.
7. The app should work even without a live RunPod/Gemma API by using a mock fallback response.
8. Keep UI simple and good for screen recording.

---

## Build the following repo structure

Create or update files so the folder looks like this:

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

## Database requirements

Use SQLite database file:

```text
neurolearn.db
```

Store it in the project root or inside `neurolearn/`.

Implement schema for these tables:

### learners

Fields:

```text
id INTEGER PRIMARY KEY AUTOINCREMENT
display_name TEXT NOT NULL
age_range TEXT
grade_level TEXT
notes TEXT
created_at TEXT NOT NULL
updated_at TEXT NOT NULL
```

### learner_support_profiles

Fields:

```text
id INTEGER PRIMARY KEY AUTOINCREMENT
learner_id INTEGER NOT NULL UNIQUE
profile_summary TEXT
communication_preferences TEXT
learning_preferences TEXT
sensory_preferences TEXT
common_barriers TEXT
effective_supports TEXT
ineffective_supports TEXT
safety_notes TEXT
created_at TEXT NOT NULL
updated_at TEXT NOT NULL
FOREIGN KEY learner_id REFERENCES learners(id)
```

### support_sessions

Fields:

```text
id INTEGER PRIMARY KEY AUTOINCREMENT
learner_support_profile_id INTEGER NOT NULL
created_by_role TEXT NOT NULL
purpose TEXT NOT NULL
selected_barrier TEXT NOT NULL
session_title TEXT
status TEXT NOT NULL
created_at TEXT NOT NULL
updated_at TEXT NOT NULL
FOREIGN KEY learner_support_profile_id REFERENCES learner_support_profiles(id)
```

### support_observations

Fields:

```text
id INTEGER PRIMARY KEY AUTOINCREMENT
support_session_id INTEGER NOT NULL
author_role TEXT NOT NULL
author_name TEXT
learning_task TEXT
observed_difficulty TEXT
what_was_tried TEXT
result TEXT
environment_notes TEXT
learner_response TEXT
created_at TEXT NOT NULL
FOREIGN KEY support_session_id REFERENCES support_sessions(id)
```

### support_recommendations

Fields:

```text
id INTEGER PRIMARY KEY AUTOINCREMENT
support_session_id INTEGER NOT NULL
support_summary_json TEXT
learner_view_json TEXT
parent_view_json TEXT
teacher_view_json TEXT
adapted_lesson_json TEXT
follow_up_question_json TEXT
safety_note TEXT
created_at TEXT NOT NULL
FOREIGN KEY support_session_id REFERENCES support_sessions(id)
```

### follow_up_results

Fields:

```text
id INTEGER PRIMARY KEY AUTOINCREMENT
support_session_id INTEGER NOT NULL
responder_role TEXT NOT NULL
outcome TEXT NOT NULL
what_helped TEXT
what_did_not_help TEXT
next_note TEXT
created_at TEXT NOT NULL
FOREIGN KEY support_session_id REFERENCES support_sessions(id)
```

---

## Seed demo data

Create a seed function that inserts one learner and support profile if database is empty.

Demo learner:

```text
Name: Ari
Age range: 9-12
Grade level: 5
Profile summary: Ari prefers visual steps, concrete examples, and short task chunks. Ari can become overwhelmed by long worksheets and noisy classroom environments.
Communication preferences: simple text, visual steps, choice options
Learning preferences: concrete examples, one-step-at-a-time guidance, visual checklist
Sensory preferences: lower-noise environment when possible
Common barriers: task initiation, noisy environment, long worksheet overwhelm
Effective supports: one-question chunks, first-step prompt, visual checklist
Ineffective supports: repeating verbal instructions without changing the task format
Safety notes: Educational support profile only. Not a clinical diagnosis.
```

---

## Barrier guide data

Create:

```text
neurolearn/data/barrier_guides.json
```

Include all barrier categories from `docs/project_design_v0.md`:

```text
CONCEPT_GAP
LANGUAGE_COMPREHENSION
REPRESENTATION_MISMATCH
EXECUTIVE_FUNCTION
PREDICTABILITY_TRANSITION
SENSORY_REGULATION
EMOTIONAL_REGULATION
COMMUNICATION_ACCESS
SOCIAL_CONTEXT
ASSESSMENT_ACCESS
```

For each category include:

```json
{
  "label": "...",
  "simple_description": "...",
  "example_signals": ["..."],
  "recommended_supports": ["..."]
}
```

Use the descriptions and support mapping from `docs/project_design_v0.md`.

---

## Sample materials

Create three simple `.md` files:

```text
neurolearn/data/sample_materials/grade5_math_fractions.md
neurolearn/data/sample_materials/grade4_science_light.md
neurolearn/data/sample_materials/grade3_reading_story.md
```

Keep them short and demo-friendly. They are not meant to be complete textbooks.

The Grade 5 fractions material should be suitable for the demo scenario:

```text
Topic: Comparing fractions with the same denominator and simple visual reasoning.
```

---

## Streamlit UI requirements

Build the app in `app.py`.

The UI should include these sections:

### 1. Header

Show app name and safety note:

```text
NeuroLearn Support Agent
Educational support suggestions only. Not a clinical diagnosis.
```

### 2. LearnerSupportProfile dashboard

Show the seeded profile and allow user to select profile.

Display:

- display name;
- age range;
- grade level;
- profile summary;
- preferences;
- common barriers;
- effective supports;
- ineffective supports.

### 3. New support session form

Fields:

```text
Role: learner | parent | teacher
Purpose: understand_learning_difficulty | adapt_lesson | create_support_plan | review_previous_support
Selected barrier: selectbox from barrier guide
Session title
Learning task
Observed difficulty
What was tried
Result
Environment notes
Learner response
```

When a barrier is selected, show helper text:

- label;
- simple description;
- example signals;
- recommended supports.

### 4. Lesson material section

Allow one of:

```text
Use sample material
Paste custom lesson
No lesson material
```

If sample is selected, load selected `.md` content.

### 5. Generate support button

When clicked:

1. create support session;
2. save observation;
3. build prompt;
4. call LLM service;
5. parse/validate output;
6. save recommendation;
7. display results.

### 6. Generated support display

Use tabs or cards:

```text
Learner View
Parent View
Teacher View
Adapted Lesson
Follow-up
Raw JSON optional expander
```

### 7. Follow-up form

Fields:

```text
Responder role: learner | parent | teacher
Outcome: helped | partially_helped | did_not_help | not_tested
What helped
What did not help
Next note
```

On save, insert follow-up result and update support profile summary using simple deterministic text append or summary helper.

---

## LLM service requirements

Create:

```text
neurolearn/services/llm_service.py
```

It should support two modes:

### Live mode

Read environment variables:

```text
RUNPOD_API_URL=
RUNPOD_API_KEY=
MODEL_NAME=gemma-4-26b-a4b-it
```

Call a compatible `/v1/chat/completions` endpoint if configured.

Use request body compatible with OpenAI-style chat completions:

```json
{
  "model": "...",
  "messages": [
    {"role": "system", "content": "..."},
    {"role": "user", "content": "..."}
  ],
  "temperature": 0.3,
  "max_tokens": 1800
}
```

### Mock fallback mode

If env vars are missing or the API fails, return a deterministic mock JSON response that matches the required schema.

This is important for video recording and development stability.

Do not crash the UI when the model call fails. Show a warning and use mock output.

---

## Prompt requirements

Create:

```text
neurolearn/services/prompt_service.py
```

The prompt must include:

- role: educational support assistant for autistic learners;
- no diagnosis instruction;
- selected barrier category;
- barrier guide description and support directions;
- learner profile;
- observation;
- optional lesson material;
- required JSON schema.

Important prompt text:

```text
The user has already selected the learning barrier category. Do not override the selected category. You may mention uncertainty and missing information, but use the selected category as the main framing.

Do not diagnose autism, medical conditions, mental health conditions, learning disorders, or disability status. Generate educational support suggestions only.

Return valid JSON only. Do not include markdown.
```

---

## AI output validation

Create a Pydantic model or robust parsing helper for the output schema.

If JSON parse fails:

1. try extracting JSON object from text;
2. if still invalid, use mock fallback response;
3. save/display a warning in the UI.

Required top-level keys:

```text
support_summary
learner_view
parent_view
teacher_view
adapted_lesson
follow_up_question
```

---

## Recommendation display requirements

Render the output in a user-friendly way.

### Learner view

Show:

- message;
- steps;
- choice options.

### Parent view

Show:

- plain explanation;
- home support;
- avoid.

### Teacher view

Show:

- classroom recommendation;
- environment adjustment;
- next observation.

### Adapted lesson

Show:

- short explanation;
- worked example;
- mini quiz.

### Follow-up question

Show question and options.

---

## Profile update behavior

For v0, profile update can be simple and deterministic.

When follow-up is saved:

- if outcome is `helped` or `partially_helped`, append `what_helped` to `effective_supports` if non-empty;
- if outcome is `did_not_help`, append `what_did_not_help` to `ineffective_supports` if non-empty;
- update `profile_summary` with a short timestamped note.

Do not use complex AI summarization for profile update in the first pass unless the basic flow is already stable.

---

## README requirements

Create a short `README.md` with:

- project name;
- purpose;
- safety note;
- v0 scope;
- setup steps;
- env configuration;
- run command;
- demo scenario.

Run command:

```bash
streamlit run app.py
```

---

## .env.example requirements

Create:

```text
RUNPOD_API_URL=
RUNPOD_API_KEY=
MODEL_NAME=gemma-4-26b-a4b-it
```

Mention that if these are empty, the app should use mock fallback.

---

## Acceptance checklist

The initial implementation is acceptable when:

- app launches with `streamlit run app.py`;
- seeded learner profile appears;
- user can start a new support session;
- user can select role, purpose, and barrier;
- barrier helper text appears;
- user can enter observation fields;
- user can choose sample material or paste a custom lesson;
- generate button produces learner/parent/teacher output;
- output is saved to SQLite;
- follow-up can be saved;
- support profile updates after follow-up;
- app works without RunPod API by using mock output;
- no part of the app claims to diagnose autism or clinical conditions.

---

## Development order

Implement in this order:

1. repo structure and requirements;
2. database schema and seed data;
3. barrier guide JSON;
4. sample materials;
5. services for database/profile/session/material loading;
6. prompt builder;
7. mock LLM response;
8. RunPod-compatible LLM call;
9. Streamlit UI;
10. follow-up save and profile update;
11. README and final smoke test.

---

## Scope guardrails

Do not add features outside this instruction unless needed to make the v0 flow work.

Do not implement:

- authentication;
- external user accounts;
- role subtypes;
- auto-classification from free text;
- diagnosis/screening;
- vector database;
- production deployment;
- complex analytics;
- medical/therapy recommendations.

If tempted to add a feature, leave a `TODO` comment instead.

---

## Final smoke test scenario

Use this exact demo scenario:

```text
Learner: Ari
Age range: 9-12
Grade: 5
Role: teacher
Purpose: create_support_plan
Selected barrier: EXECUTIVE_FUNCTION
Session title: Ari fraction worksheet support
Learning task: Complete a fraction worksheet about comparing fractions.
Observed difficulty: Ari looked at the worksheet but did not start.
What was tried: The teacher repeated the instruction verbally.
Result: Ari still did not start.
Environment notes: Classroom was noisy.
Learner response: Ari said, "Too many questions. I don't know where to start."
Lesson material: Grade 5 math fractions sample.
```

Expected output should include:

- learner-facing one-step guidance;
- choice options such as show example, try one question, take short break;
- parent explanation that this may be task-initiation support, not laziness;
- teacher recommendation to break the worksheet into one-question chunks;
- follow-up question about whether chunking helped.

