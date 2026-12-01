---
name: coach-format
description: Use when reading or writing the athlete's plan files (month, week or day plan), writing a planned session, logging a plan update, or publishing sessions to the intervals.icu calendar.
user-invocable: false
---

# Plan format

How the athlete's plan files are laid out and how a planned session reaches the calendar. The markdown files are the truth; intervals.icu receives a copy.

## Files

All paths are relative to the data folder; the `coach-data` skill finds it.

| File | Path | Written by |
|---|---|---|
| Season plan | the path the data index gives | `coach-plan-season` |
| Month plan | `plan/months/<first Monday of the block>.md` | `coach-plan-month`, `coach-adjust` |
| Week plan | `plan/weeks/<Monday>.md` | `coach-plan-week`, `coach-adjust`, `coach-review-week` |
| Day plan | `plan/days/<date>.md` | `coach-plan-week`, `coach-adjust`, `coach-today`, `coach-review-session`, `coach-nutrition` |

Dates are `YYYY-MM-DD`. Each file follows its template in [templates/](templates/): same headings, same order, same field names. The templates hold invented data; copy the layout, never the values.

- **Status.** Week and month plans carry `DRAFT`, then `APPROVED`, then `CLOSED`. Closed means reviewed. A day plan follows its week. A season plan carries `DRAFT`, then `APPROVED`.
- **How far ahead.** Season plan: the span `coach-plan-season` gives. Month plan: the current block, plus the next one drafted during the current block's last week. Week plan: the current week, plus next week's draft from Sunday, or earlier when `coach-race` prepares a taper. Day plans: all seven are created when the week is drafted.
- **One file per week**, from the moment it is drafted. The current week is found by date.
- **Commit** to the workspace's local repository after each write.
- **Tables** belong in files. A message to the athlete is short and has none.

## A day plan

Five sections, filled in as the day goes on:

1. **Planned sessions**, written in full here and nowhere else.
2. **Readiness verdict**, with the inputs behind it. One a day. A provisional verdict is replaced by the real one. A later verdict, after something new or as a correction, is added below the first with its time and its reason, and the latest one is the day's. An anchor note from the daily check goes below the inputs.
3. **How I felt**: the subjective log.
4. **Session reviews**, including a planned session that had no activity.
5. **Nutrition target**, present once `coach-nutrition` has given one. One line each time a target is worked out: the time, `estimate` or `final`, the kcal, the grams of carbohydrate, protein and fat, then what it was built on (the base day, the net energy of each activity and planned session with its source and gross, the load and its tier, the weight, and any rule that moved a figure). Lines are added, never rewritten, and the latest is the day's.

## A planned session

Fixed fields, in this order: sport, duration, planned load, purpose, targets, caps, calendar. The title is the heading, with the session's number. A session keeps its number for as long as it stays on its day, because its calendar event is found by it: a removed session's number is not reused that day, and a new session takes the next unused one. Write `none` for an empty field. Then the steps in intervals.icu workout text, in a code block, so calendar sync publishes them as written.

The title is also the event's name on the calendar and the watch: a short name, which may be playful, then the structure with its target, for example `Stair Climber · 5x4' @ 240 W` or `Long Way Round · 2h easy`. The structure keeps the name useful when the athlete scrolls a calendar.

The code block is part of the plan the athlete approves. A swim, ride or run is published only from its code block, never from steps written at publish time.

Between the fields and the steps, plain lines with no dash, each only when it applies:

- `Where and when:` the start time and place of a session someone else organises.
- `Fuel:` where the fuelling default in `coach-rules` calls for it: carbohydrate per hour and when to start.
- `Anchors:` for each figure in the targets, the caps or a `Sets:` line that was worked out from an anchor: what the figure is, the percentages, the anchor and its value, for example `Anchors: intervals 88-94% of FTP 280 W; cap 105% of FTP 280 W`. Percentage steps in the workout text need no entry. Every session with a figure in watts, pace or heart rate carries the line, as `Anchors: none` when no figure came from an anchor; a session with no such figure has none. "Anchors in a plan" in `coach-rules` says how the line is used.
- `Sets:` for a swim: the sets as they are to be swum, in the notation the review uses for a swim's name with the rest added as `r` and seconds, for example `Sets: 300 / 4x50 drill r20 / 5x200 @1'52-1'55 r30 / 100`. This line is the plan for the swim; the steps below it are a copy in minutes for the watch.

A race is a planned session with the purpose `race, priority <A, B or C>`: its sport is the race's (`triathlon` for one), its duration the expected finishing time, and its steps one line for that duration.

A session moved to another day is removed from its old day and added on the new one with that day's next unused number; its old calendar event is removed and a new one published. A brick is two sessions, each with `brick with session <n>` in its purpose.

Workout text, as far as it is tested:

- One step per line: `- 10m 60%` is 10 minutes at 60% of threshold.
- `m` means minutes and `s` seconds. `200m` is 200 minutes.
- Pace targets (`65-75% Pace`) need the sport's threshold pace set in intervals.icu.
- Distances in metres and repeats with rests are not established, so write swim steps in minutes and put the distance in the session's targets. That includes the repeat form the day plan template uses (`Main set 4x`, then its steps). Until they are, the read-back check in [calendar-sync.md](calendar-sync.md) is what catches a session that was parsed wrongly.
- A line with no dash starts a section and names it. A name ending in a count, `Block 1 5x`, repeats the steps under it that many times, and a blank line ends the repeat; a repeat inside a repeat is not established. Sections do not mark steps: intervals.icu marks the first step as warm-up and the last as cool-down. Plain lines above the first section are a note for the athlete, not steps.
- `ramp 45-75%` rises evenly over the step, and `ramp 70-45%` falls. A range without `ramp`, `- 10m 60-70%`, is a band, which a trainer holds at one level.
- Cadence follows the target: `90rpm`, or `85-95rpm` for a range.
- Text before the duration is the step's prompt, shown while it runs: `- Spin up 10m ramp 45-60%`. Keep figures with a unit (`%`, `w`, `m`, `s`, `rpm`) out of a prompt; whether the parser takes them for the step's own is not established.
- `freeride` in place of a target lets the rider set the power, for an all-out effort. That the trainer then releases its power control is not established; the read-back shows at least that the step is a free ride.

### Ride steps

A ride has three sections: a warm-up, the main set and a cool-down, shaped as the "Bike warm-up" default in `coach-rules` says. In the main set each work step has one target, so the trainer holds what the plan means; a band is for easy riding, where any level inside it will do. A work step carries its cadence, and a step with something to say carries a prompt: what to feel, what to watch, when to stop. An all-out effort is a `freeride` step with its pacing in the prompt, in words. Invented example, a threshold session with an FTP of 240 W:

```
Warmup
- Spin up 10m ramp 45-70% 90rpm
- Build 1m 105% 95rpm
- Easy 2m 55%
- Build 1m 110% 95rpm
- Easy 2m 55%
- Ready 4m 60% 90rpm

Main set 4x
- Smooth and seated 5m 100% 88-92rpm
- Easy spin 2m 55%

Cooldown
- Spin down 8m ramp 60-45% 90rpm
```

Percentage steps resolve against an FTP. Which one a trainer app uses, intervals.icu's or its own, is not established: where the athlete rides in an app whose FTP may differ from the profile's, write the steps in watts (`240w`) and say so in the plan.

## A plan update

1. Rewrite each affected day plan so it shows the current plan cleanly, with no struck-through history.
2. Append one entry to "Changes" in the week plan: when, when approved, what changed from what to what, why, and the effect on the week's targets.

A day in the past, or a session already paired with an activity, stays as it is.

## The subjective log

The athlete's own scores, under "How I felt" in the day plan. Every score is optional.

| Score | Scale | When |
|---|---|---|
| Effort | 0 to 10 | per activity; also written to the activity in intervals.icu |
| Overall feel | 1 to 5 | per day |
| Soreness | 1 to 5 | per day |
| Pain | 0 to 10 | per limitation in the athlete profile |
| Illness | flag | per day |
| Note | free text | any time |

Whichever skill hears a score writes it, at once and without asking, including a plain remark such as "tired". Ask at most once each morning and once per activity; carry on without an answer.

## Week view

`scripts/week.py`, next to this file, prints the current week from the plan files with no model involved: one compact line per planned session, marked done, partly, missed or ahead. The athlete can run it at any time.

After any write to a week plan or a day plan, refresh the stored copy:

    python <this skill's folder>/scripts/week.py --data <data folder> --out current_week.md

It reads the session headings, the `Duration` field, the steps and the review headings, so keep those exactly as the templates have them.

## Calendar sync

Any skill about to publish, update or remove a calendar event reads [calendar-sync.md](calendar-sync.md) first.

## Vocabulary

Use these terms, with these meanings, in every file and message.

| Term | Meaning |
|---|---|
| Athlete | the one person being coached |
| Sport mode | which sports a plan covers: triathlon, or a single sport |
| Focus | the sport given priority inside a plan |
| Planned session | one unit of training the plan prescribes for a specific day |
| Key session | a planned session named in its week's row of the month plan |
| Hard session | a planned session or activity with enough fast work to count against the weekly cap; a hard swim is counted apart |
| Brick | a ride and a run planned back to back: two planned sessions that count once |
| Race priority | A, B or C on a target race; it sets what is planned before and after the race |
| Activity | one recorded, completed unit of training, as it arrives from the activity source |
| Session review | the assessment of one activity, against its planned session where one exists |
| Coach's note | the form of a session review written to the activity's description: plain sentences, with the time in zones |
| Season plan | the plan above the month plans: the phases, and a week role for every week |
| Week role | what a week is for: load, easy, taper, race or recovery |
| Day plan, week plan, month plan | the plan at three resolutions |
| Plan update | a change to an existing plan after something happened or circumstances changed |
| Athlete profile | the standing facts about the athlete: goals, anchors, availability, limitations, equipment |
| Anchor | a dated, measured value in the athlete profile that targets are worked out from |
| Anchor method | how an anchor was found: tested, derived (from a test with a figure from elsewhere) or estimated; targets come only from tested |
| CP and W′ | critical power and the limited reserve above it, in kJ; all-out power for a time t is CP + W′/t |
| Confirmed, moved | what a test does to the anchor it tests: inside the confirm band it stays, outside it gets a new value |
| Out of date | said of a planned session whose figures came from an anchor value that a newer tested value has replaced, when the newer one gives other figures; the rule is "Anchors in a plan" in `coach-rules` |
| Anchor note | the daily check's line about a session's anchors: that the session is out of date, or that its plan does not record them |
| Athlete rules | the athlete's own rules; they override the coaching rules |
| Coaching rules | the general limits and defaults |
| Daily check | the morning answer to "what is today's session and am I ready for it" |
| Readiness verdict | the daily check's conclusion: go, modify or skip |
| Week review | the assessment of a finished week against its week plan |
| Subjective log | the athlete's own scores for a day |
| Race preparation | what is planned between today and a target race: the plan that carries it, the taper and race week |
| Openers | the short easy session the day before a race, with a few pickups of 20 to 30 seconds |
| Prediction | the time the athlete could race today, given with a range and what it rests on; for a triathlon each leg, the transitions and the total |
| Result | a race or a test with its time and distance; the strongest evidence for a prediction |
| Nutrition target | the energy, carbohydrate, protein and fat a day calls for; an estimate while a session is still ahead, final once the day's training is recorded |
| Base day | the energy the athlete uses on a day with no training |
| Net exercise energy | what an activity or a planned session costs above what the base day already counts for its minutes |
| Load tier | one of five levels of a day's load that set its carbohydrate and protein |
| Calendar sync | publishing approved planned sessions to intervals.icu |
| Approval | the athlete's explicit acceptance of something a skill proposes to write |
