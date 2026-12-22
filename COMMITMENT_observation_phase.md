# Sherlock Finance — Observation Phase Commitment

Published before the first observation session. This file is committed by SHA-256 and timestamped with OpenTimestamps.

## 1. Phase

- First session: Monday, January 4, 2027.
- Duration: 60 trading sessions (NYSE calendar), ending Wednesday, March 31, 2027.
- Market holidays inside the window (no session): January 18, February 15, March 26, 2027.
- Directional accuracy is counted on day-over-day transitions, starting with the transition from January 4 to January 5 (59 transitions per equity).

## 2. Observation set

- All 99 equities of the calibration baseline published on December 21, 2026 (`baseline_2026-12-21.csv`, SHA-256 `e0d2a48a79240a3c207e0ad1f0d532bd174750852509a846c36b3c538ad1087b`).

## 3. Frozen configuration

- SHA-256 of the frozen configuration file: `453c100e1940c1e22b6cb6db0d6fe7784023472c655cc03f950691fd66666c0e` (file `sherlock_config_frozen_2027-01-04.txt`, kept private)
- The configuration fixes, for every equity, the selection of ordered islands and, where applicable, a scale factor applied to the final readout (two equities).
- No re-selection, re-scaling or re-calibration is allowed during the phase. Any change ends the phase and restarts the count. Any revision of the configuration takes place only after the end of the phase.
- The configuration itself is not disclosed.

## 4. Daily procedure

- Readouts for all 99 equities are generated at 10:05 a.m. ET.
- The daily readout file is committed by SHA-256 and timestamped by 10:15 a.m. ET, before the close.
- After the close, the realized closing prices are appended to the ledger.

## 5. Published cards

- On every Tuesday and Thursday of the phase, the readouts of three equities are published by 10:15 a.m. ET, with a public timestamp.
- The three equities are chosen by the following rule, fixed here. Eligible equities are those with MAPE below 1.99% and directional accuracy above 75% in the calibration baseline of December 21, 2026. Each card shows the next three eligible equities in alphabetical order, cycling through the list. The rule does not depend on any realized value of the observation phase.
- The published readouts are a sample of the record. The evaluation uses all 99 equities in every session.

## 6. Input validation

- Before each readout is recorded, the captured inputs are checked against an independent second source: Google Finance, with a tolerance of 0.25% on the session open price. The primary data source is the Alpaca API.
- A session whose inputs fail the check is declared void before the close and recorded as void in the ledger. No session is excluded after the close on the basis of its result.

## 7. Evaluation

- Metrics: MAPE and directional accuracy, as defined in the README of this repository.
- Reference readouts under the same definitions: the session open price, the previous close, and the market price at 10:05 a.m. ET.
- Pre-specified criteria, computed on all 99 equities: cumulative mean MAPE below 2%; directional accuracy above 70%; directional accuracy above the open-price reference; directional accuracy above the 10:05 a.m. ET price reference.

## 8. Independent verification

Section 26.5, item 5, of the working paper (v1.0) provides for an independent auditor. No independent auditor is appointed for this observation phase. The integrity of the record rests on the SHA-256 commitment of the frozen configuration file, the daily SHA-256 commitment of the readouts before 10:15 a.m. ET, and OpenTimestamps proofs for each. This deviation from the paper is declared here, before the first observation session, and will be reported in the next version of the paper.

## 9. Deviations from the working paper (v1.0)

Declared before the first session:

- Duration is fixed at 60 sessions (the paper describes 30 sessions, extendable to 60).
- The observation set is the full universe of 99 equities.
- No independent auditor (Section 8 above).
