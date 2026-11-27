# Vehicle data quality monitoring: how to solve it

## The problem

Hundreds of millions of vehicle data points arrive every day, with no contact with the vehicles
or their drivers. Customers need to be told when a vehicle has gone silent or when its data has
become irregular. Three constraints shape everything: causes are ambiguous (holiday or
malfunction?), drivers and vehicles must not be profiled, and only a short window of history may
be used.

This document is a standalone solution design. It is not part of the Sentrilog product.

## The core idea

You cannot know *why* one vehicle is silent, so do not try to output a yes/no alarm. Output a
**quality state with a reason and a confidence**, built from evidence that separates the causes.
And monitor **the data stream, not the driver**: every feature describes the pipe (cadence, gaps,
plausibility), never where or when someone drives. That reframing is what satisfies the
no-profiling constraint.

## 1. What "bad data" means (check types)

| Check | Example | History needed |
|---|---|---|
| Validity | speed 400 km/h, GPS at (0,0), negative fuel | none |
| Cross-signal consistency | speed > 0 with ignition off; odometer delta disagrees with GPS distance | none or last point |
| Monotonicity | odometer goes down | last point |
| Stuck value | one sensor frozen while others change | minutes |
| Cadence | expected 1 point / 30 s during a trip, receiving 1 / 5 min | minutes |
| Timeliness | event time vs ingestion time lag growing | minutes |
| Duplicates, out-of-order, clock skew | timestamps in the future | none |
| Silence | no data at all | days |

Most checks need no history at all. Only silence needs a window, which is the hard one.

## 2. Telling a holiday from a malfunction

Collect evidence instead of guessing. In rough order of strength:

1. **How the last session ended.** Clean ignition-off while parked points to benign. Data cut
   off mid-trip at 80 km/h points to a fault or lost connectivity. Battery voltage decaying
   before silence points to a dying device.
2. **Partial silence.** A holiday silences every signal. If GPS still arrives but fuel level
   stopped, it is a sensor or integration fault, with no ambiguity.
3. **Cohort correlation.** If 4% of vehicles sharing a firmware version, device model, mobile
   carrier, data provider or region go silent in the same hour against a normal 0.3%, it is a
   systemic fault, not 500 holidays. This is population-level, so it profiles nobody. It also
   catches your own pipeline breaking.
4. **Heartbeats.** If the device pings while parked, a parked vehicle and a dead device look
   different. Worth asking whether this signal exists.
5. **Gap-length statistics.** From an aggregate distribution of silence durations per cohort
   (fleet type, region), compute how unusual a silence of length *t* is. Escalate as it passes
   the cohort's p95, then p99. Account for weekends and public holidays at population level.
6. **What happens on return.** Odometer unchanged means the vehicle really was idle. Odometer
   up 500 km with no data in between means data was lost. This is a confirmed label, obtained
   for free.

Combine these into a score per vehicle, starting as a transparent weighted rule set and only
later a trained model once point 6 has produced enough labels.

## 3. Architecture

```
ingest (Kafka) -> stream processor (Flink, keyed by vehicle)
   Tier 1  stateless per-record rules            -> quality flags on each point
   Tier 2  per-vehicle rolling state (TTL-bound) -> stuck, cadence, monotonicity
   Tier 3  silence timers                        -> SUSPECT / SILENT with evidence
   Tier 4  cohort aggregates per minute          -> systemic incidents
-> state store (last-seen, quality state) + OLAP store (aggregates) -> API, dashboard, webhooks
```

Points that matter:

- **Absence produces no event.** An event-driven job never fires for a silent vehicle. Use
  per-key timers, or a periodic sweep over a last-seen table.
- **Late is not missing.** Compare event time with ingestion time and use watermarks, or buffered
  uploads after a tunnel will look like outages.
- **Cohort incidents suppress individual alerts.** One "provider X degraded" notice, not 10,000
  vehicle alerts.
- **The limited window is enforced by design.** Per-vehicle state holds only small aggregates
  (last-seen per signal, counts, a quantile sketch) with a TTL of, say, 14 to 28 days. No raw
  trajectories are kept for monitoring.
- **Scale is modest.** A few hundred million points a day is a few thousand per second on
  average. Tier 1 is trivially parallel; state is one small record per vehicle.

State machine per vehicle and per signal: `OK -> SUSPECT -> DEGRADED / SILENT`, where `SILENT`
carries `likely_idle`, `likely_fault` or `unknown`, plus reason codes. Saying "unknown" honestly
is better for customers than a confident wrong answer.

## 4. Proving it works without ground truth

- **Fault injection.** Take clean streams, then drop, freeze, delay or corrupt them. Measure
  recall and time to detect.
- **Retrospective labels.** The odometer-on-return check and late-arriving backfills.
- **Shadow mode.** Run silently for weeks, review alert volume and samples before customers see
  anything.
- **Customer feedback.** A "this was wrong" button on each alert.
- Track precision, time to detect, and alerts per 1,000 vehicles per day.

## 5. Order to build it

1. Tier 1 rules and the last-seen table. Immediate value, almost no risk.
2. Cohort-level silence monitoring. Catches the big, unambiguous incidents.
3. Per-vehicle silence scoring with evidence 1, 2 and 5.
4. Return-based labelling, then tune the weights or train a model on it.

## Questions worth asking the people who set the problem

- Which signals exist: ignition state, odometer, device heartbeat, battery voltage?
- Does data come from dongles or OEM cloud APIs, pushed or polled?
- How long is the "limited window", and is it a legal limit or a product choice?
- Who acts on an alert, and which is costlier for them: a false alarm or a missed fault?

## A prototype that would prove it

The natural next step:

- a simulator producing synthetic vehicle streams with injected holidays, device deaths, stuck
  sensors and a provider outage;
- the Tier 1 to Tier 4 detectors in plain Python over that stream;
- a report of precision, recall and time to detect per fault type.

With a fixed seed, holidays should land in `likely_idle`, mid-trip cutoffs in `likely_fault`, and
the provider outage should surface as one cohort incident.
