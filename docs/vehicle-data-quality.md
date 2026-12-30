# Vehicle data quality monitoring: solution design (v2.1)

## 1. Problem and constraints

The company processes hundreds of millions of vehicle data points a day and wants to tell its
customers when a vehicle has stopped providing data or when data points have become irregular.
Three constraints shape the design. It has no contact with drivers, so it cannot ask why a vehicle
is quiet. Silence is ambiguous: the driver may be on holiday, or the device may be dead. And it
wants to avoid profiling drivers or vehicles and to rely on a limited window of history.

## 2. Core idea

The monitor describes the data path, not the driver. For each vehicle it publishes three things: a
fact ("no contact since 6 March 17:42"), an assessment of the cause that is allowed to be
"unexplained", and the evidence behind it.

Silence on its own is weak evidence. Most sources only report while the vehicle is in use (this
design calls them **usage-coupled**), so a silent vehicle is usually a parked one. Section 5.1 shows
the arithmetic: a rule of "silent for 7 days" is wrong for most of the vehicles it flags unless
faults are unusually common. The design therefore never turns silence alone into a fault claim. It
looks for evidence that a parked car does not produce: a fault upstream of the vehicle, the way the
stream ended, a parked heartbeat that stops, an odometer that moved while no data arrived, a break
from the vehicle's own recent pattern (used only to rank), or an expectation the customer declared
(section 5.2). Where none of these applies, the monitor says the cause is unknown.

Terms: a **vehicle source** is one vehicle seen through one provider and device. A **cohort** is the
vehicle sources of one customer that share a provider and device generation. **Contact** is evidence
that the source was recently alive. An **episode** is one unbroken period without contact. A
**signal group** is a set of signals that arrive together, such as odometer and speed. **W** is the
window of history the monitor may hold. A **shadow run** computes a rule without showing customers
the result.

## 3. Assumptions

The problem statement gives none of these numbers. Phase 1 (section 11) measures each one.

| Assumption | Value | Basis |
|---|---|---|
| Volume | 500M points a day | "hundreds of millions"; 500M / 86,400 s = 5,787 events/s |
| Fleet | 1.5M vehicle sources | assumed; 500M / 1.5M = 333 points per vehicle-day |
| Window W | 28 days | assumed; question 1 in section 12 |
| Usage-coupled share | 80% of sources | assumed; the rest send a heartbeat while parked |
| Data-loss rate f | 1.1e-4, 1e-3 or 5e-3 per vehicle-day | low: 2% of devices fail a year, doubled for other losses (0.02 / 365 x 2); the others are 0.1% and 0.5% a day |
| Healthy 7-day silences | 0.3% of usage-coupled sources start one each day | assumed; 1.2M x 0.003 = 3,600 a day |
| Team | 3 engineers | assumed; sets the delivery order |

## 4. What is measured

### 4.1 Contact

Each record carries `measured_at` (the source's clock, sometimes missing) and `ingest_ts` (our
clock). A single clock is not enough: our own outage would look like fleet-wide silence on one, and
a device whose clock reset to 1970 would look dead on the other. So contact is decided per record:

| Record | Counts as contact? | Reason |
|---|---|---|
| Pushed by the device over its own session | yes, at ingest time | the device is alive now, even if it is flushing an old buffer |
| Polled, `measured_at` set by the vehicle (section 4.2) and newer than the last one seen, or missing with a changed value | yes, at `measured_at`, or at ingest time if it is missing | the value is new |
| Polled, `measured_at` unchanged, or missing with the value unchanged | no | a provider cache answers for a dead device |
| Polled, `measured_at` older than the last one seen | no | a resend or a backfill, not a live device |

A `measured_at` more than 5 minutes ahead of `ingest_ts`, earlier than the source's enrolment, or
stamped by the provider's clock is treated as missing; the first two are flagged `CLOCK_INVALID`.

### 4.2 What each source can show

Rules assume capabilities many sources lack. A table per (provider, device generation), measured
from the data, records: pushed or polled; whether the vehicle or the provider sets `measured_at`;
whether a parked heartbeat exists, its interval and when devices stop it; whether trips end with an
ignition-off record; whether the odometer is read from the vehicle; and the normal cadence per
signal group. A rule whose precondition is missing returns "not assessable", never a verdict.

### 4.3 Irregular values

Checks run on each record newer than the last one seen, against values kept per vehicle and signal
group (last value, last timestamp, distance since last change). No history or position is stored.

| Code | Rule |
|---|---|
| `OUT_OF_RANGE`, `SENTINEL_VALUE` | outside the physical range; known placeholder such as 0,0 or 65535 |
| `RATE_OF_CHANGE` | odometer rising faster than 250 km/h, measured across at least 5 km; speed changing faster than 12 m/s^2 |
| `ODOMETER_REGRESSION`, `UNIT_CHANGED` | value goes backward; ratio to the last value is 0.621 or 1.609 (km and miles swapped) |
| `STUCK` | unchanged over 14 times the distance in which this signal normally changes once in its cohort (14 is assumed) |
| `CROSS_SIGNAL_MISMATCH` | speed above 10 km/h with ignition off, where ignition is not derived from engine speed; speed above 10 km/h for 10 minutes while the odometer does not move |
| `SIGNAL_DROPPED` | a signal group seen in the last 7 days is absent for 72 hours while another group of the same vehicle state (driving, parked, charging) continues |
| `CADENCE_LOW`, `LATE_DELIVERY` | interval above 3 times normal during a trip; delivery delay above 10 times the cohort's median, counted once per upload burst |

**One violation flags nothing.** A vehicle is `DEGRADED` for a signal group when a 7-day bucket
holds 4 or more violations of one check. `UNIT_CHANGED` and `ODOMETER_REGRESSION` are steps, flagged
when the next 3 records stay on the new level; `STUCK` and `SIGNAL_DROPPED` flag directly. At 390
records per group a week (333 x 7 / 6 groups) and an assumed glitch rate of 1e-4, the Poisson chance
of 4 or more is 9.6e-8: 3.5 false flags a week over 36M tests (1.5M sources x 6 groups x 4 checks).
Glitches come in bursts, so a shadow run refits the threshold to a budget of 50 false flags a day.

**Cohort data incident.** If one check starts firing across a whole cohort (for example a firmware
release that switches the odometer to miles), the monitor publishes one cohort-level finding with a
count and a start time, not thousands of vehicle alerts.

## 5. Telling a holiday from a malfunction

### 5.1 Why silence alone is not enough

Let f be the rate of real data loss per vehicle-day and h the rate at which a rule fires on a
healthy vehicle. A rule that catches every loss has precision f / (f + h).

| Rule | h per vehicle-day | f = 1.1e-4 | f = 1e-3 | f = 5e-3 |
|---|---|---|---|---|
| No contact for 7 days, usage-coupled source | 3e-3 (section 3) | 3.5% | 25% | 63% |
| h needed for 60% precision | | 7.3e-5 | 6.7e-4 | 3.3e-3 |

Even in the most favourable scenario, more than one flagged vehicle in three belongs to someone who
is simply away. The answer also depends on f, which nobody has measured. So Phase 1 bounds f, and
7 days of silence is published as a fact, never as a fault.

### 5.2 The evidence

| Evidence | What it shows | Needs | Published as |
|---|---|---|---|
| Open transport or credential incident covers the vehicle | the fault is upstream, not in the vehicle | nothing | `feed_interrupted` with the incident id |
| `STREAM_ENDED_MID_TRIP` | last record had speed above zero or ignition on, no ignition-off followed, and 24 hours have passed | explicit ignition-off records on this source | evidence code |
| `HEARTBEAT_OVERDUE` | at least 2 parked heartbeats arrived after the trip ended, then 3 intervals were missed, sooner after parking than this cohort's devices stop on their own | a parked heartbeat and its measured sleep onset (section 4.2) | evidence code |
| Data gap on return | after a silence of at least 1 hour and 3 times the source's normal cadence, the odometer is more than 2 km above its last value, and no buffered record fills the stretch within 24 hours of contact returning | an odometer read from the vehicle, on a pushed source that reports during trips | `data_loss_confirmed` plus `gap_distance_km` |
| Recent-pattern break | regular contact in the window, then silence (section 5.3) | 3 days of silence | ranking hint, never a claim |
| Declared interval exceeded | the customer said how often these vehicles report | customer configuration | `expectation_missed` |

- The two prior heartbeats in `HEARTBEAT_OVERDUE` prove there was coverage where the car is parked.
  Without them a basement car park and a dead device look the same, so the rule does not run.
- `STREAM_ENDED_MID_TRIP` waits 24 hours for tunnels and ferries. A car left in an underground car
  park for a holiday still fires it, so it stays supporting detail until section 5.4 promotes it.
- A data gap on return is the only cheap proof of loss, but it arrives late and a dead device never
  returns. So it confirms losses; it cannot be the only way to find them.
- Devices stop the parked heartbeat on purpose after some days parked or below a 12 V threshold. A
  stop after the cohort's measured sleep onset, or after falling voltage, is expected, not evidence.
- An episode that overlaps an incident has its evidence codes voided and stays out of the precision
  check and cohort baselines, or a feed outage would mark every car that was moving when it began.

### 5.3 The recent-pattern hint

The brief allows a limited window of history, and a vehicle's own recent regularity is the strongest
cheap signal for which silences deserve attention. Each vehicle source holds a 28-bit map, one bit
per day with contact. Bits fall off the end each day, so the window is enforced by the data
structure and nothing older than W can influence the result.

Let s = whole silent days, n = 28 - s (pre-gap days still in the map) and a = active days among n:

```text
q = (1 - a/n)^s         break = strong    if s >= 3 and q < 0.005
                        break = moderate  if s >= 3 and q < 0.05
                        break = none      otherwise; not computed once n < 14
```

| Vehicle | a of n | s | q | break |
|---|---|---|---|---|
| Weekday van after a bank-holiday weekend | 19 of 25 | 3 | 0.014 | moderate |
| The same van after 5 silent days | 17 of 23 | 5 | 0.0012 | strong |
| Car used every other day or so, silent a week | 8 of 21 | 7 | 0.035 | moderate |
| Occasionally used car, silent a week | 5 of 21 | 7 | 0.15 | none |

q is not a probability of a fault: silent days come in runs (weekends, holidays), and a regular
vehicle whose driver goes on holiday scores "strong" too. The hint ranks silences; it does not decide
them. Only the band is published. In the Phase 3 shadow run, if silences in the "strong" band do not
end in a data gap more often than others of the same length, the hint is removed.

### 5.4 Assessment and precedence

The first matching row wins.

| # | Condition | State | Assessment |
|---|---|---|---|
| A | The monitor itself did not look (loader lag, or a poller that did not run) | `NOT_EVALUATED` | none |
| B | An open transport or credential incident covers this source, and it has had no contact since the incident opened | `NO_CONTACT` | `feed_interrupted` |
| 1 | Access revoked, or repeated 401/403/404 for this vehicle only | `ACCESS_ENDED` | none |
| 2 | Enrolled 72 hours ago and never contacted | `AWAITING_FIRST_CONTACT` | none |
| 3 | No contact for 24 hours, and the customer marked the vehicle inactive or the provider reports sharing paused | `NO_CONTACT` | `known_cause` |
| 4 | Contact returned in the last 7 days with a data gap that no incident or access pause covers | `RECEIVING` or `QUIET` | `data_loss_confirmed` |
| 5 | An evidence code that has passed its precision check for this cohort | `NO_CONTACT` | `data_loss_likely` |
| 6 | Declared interval exceeded | `NO_CONTACT` | `expectation_missed` |
| 7 | Silent 7 days where no interval is declared; or silent 3 days with an evidence code | `NO_CONTACT` | `silence_unexplained` |
| 8 | Otherwise | `RECEIVING` (contact in the last 24 hours) or `QUIET` (longer) | none |

A vehicle with contact and an open value finding is `DEGRADED`. After W with no contact the row
keeps only "no contact for longer than the window".

**The precision check in row 5.** An evidence code starts as supporting detail under
`silence_unexplained`. It is promoted to `data_loss_likely` for a cohort only after at least 50
shadow-run episodes, of which at least 60% ended in a confirmed loss (a data gap on return or a
"device replaced" marking). Episodes still silent at the end of the window count as not confirmed,
so a code that mostly finds dead devices is promoted only where customers mark replacements.

### 5.5 Faults upstream of the vehicle

An incident is one object with a scope ("provider X, all vehicles"), not a write per vehicle.

| Detector | Opens when |
|---|---|
| Transport | a feed's error rate jumps, or contacts per poll attempted fall below half of both the preceding 30 minutes and the same time of day a week earlier, for two 5-minute buckets (an outage is a cliff; the nightly fall in driving takes hours) |
| Credential | more than 20% of the vehicles behind one customer credential return 401/403 together |
| Our own blindness | the loader is lagging, or a job has not succeeded on schedule |
| Cohort excess silence | more gaps in one cohort stay open than its last W days predict, and the customer's other cohorts do not show the same excess in the same block |

The last detector finds a fault that takes out part of a cohort, such as a firmware release that
bricks 3% of devices. Of 2,000 gaps that started in one 6-hour block, history for the same weekday
says 3% are still open after 72 hours: 60 expected, standard deviation about 10.8 (binomial 7.6,
variance doubled for assumed dispersion). A 3% loss leaves 58 more open, 5.4 standard deviations; a
threshold of 3.9 over 22,400 tests a week (200 assumed cohorts x 4 blocks x 4 ages x 7 days) gives
about one false incident a week. The incident covers only the gaps still open in that block and does
not trigger row B: about half are ordinary parking, so each vehicle keeps its own assessment.

## 6. No profiling and a limited window

**What the monitor may hold per vehicle:** facts about the data path (which signals arrive, at what
cadence, when the device last answered), the 28-day contact map, and a few last values needed by the
checks. **What it may not hold or publish:** positions, any model of where or when someone drives, a
per-vehicle fault probability, a predicted return date, or anything older than W.

The rules are enforced by tests, not by intent:

| Test | What it proves |
|---|---|
| Window independence | with cohort configuration held fixed, changing any vehicle record older than W changes no output; enrolment date and an ever-contacted flag are account facts, not history |
| Retention register | every per-vehicle column, queue and log has an expiry, or the build fails |
| Deletion canary | an hour after a synthetic vehicle's access is revoked, every store holds only its id, `ACCESS_ENDED` and the revocation time, for W; a restore from backup does not bring the rest back |
| Output allow-list | only the listed states, codes and fields leave the service, and `note` is one of a fixed list of sentences |
| Derivability | every published time, distance and evidence code can be recomputed from the records delivered to that customer |

Cohorts stay inside one customer unless the contract allows pooling. A pooled cohort publishes a
figure only with at least 20 vehicles from at least three customers, none supplying over half.

## 7. Architecture

There is no stream processor. Nothing here needs an answer in under five minutes, and silence
produces no event to react to, so it is a query over a last-contact table.

```text
 devices --push--> gateway ------+
                                 +--> Kafka --> Loader (1-minute batches)
 OEM clouds <--poll-- pollers ---+              | contact rule, value checks
                         |                      v
                  poller run log ---------> Postgres (primary + replica)
                         |                      ^
                         v                      |
                Incident detector       Evaluator (every 5 minutes)
                (transport, credential, | one pure function: classify(row, config, now)
                 excess silence)        | writes only when the result changes
                         |                      |
                         +----------+-----------+
                                    v
                 API: state, transitions, incidents, fleet summary
```

- **Assumed to exist.** The gateway, the pollers and Kafka. The monitor needs from them only a log
  of every poll attempt and its result. It adds about $1,150 a month at list prices: Postgres
  primary and replica $800, five small containers $300, an external checker $50.
- **Loader.** Commits Kafka offsets in the same Postgres transaction as the state it wrote, and only
  if the stored offset is the one it started from, so neither a restart nor two overlapping loaders
  can skip or double-count.
- **Evaluator.** `classify` is a pure function of the row, the configuration and the time, which
  makes every state reproducible and testable.
- **Self-monitoring.** Every job pages when it has not succeeded on schedule. A monitor that fails
  silently reports healthy vehicles as silent.
- **Recovery.** After a provider outage, pollers fetch only the latest snapshot and ramp up over 30
  minutes, so the recovery does not become a second incident.

## 8. Per-vehicle state

One row per vehicle source, under 512 bytes: 1.5M x 512 bytes = 0.77 GB in total.

| Field | Lifetime |
|---|---|
| Last contact (our clock and the source's clock) | W |
| 28-day contact map (4 bytes) | W by construction |
| How the last trip ended; parked heartbeats since | W |
| Last odometer value | W |
| Per signal group (never position): last value, last timestamp, distance since the value changed, two 7-day violation counters per check | 14 days |
| Episodes, open and closed (id, start, end, evidence codes, gap distance), and the state transitions the API serves, in a side table | W |

## 9. What the customer receives

```json
{
  "vehicle_source_id": "vs_8f3a2c",
  "state": "NO_CONTACT",
  "assessment": "silence_unexplained",
  "evidence": ["STREAM_ENDED_MID_TRIP"],
  "recent_pattern": {"break": "strong"},
  "no_contact_since": "2026-03-06T17:42:00Z",
  "evaluated_through": "2026-03-12T17:55:00Z",
  "incident_ids": [],
  "not_assessable": [{"rule": "HEARTBEAT_OVERDUE", "reason": "no_parked_heartbeat"}],
  "note": "Cause unknown. The stream stopped during a trip and the silence breaks the recent pattern."
}
```

- **No numeric confidence.** Customers read a percentage as "the chance the driver is away", which
  the monitor does not know.
- **Fleet summary.** Four counts that add up to the fleet: as expected (`RECEIVING` or `QUIET` with
  no assessment, `known_cause`); needs attention (`data_loss_confirmed`, `data_loss_likely`,
  `expectation_missed`, `DEGRADED`, `ACCESS_ENDED`, `AWAITING_FIRST_CONTACT`); cannot be verified
  (`silence_unexplained`, by length of silence); not assessed (`NOT_EVALUATED`, `feed_interrupted`).
- **Customer input.** The customer can declare an expected contact interval per fleet group and can
  mark a vehicle "inactive until" or "device replaced". The customer has the context the company
  lacks, and "device replaced" is the best fault label available.

## 10. Validation without ground truth

1. **Measure first.** Queries over the last W days of data bound f (gaps on return from below,
   silences still open from above) and give the usage-coupled share and each rule's healthy rate.
2. **A fixed rule to beat.** "No contact for 7 days" ships first. Every later mechanism must beat it
   on the same episodes or be removed.
3. **A fleet simulator with known causes**: parked, holiday, basement car park, device death,
   provider outage, clock reset, frozen provider cache. It is the only source of a true label for a
   device that dies on a parked car.
4. **Shadow runs.** Each rule runs unseen until its false-flag rate is measured.
5. **Labels from outcomes.** Data gaps on return and "device replaced" markings confirm losses.

## 11. Delivery order

| Phase | Weeks | Built | What it proves |
|---|---|---|---|
| 1 | 1 to 3 | Nightly SQL over the last W days of existing data, sent as a daily report to two customers: last contact, never-connected vehicles, out-of-range and sentinel values. All section 3 measurements and the capability table of section 4.2. | The product is useful before any new service exists, and every assumption gets a number. |
| 2 | 3 to 7 | Loader, contact rule, evaluator, transport and credential incidents, 7-day fact, return outcome, read API, "inactive" and "device replaced" marking, deletion, section 6 tests | The monitor tells its own blindness, a feed, a credential and a vehicle apart, and fault labels start to accumulate. |
| 3 | 7 to 11 | Per-record value checks, `DEGRADED`, cohort data incidents, declared intervals, stream-end code, recent-pattern hint in shadow | Value findings are correct on verifiable cases; the hint does or does not carry information. |
| 4 | shadow from 8; visible per cohort when its check passes, not before 12 | Cohort excess-silence test, heartbeat code, promotion to `data_loss_likely` | Which evidence codes are precise enough to claim a loss. |
| 5 | after one quarter | Webhooks, digest, committed freshness and detection targets | Alerts shorten data loss. |

## 12. Questions to ask the company

1. How long is the limited window, and may a vehicle's own contact history inside it be used?
2. What share of sources only report while driving, and which send a heartbeat while parked?
3. Which signals exist: explicit ignition-off, odometer, device heartbeat, battery voltage?
4. Is there a device-replacement or SIM-deactivation feed? It would label dead devices at scale.
5. Will customers declare expected contact intervals and mark vehicles inactive?
6. Who acts on an alert, and which costs them more: a false alarm or a missed fault?

## 13. Choices a reviewer may challenge

- **Using a vehicle's own 28-day contact history.** For a usage-coupled source this is a record of
  the days the vehicle was driven, and a strict reading calls that a profile. This design reads
  "limited window" as permission for a short, self-expiring memory, uses it only to rank, and offers
  to drop it. Without it, the fleet's 3,600 new 7-day silences a day are ordered only by length.
- **Publishing the distance driven during a data gap, and the mid-trip code.** Both describe a
  journey. Each is computed only from records delivered to that customer (the derivability test in
  section 6), so nothing new is disclosed, and the distance lets the customer correct mileage
  billing for the gap.
- **A fixed 7-day default.** It is arbitrary. It exists as a floor that needs no history, and a
  declared interval replaces it wherever the customer supplies one.
- **The pessimism rests on one assumed number.** If far fewer than 80% of sources are
  usage-coupled, the heartbeat rule covers most of the fleet and far more silences can be explained.
