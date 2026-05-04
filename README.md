# NeuroLearn Support Agent

NeuroLearn Support Agent is an initial prototype concept for an autism-aware educational support system.

The app is designed around a learner-centered support profile. Parents, teachers, and learners can submit structured observations, select a possible learning barrier category, and receive practical support suggestions for the learner, parent, and teacher.

This repository is in the initial design/development stage. The documentation records approved design decisions and a recommended first implementation plan. The application is expected to change as implementation facts appear.

## Safety note

This system does not diagnose autism, mental health conditions, learning disorders, or disability status. It identifies possible learning barriers from available context and suggests educational accommodations for review by learners, parents, and educators.

## Approved v0 direction

- Use `LearnerSupportProfile` as the central anchor.
- Support only three roles: `learner`, `parent`, and `teacher`.
- Use deterministic barrier selection in v0.
- Generate learner, parent, and teacher support outputs.
- Use Python, Streamlit, SQLite, and a Gemma 4 API endpoint or mock fallback.
- Exclude auth, middleware, automatic diagnosis, complex RAG, and production user management.

## Docs

Start here:

```text
docs/project_design_v0.md
docs/codex_initial_development_instructions.md
docs/learning_barrier_classification_references.md
```

## Planned run command

After implementation:

```bash
streamlit run app.py
```

## Planned environment variables

```text
RUNPOD_API_URL=
RUNPOD_API_KEY=
MODEL_NAME=gemma-4-26b-a4b-it
```

If API variables are missing, the app should use mock fallback output so the demo remains stable.
