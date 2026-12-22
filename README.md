# ReadyMAMA

A birth preparedness assessment app built with Flutter for a client. An expectant mother answers a bilingual (English and Filipino) questionnaire and sees how ready she is in each area. It works offline.

**Status:** in development (version 0.1.0).

| Area | State |
|---|---|
| Assessment: 59 questions across delivery plan, hospital bag, emergency plan, self-preparedness, support person and danger signs | Built |
| Readiness scoring and results screen | Built |
| Danger sign screening, kept separate from the score | Built |
| Dashboard, hospital bag, emergency contacts, reminders, profile | Placeholder screens |

This is not a medical device and does not replace advice from a health professional.

## Tech stack

Flutter, Riverpod, Drift (SQLite) for offline storage, go_router.

## Run locally

Requires Flutter with Dart 3.12 or newer.

```bash
flutter pub get
flutter run
```

## Checks

```bash
flutter analyze
flutter test      # 69 tests
```

`tools/verify_question_bank.py` checks the question bank against its source document. Scoring rules and judgement calls are recorded in [UPDATED_DETAILS.md](UPDATED_DETAILS.md).

## Project structure

```text
lib/app        application root
lib/core       database, translations, routing, theme
lib/features   assessment, dashboard, hospital bag, emergency, reminders, profile
assets/i18n    English and Filipino text
```

## My role

Solo developer.
