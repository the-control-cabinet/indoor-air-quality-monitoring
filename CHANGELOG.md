# Changelog

## [0.3.2] - 2026-12-01 (batch 22)
- README: status moved from the title to the status badge; portfolio numbering replaced by the programme steps (A-F) and levels; portfolio badge links to the account page.

## [0.3.1] - 2026-11-19
- Doc 01 §6: v3 runs on 18 and 19 Nov (both ended on the maximum run; 2 → 3 h after the first), the decision rule for the recovery setting, and the `initial` trap: the helper's YAML value now matches the chosen 3 h (config/master-bedroom-dehumidifier.yaml), so a reload can't undo it.

## [0.3.0] - 2026-11-18
- Dehumidifier v3 (doc 01 §5, config/master-bedroom-dehumidifier.yaml): maximum run counted from a stored start time (an HA restart stretched a 2 h limit to 2 h 36 min on 17 Nov); the peak keeps rising while it runs (switched on before the spike peaked); run time in the stop log. Second run analysed; first v3 run started 18 Nov.

## [0.2.0] - 2026-11-16
- First live control: shower dehumidifier in the main bedroom (doc 01, config/master-bedroom-dehumidifier.yaml): proof of running from plug power, baseline = lower of the 2-hour minimum and the 24-hour median, stop when 80 % of the spike has cleared (2-point floor), minimum and maximum run, power cut-and-restore, logged runs; designed from a week of humidity data.
- Points list, lessons and roadmap updated (mould-risk indicator next).

## [0.1.1] - 2026-10-28
- Air purifiers and humidifier added as DCV/IAQ actuators.

## [0.1.0] - 2026-10-27 (draft)
- Points list, sensor technology (eCO2 vs NDIR), IAQ bands and alerts, DCV design, NDIR ESPHome example, roadmap.
