# Privacy policy

**Effective date:** 2026-12-03 (previous version: 2026-10-28)

This policy covers Pacelake, a personal, single-user data project built by Samuel Fernandes.

## Who uses it

The project processes only its owner's data. It is not offered to other athletes. Do not authorize the Pacelake Intervals.icu application with your account.

## What data it accesses

Using the owner's own credentials, the project reads from Intervals.icu:

- Activity data, such as type, date, duration, heart rate and other activity measurements.
- Wellness data, such as sleep, resting heart rate and other daily measurements.
- Athlete settings needed to interpret those measurements, such as heart rate zones.

The pipeline only reads. It does not create, change or delete anything in Intervals.icu.

## How the data is used

Only to process, analyze and display the owner's own training and wellness information.

## Where the data is stored

In a Databricks Free Edition workspace controlled by the owner, using Databricks-managed storage. The data is not stored in this public repository. Examples and tests in the repository use synthetic data.

## Sharing

The data is not sold, shared or disclosed to third parties. The only external parties involved are the providers that host the owner's services (Intervals.icu and Databricks).

## Retention and deletion

The data is kept while the project is active. The owner can delete it at any time. Detailed retention rules are an open question (Q10).

## Revoking access

The owner can revoke the API key at any time from the Intervals.icu settings. After revocation the pipeline can no longer read new data.

## Contact

Questions about this policy can be raised through this repository's issues on GitHub.

## Changes

Changes to this policy are recorded in this repository's history. The 2026-12-03 version reflects the move from Azure services to Databricks Free Edition and the deferral of the web application.
