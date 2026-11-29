# Reviewing a swim

Read from `coach-review-session` before writing a swim's Splits, Execution, Notes or name. The examples use invented numbers.

## What the stroke figures say

Pace against the plan decides; the stroke figures explain how the pace was made. Speed is stroke rate times distance per stroke, so a change in pace is read through those two:

- distance per stroke down: the stroke shortened, the catch slipping;
- rate down: the rhythm dropped.

SWOLF (seconds plus strokes per length) is read only beside pace: a longer, slower stroke can score the same as a faster swim. It goes last on a set's line.

The device detail's `file.sets` gives these per rep. Read them knowing how the watch counts:

- A stroke is one full cycle of the arm wearing the watch, and the rate is in those cycles, as Garmin Connect shows it. A source that counts each arm's stroke gives about twice the figure: check which one a source uses before setting the two side by side.
- Rate and distance per stroke are taken over the rep's swum lengths, push-off and turn included, so they compare only between sets in the same pool length at the same rep distance. A stop inside a rep is its `pause_s`: the pace includes it, the stroke figures do not.
- A drill not marked as a drill on the watch is counted as a swum stroke, with strokes. A set's kind (drill, kick, pull, fins) comes from the plan's `Sets:` line.

## Splits and Execution

A swim is its sets, so the Splits section lays out all of them, in order, from the laps: what the set was, pace per 100 m (a range across the reps), rest and heart rate, and for a swum set without equipment its strokes per length, rate and SWOLF. These come from the device detail's `file.sets` where it has them (each entry there is one rep; group the reps into the plan's sets), otherwise strokes per length and SWOLF from the laps; with neither, the device detail's session averages, once, on the main set's line, marked as averages. Drill, kick and equipment sets carry no stroke figures. Rest comes from `rest_after_s` where the laps lack it. A set's rest is the rest between its reps; the rest after its last rep is the change to the next set, and is not judged. Name drills and equipment on the set's line. Execution then judges against the planned session's `Sets:` line, set by set (without laps, say that the sets could not be checked), and gives only the size of each miss (reps short, seconds off the range, rest over the plan, beats over the cap). A set with no pace target (easy, technique, warm-up or cool-down) is judged on its heart-rate cap alone: its pace, longer rest, and reps added or dropped while the swim's distance stays within a tenth of the plan are not misses. Rest over the plan is a miss only in a set with a pace target. A plan's "easy" or "nothing fast" is judged by time in zones, as "Hard sessions and hard days" in `coach-rules` counts effort; a pace is fast only against a tested CSS, never against an estimate. A heart-rate cap is judged on each rep's average, from the laps or else the file; a peak inside a rep is not a pass. On a swim that stays easy by time in zones, a rep up to 5 beats over the cap is a 🟡 finding and leaves the verdict at done as planned. A set the plan did not have is named in Notes and counts toward the verdict and the caps.

```
⏱ Sets (pace per 100 m · rest · HR · strokes per length · rate · SWOLF)
WU 300 · 1'56 · HR 118 · 15/len · 31/min · SWOLF 44
4x50 drill · 2'05-2'12 · r20" · HR 110-121
5x200 · 1'52-1'55 · r30-40" · HR 131-136 · 14-15/len · 30-31/min · SWOLF 42-44
8x50 fins · 1'45-1'48 · r15" · HR 138-146
CD 100 · 2'04 · HR 115 · 16/len · 31/min · SWOLF 47
```

A rep's heart rate in the file is the same wrist reading as the laps'; it stands in where the laps have none.

## Fades

Within the repeats of one swum set (3×300, say), a last rep 2 s per 100 m or more slower than the first is a fade: one Notes line, within the Notes limit and not one of the device lines. It opens with what happened, in words (the set faded, and why), then gives the figures that show it, each with what it means. It names the cause, first rep against last. A last rep whose `pause_s` is longer than the first's by 1 s or more per 100 m of the rep comes first: the time went in a stop, and the how is to swim the rep through and rest where the plan does. Then, where one fell, the stroke figure that fell more in percent: distance per stroke ("the stroke shortened") or rate ("the rhythm dropped"), and both when each fell 1% or more. Then the how: for a shortened stroke, hold the catch, or lift the rate a touch in the last rep to keep the pace; for a dropped rhythm, hold the rate. When the first rep was at or faster than the fast end of the plan's range, say so: an even start is part of the fix. Without stroke figures, the line gives the pace alone.

Pull-buoy, paddle, fin and kick sets are not compared with swum sets.

```
🧠 Your 4x400 faded because the stroke shortened: 2'00 → 2'04 per 100 m from the first rep to the last, with the rhythm held at 29 a minute while each stroke went 3% less far. Start rep 1 mid-range, and lift the rate a touch when it slips.
```

## Like for like

For a swim, the comparison with the last session of the same kind (the Notes row in `coach-review-session`) is the main set (with two, the longer in total distance) against the most recent earlier set of the same format: same rep distance, freestyle, no equipment, same pool length, within the last eight weeks. Find it from the names in the activities list (a reviewed swim's name carries its sets, as Name gives them; a swim whose name does not is passed over) and take its figures from that swim's device detail. One line, not one of the device lines. It opens with what the comparison means, in a sentence: faster, slower, or the same pace for less or more work, and what moved it: the stroke figure that changed more in percent (the stroke longer or shorter, the rhythm quicker or slower), or both when each changed 1% or more. Then the figures, then and now: the set's average pace per 100 m, strokes per length and rate (a figure that did not change, once), each with what its change means (fewer strokes per length: each stroke carries you further; a lower rate: the arms turn slower). In the coach's note the figures may follow as a short list, one per line. A set whose reps hold a `pause_s` says so, and the stroke figures explain only the pace without it. Where either side has no stroke figures, compare pace alone; with no set of the same format in eight weeks, there is no line.

```
🧠 Faster than the 4x400 two weeks ago, from a longer stroke at the same rhythm: 2'02 → 1'59 per 100 m, 15.3 → 14.9 strokes a length (each stroke carries you about 3% further), at 30 a minute both times.
```

## Name

`Swim - ` and the sets as swum, in order, joined by `/`. Each set is its distance or reps, a word for a drill or equipment, and for a main set (not the warm-up, drills or cool-down) `@` with the pace per 100 m across the reps. For example `Swim - 300/4x50 drill/5x200@1'52-1'55/8x50 fins@1'45-1'48/100`. Without laps: the planned session's title in title case, or the sport and its character for an unplanned swim.
