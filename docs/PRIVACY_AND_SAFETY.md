# Privacy and Safety

## Product position

MindRhythm is a general-wellbeing and self-reflection product. It is not a diagnostic system, medical device, therapist, crisis-monitoring service, or substitute for professional care.

## Privacy commitments

### Local processing

The intended production configuration performs event processing, baseline calculation, activity selection, and language-model inference on the Android device.

The application should not request the Android `INTERNET` permission for its core offline configuration. Cloud analytics, advertising SDKs, and remote crash-reporting SDKs are excluded from that configuration.

### Data minimization

MindRhythm collects only information required for an enabled feature.

Potentially stored:

- wellbeing check-ins;
- user-selected context;
- app category and summarized foreground duration;
- notification counts and timing metadata;
- optional sleep and activity summaries;
- activity completion and usefulness feedback; and
- optional encrypted journal notes.

Explicitly excluded:

- notification message content;
- typed text from other applications;
- contacts and sender identities;
- call and message logs;
- screen contents;
- camera and microphone recordings;
- precise location; and
- advertising identifiers.

### User control

The application provides:

- independent controls for each optional data source;
- a clear explanation before Android settings access is requested;
- data-retention controls;
- deletion of individual entries;
- deletion of all local data;
- optional user-initiated local export; and
- the ability to disable or remove the local model.

### Storage

- Structured records use app-private storage.
- Sensitive notes are encrypted using keys protected by Android Keystore.
- Authentication can protect application access.
- Automatic platform backup is disabled when it would violate the local-only promise.
- Raw events are retained only as long as required to build summaries.

## Safe interpretation

The application distinguishes among:

- **measurement:** a value directly observed or entered;
- **association:** two measurements that changed together;
- **interpretation:** a possible explanation supplied by the user; and
- **clinical conclusion:** something the application does not produce.

Approved language:

> Lower-energy check-ins occurred on several days when sleep was below your usual range.

Disallowed language:

> Your sleep pattern proves that you are depressed.

## Language-model safety

The language model cannot:

- create diagnoses;
- estimate clinical risk from passive behaviour;
- advise starting, stopping, or changing medication;
- claim that an association establishes causation;
- invent unavailable measurements;
- pressure the user to continue an activity; or
- conduct unrestricted emergency counselling.

Structured outputs are validated before display. A deterministic renderer is used when generated output violates product rules.

## Activities

Activities are selected from a versioned and reviewed local catalogue. Free-form model-generated treatment instructions are not allowed.

Each activity includes:

- concise instructions;
- expected duration;
- suitability rules;
- accessibility alternatives; and
- conditions under which it should not be suggested.

The user can dismiss an activity without penalty and prevent it from being suggested again.

## Emergency support

MindRhythm cannot guarantee detection of distress or an emergency. Passive measurements are never used to conclude that a user is safe.

The interface includes a persistent support option that can provide:

- a user-configured trusted contact;
- the system emergency-call action; and
- locally bundled, region-appropriate crisis resources.

If a user explicitly reports immediate danger, the conversational experience stops and a fixed support screen is displayed. The screen clearly states that the application is not an emergency service.

## Inclusion and accessibility

- Avoid shame, streak loss, and failure language.
- Do not assume that high phone use is harmful.
- Support reduced motion, scalable text, screen readers, and colour-independent status indicators.
- Allow users to hide measurements that increase distress.
- Keep check-ins optional and easy to dismiss.
- Evaluate content with mental-health professionals and people with lived experience before public release.

## Validation requirements

Before real-world health claims are made, the product requires:

- usability testing;
- security and privacy review;
- evaluation of false or misleading observations;
- bias and accessibility review;
- professional review of all activity content;
- applicable legal and regulatory assessment; and
- a plan for reporting and addressing harmful outputs.
