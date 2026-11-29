# Reviewing a swim

Read from `coach-review-session` before writing a swim's Splits, Execution, Notes or name. The examples use invented numbers.

## What the stroke figures say

Pace against the plan decides; the stroke figures explain how the pace was made. Speed is stroke rate times distance per stroke, so a change in pace is read through those two:

- distance per stroke down: the stroke shortened, the catch slipping;
- rate down: the rhythm dropped.

SWOLF (seconds plus strokes per length) is read only beside pace: a longer, slower stroke can score the same as a faster swim. It goes last on a set's line.

The device detail's `file.sets` gives, per rep, `strokes_per_length`, `stroke_rate_per_min`, `distance_per_stroke_m` and `swolf`. Read them knowing how the watch counts:

- A stroke is one full cycle of the arm wearing the watch, and the rate is in those cycles, as Garmin Connect shows it. A swimming book's strokes per minute counts both arms: double the watch's rate before setting it beside one.
- Rate and distance per stroke are taken over the rep's lengths, push-off and turn included, so they compare only between sets in the same pool length at the same rep distance.
- A drill not marked as a drill on the watch is counted as freestyle, with strokes. A set's kind (drill, kick, pull, fins) comes from the plan's `Sets:` line.

## Splits and Execution

A swim is its sets, so the Splits section lays out all of them, in order, from the laps: what the set was, pace per 100 m (a range across the reps), rest and heart rate, and for a swum set without equipment its strokes per length, rate and SWOLF. These come from the device detail's `file.sets` where it has them (each entry there is one rep; group the reps into the plan's sets), otherwise strokes per length and SWOLF from the laps; with neither, the device detail's session averages, once, on the main set's line, marked as averages. Drill, kick and equipment sets carry no stroke figures. Rest comes from `rest_after_s` where the laps lack it. Name drills and equipment on the set's line. Execution then judges pace against the planned session's `Sets:` line, set by set (without laps, say that the sets could not be checked), and gives only the size of each miss (reps short, seconds off the range, rest over the plan, beats over the cap). A set the plan did not have is named in Notes and counts toward the verdict and the caps.

```
⏱ Sets (pace per 100 m · rest · HR · strokes per length · rate)
WU 300 · 1'56 · HR 118 · 15/len · 31/min · SWOLF 44
4x50 drill · 2'05-2'12 · r20" · HR 110-121
5x200 · 1'52-1'55 · r30-40" · HR 131-136 · 14-15/len · 30-31/min · SWOLF 42-44
8x50 fins · 1'45-1'48 · r15" · HR 138-146
CD 100 · 2'02 · HR 115
```

A rep's heart rate in the file is the same wrist reading as the laps' and adds nothing to judge.

## Fades

Within the repeats of one swum set (3×300, say), a last rep 2 s per 100 m or more slower than the first is a fade: one Notes line with the figures, within the Notes limit and not one of the device lines. It names the cause from the first rep's stroke figures against the last's: distance per stroke down 1% or more is "the stroke shortened", rate down 1% or more is "the rhythm dropped", and both fell is both. Then the how: for a shortened stroke, hold the catch, or lift the rate a touch in the last rep to keep the pace; for a dropped rhythm, hold the rate. When the first rep was at the fast edge of the plan's range, say so: an even start is part of the fix. Without stroke figures, the line gives the pace alone.

Pull-buoy, paddle, fin and kick sets are not compared with swum sets; the file does not know the equipment, so take it from the plan's `Sets:` line.

```
🧠 4x400 faded: 2'00 → 2'04 per 100 m from the first rep to the last. Rate held at 29/min, distance per stroke fell 4.5%: the stroke shortened. Start rep 1 mid-range, and lift the rate a touch when it slips.
```

## Like for like

For a swim, the comparison with the last session of the same kind (the Notes row in `coach-review-session`) is the main set against the most recent earlier set of the same format: same rep distance, freestyle, no equipment, same pool length, within the last eight weeks. Find it in the activities list (a reviewed swim's name carries its sets, as Name gives them) and take its figures from that swim's device detail. One line: pace, strokes per length and rate, then and now, and what moved the pace: a longer stroke, a quicker rhythm, or both. Where either side has no stroke figures, compare pace alone; with no set of the same format in eight weeks, there is no line.

```
🧠 Against the 4x400 two weeks ago: 2'02 → 1'59 per 100 m, 16.0 → 15.6/len at 30/min: the gain came from a longer stroke.
```

## Name

`Swim - ` and the sets as swum, in order, joined by `/`. Each set is its distance or reps, a word for a drill or equipment, and for a main set (not the warm-up, drills or cool-down) `@` with the pace per 100 m across the reps. For example `Swim - 300/4x50 drill/5x200@1'52-1'55/8x50 fins@1'45-1'48/100`. Without laps: the planned session's title in title case, or the sport and its character for an unplanned swim.
