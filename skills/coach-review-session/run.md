# Reviewing a run's form

Read from `coach-review-session` when a run's device detail has `run` or `dynamics`. What each field holds is in `coach-data`. The examples use invented numbers.

## What the form figures say

Speed is cadence times step length. At running speeds a runner gets faster mostly by lengthening the step: cadence rises only about 6 steps a minute for each 1 m/s. So:

- a speed-up from a longer step is normal, and on a planned easy run it is how the run turned steady;
- a step that shortens at the same cadence is how speed is lost when tired.

Ground contact rising at the same pace is the best-supported sign of fatigue. Bounce (vertical oscillation) barely changes with fatigue. Vertical ratio is bounce divided by step length, so it falls as the step lengthens.

Every figure moves with pace and ground. Form is therefore compared only between stretches run at matched pace on similar ground:

- **Within a run:** `first_vs_last.matched`.
- **Across runs:** the same third of each run, within 10 s/km in pace and, where both runs have it, in grade-adjusted pace.

**Noise.** Between two stretches, these are measurement noise, and are called "the same":
- cadence within 4 steps a minute;
- contact time within 10 ms;
- bounce within 1 cm;
- step length within 3%.

A change in form becomes a trend only once it holds across three matched runs.

**A level that shifts from one run to the next and stays there** may come from a new watch or sensor, other shoes or another surface, rather than from form. Say so when it first appears, and judge it as form only once later runs on the usual kit and ground keep it.

**Garmin's colour bands** come from chest sensors and shift with pace. Give them only as context, with the pace beside them. `power_w` is compared only with the athlete's own runs from the same device, never with another brand's power or zones.

## The form line in Notes

A steady run is one planned as easy, long or steady: continuous, at one effort, not intervals, a tempo or a progression. A steady run with `dynamics` always gets one Notes line on form: item 3 of the device lines in `coach-review-session`, and the "Running form" part of the coach's note. Any other run gets one only when item 1, 2 or 3 below applies. It opens with what happened, in words, then gives the figures, each with what it means.

**Late fade** in a run of an hour or more is either of these:
- (a) `matched`, with contact time up 5% or more;
- (b) the last third 3% or more slower on similar ground, with cadence within 2 steps a minute and the step 3% or more shorter. Similar ground means `speed_change_pct` and `gap_speed_change_pct` are within 2 points of each other; without grade-adjusted speed, the ground is taken as similar.

Take the first of these four that applies:

1. **Form faded late.** A late fade, said as a durability sign for the long-run build, not as an injury warning:
   - (a): contact time rose at the same pace;
   - (b): the step shortened as the legs tired.
2. **Where a speed-up came from.** For a planned easy or steady run, not one planned as a progression, where `speed_change_pct` is 3 or more, and so is `gap_speed_change_pct` where the device gives it. Name the part that rose more in percent, step or cadence.
   - A longer step is the usual way an easy run turns steady. The cue is to shorten the step and keep the rhythm.
   - Leave this out when `step_change_pct` plus `cadence_change_pct` falls more than 2 points short of `speed_change_pct`: the figures don't add up, so something else, such as a pause, moved the pace.
3. **Heart-rate drift with form.** For a steady run of any length whose analysis gives drift of 5% or more and whose thirds are `matched`:
   - With contact time up 5% or more, or the step 3% or more shorter with cadence within 2 steps a minute, the drift points to the legs' durability.
   - Otherwise it points to heat, fluids or aerobic fitness.
4. **Form through the run.** For a steady run where none of the above applies: cadence, contact time and step from the first third to the last, each with what it means.
   - Thirds `matched` and every change within noise: the form held.
   - Thirds not `matched`: give each one's grade-adjusted pace too, since every figure moves with pace. Where the last third was as quick or quicker and contact time did not rise beyond noise, there is no sign of tiring; otherwise say what moved, with no verdict.
   - A change beyond noise that item 1 does not cover (a run under an hour, say): name what moved and by how much, with no verdict.

A third with a `pause_s` of a minute or more says so where its pace is used.

```
🧠 The run got faster from a longer step, not a quicker rhythm: the last third was 6% quicker than the first on the same kind of ground, with your step 5% longer and cadence up only 1%. That is how an easy run turns steady. When you notice yourself striding out, shorten the step and keep the rhythm.
🧠 Your form faded late: in the last third, at the same pace as the first, ground contact rose from 238 to 252 ms (6%) with cadence steady at 178. That is a durability sign for the long-run build, not an injury warning.
🧠 Your form held to the end: from the first third to the last, cadence 176 to 177, ground contact 251 to 249 ms and step 1.02 to 1.03 m, all within measurement noise, so the legs were not tiring.
```

## Like for like

For a run, the comparison with the last session of the same kind (the Notes row and "Against last time" in `coach-review-session`) adds form. It is not one of the device lines.

**Which stretches to compare.** Use the most recent earlier run of the same kind within eight weeks, and take its device detail. Compare the middle thirds, which sit after the warm-up and before the finish; if they differ by more than 10 s/km in pace or grade-adjusted pace, the first thirds, then the last thirds. Give heart rate beside the form: the same form for less heart rate points to fitness or freshness, not form. With no matched pair, say in a clause that the two runs went at different paces, so their form is not compared, and compare pace and heart rate alone. A run without `dynamics` (under 25 minutes, or without cadence and contact data) compares its `run` averages instead, when the two runs' average paces are within 10 s/km on similar routes.

**Open with what it means.** Each word maps to a figure beyond the noise limits:
- **Quicker:** cadence up.
- **Lighter:** contact time down.
- **Heavier:** contact time up.
- **Longer or shorter step:** step length 3% or more apart.
- **The same:** everything within noise.

Then give the figures.

```
🧠 Same form as the long run two weeks ago at 5:55/km: cadence 178 against 177 and contact 244 against 246 ms, both within measurement noise. Heart rate was 4 beats lower, which points to fitness rather than form.
```

## Cadence advice

Give no cadence number or target.

When the athlete reports knee or hip pain, in "How I felt" or in chat, Next may suggest a few more steps a minute at the same pace, once for that complaint. Offer it as a way to lower knee and hip load. The lab evidence supports that, but it is unproven as injury prevention, and the suggestion says so.
