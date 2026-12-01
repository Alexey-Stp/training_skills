# Workout text

How a planned session's steps are written for intervals.icu, as far as it is tested. What is not established here is caught by the read-back in [calendar-sync.md](calendar-sync.md).

- One step per line: `- 10m 60%` is 10 minutes at 60% of threshold, and `- 10m 230w` 10 minutes at 230 W. Whether a target is a percentage or in watts is "Step targets" in `coach-rules`.
- `m` means minutes and `s` seconds. `200m` is 200 minutes.
- Pace targets (`65-75% Pace`) need the sport's threshold pace set in intervals.icu.
- Distances in metres are not established, so write swim steps in minutes and put the distance in the session's targets.
- A line with no dash starts a section and names it. A name ending in a count, `Main set 4x`, repeats the steps under it that many times, and a blank line ends the repeat; a repeat inside a repeat is not established. Sections do not mark steps: intervals.icu marks the first step as warm-up and the last as cool-down. Plain lines above the first section are a note for the athlete, not steps.
- `ramp 45-75%` rises evenly over the step, and `ramp 70-45%` falls; a ramp in watts is not established. A range without `ramp`, `- 10m 60-70%`, is a band, which a trainer holds at one level.
- Cadence follows the target: `90rpm`, or `85-95rpm` for a range. A cadence after `freeride` is not established.
- Text before the duration is the step's prompt, shown while it runs: `- Wake up 10m ramp 40-60%`. Write a prompt in words: whether the parser takes a figure with a unit inside it (`110%`, `3m`) for the step's own is not established.
- `freeride` in place of a target lets the rider set the power, for an all-out effort, with its pacing in the prompt. That the trainer then releases its power control is not established; the read-back shows at least that the step is a free ride.
