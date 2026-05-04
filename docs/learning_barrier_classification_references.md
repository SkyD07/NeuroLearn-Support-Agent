# Learning Barrier Classification v0 — Reference Notes

## Purpose

This document explains the reference basis for the proposed **Learning Barrier Classification v0** for an autism-aware education support system.

The taxonomy is intended for **educational support-needs profiling**, not medical diagnosis. The system should classify possible barriers to learning access, generate a **root-cause hypothesis**, recommend educational accommodations, and show uncertainty where evidence is insufficient.

Suggested product wording:

> This system does not diagnose autism, mental health conditions, learning disorders, or disability status. It identifies possible learning barriers from available context and suggests educational accommodations for review by learners, parents, educators, and qualified professionals.

---

## Core design references

### 1. WHO International Classification of Functioning, Disability and Health (ICF)

**Use in taxonomy:**

The ICF is the main conceptual foundation for treating learning difficulty as an interaction between the learner, the activity, participation, and environmental factors. This supports the design choice to classify **barriers** rather than labeling the learner as deficient.

**Relevant idea:**

Functioning and disability occur in context, and environmental factors can act as either barriers or facilitators.

**Reference:**

- World Health Organization. *International Classification of Functioning, Disability and Health (ICF).*  
  https://www.who.int/standards/classifications/international-classification-of-functioning-disability-and-health

---

### 2. Universal Design for Learning (UDL) Guidelines by CAST

**Use in taxonomy:**

UDL supports the design of flexible learning environments through multiple means of engagement, representation, and action/expression. This directly informs barrier classes such as `REPRESENTATION_MISMATCH`, `COMMUNICATION_ACCESS`, `ASSESSMENT_ACCESS`, and `EMOTIONAL_REGULATION`.

**Relevant idea:**

There is no single best way for all learners to engage with content, understand information, or express learning. Learning systems should provide options.

**Reference:**

- CAST. *Universal Design for Learning Guidelines.*  
  https://udlguidelines.cast.org/
- CAST. *Representation — UDL Guidelines.*  
  https://udlguidelines.cast.org/representation/
- CAST. *Action & Expression — UDL Guidelines.*  
  https://udlguidelines.cast.org/action-expression/

---

### 3. CDC autism characteristics and diagnostic caution

**Use in taxonomy:**

CDC materials are used only as background for autism-related domains: social communication, restricted/repetitive behaviors or interests, sensory differences, and different ways of learning, moving, or paying attention. The taxonomy deliberately avoids using DSM-5 criteria as an automated diagnosis.

**Relevant idea:**

Autistic people may have differences in communication, interaction, sensory processing, learning, movement, and attention, but clinical diagnosis requires appropriate professional evaluation.

**Reference:**

- Centers for Disease Control and Prevention. *Signs and Symptoms of Autism Spectrum Disorder.*  
  https://www.cdc.gov/autism/signs-symptoms/index.html
- Centers for Disease Control and Prevention. *Clinical Testing and Diagnosis for Autism Spectrum Disorder.*  
  https://www.cdc.gov/autism/hcp/diagnosis/index.html

---

### 4. Evidence-Based Practices for autistic learners: NCAEP / NPDC / AFIRM / IRIS

**Use in taxonomy:**

These references support the recommendation layer after a barrier is classified. They are especially useful for mapping barriers to practical supports such as visual supports, task analysis, prompting, modeling, social narratives, reinforcement, and communication supports.

**Relevant idea:**

Educational recommendations should be grounded in evidence-informed practices rather than only general LLM suggestions.

**References:**

- Steinbrenner, J. R., Hume, K., Odom, S. L., Morin, K. L., Nowell, S. W., Tomaszewski, B., Szendrey, S., McIntyre, N. S., Yücesoy-Özkan, S., & Savage, M. N. (2020). *Evidence-Based Practices for Children, Youth, and Young Adults with Autism.* National Clearinghouse on Autism Evidence and Practice, Frank Porter Graham Child Development Institute, University of North Carolina at Chapel Hill.  
  https://ncaep.fpg.unc.edu/wp-content/uploads/EBP-Report-2020.pdf
- National Professional Development Center on Autism Spectrum Disorder. *Evidence-Based Practices.*  
  https://autismpdc.fpg.unc.edu/ebps/
- AFIRM. *Modules.*  
  https://afirm.fpg.unc.edu/afirm-modules/
- IRIS Center. *Autism Spectrum Disorder: Evidence-Based Practices.*  
  https://iris.peabody.vanderbilt.edu/module/asd2/cresource/q1/p02/

---

## Barrier classes and source mapping

| Code | Barrier class | Why it exists | Main source basis | Example support direction |
|---|---|---|---|---|
| `CONCEPT_GAP` | Concept / prerequisite gap | The learner may not yet understand the academic concept or prerequisite skill. | General education design + UDL representation; used to distinguish access barriers from true content knowledge gaps. | Reteach prerequisite, use concrete example, retrieve simpler lesson material. |
| `LANGUAGE_COMPREHENSION` | Language / instruction comprehension | The task wording, vocabulary, hidden implication, or instruction style may block access. | UDL representation; CDC communication differences; ICF activity/environment interaction. | Rewrite literally, simplify vocabulary, define terms, provide examples. |
| `REPRESENTATION_MISMATCH` | Learning format mismatch | The learner may need content represented differently, such as visual, concrete, stepwise, or interest-based. | UDL representation principle; CAST states that no single means of representation is optimal for every learner. | Convert text into visual explanation, worked example, diagram, sequence, or concrete analogy. |
| `EXECUTIVE_FUNCTION` | Planning / task initiation / sequencing | The learner may understand the task but struggle to start, plan, sequence, monitor, or complete it. | ICF activity performance; evidence-based supports such as task analysis and structured supports. | Checklist, first-step prompt, task chunking, timer, task analysis. |
| `PREDICTABILITY_TRANSITION` | Predictability / transition barrier | The learner may struggle when switching activities, facing uncertainty, or dealing with unexpected changes. | CDC autism characteristics; evidence-informed visual supports and schedules; ICF environmental fit. | Visual schedule, first-then plan, transition warning, preview of change. |
| `SENSORY_REGULATION` | Sensory environment barrier | Noise, light, crowding, texture, movement demands, or screen load may reduce access to learning. | CDC sensory differences; ICF environmental factors. | Quiet option, break, reduce stimuli, seating/environment adjustment. |
| `EMOTIONAL_REGULATION` | Anxiety / frustration / overload | The learner’s emotional state may block participation, especially after ambiguity, repeated failure, sensory overload, or pressure. | UDL engagement; ICF participation; autism education supports should reduce barriers and increase access. | Calm mode, low-pressure retry, easier entry task, validation, break option. |
| `COMMUNICATION_ACCESS` | Response / communication access | The learner may know something but be unable to express an answer, request help, or communicate needs in the expected format. | UDL action/expression; CDC communication differences; evidence-based communication supports. | Choice buttons, AAC-style options, typed response, visual response board, extra processing time. |
| `SOCIAL_CONTEXT` | Social / classroom participation barrier | Group work, peer interaction, hidden rules, or social expectations may block learning access. | CDC social communication domain; social narratives and peer/classroom supports from autism EBP sources. | Social narrative, group role card, explicit rule explanation, teacher mediation note. |
| `ASSESSMENT_ACCESS` | Test/worksheet format barrier | The assessment may measure format access, language load, timing, or response mode instead of actual knowledge. | UDL action/expression; ICF activity/participation framing. | Alternative response mode, reduced ambiguity, untimed option, oral/visual/choice-based assessment. |

---

## Why this is a classification of barriers, not diagnosis

The taxonomy separates **observed behavior** from **possible barrier** and **recommended next probe**.

Example:

```json
{
  "observation": "Learner refuses to start worksheet",
  "possible_barriers": [
    "EXECUTIVE_FUNCTION",
    "LANGUAGE_COMPREHENSION",
    "EMOTIONAL_REGULATION",
    "SENSORY_REGULATION"
  ],
  "root_cause_hypothesis": "The worksheet may feel too large, unclear, overwhelming, or inaccessible in the current environment.",
  "confidence": "medium",
  "next_probe": "Offer one item only with a visual first-step prompt and check whether the learner can begin."
}
```

The system should avoid claims like:

```text
The learner refused because they are autistic.
The learner has executive dysfunction.
The learner has anxiety disorder.
```

Instead, use cautious educational language:

```text
The available evidence suggests a possible task-initiation or instruction-access barrier. Try a first-step prompt and one-question chunk to test whether access improves.
```

---

## Recommended classifier output schema

```json
{
  "barrier_profile": {
    "primary_barrier": "EXECUTIVE_FUNCTION",
    "secondary_barriers": ["LANGUAGE_COMPREHENSION", "EMOTIONAL_REGULATION"],
    "confidence": "medium",
    "evidence": [
      "Learner did not start the task",
      "Task is multi-step",
      "No direct evidence yet that the concept itself is misunderstood"
    ],
    "missing_information": [
      "sensory context",
      "whether learner can solve one item with support",
      "preferred communication mode"
    ]
  },
  "next_probe": {
    "purpose": "Differentiate concept gap from access/task-initiation barrier",
    "action": "Offer one question only with a visual first-step prompt"
  },
  "recommended_adaptation": {
    "learner_support": "Let's do only the first step together.",
    "teacher_support": "Break the worksheet into one-question chunks and give a visible checklist.",
    "parent_support": "Use a first-then plan at home: first one short task, then a preferred activity."
  },
  "safety_note": "This is an educational support hypothesis, not a clinical diagnosis."
}
```

---

## Agent tool mapping

| Barrier | Suggested agent tool |
|---|---|
| `CONCEPT_GAP` | Lesson retriever, prerequisite explainer, worked-example generator |
| `LANGUAGE_COMPREHENSION` | Instruction simplifier, literal-language rewriter, vocabulary definer |
| `REPRESENTATION_MISMATCH` | Visual explanation generator, diagram/story/concrete-example adapter |
| `EXECUTIVE_FUNCTION` | Checklist generator, task analysis tool, first-step prompt generator |
| `PREDICTABILITY_TRANSITION` | Visual schedule tool, first-then planner, transition preview generator |
| `SENSORY_REGULATION` | Sensory accommodation recommender, low-stimulation mode selector |
| `EMOTIONAL_REGULATION` | Calm-mode coach, low-pressure retry generator, break planner |
| `COMMUNICATION_ACCESS` | Choice-board generator, AAC-style response options, alternative answer format tool |
| `SOCIAL_CONTEXT` | Social narrative generator, group-role card generator, teacher mediation note tool |
| `ASSESSMENT_ACCESS` | Alternative assessment generator, ambiguity reducer, response-format adapter |

---

## Suggested writeup paragraph

The project uses a custom Learning Barrier Classification v0 as an educational support-needs taxonomy. The taxonomy is informed by the WHO ICF model, which frames functioning as an interaction between the learner and environmental context; CAST Universal Design for Learning, which emphasizes flexible engagement, representation, and action/expression; CDC autism guidance, which identifies communication, sensory, learning, attention, movement, and behavioral differences without using them as automated diagnostic labels; and autism evidence-based practice resources from NCAEP, NPDC, AFIRM, and IRIS. The classifier does not diagnose autism or clinical conditions. Instead, it generates a root-cause hypothesis about possible access barriers and maps those barriers to educational accommodations for learners, parents, and teachers to review.

---

## Short bibliography

1. World Health Organization. *International Classification of Functioning, Disability and Health (ICF).* https://www.who.int/standards/classifications/international-classification-of-functioning-disability-and-health
2. CAST. *Universal Design for Learning Guidelines.* https://udlguidelines.cast.org/
3. CAST. *Representation — UDL Guidelines.* https://udlguidelines.cast.org/representation/
4. CAST. *Action & Expression — UDL Guidelines.* https://udlguidelines.cast.org/action-expression/
5. Centers for Disease Control and Prevention. *Signs and Symptoms of Autism Spectrum Disorder.* https://www.cdc.gov/autism/signs-symptoms/index.html
6. Centers for Disease Control and Prevention. *Clinical Testing and Diagnosis for Autism Spectrum Disorder.* https://www.cdc.gov/autism/hcp/diagnosis/index.html
7. Steinbrenner, J. R., et al. (2020). *Evidence-Based Practices for Children, Youth, and Young Adults with Autism.* National Clearinghouse on Autism Evidence and Practice. https://ncaep.fpg.unc.edu/wp-content/uploads/EBP-Report-2020.pdf
8. National Professional Development Center on Autism Spectrum Disorder. *Evidence-Based Practices.* https://autismpdc.fpg.unc.edu/ebps/
9. AFIRM. *Modules.* https://afirm.fpg.unc.edu/afirm-modules/
10. IRIS Center. *Autism Spectrum Disorder: Evidence-Based Practices.* https://iris.peabody.vanderbilt.edu/module/asd2/cresource/q1/p02/
