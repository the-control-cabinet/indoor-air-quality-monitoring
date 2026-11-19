# 01 · Shower Dehumidifier: Stop When the Spike Has Cleared, Not at a Fixed Setpoint

[← Back to README](../README.md)

**Status (16 Nov 2026): live in the main bedroom (en-suite showers vent into it). First run worked as designed; baseline refined the same day from a week of data.**

## 1. The problem

A plug-in dehumidifier is started by hand (touch button) after showers. Its own timer has a 6-hour minimum, so it runs far longer than needed. The plug can cut power, but the dehumidifier does not restart when power returns, which is useful: cutting and restoring power turns it off and leaves it ready for the next touch.

## 2. What a week of data showed (9-16 Nov)

| Observation | Consequence |
|---|---|
| Resting humidity drifts 47-55 % across the week | A fixed target (e.g. 52 %) would never stop on some days |
| Shower spikes are +6 to +12 points | Large enough to detect against the room's own level |
| Most of a spike clears in 30-60 min without help, then a slow 1-3 point tail lasts hours | Chasing the tail wastes energy: stop when **most** of the spike has gone |
| Afternoons run **2.5-3.5 points lower** than overnight | A baseline taken from the hours before the showers is raised by the night (sleeping, a cooler room) |

## 3. Control logic

| Element | Rule |
|---|---|
| Running | Plug power > 20 W (runs at ~62 W) for 10 min; drops below 20 W must last 5 min (fan-only or defrost phases) |
| Baseline (at start) | The **lower** of the 2-hour minimum before start and the room's **24-hour median** |
| Peak (at start) | The 1-hour maximum before start (or the current average if higher) |
| Stop level | Baseline + the larger of 2 points and 20 % of the rise (i.e. 80 % of the spike removed) |
| Stop condition | The 5-minute average ≤ stop level for 10 min after at least 10 min running; or a 2-hour maximum run |
| Action | Cut the plug, wait 15 s, power it again; if it restarts by itself, cut it and leave it off (logged) |
| Record | Activity lines at start (power, baseline sources, peak, stop level) and stop (reason, humidity) |

All thresholds are helpers (recovery %, minimum margin, maximum run), tuned from the logged runs. Package: [config/master-bedroom-dehumidifier.yaml](../config/master-bedroom-dehumidifier.yaml).

## 4. First run (16 Nov)

Started 08:50 at 61.9 W; baseline 51.0 %, peak 55.3 %, stop level 53.0 % (the 2-point floor applied: a small spike). Running from 09:00; the average reached ≤ 53 % at ~09:47; plug cut at 09:57:49, restored 09:58:04; the dehumidifier stayed off. About 67 minutes in total, against its 6-hour minimum timer.

## 5. Second run (17 Nov) and v3

| | 17 Nov |
|---|---|
| Switched on | 08:58, as the showers started (51.2 % and rising) |
| Real peak | 61.7 % at 09:30, half an hour **after** the start |
| Baseline / stop level | 49.1 % / 51.1 % |
| Stopped | 11:34 by the **maximum run**, at 52.3 %; stayed off after the plug was restored |
| Total | 2 h 36 min |

Two faults showed up:
1. **The maximum-run timer was reset by a Home Assistant restart.** It counted from the "running" sensor's last change, and the restart at 09:43 reset that, so a 2-hour limit ran 2 h 36 min.
2. **The peak was captured too early.** It was taken at switch-on, so a spike that kept rising gave too low a peak, and the stop level fell back to the 2-point floor.

**v3 (17 Nov evening):** the start time is stored in a date/time helper when the dehumidifier starts, and the maximum run counts from that (a restart can't reset it); a new automation keeps **raising the stored peak** while the plug draws power, so the stop level follows the real spike; the stop log line now includes the run time. The 80 % recovery setting stays until more large spikes have been logged (on 17 Nov, 75 % recovery came ~30 minutes before the end). First v3 run: 18 Nov from 08:31, the peak tracked 55.3 → 58.4 % in its first 20 minutes.

## 6. Runs on v3 (18-19 Nov) and the maximum run

| | 18 Nov | 19 Nov |
|---|---|---|
| Run | 08:31:30 → 10:32 (122 min) | 09:04 → 12:10 (~3 h) |
| Peak tracked / baseline / stop level | 55.3 → 62.1 % / 51.5 % / 53.6 % | stop level 55.8 % |
| Ended by | **Maximum run** (2 h), average 57.3 % (45 % of the spike cleared) | **Maximum run** (3 h), room ~54 % |

Both v3 fixes worked: the peak followed the real spike, and the maximum run held through the day. After 18 Nov the maximum run was raised **2 → 3 h** (one change). On 19 Nov the room *was* below the stop level by the end but the average hadn't caught up, so it stopped on time instead.

**Decision rule:** if the next run also ends on the maximum run, lower the recovery setting **80 → 70-75 %** (stop when 70-75 % of the spike has cleared).

**A trap found on 19 Nov:** the 3 h was set on the helper only, while the YAML still said `initial: 2`. `initial` puts a helper back to that value on every **Input numbers reload** or restart, and a reload for an unrelated package that afternoon would have reset it. The YAML now holds the chosen value (`initial: 3`). Lesson: **a tuned value lives in the configuration, not only in the UI**, or a routine reload quietly undoes the tuning (on a BMS: setpoints saved to the controller's database, not only written live).

## 7. BMS parallels

- **Control against a moving baseline** rather than a fixed setpoint (like a demand-based reset).
- **Proof of running from power** (a current-switch status) rather than trusting the command.
- **Minimum run, hold-off and maximum run** to stop short cycling and runaway.
- **Every action logged with the values used**, so tuning comes from data.
- **State that has to survive a restart lives in a stored value**, not in "time since a sensor last changed" (a controller's run-hours counter, not its uptime).
