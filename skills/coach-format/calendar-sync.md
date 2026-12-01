# Calendar sync

Publishing approved planned sessions to the intervals.icu calendar. intervals.icu forwards them to the watch itself, for the next seven days.

## Who does what

| Skill | Publishes | Looks for calendar differences |
|---|---|---|
| `coach-plan-week` | the whole week, Monday to Sunday, in one go, after approval | before it publishes |
| `coach-adjust` | only the sessions a plan update affects: updated, added or removed | before it changes a session |
| `coach-review-week` | nothing | once a week, for published sessions still ahead |
| `coach-today` | nothing | no; it does not read the calendar, and only warns when the week plan says "not synced" |

## Publishing

1. **Check approval.** The week plan's status is `APPROVED`, or the plan update was approved in this conversation. A `DRAFT` is never published.
2. **Build one event per planned session**: the title, without the session's number, as the event's name; sport, date, duration, planned load; and as `description` the session's code block, copied character for character. A swim, ride or run is published only from its code block: one without a block is not published until its steps are written and approved, so tell the athlete which and offer the plan update that writes them. Rest days, weekly targets and reasoning stay in markdown. A race the calendar already holds as the athlete's own entry is not published again: its session reads `Calendar: not published (race on calendar)`.
3. **Give each event a stable `external_id`**: `coach-<date>-<n>`, where `<n>` is the session's number in its day plan. Example: `coach-2027-02-02-1`.
4. **Send** all the events in one call: `POST /api/v1/athlete/0/events/bulk?upsert=true`. With `upsert=true` an event whose `external_id` already exists is updated in place. A plain `POST .../events` with the same `external_id` creates a second event, so every send goes through the bulk call.
5. **Read back** each event with its parsed steps and compare it with the day plan: the name with the title, the total duration, and every step in order, with its duration, its target (one value, a band, or a ramp's start and end, in the same units), its cadence, its prompt, a free ride where the code block has one, and each repeat's count. A step that differs is a mismatch: the workout text was parsed wrongly. For that session: remove the event, since the calendar must not hold something the athlete did not approve; tell the athlete which session and what intervals.icu made of it; and offer to rewrite its steps so they read back as planned, a plan update shown and approved like any other. Where the event read back carries a load that intervals.icu worked out, and it differs from the planned load by more than 10%, tell the athlete both figures in one line. The plan keeps its own figure, and a difference in load alone is not a calendar difference.
6. **Record the result** per session in the day plans: `Calendar: published (event <id>)` or `Calendar: not synced (<what went wrong>)`; a race the calendar already holds keeps `Calendar: not published (race on calendar)` and counts as published for the header. In the week plan header: `Calendar sync: last successful publish <date time>` when every session is published, otherwise `Calendar sync: not synced (<which sessions>)`. A failed publish leaves the week `APPROVED`; sending again is safe.

Done when every planned session of the scope has an event that reads back as planned (or is a race the calendar already holds), or the week plan says "not synced" and the athlete has been told why.

## Whose events

- An event is the suite's own when its `external_id` starts with `coach-`. `external_id` is returned when an event is read.
- Change and remove only the suite's own events. Remove one with `DELETE /api/v1/athlete/0/events/<event id>`, using the id recorded in the day plan, then read the day back to confirm it is gone.
- Everything else on the calendar (races, notes, sessions added by hand) is planning context: read it, leave it.
- An event on a past day, or one already paired with an activity, stays as it is.

## Calendar differences

A calendar difference is a published session that differs in intervals.icu from the markdown plan.

1. Show the athlete both versions.
2. Ask which stands: take the calendar's version into the plan, or restore the plan's version.
3. Hand the answer to `coach-adjust`, which carries out either one: the first as a plan update logged in "Changes", the second as a re-publish.

Until the athlete answers, both sides stay as they are.

## Pool swims

Publish them like any other session. Their export to the watch has open bugs, and distance steps are where workout text is least certain, so the read-back in step 5 matters most here.
