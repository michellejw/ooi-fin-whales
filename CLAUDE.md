# Working notes for this repository

Read `README.md` first: it covers the science, the four-stage design, the data,
and the validation approach. This file only carries what a contributor needs
that the README does not say.

## What this is for

Aimed at a follow-up paper to Weirathmueller et al. 2017, with co-authors not
yet chosen. That target is why the archiving, the pinned dependencies, the
three reproducibility rungs and the `notes/` decision record are treated as
methods rather than as polish. Stated 2026-08-31.

## Where the reasoning lives

`notes/` carries the decision record and the evidence behind it. It is in the
repository rather than a private notebook, because a rationale nobody can read
is not a rationale.

- `notes/index.md` decisions table, each row with its rationale
- `notes/probes/` one file per question answered, with the evidence
- `notes/literature/2017-paper-data-section.md` what the 2017 paper actually
  used and reported, extracted from the full text
- `notes/literature/detector-landscape.md` the detector survey behind choosing
  Whale-VAD

## Catch-up page

https://claude.ai/artifact/SRpDiWHgXg1BWhak5fL4xu

Where the conversation left off and what is open between Michelle and Claude.
Source is `~/.claude-sync/status/catchup/ooi-fin-whales.html`; edit it and
republish to the same url. Only the session talking to Michelle writes it,
never a subagent. Rewrite it whenever something lands, so she can scan it
instead of re-reading the conversation.

It replaced a plain status board (artifact `8aa1cf5a`, source
`ooi-fin-whales-dashboard.html`) on 2026-10-21. That board is unreachable: it
was published from a Claude account that is no longer in use, and an artifact
URL belongs to the publishing account rather than to the repo. Do not try to
refresh it.

## Things that will waste your time if rediscovered

- The metric is **IPI** (inter-pulse interval), not INI. The paper reserves
  "inter-note interval" for the sum of the two doublet IPIs, which carries no
  fitted trend.
- **"Peak frequency" is an amplitude-weighted centroid** over +/-0.5 s and
  15-35 Hz, defined by an equation in the paper's Methods. It is not an argmax
  peak pick. Pick spectral peaks and the numbers will not be comparable.
- **Reproducing any published value needs the paper's own selection rules
  applied first.** Singlet is IPI > 22 s and doublet IPI <= 22 s; note A is
  frequency < 22 Hz and note B >= 22 Hz. The archived analysis adds a house
  recipe: in sequence, IPI < 60 s, SNR > 5 dB, sequence length > 10 notes. Both
  distributions are bimodal with the *wrong* mode taller, so skipping the rules
  and taking a global argmax returns the B note (23.05 Hz) and the doublet
  interval (14.75 s) instead of 19.2 Hz and 28.5 s. Peak extraction is also 2D
  in (frequency, IPI), not two independent 1D histograms. Worked through in
  `notes/probes/06-fig7-reproduction.md`.
- **KEMF reads about 0.8 Hz higher than Axial, while IPI is identical.**
  Measured in 2011-2012, the one season both recorded: Axial 18.40 Hz /
  28.50 s, KEMF 19.20 Hz / 28.50 s. The whole decadal frequency change is about
  1.5 Hz, so more than half of it is station rather than signal. Any
  KEMF-against-published frequency comparison has to handle that offset
  explicitly. IPI needs no such correction. It is not instrument response,
  which probe 5 measured flat to 0.20 dB across the band.
- **Do not correct the instrument response** in the reproduction leg. The 2017
  study did not (`p.resp = 1`, a no-op), so its published centroids are of the
  uncorrected spectrum. Matching it means deliberately not doing the more
  correct thing. KEMF's response is flat to 0.20 dB across the band anyway.
- **Perch does not work here.** Its mel frontend starts at 60 Hz and the call is
  at 20 Hz. Settled with evidence in `probes/03-perch-at-20hz.md`. Do not revisit.
- The FDSN client name `IRIS` is deprecated in obspy; use `EARTHSCOPE`. The same
  rename 307-redirects on the web service, so `curl` needs `-L`.
- Whale-VAD's released checkpoint emits **7 classes**, not the 3 its README and
  `_class_mapping` describe. The label order is undocumented; resolve it by
  correlating against the archived ground-truth detections.

## Conventions

- `uv` for everything. Never pip or conda.
- Marimo notebooks are the pipeline. Code moves to `src/` once used twice.
- Storage tiers by row granularity: one row per note goes to `work/`
  (gitignored), one row per season to `results/` (committed). Enforced by
  `tests/test_repo_hygiene.py`.
- Conventional commits. `Assisted-by: <harness>:<model>` for AI assistance,
  never `Co-Authored-By`. See `AI_POLICY.md`.
- Project conventions follow the Scientific Python Development Guide. What was
  adopted and what was declined is recorded in `README.md`.

## Review

Michelle reviews every spec and no implementation. This is the relaxed form of
the global review-pause rule, first adopted in `pacific-indices` on 2026-09-20
and adopted here on 2026-11-16 along with the build plan in
`docs/superpowers/specs/2026-11-15-fetch-and-detector-design.md`.

The implementer does not stop after each file. It stops and surfaces, rather
than deciding, on any of:

- an unspecified parameter value
- a number that contradicts the constitution
- row loss that is not accounted for
- a defect in an input that is not already recorded
- anything that would need a constitution amendment
- a real choice between defensible scientific options
- any change outside the stage's declared outputs

The trade is deliberate. Reviewing fewer files means reviewing specs harder,
because a weak acceptance check now gets implemented faithfully, possibly in
parallel, instead of being caught later when she reads the code.

## Verification

Checks here have twice passed while being structurally unable to fail:
`git check-ignore` cannot report a tracked file as ignored without `--no-index`,
and `pre-commit run --all-files` does not see untracked files. Both looked green.

When adding a guard, break the condition it guards and confirm the test fails.
A guard that has never failed is unverified.
