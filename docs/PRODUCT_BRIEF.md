# Product Brief

## Product

**MindRhythm** is a private Android wellbeing companion that helps users notice changes in their routines and learn which small actions appear helpful for them.

## Problem statement

People commonly experience changes in mood, energy, concentration, sleep, and routine without seeing how those changes relate. Manual journals provide useful context but require consistent effort. Screen-time tools measure duration but do not know how the user felt. Conversational assistants can provide support but often lack behavioural context.

Users need a low-effort and privacy-conscious way to:

- notice meaningful changes from their normal routine;
- connect those changes with direct wellbeing check-ins;
- receive a small and appropriate action rather than a generic lecture; and
- remember which actions they previously found helpful.

## Target users

The initial audience is adults who want to understand everyday stress, energy, attention, and routine patterns. The product is intended for general wellbeing and is not a replacement for professional mental-health care.

## Proposed solution

MindRhythm combines:

1. **Active input:** brief mood, energy, tension, sleep-quality, and context check-ins.
2. **Passive context:** permission-based Android measurements such as foreground app categories, app switching, notification timing, physical activity, and optional Health Connect records.
3. **Personal analysis:** comparisons against the user's own recent baseline.
4. **Guided action:** selection from a reviewed library of low-risk wellbeing activities.
5. **Outcome learning:** before-and-after feedback that ranks activities by reported usefulness in similar contexts.

## Example experience

A user reports low energy and high tension. MindRhythm observes that recent sleep is below the user's normal range and that the current work period contains more interruptions than usual.

The application presents:

> Your energy is lower than your recent average. Sleep has also been shorter and this work period has contained more interruptions than usual. These changes may be related, but the available data cannot establish a cause.

It offers one action, such as a five-minute walk followed by a short notification-free period. The user rates energy and tension afterward. If similar results repeat, MindRhythm can report that the action has often been followed by an improvement for that user.

## Core features

### Quick check-ins

- Mood: 1–5
- Energy: 1–5
- Tension: 1–5
- Sleep quality: 1–5
- Context: work, study, commute, rest, social, or custom
- Optional private note

### Personal baseline

The baseline engine estimates the user's normal range for each available measurement. It requires sufficient observations and reports low confidence when data is sparse.

### Wellbeing dimensions

MindRhythm avoids a single opaque score. It presents separate dimensions:

- subjective wellbeing;
- routine stability;
- attention and interruption load;
- physical activation; and
- digital recovery time.

### Activity feedback loop

Each suggested activity records:

- context before the activity;
- selected activity and duration;
- check-in before and after;
- user-reported usefulness; and
- whether the user wants the activity suggested again.

## Differentiation

MindRhythm does not compete solely as a mood journal, screen-time dashboard, or chatbot. Its defining feature is a local, closed feedback loop that connects personal context to a small action and measures whether the user reports a benefit.

The primary differentiators are:

- interruption and return-to-activity measurements rather than screen time alone;
- comparison with a personal baseline rather than universal limits;
- before-and-after activity outcomes;
- transparent evidence and confidence for each observation;
- useful operation without an account or network connection; and
- collection boundaries that exclude message content and invasive sensors.

### Competitive position

MindRhythm connects capabilities that are usually separated:

| Product category | Common strength | Gap addressed by MindRhythm |
|---|---|---|
| Mood journals | Direct emotional check-ins | Add permission-based behavioural context |
| Digital-wellbeing tools | Screen-time and focus controls | Add the user's reported mood, energy, and tension |
| Symptom trackers | Long-term factors and correlations | Add immediate interruption context and activity feedback |
| AI companions | Accessible conversation and exercises | Ground reflections in transparent, locally calculated facts |
| Research sensing platforms | Rich passive measurements | Offer a smaller, consumer-controlled, offline experience |

The product does not claim that each individual capability is new. Its innovation is the privacy-preserving loop that observes a personal change, recommends one eligible activity, measures the reported response, and improves the next recommendation.

## Real-world value

MindRhythm is intended to create practical value without making medical claims:

- **Earlier awareness:** show a change while it is still understandable and actionable.
- **Lower effort:** combine short check-ins with optional context rather than requiring a long daily journal.
- **Personal usefulness:** remember which activities the user found helpful instead of repeating generic advice.
- **Privacy and access:** preserve core functionality offline and without an account.
- **User agency:** explain evidence, confidence, and missing data so the user can accept or reject each observation.

A successful experience is not one that maximizes engagement. It is one that helps the user understand a pattern, take a manageable action, and leave the application.

## Success measures

Initial product evaluation should measure:

- check-in completion rate;
- median time required for a check-in;
- percentage of observations the user considers relevant;
- percentage of suggested activities completed;
- user-reported usefulness of completed activities;
- retention without excessive notifications;
- local inference latency; and
- battery and memory use.

These are product and usability measures. They do not establish clinical effectiveness.

## Scope boundaries

MindRhythm does not:

- diagnose depression, anxiety, attention disorders, burnout, or any other condition;
- infer emotion solely from phone activity;
- provide medication recommendations;
- monitor conversations, typing, camera, or microphone input;
- guarantee detection of distress or emergencies; or
- replace a qualified healthcare professional.
