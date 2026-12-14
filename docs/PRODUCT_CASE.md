# Why MindRhythm

## A gap between logs and support

A mood journal knows how a user feels, but usually lacks the context surrounding that feeling. A screen-time tool knows how long applications were open, but not whether the user felt calm, tired, focused, or overwhelmed. A conversational assistant can offer an exercise, but may not remember whether that exercise was useful in a similar situation.

MindRhythm connects these disconnected pieces without turning the phone into an invasive monitoring device.

## A different product loop

The core experience is a private learning cycle:

```text
A change from the user's normal pattern
                +
A short wellbeing check-in
                ↓
An observation with visible evidence
                ↓
One suitable activity
                ↓
Before-and-after feedback
                ↓
A better personal ranking next time
```

Four design choices make this loop useful:

1. **The user is their own reference.** MindRhythm looks for changes from a personal baseline instead of applying a universal screen-time limit.
2. **Interruptions have a cost beyond duration.** The application considers app switching, likely notification reactions, and estimated time taken to return to an activity.
3. **Suggestions produce feedback.** The user records whether an activity appeared helpful, allowing future suggestions to reflect personal experience.
4. **AI explains; code measures.** Deterministic analytics calculate the facts. A constrained local model turns those supplied facts into clear and supportive language.

The product does not claim that mood tracking, screen-time analysis, or AI conversation is individually new. Its contribution is joining them in a transparent, privacy-preserving feedback loop.

## The phone as a private context engine

MindRhythm depends on capabilities naturally available on Android:

- foreground app and screen-state events;
- notification timing and app category;
- optional physical-activity context;
- optional sleep and activity records through Health Connect;
- immediate check-ins that require only a few taps;
- timely one-to-five-minute wellbeing activities; and
- local storage and model inference.

A desktop dashboard could display a report, but it could not provide the same continuous context or immediate interaction. In MindRhythm, the phone is the sensor, processor, private record, and delivery surface.

The design deliberately avoids camera, microphone, precise location, contacts, typed text, screen contents, and message contents. Useful context should not require maximum data collection.

## From concept to a working flow

The first version relies on established Android components and preserves a fallback for every optional capability.

| Product need | Primary approach | If unavailable |
|---|---|---|
| Check-ins and evidence cards | Kotlin and Jetpack Compose | Always available offline |
| Structured local history | Room | Seeded in-memory demonstration data |
| App-use patterns | UsageStatsManager after user approval | Manual check-ins continue to work |
| Interruption timing | NotificationListenerService metadata | Interruption measurements are omitted |
| Sleep and movement | Optional Health Connect records | User enters sleep quality manually |
| Background summaries | WorkManager | Summaries run when the app opens |
| Sensitive note protection | Android Keystore | Optional notes remain disabled |
| Supportive reflection | Quantized local model | Deterministic template renderer |

The core path requires no root access, Accessibility Service, cloud backend, continuous model execution, or operating-system modification.

The initial end-to-end flow is intentionally narrow:

1. Complete a check-in.
2. Read a synthetic or collected context summary.
3. Compare it with a personal baseline.
4. Display one evidence-backed observation.
5. Complete one suggested activity.
6. Record before-and-after feedback.
7. Generate a local reflection.

Optional health integrations and a broader activity catalogue can be added after this loop is reliable.

## Useful failure modes

MindRhythm is designed to say less rather than guess.

| Situation | Behaviour |
|---|---|
| Baseline is too sparse | Show “not enough information yet” |
| Permission is declined | Preserve manual-only operation |
| Health records are missing | Omit the affected observation |
| Notification reaction is ambiguous | Label it as likely, not confirmed |
| Model is slow or unavailable | Use a deterministic reflection |
| Generated text introduces an unsupported claim | Reject it before display |
| Battery conditions are unsuitable | Defer non-urgent aggregation |

This makes the application demonstrable with synthetic data while keeping production behaviour honest about uncertainty.

## What changes for the user

MindRhythm can help a user:

- notice a routine change earlier;
- understand the context surrounding low-energy or high-tension check-ins;
- replace generic advice with one manageable activity;
- remember which activities they personally found useful;
- keep intimate behavioural and journal information on the phone; and
- optionally share a user-controlled summary with a trusted professional.

A successful interaction is short. The goal is not to keep the user engaged with the application. The goal is to help them understand a pattern, take a manageable action, and return to their day.

## How usefulness will be measured

The first product studies should measure:

- how long a check-in takes;
- how often users consider an observation relevant;
- how often suggested activities are completed;
- the before-and-after change reported by the user;
- whether an activity remains useful in similar contexts;
- retention without excessive reminders;
- the percentage of the core experience available offline; and
- battery, memory, and local inference performance.

These measurements assess usability and perceived usefulness. They do not establish diagnosis, treatment, or clinical effectiveness.

## Designed to earn trust

Local processing removes the need to upload raw behavioural or journal data. Progressive permissions let people begin with check-ins and add context only after understanding its value. Every observation includes its evidence, confidence, and missing information.

MindRhythm supports self-reflection and general wellbeing. It does not diagnose conditions, recommend medication, replace professional care, or guarantee detection of emergencies. A narrow and honest promise is more valuable than an impressive but unsafe claim.
