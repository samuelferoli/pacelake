# Data model (proposal)

**Status:** Proposed on 2026-12-03 from a profile of real activity and wellness responses. Awaiting Samuel's decisions in Q01, Q08, Q17 and Q19.  
**Last updated:** 2026-12-03

This document proposes grains, tables and rules. It does not contain personal values; field names come from the Intervals.icu API.

## Observations that shape the model

Profile of one month of the owner's data (8 activities, 30 wellness days), run on 2026-12-03:

- **Activities return about 160 fields, and most are empty for this athlete.** Power-model, weather, running-dynamics and nutrition fields were 100% null: there is no power meter and those features are not recorded. Bronze keeps everything; silver keeps only fields with meaning for this athlete.
- **Two start times.** `start_date` is UTC (`Z` suffix) and `start_date_local` is local wall-clock time without an offset; `timezone` was null. The training day is derived from `start_date_local`.
- **Non-locomotion activities report distance.** A `WeightTraining` session carried distance, pace, cadence and elevation, produced by the watch counting steps in the gym. These measurements are not meaningful for strength sessions.
- **Load is heart-rate based.** `icu_training_load` equals `hr_load` with `hr_load_type = HRSS`. Heart rate under-represents strength effort. RPE fields (`perceived_exertion`, `icu_rpe`, `session_rpe`, `feel`) and `kg_lifted` are empty because they are not entered.
- **Athlete state is copied into each activity.** `icu_atl` and `icu_ctl` on an activity are the athlete's fitness and fatigue at that time, not properties of the session.
- **Athlete settings are copied into each activity.** `lthr`, `athlete_max_hr`, `icu_resting_hr`, `icu_hr_zones` and `icu_weight` reflect configuration at the time of the activity.
- **Change tracking fields exist.** `created`, `icu_sync_date` and `analyzed` show when an activity arrived or was reprocessed.
- **Wellness is keyed by date.** `id` is the calendar date. Populated fields: `restingHR`, `sleepSecs`, `sleepScore`, `sleepQuality`, `steps`, `ctl`, `atl`, `rampRate`. About one day in five had no sleep or resting heart rate.
- `sportInfo` is a nested array with cycling estimates (eFTP); not relevant now.

## Layers

| Layer | Object | Grain | Write strategy |
| --- | --- | --- | --- |
| Landing | Volume `landing`, path `<endpoint>/ingest_date=YYYY-MM-DD/<run_id>.json` | One file per API response | Append-only (D17, D18) |
| Bronze | `bronze.activities_raw`, `bronze.wellness_raw` | One row per record per response, all source fields, plus `_ingested_at`, `_source_file`, `_run_id` | Append |
| Silver | `silver.activities` | One row per activity `id` | MERGE on `id` |
| Silver | `silver.wellness_daily` | One row per date | MERGE on date |
| Silver | `silver.athlete_settings` (if Q19 is accepted) | One row per settings version | SCD type 2 (`valid_from`, `valid_to`, `is_current`) |
| Gold | `dim_date` | One row per calendar day, including days without data | Rebuild |
| Gold | `dim_activity_type` | One row per source `type`, mapped to a modality group (strength, run, walk, other) | Rebuild from a versioned mapping |
| Gold | `fact_activity` | One row per activity | Rebuild or MERGE |
| Gold | `fact_daily` | One row per calendar day | Rebuild |
| Gold | `agg_weekly` | One row per ISO week | Rebuild |

## Proposed silver rules

1. Keep `id` as a string; it carries an `i` prefix.
2. Store both `start_ts_utc` and `start_ts_local`; derive `activity_date` from the local timestamp.
3. Standardize units in column names (`_s`, `_m`, `_bpm`, `_m_per_s`).
4. Keep distance, pace, speed, stride and elevation only for locomotion modalities (run, walk, hike). For other modalities set them to null and record the rule.
5. Keep `icu_atl` and `icu_ctl` out of the activity table; daily fitness and fatigue come from wellness.
6. Null is not zero. A missing sleep record stays null and is excluded from averages.
7. Deduplicate by natural key, keeping the most recent version by `icu_sync_date` (activities) or `updated` (wellness).

## Proposed gold contents

- `fact_activity`: duration, moving time, training load and load type, average and maximum heart rate, intensity, calories; distance and pace for locomotion only.
- `fact_daily`: wellness measurements joined with activities aggregated per day (sessions, minutes and load by modality). A day without training has load 0; a day without a sleep record has null sleep.
- `agg_weekly`: total load, minutes by modality, training days, average sleep (non-null days only), resting heart rate trend, end-of-week ATL and CTL.

Joining daily wellness directly to activities would repeat a day's measurements once per activity. Aggregate activities to the day first, then join.

## Candidate questions for the first release (Q01)

1. How much did I train each week, split by strength and running?
2. How consistent am I (training days per week)?
3. Is fatigue rising faster than fitness (ATL versus CTL, ramp rate)?
4. How are sleep and resting heart rate trending?
5. In runs, is pace improving at a similar heart rate?

With a few weeks of data, relationships such as sleep versus next-day performance are noise. Backfill the full history and present such comparisons as exploration, not conclusions.

## Data quality checks (proposed)

- Activity `id` and wellness date are not null and unique in silver.
- Durations are positive; heart rates fall in a plausible range.
- Activity dates are not in the future.
- A failed check stops the job before gold is rebuilt.
