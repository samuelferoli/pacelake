# Data sources and observations

**Status:** evidence summary, not a final data contract.  
**Last updated:** 2026-12-03

## Intervals.icu

The owner records activities with an Amazfit Bip U Pro. Zepp is connected directly to Intervals.icu for activity and wellness downloads. Zepp can continue publishing separately to Strava.

The project's activity source is Zepp through Intervals.icu. Strava-sourced activities are not assumed to have the same API availability.

### Evidence reported by Samuel

| Check | Date | Result | Limit |
| --- | --- | --- | --- |
| Import historical Zepp activities | 2026-10-21 | Activities appeared in Intervals.icu | Manual historical import |
| Read activities API | 2026-10-21 | Non-empty records with source ZEPP | Sample date range only |
| Read wellness API | 2026-10-21 | Daily records with sleep and other fields | Some days and fields were null |
| Observe newly recorded activities | 2026-10-26 | New activities appeared in Intervals.icu | No measured delay |
| Call the API from Databricks Free Edition | 2026-12-03 | HTTP 200 from a serverless notebook (F10) | Athlete endpoint only |
| Profile one month of activities and wellness | 2026-12-03 | 8 activities, 30 wellness days; field profile in [data model](data-model.md) | One month; mostly strength sessions |

### Endpoints

| Purpose | Method | Path | Parameters |
| --- | --- | --- | --- |
| Athlete profile and settings | GET | `/api/v1/athlete/0` | none |
| List activities | GET | `/api/v1/athlete/0/activities` | `oldest`, `newest` (ISO dates) |
| List wellness records | GET | `/api/v1/athlete/0/wellness` | `oldest`, `newest` (ISO dates) |

Host: `https://intervals.icu`. With a personal API key, athlete `0` refers to the key owner, so no athlete identifier needs to appear in code. Authentication is HTTP Basic with the literal username `API_KEY` and the key as password.

The key is stored in a Databricks secret scope (D25). It is never committed, printed or written to the lake.

### Rate limits

Reported in the Intervals.icu API guide (re-check before implementation):

- Limits per rolling 15-minute window and per day; the daily limit resets at midnight UTC.
- Remaining quota is returned in `X-RateLimit-*` headers.
- Over-limit requests receive HTTP 429 with a `Retry-After` header.
- An additional per-IP limit of about 10 calls per second exists and does not return headers.

A daily run needs only two or three requests. The full backfill (F17) should request wide date windows and honor `Retry-After`.

### Field notes

| Dataset | Fields | Notes |
| --- | --- | --- |
| Activities | `id`, `type`, `name`, `start_date`, `start_date_local` | `id` is a string with an `i` prefix; `start_date` is UTC, `start_date_local` has no offset |
| Activities | `moving_time`, `elapsed_time`, `icu_recording_time` | Seconds |
| Activities | `distance`, `average_speed`, `max_speed`, `pace`, `gap`, `average_stride`, elevation fields | Metres and metres per second; also populated for strength sessions by step counting |
| Activities | `average_heartrate`, `max_heartrate`, `calories`, `icu_intensity` | Measurements and Intervals.icu calculations |
| Activities | `icu_training_load`, `hr_load`, `hr_load_type` | Heart-rate-based load (HRSS) because there is no power meter |
| Activities | `icu_atl`, `icu_ctl` | Athlete state at the time of the activity, not session properties |
| Activities | `lthr`, `athlete_max_hr`, `icu_resting_hr`, `icu_hr_zones`, `icu_weight` | Settings snapshot; candidates for history tracking (Q19) |
| Activities | `created`, `icu_sync_date`, `analyzed` | Arrival and reprocessing timestamps; useful for deduplication |
| Activities | `source`, `device_name`, `external_id`, `file_type` | Lineage |
| Wellness | `id` | Calendar date; natural key |
| Wellness | `restingHR`, `sleepSecs`, `sleepScore`, `sleepQuality`, `steps` | Populated on most days |
| Wellness | `ctl`, `atl`, `rampRate`, `updated` | Daily fitness, fatigue, ramp rate; last update time |
| Wellness | `hrv`, `hrvSDNN`, `avgSleepingHR`, `spO2`, `readiness`, subjective fields | Empty in the sample; do not promise them |

A null means the value is absent in the record. It does not explain why (no measurement, no source support, no sync). Keep null distinct from zero.

### Contract questions

- Exact meanings and units of the selected fields.
- Which calculations are Intervals.icu-derived rather than device measurements.
- How deleted activities appear in list responses.
- Which date owns an overnight sleep record.
- Whether identifiers stay stable through reimports.
- Whether wellness refreshes without visiting the website (F07).

## Deferred source: manual application records

Exercises, sets, repetitions, loads and goals entered in a Django application (D05) are deferred with the application.

## Not used: webhooks

Intervals.icu offers webhooks through an OAuth app. The Pacelake OAuth app was approved on 2026-11-11, but the current plan uses batch polling (D21). Webhooks remain a future option.

## Evidence handling

Keep personal payloads outside the public repository. Create synthetic fixtures for tests once the field subset is chosen. Public notes contain status, methods and sanitized findings only.

## References

- [Intervals.icu API guide](https://forum.intervals.icu/t/api-access-to-intervals-icu/609)
- [API integration cookbook](https://forum.intervals.icu/t/intervals-icu-api-integration-cookbook/80090)
- [Intervals.icu API terms](https://www.intervals.icu/api-terms/)
- [Zepp integration announcement](https://forum.intervals.icu/t/amazfit-zepp-support-available/107652/1)
- [Reported unattended wellness refresh limitation](https://forum.intervals.icu/t/wellness-data-sleep-only-syncs-from-zepp-after-manual-web-login/122754)
