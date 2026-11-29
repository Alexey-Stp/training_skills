# Reviewing a run's form

Read from `coach-review-session` when a run's device detail has `run` or `dynamics`. The examples use invented numbers.

## What the form figures say

Speed is cadence times step length. At running speeds a runner gets faster mostly by lengthening the step: cadence rises only about 6 steps a minute for each 1 m/s. So:

- a speed-up from a longer step is normal, and on a planned easy run it is how the run turned steady;
- a step that shortens at the same cadence is how speed is lost when tired.

Ground contact rising at the same pace is the best-supported sign of fatigue. Bounce (vertical oscillation) barely changes with fatigue. Vertical ratio is bounce per step, so it falls as the step lengthens.

Every figure moves with pace. Form is therefore compared only between stretches run at matched pace on similar ground:

- **Within a run:** `dynamics.first_vs_last.matched` says when the run's own first and last thirds qualify. The thirds leave out the first 10 minutes.
- **Across runs:** compare a third with a third that is within 10 s/km of it in both pace and grade-adjusted pace.

Read the watch's figures knowing what they are:

- **Step length.** Garmin's "stride length" is one step (`step_m`).
- **Colour bands.** The bands Garmin shows come from chest sensors and shift with pace. Give them only as context, with the pace beside them.
- **Power.** `power_w` is the device's own running power, on its own scale and dependent on the weight setting. Compare it only with the athlete's own runs from the same device, never with another brand's power or zones.
- **Sensor jumps.** A jump between similar runs of more than 15 ms in contact time or 1 cm in bounce is a change of sensor, placement or firmware, not of form. Say so, and start comparisons again from that run.
- **Noise.** Between two runs, changes smaller than 4 steps a minute in cadence, 10 ms in contact time, 1 cm in bounce or 3% in step length are measurement noise: call them "the same". A change in form is a trend only once it holds across three matched runs.

## The form line in Notes

At most one Notes line comes from form. It is item 3 of the device lines in `coach-review-session`. It opens with what happened, in words, then gives the figures, each with what it means. Take the first of these that applies:

1. **Form faded late.** Applies to a run of an hour or more whose thirds are matched:
   - contact time up 5% or more, or
   - the step 3% or more shorter with cadence within 2 steps a minute.

   Say it as a durability sign for the long-run build, not as an injury warning.
2. **Where a speed-up came from.** Applies to a planned easy or steady run whose `speed_change_pct` is 3 or more. Name the part that rose more in percent, step or cadence. A longer step is the usual way an easy run turns steady; the cue is to shorten the step and keep the rhythm. A run planned as a progression is left out.
3. **Heart-rate drift with form.** Applies to a steady run whose analysis gives drift of 5% or more and whose thirds are matched:
   - Drift with steady form points to heat, fluids or pace.
   - Drift with contact time up, or a shorter step, points to the legs' durability.

```
🧠 The run got faster from a longer step, not a quicker rhythm: the last third was 6% quicker than the first, with your step 5% longer and cadence up only 1%. That is how an easy run turns steady. When you notice yourself striding out, shorten the step and keep the rhythm.
🧠 Your form faded late: in the last third, at the same pace as the first, ground contact rose from 238 to 252 ms (6%) with cadence steady at 178. That is a durability sign for the long-run build, not an injury warning.
```

## Like for like

For a run, the comparison with the last session of the same kind (the Notes row in `coach-review-session`) may add form. Take a third of this run and a third of the most recent earlier run of the same kind within eight weeks, within 10 s/km of each other in both pace and grade-adjusted pace. Get the earlier run's figures from its device detail.

Open with what the comparison means: form the same, quicker and lighter, or heavier. Then give the figures, each beyond the noise limits above or called the same. Without a matched pair, compare pace and heart rate alone, as before.

```
🧠 Same form as the long run two weeks ago at 5:55/km: cadence 178 against 177 and contact 244 against 246 ms, both within measurement noise. Heart rate was 4 beats lower, so the gain is in fitness, not in form.
```

## Cadence advice

Give no cadence target, 180 or any other. Suggest a trial of 5% more steps a minute at the same pace only when the athlete profile records knee or hip pain, and offer it as a way to lower load, not to run faster.
