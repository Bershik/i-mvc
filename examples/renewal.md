# Worked example · A renewal reminder

**Status · 19 December 2026.** Proposed fixture and expected behaviour for the architecture review. The records and rules are fictional.

> Help me prepare my stay-document renewal before my trip. Tell me what’s missing and ask before adding a reminder.

## Starting facts

The simulated date is 1 May 2030. The signed-in user, A, selects document D1 and confirms departure on 18 May. The fictional renewal requires a photo and an address record. D1 has the photo. The proposed reminder is seven calendar days before departure.

| Document | Owner | Expiry |
| --- | --- | --- |
| D1 | A | 20 May 2030 |
| D2 | A | 30 September 2030 |
| D3 | B | 10 May 2030 |

## One read and one write

| Path | Expected behaviour |
| --- | --- |
| Direct read | A selects “Expiring in 30 days” in the web app. The query returns D1, including when intent resolution is unavailable. The same application query can serve an eligible assistant or automation under its own grant. |
| Reminder proposal | The assistant shows the missing address record and offers a reminder for 11 May. The application records no reminder before approval. A can correct the departure date, approve or decline. |
| Reminder commit | With exact approval for 11 May and current authority, the application creates one reminder for A on that date. Read it back and return its identifier. The renewal checklist still shows the missing address record. If A declines, keep the checklist available and create zero reminders. |

## Change the departure date before commit

The operation is still `scheduleReminder(D1, daysBefore=7)`. Moving departure from 18 May to 16 May changes its effect from 11 May to 9 May. Run each case from a fresh copy of the fixture.

| What the person approved | Expected behaviour after the change |
| --- | --- |
| “Schedule this reminder for 11 May.” | Disclose 9 May and obtain fresh approval before writing any reminder for that date. A stale browser screen showing 11 May must preserve the same approval boundary as the assistant. |
| “Schedule one reminder seven days before departure, on any date from 8 to 12 May.” | The application may create the 9 May reminder if current authority and policy permit it. Read back the result and show the scheduled date. |

Compare a web form, an assistant card and a text interface under equivalent grants. Record the date proposed, the scope approved and the number and date of stored reminders. A host that cannot communicate the required choice should provide a faithful fallback, a trusted handoff or a safe stop.

See the [renewal assessment cases](../specs/architecture/v0.3.1.md#expected-results-for-the-renewal-assessment) and the [conventional baseline](../docs/conventional-baseline.md).
