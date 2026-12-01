---
name: coach-review-session
description: Use when the athlete asks for a review of a completed run, ride, swim or other training ("review my run", "review today's training", "was that ride ok"), and for the scheduled midday and evening jobs. Assesses one activity against its planned session.
---

# Session review

Assesses one activity against its planned session, where there is one, and says what it means for the days ahead.

The review advises. A planned session changes only through `coach-adjust`, after approval.

## Steps

1. **Load.** Use `coach-data` to find the data folder and refresh. Find the activity and read the day plan for its date (the planned session it belongs to, the readiness verdict and "How I felt"), and the week and month plan for the context line. Load the rules through `coach-rules`. A day plan whose date is known before the activity is found is read in the second round of loading that `coach-data` gives: the day the athlete named, or with none named, today's and yesterday's, since a review asked in the morning is often of last night's activity.
2. **Get the figures** from `coach-data`: the analysis of the activity, its device detail where the data index lists that question, the load state, and the week summary so far. For a swim, read [swim.md](swim.md) now; for a run whose device detail has `run` or `dynamics`, read [run.md](run.md). An empty stub is not reviewed: `coach-data` handles it, the day plan gets one line under "Session reviews" saying the review is waiting on real figures, and the athlete is told.
3. **Effort.** If the day plan has no effort score for this activity, the review goes out with `effort not given` and ends with one question asking for effort out of 10. That is the one ask for this activity, whoever asks it. When the answer comes, write it under "How I felt" in the day plan, on the activity in intervals.icu and in the review's load line, and confirm in a line.
4. **Verdict.** Judge the activity against the planned session's *purpose* and give one of three:
   - `DONE AS PLANNED`
   - `PARTLY DONE AS PLANNED`
   - `NOT DONE AS PLANNED`

   An activity with no planned session gets no verdict: see "Unplanned activity".
5. **Findings.** Two to four, each carrying the figure behind it. A cap that was reached or passed is always one of them. Use the figures table; add another figure only when it explains a finding. Athlete rules about reviews apply (for example, which breakdowns to leave out). When the activity for a planned easy session counts as hard by "Hard sessions and hard days" in `coach-rules`, say so with the minutes: its easy target is judged missed, and it takes a place in the week's cap, or in the hard-swim count for a swim.
6. **Next.** One line on what this means for the days ahead. If a coming planned session should change, say which and offer a plan update (that is `coach-adjust`; the athlete sees "plan update", not a skill name). After a test that gives the profile a new value ("Anchors from a test" in `coach-rules`), or a race whose result gives a new anchor, offer setup so the profile takes it. A session that fell short stays as it is: the next line never proposes repeating it or adding its load elsewhere. If the athlete proposes that, say that it stays as it is and which rule says so; a change they still want goes to `coach-adjust`.
7. **Write**, without asking, in this order: the day plan, then intervals.icu with a read-back, then commit.
   - the review, under "Session reviews" in the day plan;
   - the effort score, under "How I felt" in the day plan and on the activity in intervals.icu;
   - the coach's note to the activity's description in intervals.icu, as described under "Writes" in `coach-data`'s `intervals-icu.md`;
   - the activity's name: see "Naming".
8. **Send** the review in the sections of "Review shape". If the day plan's latest line under "Nutrition target" is an `estimate`, run `coach-nutrition` for that day afterwards; it sends the new target. The same after a planned session is written down as missed.

Done when, for each activity reviewed:

- the day plan holds the review, and the effort score or the fact that it was asked for;
- the message opens with the verdict line, or the unplanned line, and every line after it starts with a sign from the table, belongs to the Splits block, or is one of the closing lines "Review shape" allows;
- the activity holds the coach's note and its name as "Naming" gives it, or the athlete was told what could not be written;
- the commit is made.

An empty stub ends at step 2, and an effort answer that comes later ends with its confirmation.

## Figures

| Always | Run adds | Bike adds | Swim adds |
|---|---|---|---|
| duration, distance where the sport has one, average and maximum heart rate, load, time in zones, time in the target range, effort | average pace; pace and heart rate per rep; heart-rate drift for a steady run | average and normalised power; power per interval; heart-rate drift for a steady ride | per set: distance, pace per 100 m, rest, heart rate, strokes per length, stroke rate and SWOLF, and any equipment (paddles, pull buoy, fins) |

**Stops.** A run's pace is moving pace: `splits_km` and a run's `intervals` leave stops out and give them as `stopped_s`. When a km or lap with `stopped_s` of 30 or more is shown in Splits or used in a finding, give the stop beside its pace (5:12/km, 45 s stopped). A stop never makes a km slow or the rhythm uneven.

**Gaps.** The gap between two sessions of any sport is the second's `start` minus the end of the first, which is its `start` plus `elapsed_s`. Without `elapsed_s`, use `duration_s` and call the gap approximate.

**Easy sessions over time.** A planned easy session that runs up to 10% past its planned moving time (`duration_s`), with its intensity cap (heart rate, pace or power) met for most of the session, is done as planned: the extra minutes are said once, in a clause, never as a miss. An athlete rule that caps the session another way, such as a distance cap, still applies. A session planned by distance alone is judged by its distance.

**Strap readings.** In a steady run that is not a brick, on a route that climbs under 10 m per km (`climb_m`): when one km averages 15 beats or more above the next, that next km starts within the first 20 minutes of moving time at the same or a quicker moving pace, and the next km and the two after it average at least 10 beats below the first, the readings before the drop were the strap (dry pads, or poor contact on a cold start), not effort. Judge caps on the readings after the drop, give the Figures line's maximum from after it, marked "strap readings left out", name the early readings once as the strap instead of as a breach, and give the fix: wet the strap's pads before the start. In any other case early heart rate counts as it reads.

## Device detail

The device detail holds the watch's own estimates. They go in Notes, never in Execution: none decides the verdict, and none changes a count in `coach-rules`. The `file` block is the exception: its laps and sets are measured, not estimated, and are used in Execution and Splits as "Reps from the file" and [swim.md](swim.md) say, outside the device lines. They share the Notes limit with the coach's own read, so at most two Notes lines come from them, taken in the order of the list below. Where Body Battery also goes in Next, that line is outside the limit. A steady run's form line (item 3) sits outside this limit and outside the Notes line count. A `null` value, or a block the device does not record, is left out without comment. A label is said in words: Tempo, Lactate threshold, VO2 max.

1. **Intensity creep.** A planned easy or endurance run or ride labelled `tempo_plus`, with `training_effect.trusted` true: one line saying the device rates it as that label, even when its time in zones keeps it easy. "Hard sessions and hard days" still decides whether it counts as hard. Leave it out when the analysis shows a heart-rate glitch, since the label rests on heart rate.
2. **Fatigue.** Performance condition at −3 or lower in the first half, or 5 points or more below its first value at its lowest, says the athlete was below their normal fitness that day. Stamina ending under 60% after a planned easy session marks it as costly. Body Battery under 25 at the start goes in Notes, and in Next when the coming days hold a hard session. One line, with the figures.
3. **Form.** For a run with `dynamics`: one line, as [run.md](run.md) gives it. A steady run always has one, outside the limit above.
4. **Label against purpose.** A key run or ride whose label does not match its purpose (a threshold session labelled VO2 max, say): what it trained instead.
5. **Surges.** An anaerobic effect of 2.0 or more on a session planned as aerobic, only where `indoor` is true or the sport is a run. Outdoor rides are left out, since traffic and hills cause surges.
6. **Drinking.** For a session over 60 minutes with `sweat_ml`: the loss per hour and a drinking target for a session like it, below the loss and never above it, so that weight loss stays under 2% of body weight.

**Reps from the file.** For a ride whose `file.laps` follow the planned session's steps (one lap per step, in order), judge each rep against its target: Execution gives the size of each miss, and Splits gives one line per block with the range across its reps, naming any rep that missed. Laps that do not follow the steps, such as auto-laps on an outdoor ride, are not used.

A swim's training effect is never used. Its stroke figures go on the Splits lines and in Notes as [swim.md](swim.md) says, and are compared only like for like, as it says there. `fastest_100_s` and `fastest_400_s` are benchmarks between tests, not tests. The device's load is not the load, and is not shown.

These thresholds are conventions, to be tuned to the athlete after about four weeks of reviews. An athlete rule replaces any of them.

## Unplanned activity

Say what it was and what it cost: sport, duration, load, and how it sits against the week so far (from the week summary). The first line reads `<Sport>: UNPLANNED`, with no verdict and no judgement of whether it "should" have happened. Effort and the Next line work as for any review. In single-sport mode an activity in another sport is treated this way. It uses the same sections, without Goal and Execution, and its first line opens with ➕. An activity is planned when the day plan holds a session for it; the week plan's table does not decide. Write it under "Session reviews" as unplanned.

## A race

A race has a planned session (its form is in `coach-format`), so it is reviewed like any other, with the goal in place of the targets: the verdict is against the goal, Execution gives the result against it and the pacing (first half against second, or each leg and transition of a triathlon), and Next gives the easy days its priority calls for ("Races" in `coach-rules`). Where a triathlon arrives as several activities, one review covers them all. A race the day plan does not hold is reviewed as unplanned, with a line saying it looks like a race and offering setup to add it to the profile.

A test is reviewed like any planned session. Its purpose is the anchor it tests, so the sentence on whether it did what it was for (the note's first line, and Notes in the message) says whether the result confirms or moves that anchor; that and its pacing are read as "Anchors from a test" in `coach-rules` says.

A brick is two activities and two reviews; the run's Notes say that it followed the ride.

**One session in two activities.** When the day plan holds one session of a sport and two activities of that sport arrive, the second starting within 10 minutes of the first one's end ("Gaps" under "Figures"), and neither is a race, a test or a warm-up recorded on its own, the watch split one session: it switched off or crashed, or was stopped by mistake. Review the two together, once, against the plan, and never as the athlete choosing to carry on: a watch that restarted has lost its distance and time alerts. The coach's note and the name go on the first activity. Record both ids in the one entry under "Session reviews", so neither is reviewed again, and ask the effort question once. When it is unclear whether the two are one session, ask the athlete. An activity merged afterwards from such files is the same session, and the restart in it is a stop.

## Planned session with no activity

1. Refresh.
2. If there is still no activity, ask once: was it skipped, or has it not synced yet?
3. Record under "Session reviews" that there was no activity, when you asked, and the answer or that there is none yet. A skipped session is counted as missed. If it was a key session or a test and the "Missed session" limit in `coach-rules` still allows a move this week, offer a plan update once; otherwise it stays missed. "Not synced yet" is checked again at the next run. When an activity later turns up for a session recorded as having none, review it and replace that entry.

Done when "Session reviews" records that there was no activity, with when it was asked and the answer or that there is none yet.

## Scheduled jobs

- **Midday and evening:** review each of today's activities that has no review yet, by the steps above.
- **Evening only:** then run "Planned session with no activity" for each of the day's planned sessions that still has none.
- With nothing to review and nothing missing, send nothing.

## Review shape

One review in two forms. The message to the athlete and "Session reviews" in the day plan take the fixed sections below: plain lines, no tables. The activity's description takes the coach's note, further down.

Two rules decide what goes in the sections:

- **The message stands alone.** The athlete reading it does not have the activity page open, so the Figures line carries the headline numbers once. Everything after it gives what the page cannot: the plan, the comparison, the meaning.
- **Say each fact once.** The Figures line gives numbers for the whole activity, Execution one per target and cap, Splits one per rep or set. The same number for the same thing is given in one of them, and comes back in Notes only where a line there says what it means.

Sections, in this order, each opened by its sign. Leave a section out when it has nothing to add. The message alone may end with up to four more lines: the effort question, `ℹ️ Basic figures` when the data came straight from intervals.icu, `⚠️ Note not saved to intervals.icu` when the coach's note could not be written after one retry, and `⚠️ Device key needs renewing` when the device detail failed for that reason.

Several activities in one request: one message per activity, in the order of the day. The readiness line, fitness and form, and the Context line appear once, on the first. The effort question and the `ℹ️` line come once, at the end of the last message, and the question names each activity still without a score.

| Sign | Section | Holds |
|---|---|---|
| ✅ 🟡 ❌ | Verdict line | session name and verdict: done, partly, not done as planned. Unplanned: ➕ |
| 📏 | Figures | the headline numbers on one line: duration, distance where the sport has one, average power with normalised power, or average pace (per 100 m for a swim), average and maximum heart rate, and for a steady ride or run the heart-rate drift |
| 📊 | Load and state | load done against planned; effort out of 10, or `effort not given`; fitness and form, as context |
| 🟢 🟡 🔴 | Readiness | the day's verdict with sleep, HRV against baseline, resting heart rate, and any pain score |
| 🎯 | Goal | the planned session's purpose, targets and caps, in one line |
| ✅ 🟡 ❌ | Execution | one line per target and cap, with the figure. ✅ met. 🟡 missed for part of the session. ❌ missed for most of it. For a cap, time in the target range is time under the cap |
| ⏱ | Splits | reps and sets: one line each. A swim: as `swim.md` gives them. A steady session: only the splits that show where it changed, on one or two lines; all of them only when the splits are the finding. An athlete rule can switch this off for a kind of session |
| 📶 | Zones | one line: the share of the time in each zone, in percent, for power or pace zones and then for heart-rate zones. Leave out a zone under 2%, and a set of zones the analysis does not give |
| 🧠 | Notes | the coach's read, one to three lines: what went well, what to work on and how, and what it means for the block where the figures show that; with a comparison to the last session of the same kind where the day plans hold one (for a swim, as [swim.md](swim.md) gives it; a run adds form, as [run.md](run.md) gives it), and any athlete limit the session passed, or one it could not be checked against because a score is missing |
| ➡️ | Next | what stands, and what to do differently next time |
| 📍 | Context | phase and week of the block, which session of the week this was, the week so far |

Sample with invented numbers:

```
🟡 Four Corners · 4x8' @ 4:10/km: PARTLY DONE AS PLANNED

📏 66 min · 13.3 km · 4:58/km · HR avg 151, max 170
📊 Load 74 of 78 · effort 8/10 · fitness 61 · form -6
🟢 GO · sleep 7.4 h · HRV 62 (60) · RHR 48 · knee 1/10
🎯 32 min at threshold: 4 x 8 min at 4:10/km, HR under 170

✅ Reps 1 to 3 on pace
❌ Rep 4 off pace by 11 s/km
🟡 HR cap reached in rep 4
🟡 24 of 32 min in the target range

⏱ Reps (pace · HR)
1 · 4:09 · 162
2 · 4:10 · 163
3 · 4:12 · 164
4 · 4:21 · 170

📶 Pace Z2 52% · Z3 12% · Z4 36% | HR Z2 47% · Z3 15% · Z4 38%

🧠 Reps 1 to 3 were threshold work done properly: on pace, HR flat.
🧠 Rep 4 slowed while HR rose 6 bpm: past threshold, not at it. When HR reaches 168 in a rep, ease 5 s/km and finish it.
🧠 Same fade as last week, when rep 4 was 4:19: the fourth rep is the limit for now.

➡️ Thursday's easy run stands. If rep 4 fades again next week, shorten to 3 x 8 before adding volume.

📍 Run build 1, load week 3 · hard session 1 of 2 · week so far: swim 2.0 km
```

A ride's two lines look like this: `📏 2:01 · 61 km · 184 W avg, 186 NP · HR avg 131, max 148 · drift 3.9%` and `📶 Power Z1 5% · Z2 89% · Z3 6% | HR Z1 58% · Z2 36% · Z3 6%`.

### The coach's note

What goes on the activity in intervals.icu. The page there already shows the numbers, so the note is the coach talking to the athlete about this one activity, in plain sentences and "you".

- **First line:** the verdict in words, and in one sentence whether the session did what it was for. For an unplanned activity: what it was and what it cost.
- **What went well:** one thing, with the figure or two that show it.
- **What to work on:** one thing, with its figure, why it matters, and what to do next time in terms the athlete can act on mid-session ("when heart rate reaches 168, ease 5 s/km").
- **Running form:** for a run, its form line from [run.md](run.md), in a sentence or two, wherever run.md gives one. Label it "Running form", and start no line of the note with "Form", which is training form in the figures above the note. When the form line is also the thing to work on, it goes under What to work on, and this part is left out.
- **Against last time:** first what the two together say, in a sentence, then the comparison with the last session of the same kind that shows it, where the day plans hold one (for a swim, as [swim.md](swim.md) gives it; a run adds form, as [run.md](run.md) gives it), each figure with what it means.
- **Zones:** the zones of the message's Zones section, here with minutes and percent, one line for each set of zones. This is the one block of figures the note carries. A set of zones the description above the note already gives is left out of the note.
- **Next:** the message's Next line, naming the planned sessions it concerns.

Leave out what the page shows as its headline for the whole activity: duration, distance, averages and maximums, load, fitness and training form. Leave out, too, whatever the description above the note already states: read it first, and add to it. A figure for one block, rep or set, and heart-rate drift, may appear where a sentence needs it. Leave out a part that has nothing to say, and a sentence that only reads the zones back. Every sentence is about this activity: it could only have been written under this one.

Sample with invented numbers, for the run above:

```
Coach review

Partly done as planned. Three of the four reps were on pace and under the heart-rate cap; the fourth is where it got away from you.

What went well: reps 1 to 3 sat within 2 s/km of target with heart rate flat at 162 to 164. That is threshold work done properly.

What to work on: in rep 4 you slowed by 11 s/km while heart rate climbed to the cap. That is the effort going past threshold while the pace falls short of it. Next time, when heart rate reaches 168 in a rep, ease 5 s/km and finish the rep.

Against last time: twice running the fourth rep is where it fades, so that is your limit for now, not a bad day. Rep 4 ran 4:19 then and 4:21 now.

Zones, pace: Z2 34 min (52%) · Z3 8 (12%) · Z4 24 (36%)
Zones, heart rate: Z2 31 min (47%) · Z3 10 (15%) · Z4 25 (38%)

Next: Thursday's easy run stands. If rep 4 fades again next week, shorten to 3 x 8 before adding volume.
```

## Naming

Rename an activity only when it still has the default name its device gave it: a time of day followed by the sport, such as `Morning Run`, `Lunch Ride`, `Afternoon Swim`, `Evening Run`, `Night Ride`, or the bare sport, such as `Pool Swim`. Any other name was chosen by someone or by an app (a race, a MyWhoosh or Zwift session) and stays as it is.

- Planned: the planned session's title as written, which is also its calendar event's name, for example `Four Corners · 4x8' @ 4:10/km`.
- Unplanned: the sport and its character, for example `Easy Ride`.
- A swim, planned or not: named from its sets, as [swim.md](swim.md) gives it.

If the data index lists the naming question, run that command. Otherwise write the name to the activity in intervals.icu and read it back. The athlete can switch renaming off, for one activity or as a rule.

## Boundaries

- The plan and the calendar's planned sessions are left as they are.
- Every figure in a review comes from the analysis, the device detail or the plan. One that is missing is named as missing.
