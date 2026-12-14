# MindRhythm

**A private, on-device companion for understanding personal wellbeing patterns and learning which small actions help.**

MindRhythm combines short mood, energy, and tension check-ins with permission-based Android signals such as app-use fragmentation, notification interruptions, physical activity, and optional sleep data. It compares recent changes with the user's own baseline, presents transparent observations, and suggests a low-risk wellbeing activity.

The product is designed for general wellbeing and self-reflection. It does not diagnose, treat, or predict mental-health conditions.

## Evaluation summary

| Dimension | MindRhythm's evidence |
|---|---|
| **Innovation** | Connects personal-baseline changes to one activity, measures the user's before-and-after response, and improves future activity ranking |
| **Mobile relevance** | Uses permission-based Android context, immediate check-ins, local storage, and on-device AI; no camera, microphone, or precise location |
| **Feasibility** | Uses established Android APIs, a narrow end-to-end flow, deterministic analytics, and a template fallback when the local model is unavailable |
| **Real-world impact** | Helps users notice changes earlier and learn which small actions they personally find useful without uploading intimate data |

The defining feature is the **closed feedback loop**, not the chatbot: observe a change, explain the evidence, try one action, measure the response, and remember what appeared helpful.

See [`docs/EVALUATION_ALIGNMENT.md`](docs/EVALUATION_ALIGNMENT.md) for the complete evaluation case.

## The problem

Changes in sleep, energy, concentration, and daily routines can be difficult to notice while they are happening. Existing tools often focus on only one part of the problem: manual mood journals, screen-time totals, or generic conversational support.

MindRhythm connects three parts of the experience:

1. How the user says they feel.
2. How their routine has changed relative to their own baseline.
3. Which small actions they report as helpful in similar situations.

## Core product loop

```text
Observe a meaningful change
          ↓
Request a short check-in
          ↓
Explain the possible association
          ↓
Offer one low-risk activity
          ↓
Measure the before-and-after response
          ↓
Learn what appears helpful for this user
```

## Product principles

- **Local by default:** analysis and model inference run on the Android device.
- **Personal, not universal:** patterns are compared with the user's baseline rather than population thresholds.
- **Explainable:** every observation shows the supporting measurements and confidence.
- **Minimal collection:** no message contents, typed text, contacts, camera, microphone, or precise location.
- **Non-diagnostic:** associations are not presented as medical conclusions.
- **User controlled:** every data source is optional and can be disabled independently.

## Key capabilities

- Ten-second mood, energy, tension, and sleep-quality check-ins
- Personal baseline for sleep, activity, digital interruptions, and routine stability
- Notification interruption and activity-recovery measurements
- Optional Android Health Connect integration
- Locally generated daily and weekly reflections
- Reviewed library of breathing, grounding, movement, and routine activities
- Before-and-after activity feedback
- Privacy dashboard and one-tap local data deletion

## Repository contents

- [`docs/EVALUATION_ALIGNMENT.md`](docs/EVALUATION_ALIGNMENT.md) — evidence for innovation, mobile relevance, feasibility, and real-world impact
- [`docs/PRODUCT_BRIEF.md`](docs/PRODUCT_BRIEF.md) — problem, solution, users, differentiation, and outcomes
- [`docs/TECHNICAL_DESIGN.md`](docs/TECHNICAL_DESIGN.md) — Android architecture, data flow, analytics, and local AI
- [`docs/PRIVACY_AND_SAFETY.md`](docs/PRIVACY_AND_SAFETY.md) — data boundaries, consent, safety, and product claims
- [`docs/DEMO_PLAN.md`](docs/DEMO_PLAN.md) — synthetic demonstration scenario and presentation flow
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — scoped implementation and validation plan

## Current status

This repository contains the product and technical documentation. Application code and model assets are intentionally not included.
