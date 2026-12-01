---
name: coach-data
description: Use at the start of any coach skill, read in parallel with that skill, the data index and `coach-rules`, and whenever training figures are needed (readiness, activities, activity analysis, device detail, device week and profile, week summary, load state). Finds the athlete's data folder and answers from the analysis layer or intervals.icu.
user-invocable: false
---

# Training data

How a coach skill finds the athlete's private files and gets its figures. This skill names questions; the athlete's data index maps each to a private command.

## Steps

1. **Find the data index.** The runtime's standing instructions carry one line, `Coach data index: <path to COACH.md>`: the workspace `AGENTS.md` in OpenClaw, the user-level `CLAUDE.md` in Claude Code. Read that `COACH.md`. If there is no line or no file, say so and point to `coach-setup`; stop there.
2. **Refresh** before reading any figure: run the index's Refresh command.
3. **Ask the question** by running the index's command for it, with the arguments filled in. Run it exactly as listed.

   Ask in one call: the refresh first, then every question the calling skill can ask so far, chained one after another in that order where the runtime can chain commands. Never run the refresh and a question side by side. Questions asked later for the same request, such as an activity's analysis, go in one call of their own, with no second refresh; a new request refreshes again.
4. **Fall back** when the index has no command for the question, or the command fails: read the basics from intervals.icu (see [intervals-icu.md](intervals-icu.md)), tell the athlete the figures are basic, and report which command is missing or broken.
5. **Check each activity** before passing it on. A Garmin-recorded activity with no streams and no detail is an empty stub: follow [garmin-fallback.md](garmin-fallback.md).

Done when the calling skill has every figure it asked for, each one either real or named as missing.

## Loading in two rounds

Each round of tool calls sends the whole conversation to the model again, so a coach skill loads in two rounds:

1. The calling skill, this skill, the data index and `coach-rules`, read in parallel.
2. In parallel, everything whose path or arguments are known by then:
   - the one call of step 3: the refresh, then each question whose arguments come from the request, the date or a file read in round 1, with "Activities in a date range" among them when an activity's id is needed later;
   - every file the calling skill or `coach-rules` says to read, at the paths the data index gives, and what its later steps use to write, such as `coach-format` and [intervals-icu.md](intervals-icu.md).

   Plan files are read beside the refresh, since the refresh changes none of them.

A third round only for what needs an answer from the second: an activity's analysis and device detail, which need its id, with every one the skill needs in one call; a file whose name another file gives; what the skill's steps read only in a case the second round settles; and a write the skill makes before its other steps, such as a score the athlete gave, once its file has been read. A file already read for this request is not read again. A plan file read for an earlier request is read again, since a scheduled job may have changed it; a skill and the data index are not. `coach-setup` writes the data index and loads as its own steps say.

Done when every figure and file the calling skill's steps use is in hand, each round was sent in parallel, and the refresh ran before the first question.

## The questions

Each command prints one JSON object. A value that is not known is `null`, never `0` and never omitted.

| Question | Arguments | Answer |
|---|---|---|
| Refresh | none | `{ok, new_activities, wellness_days, errors[]}` |
| Readiness for a date | date | `{date, score, inputs: {sleep_hours, sleep_score, hrv, hrv_7d, hrv_baseline, resting_hr, resting_hr_baseline, form, device_readiness}}` |
| Activities in a date range | from, to | `{activities: [{id, start, sport, name, duration_s, elapsed_s, distance_m, load, work_kj, device_kcal, source, paired_event_id, stub}]}` |
| Analysis of one activity | activity id | `{id, sport, duration_s, elapsed_s, distance_m, load, hr_avg, hr_max, cadence_avg, climb_m, power_avg_w, power_norm_w, intervals: [{label, duration_s, elapsed_s, stopped_s, distance_m, pace_s_per_km, pace_s_per_100m, power_w, hr_avg, hr_max, cadence}], splits_km: [{km, pace_s_per_km, stopped_s, hr_avg, hr_max, cadence}], drift_pct, blocks: [{start_min, duration_s, power_avg_w, first_half_w, second_half_w, overs_avg_w, unders_avg_w, power_30s_max_w, power_30s_min_w, hr_avg, hr_max}], time_in_zones_s[], hr_time_in_zones_s[], time_in_target_s, stub}` |
| Week summary | Monday's date | `{monday, sports: {<sport>: {sessions, hours, load, distance_km}}, total: {hours, load}, easy_sessions, hard_sessions, monotony}` |
| Load state | date (optional; today when left out) | `{date, fitness, fatigue, form, ramp}` |
| Device detail for one activity (optional) | activity id | `{id, garmin_id, matched_by, sport, indoor, training_effect: {aerobic, anaerobic, label, label_class, trusted}, device_load, body_battery: {start, change}, performance_condition: {first, first_at_min, min_first_half, last, min}, stamina: {start, end, min}, sweat_ml, dynamics: {thirds: [{pace_s_per_km, gap_s_per_km, hr, cadence, step_m, gct_ms, vertical_oscillation_cm, vertical_ratio_pct, pause_s}], first_vs_last: {matched, speed_change_pct, gap_speed_change_pct, cadence_change_spm, cadence_change_pct, step_change_pct, gct_change_ms, gct_change_pct, vertical_ratio_change}}, run: {cadence_spm, step_m, gct_ms, vertical_oscillation_cm, vertical_ratio_pct, power_w}, swim: {swolf, strokes_per_length, fastest_100_s, fastest_400_s}, file: {laps: [{n, duration_s, avg_power_w, max_power_w, hr_avg}]} or {pool_length_m, sets: [{n, distance_m, duration_s, pace_s_per_100m, lengths, strokes_per_length, swolf, stroke_rate_per_min, distance_per_stroke_m, pause_s, rest_after_s, hr_avg}]}}`: the recording device's own estimates for the activity, and its laps from the original file |
| Device week (optional) | Monday's date | `{monday, sunday, through, sessions: [{date, sport, indoor, name, duration_s, label, label_class, aerobic, anaerobic, device_load, trusted, counted}], label_counts: {easy, tempo_plus, untrusted}, device_load_by_sport: {<sport>: load}, hrv: {days, rolling_ms, band_ms, z, days_outside_band, days_below_band, days_above_band, low_nights}, sleep: {nights, avg_hours, norm_hours, nights_under_7h}, vo2max: {run: {latest, change_4w}, bike: {latest, change_4w}}}` |
| Device profile (optional) | date (optional; today when left out) | `{date, volume: {<sport>: {weeks_4, weeks_12, weeks_52}}, longest_30d: {run_km, ride_h, swim_m}, zones: [{sport, method, threshold_hr, max_hr, resting_hr, floors}], vo2max: {<sport>: {latest, latest_date, change_4w, monthly}}, best_efforts: {run: [{distance_m, best_12m, best_90d, ignored}], swim: [...]}, intensity_12w: {sessions: {easy, tempo_plus}, load_share: {easy, tempo_plus, anaerobic}}, recovery_by_weekday: {<Mon to Sun>: {sleep_hours, sleep_score, stress, body_battery_max}}, hrv: {baseline_ms, band_ms}}` |
| Best efforts in a date range (optional) | sport, from, to | `{efforts: [{activity_id, date, distance_m, time_s}]}`: the fastest time for each standard distance |
| Food intake for a date (optional) | date | `{date, kcal, carbs_g, protein_g, fat_g, items}` |
| Name an activity (optional) | activity id | `{id, name}`; renames the activity in intervals.icu |

`device_readiness` is optional and often `null`. `duration_s` is moving time; `elapsed_s` is the clock time from start to finish, stops included, so a session ends at its `start` plus `elapsed_s`. In `splits_km`, and in a run's `intervals` where the streams allow, `pace_s_per_km` is moving pace: the seconds stood still or with the watch paused inside that km or lap are left out of it and given as `stopped_s` (`null` for a lap the streams do not cover), and a lap's `elapsed_s` is its clock time. Walking counts as moving here, and so does a slow climb on a walk, hike or trail run, unlike `pause_s` in `dynamics`. `blocks` (`null` when the analysis layer gives none) lists each sustained effort of a ride at tempo or above, 2 minutes or more, from the power stream: its average, its two halves, and only for a block that alternates (an over-under) `overs_avg_w` and `unders_avg_w`, the averages of its parts above and below its mean. `time_in_zones_s` is in the sport's own zones (power for a ride with power, pace for a run or a swim, heart rate otherwise) and `hr_time_in_zones_s` in heart-rate zones; when a command gives neither, read the activity's zone times from intervals.icu. `work_kj` is the work a power meter measured and `device_kcal` the recording device's own energy figure; when a command gives neither, read them from the activity in intervals.icu. There is no command for weight: work it out from the wellness records in intervals.icu, as the athlete profile says. `hrv_7d` is the average of the last seven nights; when a command does not give it, work it out from the wellness records in intervals.icu. A scheduled sync on the athlete's machine is a head start; still refresh.

Device detail is what the watch itself estimated, matched to the activity by its device id or its start time; `garmin_id` is `null` when nothing matched, and then every block is `null`. `label_class` is `easy` for the Recovery and Aerobic base labels and `tempo_plus` for Tempo and above. `trusted` is `false` for a swim, where the training effect rests on wrist heart rate in water. `device_load` is on the device's own scale: it is never the load, and never added to it. A block the device does not record is `null`: an indoor ride recorded by an app has no stamina, performance condition or Body Battery. `indoor` is true for a trainer, virtual or pool session. `file` comes from the activity's original file, for rides and swims only: a ride's laps (one per workout step for a structured session), or a pool swim's swum laps with the rest after each. Each entry in `sets` is one rep as the watch recorded it (8×50 is eight entries), and grouping reps into the plan's sets is the calling skill's job. A stroke is one full cycle of the arm wearing the watch. `stroke_rate_per_min` and `distance_per_stroke_m` are taken over the rep's swum lengths, push-off and turn included, and `pause_s` is time stopped inside the rep, which the pace includes. A rep whose lengths do not match its count, or that has a length without a time, has all its stroke figures and `pause_s` `null`; a rep where some lengths have strokes and others none has its stroke figures `null`. The file does not know equipment, and a swim set's heart rate is wrist heart rate in water. `file` is `null` when there is no file to read. `dynamics` is given for a run of 25 minutes or more with cadence or ground-contact data: three thirds by distance of the run after its first 10 minutes, each from its running samples only (time below 1.8 m/s grade-adjusted and 140 steps a minute, a stop or a walk, is its `pause_s`), and the change from the first third to the last: speed and grade-adjusted speed in percent (positive is faster); cadence, contact time and vertical ratio in units, as the thirds show them; cadence, step and contact time in percent. `matched` means both thirds ran within 10 s/km in pace and, where the device gives it, in grade-adjusted pace (`gap_s_per_km`). `run` holds the run's averages; a value the device records as 0 (no sensor, no power) is `null`. Garmin's "stride length" is one step, hence `step_m`. `power_w` is the device's own running power, on its own scale. `swim` is given for a swim. An error that starts `GARMIN_KEY_PROBLEM` means the device key needs renewing: the calling skill says so in the one line it allows for it and goes on without device detail. Any other device-detail error: go on without it. Step 4 does not apply, since the other figures are not basic.

The device week and the device profile follow the same rules for errors and for the device's load. Their label counts and the 12-week intensity count only run and ride sessions of 20 minutes or more; shorter ones (commutes, warm-ups) are listed with `counted` false. In the device week, `through` is the last day counted, which is today while the week is still running. `days_outside_band` counts the days the seven-night HRV average sat outside the athlete's band (split into `days_below_band` and `days_above_band`), and `low_nights` the nights more than 1 SD below the baseline. `change_4w` compares with a reading 4 to 6 weeks back and is `null` without one. A block whose source failed is `null`. In the profile, volumes are averages per week over the last 4, 12 and 52 weeks. Each best effort gives the fastest plausible time over 12 months and over 90 days, and `ignored` lists faster times set aside as recording glitches; those are never used. In `recovery_by_weekday`, a weekday's sleep is the night before it; sleep hours are the figure to trust, and stress is a hint only.

## Keys

Key files live in the home directory, at the paths the index lists. Pass a key file's path to a command or read it only to make a call. In files, messages and logs, refer to a key by its file path. Asked for a key's value, give the path.

## Boundaries

- Run only commands the data index lists, and leave the analysis layer's scripts as they are. A broken command is reported, then step 4 applies.
- A number comes from a command or from intervals.icu. When neither has it, say it is missing.
- Garmin is read-only. Planned sessions reach the watch through intervals.icu.
- Writes to an activity in intervals.icu (effort, the review, the name, the fallback upload) are listed in [intervals-icu.md](intervals-icu.md); calendar events belong to `coach-format`.
