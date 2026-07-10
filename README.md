# Mile Mind — Route Observations (ODbL)

Derived database of **observed commercial flight route frequencies**, published
by [Mile Mind](https://getmilemind.com) in compliance with the ODbL 1.0
share-alike obligation.

## What this is

Each row is an (operating carrier, origin, destination) pair with the number of
flights observed during the stated data period:

| column | meaning |
|---|---|
| `operating_carrier` | IATA airline code of the operating carrier |
| `origin_iata` / `dest_iata` | IATA airport codes |
| `observed_flights` | count of observed flights in the period |
| `data_period` | observation window (e.g. `2026-Q1`) |
| `source` | upstream source identifier |
| `refreshed_at` | date this derivative was last regenerated |

Current snapshot: **44,190 rows** (period `2026-Q1`).

## Derivation & attribution

This is a **derivative database** of crowd-sourced ADS-B flight observations:

> Route observations © [adsb.lol](https://adsb.lol) contributors, via
> [MrAirspace](https://github.com/MrAirspace) quarterly datasets.
> Licensed under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Mile Mind aggregates the upstream per-flight observations into per-route
frequency counts and uses them (isolated from all other product data) to label
route suggestions as "observed" vs "historical".

## License

This database is made available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
Any public use of a derivative of this database must also comply with ODbL 1.0
(attribution + share-alike). See `LICENSE`.

## Refresh cadence

Regenerated when the upstream quarterly dataset updates (roughly quarterly).
