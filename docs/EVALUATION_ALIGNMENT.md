# Evaluation Alignment

This document maps MindRhythm to four evaluation dimensions: innovation, mobile relevance, feasibility, and real-world impact.

## Innovation — 25 points

### What is new

MindRhythm is not another mood journal, screen-time counter, or unrestricted chatbot. Its central innovation is a private, closed learning loop:

```text
Personal baseline change
        +
Direct wellbeing check-in
        ↓
Transparent observation
        ↓
One suitable activity
        ↓
Before-and-after feedback
        ↓
A better personal ranking next time
```

The product combines four ideas in one workflow:

1. **Personal baseline:** it asks whether behaviour changed for this user rather than applying a universal screen-time limit.
2. **Interruption recovery:** it measures app switching, likely notification reactions, and estimated return time instead of relying on total screen time alone.
3. **N-of-1 learning:** it learns which low-risk activities the user reports as helpful in a specific context.
4. **Explainable local AI:** deterministic code calculates every measurement; on-device AI explains supplied facts without inventing a diagnosis.

### Why this is meaningfully different

- Mood journals know how a user feels but usually lack passive digital context.
- Digital-wellbeing tools know how a phone is used but not how the user feels.
- AI companions can converse but may not have transparent behavioural evidence.
- Broad symptom trackers can show correlations but are not centred on interruption recovery and immediate before-and-after activity feedback.

MindRhythm connects these categories while deliberately collecting less sensitive data than many passive-sensing approaches.

### Innovation proof in the prototype

The prototype will demonstrate two fictional users with similar total phone use but different personal baselines. Only the user with a meaningful change receives an observation. It will then show how activity feedback updates that user's future activity ranking.

## Mobile relevance — 25 points

### Why the phone is essential

The experience depends on capabilities available on an Android phone:

- foreground app and screen-state events;
- notification timing and app category;
- optional physical-activity context;
- optional sleep and activity records through Health Connect;
- immediate, low-effort check-ins;
- timely wellbeing activities; and
- private on-device inference.

A desktop dashboard could display results, but it could not provide the same continuous personal context or timely interaction. The phone is the sensing, computing, storage, and intervention platform.

### Mobile-first interaction

- Check-ins require only a few taps.
- Observations are delivered as compact evidence cards.
- Activities are designed for one to five minutes.
- Collection continues through lightweight event summaries rather than continuous heavy processing.
- The core flow works offline and without an account.
- Every optional Android data source has an independent control.

### Responsible use of mobile capabilities

MindRhythm intentionally avoids camera, microphone, precise location, contacts, typed text, screen contents, and message contents. The goal is to obtain useful context with the smallest reasonable privacy cost.

## Feasibility — 25 points

### Why it can be built

The first version uses established Android components:

| Requirement | Implementation | Fallback |
|---|---|---|
| Check-ins and evidence cards | Kotlin and Jetpack Compose | Fully available offline |
| Local structured data | Room | Seeded in-memory data for demonstration |
| Usage patterns | UsageStatsManager with user-granted access | Manual check-ins remain functional |
| Notification timing | NotificationListenerService with user-granted access | Omit interruption metrics |
| Sleep and activity | Optional Health Connect permissions | User-entered sleep quality |
| Background aggregation | WorkManager | Aggregate when the app opens |
| Key protection | Android Keystore | Sensitive notes disabled if unavailable |
| Reflection generation | Quantized local model | Deterministic template renderer |

The design requires no root access, Accessibility Service, custom operating-system changes, cloud backend, or continuous model execution.

### Scope control

The first version has one complete flow:

1. Complete a check-in.
2. Read a synthetic or collected context summary.
3. Compare it with a personal baseline.
4. Display one evidence-backed observation.
5. Complete one suggested activity.
6. Record before-and-after feedback.
7. Generate a local reflection.

Optional health integration, larger activity libraries, and long-term validation are deliberately separated from the core build.

### Technical risk management

| Risk | Mitigation |
|---|---|
| Missing permissions | Preserve a useful manual-only mode |
| Sparse baseline data | Seed fictional history for demonstration and report insufficient confidence in production |
| Model latency or memory pressure | Load only on demand, cache output, and retain template fallback |
| Battery impact | Summarize events in batches and avoid continuous inference |
| Incorrect AI statement | Generate from structured facts and validate output before display |
| Ambiguous notification reaction | Label it as a likely reaction, not a confirmed response |

## Real-world impact — 25 points

### Who benefits

The initial users are adults, particularly students and working professionals, who want to understand everyday changes in energy, tension, attention, sleep, and routine without uploading intimate information to a remote service.

### Practical value

MindRhythm can help a user:

- notice a routine change earlier;
- understand the context surrounding low-energy or high-tension check-ins;
- replace generic advice with one manageable action;
- remember which actions they personally found useful;
- discuss a user-controlled summary with a trusted professional if they choose; and
- use the product where connectivity is limited or cloud processing is undesirable.

### Measurable outcomes

The initial evaluation will measure:

- check-in completion and time required;
- percentage of observations users mark as relevant;
- activity completion rate;
- before-and-after change reported by the user;
- repeated usefulness of the same activity in similar contexts;
- retention without excessive reminders;
- percentage of core flows completed offline; and
- battery, memory, and local inference performance.

These outcomes evaluate usefulness and behaviour. They do not establish diagnosis, treatment, or clinical effectiveness.

### Scalability and trust

Local processing removes the need to upload raw behavioural or journal data. A reviewed activity catalogue and deterministic analytics can be translated and adapted without retraining the core system. Progressive permissions let users begin with manual check-ins and add context only when they understand its value.

### Safety boundary

MindRhythm supports self-reflection and general wellbeing. It does not diagnose conditions, recommend medication, replace professional care, or guarantee detection of emergencies. This narrow claim makes the product safer and more credible while preserving meaningful everyday value.

## Summary

| Dimension | Evidence |
|---|---|
| Innovation | Personal-baseline, interruption-recovery, and activity-outcome loop with explainable local AI |
| Mobile relevance | Android-derived context, immediate check-ins, on-device storage and inference |
| Feasibility | Established APIs, narrow end-to-end scope, permission fallbacks, no backend requirement |
| Real-world impact | Earlier self-awareness, personalised low-risk actions, measurable usefulness, strong privacy boundary |
