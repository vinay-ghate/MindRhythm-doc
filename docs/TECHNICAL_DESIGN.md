# Technical Design

## Overview

MindRhythm is designed as a local-first Android application. Lightweight Android services collect permission-based events, deterministic analytics produce measurements, and a small local language model converts approved structured facts into clear reflections.

```text
Android event sources
        ↓
Normalization and minimization
        ↓
Encrypted local storage
        ↓
Baseline and association engine
        ↓
Activity selection
        ↓
Constrained local language model
        ↓
Compose user interface
```

## Proposed Android stack

- Kotlin
- Jetpack Compose
- Room
- WorkManager
- Android Keystore
- UsageStatsManager
- NotificationListenerService
- Optional Health Connect integration
- A quantized Android-compatible local model runtime

## Implementation choices

| Product need | Practical implementation | Failure-safe behaviour |
|---|---|---|
| Fast check-ins | Native Compose controls and Room writes | No model dependency |
| Personal baseline | Median-based Kotlin calculations | Show insufficient data instead of guessing |
| App-use context | UsageStatsManager after explicit access | Continue in manual-only mode |
| Interruption context | NotificationListenerService metadata | Omit the metric when access is absent |
| Sleep and movement | Optional Health Connect records | Use user-entered sleep quality |
| Supportive reflection | Small local model using structured facts | Render a deterministic template |
| Timely background work | WorkManager with battery-aware constraints | Aggregate when the app next opens |
| Sensitive note storage | Android Keystore-protected encryption | Disable notes if secure storage fails |

No backend is required for the core flow. No root access, Accessibility Service, continuous camera or microphone processing, or operating-system modification is required.

## Data sources

### Required user input

- Mood, energy, and tension scores
- User-selected context
- Activity usefulness feedback

### Optional Android sources

- Foreground application events from UsageStatsManager
- Screen interactive-state events where available
- Notification package, category, posted time, and removal time
- Physical activity when the relevant permission is granted
- Sleep and activity records selected through Health Connect

Notification titles, message bodies, sender names, and action contents are excluded.

## Permissions strategy

Permissions are requested progressively when a feature is enabled. The application remains useful with manual check-ins alone.

Potential access includes:

- Usage Access through Android settings
- Notification Access through Android settings
- Notification permission for MindRhythm reminders
- Activity Recognition for optional movement context
- Selected Health Connect permissions

The design excludes Accessibility Service, precise location, microphone, camera, contacts, call logs, and broad package visibility.

## Event model

```text
WellbeingCheckIn
- id
- timestamp
- mood
- energy
- tension
- sleepQuality
- context
- optionalEncryptedNote

AppSessionSummary
- periodStart
- periodEnd
- appCategory
- foregroundDuration
- switchCount

InterruptionSummary
- periodStart
- periodEnd
- notificationCount
- likelyReactionCount
- medianLikelyReactionDelay
- estimatedReturnDelay

HealthContext
- date
- sleepDuration
- activeMinutes
- steps
- sourceAvailability

WellbeingActivity
- id
- activityType
- startedAt
- completedAt
- beforeCheckInId
- afterCheckInId
- userRatedHelpful

GeneratedReflection
- period
- structuredInputHash
- generatedAt
- text
- modelVersion
```

Raw events should be aggregated and removed after a short retention period when detailed records are no longer needed.

## Baseline engine

The engine calculates a rolling baseline from recent valid periods. It should account for time of day and weekday when enough observations exist.

A standardized deviation can be represented as:

```text
deviation = (current value - baseline median) / robust variability
```

Median and median absolute deviation are preferable to mean and standard deviation for noisy behavioural measurements.

Every result includes:

- observation count;
- missing-data percentage;
- baseline period;
- deviation direction and magnitude; and
- confidence: insufficient, low, medium, or high.

No observation is produced when the minimum data requirement is not met.

## Association engine

The initial version uses transparent calculations rather than predictive clinical models.

Example questions include:

- Are low-energy check-ins more common after below-baseline sleep?
- Is high tension reported more often during periods with above-baseline interruption load?
- Which completed activities are most often followed by a user-reported improvement?

Associations are presented as observations, never as causal conclusions.

## Activity selection

Activities come from a reviewed local catalogue with metadata:

```text
ActivityDefinition
- type
- title
- instructions
- expectedDuration
- suitableContexts
- contraindicationNotes
- accessibilityOptions
- contentVersion
```

Selection uses deterministic eligibility rules followed by a personal ranking based on prior feedback. The user can hide any activity permanently.

## Local language model

The model receives only a compact structured summary. It does not query raw notification events or unrestricted historical notes.

Example input:

```json
{
  "energy_change": -0.8,
  "sleep_change_minutes": -52,
  "interruption_change_percent": 38,
  "best_previous_activity": "short_walk",
  "helpful_count": 6,
  "attempt_count": 8,
  "confidence": "medium"
}
```

Generation constraints:

- use only supplied facts;
- state uncertainty;
- do not diagnose;
- do not recommend medication;
- recommend no more than one or two eligible activities;
- do not use judgmental language; and
- redirect explicit emergency statements to the fixed safety flow.

A deterministic template renderer remains available when the model is unavailable or disabled.

## Performance design

- Event processing uses small batches.
- Historical raw events are converted into hourly and daily summaries.
- Model inference runs only after an explicit user action or scheduled reflection.
- The model is unloaded when no longer required.
- Generated reflections are cached by structured-input hash.
- Heavy aggregation can be deferred until charging or idle.
- The core experience remains functional without model inference.

## Initial implementation scope

The first functional version should include:

1. Local onboarding and consent controls
2. Manual check-ins
3. Seeded synthetic history
4. Usage and interruption summaries
5. Personal baseline cards
6. One activity flow with before-and-after feedback
7. Local reflection generation or deterministic fallback
8. Privacy dashboard and data deletion

Optional Health Connect support can follow after the core loop is stable.

## Android references

- [UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager)
- [NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService)
- [Health Connect](https://developer.android.com/health-and-fitness/health-connect)
- [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent)
- [Android Keystore](https://developer.android.com/privacy-and-security/keystore)
