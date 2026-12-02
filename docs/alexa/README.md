# Alexa's project: when does the singing peak, and where does it peak first?

A standalone undergraduate project running alongside the main detector work and
independent of it. It uses only the archived 2017 per-note detections already in
`data/fin-call-patterns/`, so it needs no new data and neither side blocks the
other. Aimed at a conference abstract in Alexa's name.

Agreed with Michelle 2026-12-02.

## The question

In 2011-2012 nine instruments were recording at once between 40N and 48N. Fin
whales sing right through the Northeast Pacific winter, but the chorus does not
have to peak at the same time everywhere. Does the peak move with latitude, and
does its date move across the decade of Axial and KENE records?

Timing is the one measurement in this archive that survives every instrument
difference in it, which is why this question can legitimately use the five
Cascadia stations the 2017 paper had to exclude from frequency analysis for
their 50 Hz sampling.

## Pacing

Alexa is a second-year undergraduate with no programming training, carrying a
full course load and a part-time job. Steps are sized for one sitting each with
weeks between them, and every step ends in something she brings to a meeting.
The early steps deliberately contain almost no code: understanding what a row
means comes before producing figures from thousands of them.

She finds the results herself. Nobody hands her an answer she could have
reached.

## The steps

**Part 1. What is a row?**

1. One hour of whale. One hour of Axial detections as a CSV. Read it, find the
   gaps between notes, write down what she notices, draw it. `step-01/`
2. Folded into step 1 as its fourth task.

**Part 2. What does a season look like?**

3. The same IPI histogram three times: Axial 2008-2009, KEMF 2011-2012, KENE
   2004-2005. They peak at 27, 14.5 and 25 s. Why would sites differ?
4. Read the 2017 paper, Methods and Figure 7 only. Bring three sentences on what
   it measured and one thing she could not follow.
5. One season day by day. Daily counts for Axial 2008-2009. Does the season
   switch off or fade?

**Part 3. The question**

6. Define "peak" before looking. Three candidate definitions written down, two
   implemented. Fixing the rule before seeing 23 answers is the same discipline
   the main build plan uses for its detection threshold.
7. All 23 files in one loop. The first genuinely hard programming step.
8. When was the recorder even on? Recording windows beside peak dates. This is
   where the five Cascadia stations reveal that they appear to start singing the
   day they were switched on. Do not warn her.
9. Peak against latitude. The poster figure.

**Part 4. Is it real, and telling people**

10. How sure is a peak date? Resample, put error bars on it.
11. Draft the abstract.

## Working arrangements

- One loader function is supplied so file format never blocks her. Everything
  above it she writes.
- Marimo, following the repo convention. Its lack of stale state removes a whole
  category of beginner confusion.
- One long-lived branch of her own, commits whenever, no pull request until the
  end. Git is worth teaching, but not on top of everything else at once.

## Known traps, for whoever supervises

- `seqnum` does not mark a continuous song. Sequence 852 of AX_2008_2009 holds
  1,624 notes spread over hours with 300 s gaps inside it.
- Detection-only data cannot distinguish silence from a recorder being off. Both
  are zero rows. This is the lesson of step 8.
- Summer is not silent. July-August runs at 20-32% of peak at Axial and KENE and
  4% at COLZA, so "season start" needs a threshold, not an onset.
