# Build plan: fetch stage and detector

**Date**: 2026-11-15

**Covers**: stages `002-fetch` through `005-aggregate`

**Status**: awaiting approval

This document plans the build. It does not restate
`.specify/memory/constitution.md`, which governs. Where the two disagree, the
constitution wins or gets amended on purpose.

## Intent

The pipeline has been specified since 2026-09-08 and none of it is built. The
goal here is a measured answer to the study's question, with Michelle's time
spent on spec review and nothing else.

The work of building a fetch stage and calibrating a neural detector is above
the level of an undergraduate research assistant, so Alexa does not carry it.
She comes back once there is a per-note table to analyze, which is the stage
her 2011-2012 station comparison already prepared her for.

## Goals

1. A per-note detection table for NV.KEMF EHZ across the chosen seasons, with
   detection time, peak frequency, IPI, and detector confidence. Lands in
   `work/`.
2. A per-season table in `results/` giving peak frequency and peak IPI under
   the study's selection rules, directly comparable to the archive's.
3. A measured bias between the 2017 matched filter and Whale-VAD on identical
   audio. The constitution names this as part of the deliverable, not as a
   side check.
4. Michelle reads four specs. Agents do the rest.

## Non-goals

- The full sixteen-season KEMF record. Sparse well-separated seasons first,
  per the decision recorded in `notes/index.md`.
- Axial, in either era. See "Station" below.
- Recovering the 2006-2013 NeMO Axial audio from PMEL or NCEI.
- The five Cascadia Initiative stations. They were a 2011-2012 deployment and
  their 23.5 Hz anti-alias cutoff already excluded them from the 2017 paper's
  frequency analysis.
- Figures intended for the paper. The constitution's Figure standards section
  is empty and must be filled before the first one, not after.

## Anti-goals

Each of these would be a failure even if the pipeline ran clean.

- A published number that depends on an unpinned `torch.hub` checkpoint.
- A reported frequency trend that is really the detector's sensitivity varying
  with frequency across the seasons.
- A detection table in which a season with no calls cannot be told apart from
  a season that was never fetched. Constitution principle IV.
- Agents generating code against specs Michelle has not read.

## Constraints

- Michelle's available time is the binding constraint on everything below.
- Whale-VAD is GPL-3.0 and sits behind the optional `whalevad` extra, reached
  through the same detector interface as the Schall baseline. Nothing in
  `src/` may import it directly.
- Frame probabilities run about 18 GB per Nov-to-March season, so they are
  `work/` output and gitignored. Per-note tables are 5-10 MB per season and
  also go to `work/`, destined for Zenodo.
- `uv` only. Marimo notebooks are the pipeline. UTC throughout. Seasons run
  1 November to 31 March, labelled by the starting year.
- Any change of station or scope beyond NV.KEMF EHZ requires a constitution
  amendment, recorded in its Governance section.

## Decisions

### Detector: Whale-VAD, not a rebuild of the 2017 matched filter

Michelle's call, 2026-11-12. The original detector was MATLAB, she no longer
has the code, and a modern published detector is more broadly defensible than
a reimplementation of a method only she can vouch for. This confirms the
choice already recorded in `notes/index.md`.

The consequence is that detection changes and measurement does not. The
amplitude-weighted centroid and the IPI calculation are equations in the 2017
Methods, and `src/ooi_fin_whales/archive.py` already implements the selection
rules. Losing the MATLAB costs nothing here.

### Station: NV.KEMF EHZ, unchanged

Considered and rejected during this conversation: making Axial
(`OO.AXCC1 HDH`, on FDSN from 2014-08-01, 200 Hz, 45.9547N 130.0090W at
1527 m, about 600 m from the 2017 paper's Axial hydrophone) the primary
station because the OOI JupyterHub holds it and would carry the compute.

That argument loses to the one already recorded in `probes/04-kemf-continuity.md`.
KEMF has recorded continuously on the same channel and the same instrument
since 2010-09-30. Axial has a gap from 2013 to 2014 and a sensor change across
it. The validation design depends on the old-versus-new comparison being purely
a detector comparison on identical hardware, which only KEMF gives. Choosing
Axial would reintroduce the exact structural limitation that choosing KEMF
dissolved.

Two findings from this conversation are worth keeping even so. The modern
Axial hydrophone is on FDSN as `OO.AXCC1 HDH` and is a close physical match to
the paper's Axial instrument, so adding it later as an independent check costs
one parameter rather than a new stage. The 2006-2013 NeMO Axial audio is not
on FDSN: a box search around the caldera for that period returns only the
Cascadia Initiative OBSs and synthetics. That closes the `notes/index.md` open
question about whether the old Axial audio is reachable, at least through
FDSN.

### Seasons: four, well separated

`2011-2012`, `2016-2017`, `2021-2022`, `2025-2026`. The first is the
validation season: the archive holds 15,268 selected notes for it, peaking at
19.15 Hz and 28.25 s. The last is the most recent complete season. The spacing
is about five years.

This is my call and the easiest thing in the document to overrule. The
reasoning is effect size. If the published trends held, then across the
fourteen years from the 2011-2012 season to the 2025-2026 season, frequency
falls about 2.4 Hz and IPI rises about 7.6 s, against histogram bins of 0.1 Hz
and 0.5 s. Four points spread over that range establish a trend; sixteen
consecutive seasons measure its shape, which is a later question and a much
larger run.

The archive's KEMF 2012-2013 season is available as a second validation point
if the first disagrees and the cause is unclear.

### Acceptance standard: the season statistic, not the note list

Whale-VAD is not asked to reproduce the 2017 detections. The archive is the old
detector's output, not ground truth, and a detector tuned to match it would
inherit its biases.

What must hold is that the measured season statistic is invariant to which
detector found the notes. On KEMF 2011-2012, running Whale-VAD and then the
study's own measurement and selection path must return a peak within one
histogram bin of the archive: 19.15 Hz plus or minus 0.1 Hz, and 28.25 s plus
or minus 0.5 s.

Two supporting checks, neither optional:

- Note count of the same order. A detector finding ten times or a tenth as
  many notes as the archive's 15,268 has changed what is being measured, even
  if the peak happens to agree.
- Peak frequency against detector confidence, compared to the archive's own
  profile rather than to flat. Probe 07 already measured the archived SNR-bin
  profile at KEMF 2011-2012 and it slopes: 21.95, 19.25, 18.85, 19.15 and
  18.65 Hz across the five SNR bins. Sloped is the expected result and flat
  would be the anomaly, so "is it flat" is the wrong question. Bin the new
  detections by confidence, extract the peak per bin, and report the two
  profiles side by side. This is a diagnostic that must be reported, not a
  gate. The gate is the season peak above.

### The selection columns are measured, not inferred from the detector

`archive.select_notes` needs four columns a frame-probability detector does not
produce: `isseq`, `seqnum`, `snr` and per-note `ipi`. Without them the
`SNR > 5 dB` and `sequence length > 10 notes` cuts cannot be applied, and the
constitution requires those cuts before any peak extraction.

All four are properties of the audio and the detection times, not of the
detector, so all four are computed in stage 004 from detection times plus the
waveform:

- `ipi`, `isseq` and `seqnum` follow from successive detection times under the
  archived recipe. This is already testable without any detector, because the
  constitution requires that IPI computed by this code from archived `dettime`
  matches the archive's own `ipi` column. The same test extends to `seqnum`.
- `snr` is measured directly: peak level in the 14-35 Hz band against the
  noise floor at the 90th percentile, the 2017 definition, evaluated at each
  detection time. It is not mapped from detector confidence.

This is the largest scope item in the document. It means stage 004 contains a
noise-floor estimator, not just two equations. The alternative, dropping the
SNR and sequence-length cuts and restating the acceptance target, is cheaper
and would break comparability with every published number. My call.

### The detection threshold is fixed before the gate runs, never tuned against it

Both supporting checks move with the Whale-VAD probability threshold, so
choosing it by what makes KEMF 2011-2012 agree is the circularity this design
exists to avoid.

The threshold is the upstream default, recorded in the stage 003 spec before
the gate run. If the gate fails at that threshold, the response is a
recalibration carried out in the open and reported as part of the measured
detector bias, not a silent adjustment. My call.

### Detection timestamps are aligned to the archive's convention, and the offset is measured

The centroid is amplitude-weighted over plus or minus 0.5 s around the
detection time, so a systematic offset between Whale-VAD's timestamp and the
2017 matched filter's `dettime` shifts both frequency and IPI. Whale-VAD emits
50 frames per second, and an onset or an argmax over a run of frames can sit a
sizeable fraction of a second from a matched-filter peak.

Stage 004's archive-only validation cannot catch this, because no detector is
involved in it. So the gate run adds an explicit measurement: match new
detections to archived `dettime` within a window, report the median offset and
its spread, and state the convention adopted. My call.

### Everything is resampled to one rate before detection

KEMF records at 100 Hz before 2013-03-01 and 200 Hz after. The only validation
season available is in the 100 Hz era, while three of the four target seasons
are in the 200 Hz era. If detector sensitivity differs between the two epochs,
that difference is indistinguishable from trend, which is anti-goal 2.

Resampling every season to a single common rate before detection removes the
variable rather than arguing about it. Whale-VAD was trained at 250 Hz, so
every season is resampled regardless and the only question is to what. The
instrument response difference between the two sampling epochs is already
measured at 0.004 dB across the analysis band, so nothing else distinguishes
them. The rate is chosen once and recorded in the stage 003 spec. My call.

The archive's KEMF 2012-2013 season straddles the rate change on 2013-03-01
and is available as a second validation point if this reasoning needs testing
rather than asserting.

### Pin the Whale-VAD checkpoint without committing it

The constitution names this as an open defect and `notes/index.md` calls it the
one remaining thing that would silently make the detection results
unreproducible.

I proposed committing the 4 MB file. That collides with the standing decision
that keeps GPL-3.0 out of this MIT repository and out of the default
environment, so the weights are not committed. Instead they are mirrored to
Zenodo for a citable DOI and their sha256 recorded in a
`kind: external-archive` manifest, which is exactly what was done for
`fin-call-patterns` on 2026-08-30. The download is verified against that hash
before use.

One discrepancy has to be settled in the same change. `pyproject.toml` declares
the extra as the PyPI package `whalevad>=0.1.6`, while the constitution and
`notes/index.md` describe a `torch.hub` pull, so it is currently undecided
which artifact the hash covers. The PyPI package is what the environment
actually installs, so that is the artifact: pin it to an exact version rather
than a floor, and hash the checkpoint separately since the package does not
carry it.

The same validation run resolves the undocumented seven-class label order, by
correlating each output channel against the archived KEMF detection times.

### Michelle reviews specs, not implementation

This project currently carries the default review pause, which stops an agent
after every significant file. At four stages that is more of her attention than
she has.

The relaxed form adopted on `pacific-indices` on 2026-09-20 applies here: she
reviews every spec and no implementation, and the implementer stops and
surfaces rather than deciding on a fixed checkable list. An unspecified
parameter value, a number contradicting the constitution, unaccounted row loss,
a new input defect, anything needing a constitution amendment, a real choice
between defensible scientific options, or any change outside the stage's
declared outputs.

The trade is real: reviewing fewer files means reviewing specs harder, because
a weak acceptance check now gets implemented faithfully instead of being caught
when she reads the code. Adopting this requires an edit to the project's
`CLAUDE.md`, which is hers to approve.

## Build order

1. `002-fetch`, already drafted, for KEMF 2011-2012 only. This is the shortest
   path to the alignment check that stage exists for: archived `dettime` values
   must land on visible spectrogram energy.
2. `003-detect`, the detector interface plus the Schall DSP baseline, then
   Whale-VAD behind the same interface. The Schall baseline is there so that
   something works before anything neural does, and to prove the interface
   admits two detectors. It is not required to clear the stage 4 gate, and the
   measured bias deliverable is 2017-versus-Whale-VAD only.
3. `004-measure`, the centroid and IPI calculation, validated first against
   archived detection times with no detector involved. The constitution already
   requires that IPI computed by this code from archived `dettime` matches the
   archive's own `ipi` column, which tests the measurement path on its own.
4. The acceptance standard above, run on KEMF 2011-2012.
5. Only then the remaining three seasons, and `005-aggregate`.

Stage 4 is a gate. If the season statistic does not reproduce, the three
remaining seasons do not run.

## Left to the builder

- Chunk length for retrieval, marked `[NEEDS CLARIFICATION]` in
  `specs/002-fetch/spec.md`.
- The actual gap structure at KEMF across the target seasons. Unmeasured, and
  measuring it is part of stage 002.
- The single resample rate, now that resampling itself is decided.
- The matching window for the timestamp offset measurement.
- Mutation harness per stage, per the global testing protocol.

## Open, needs Michelle

- Approve this document.
- Approve the `CLAUDE.md` change relaxing review pauses.
- Confirm or change the four seasons.
