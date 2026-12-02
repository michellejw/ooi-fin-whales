---
title: "Step 1. One hour of fin whales"
subtitle: "Fin whale song project, the first of about eleven short steps"
date: "2 December 2026"
geometry: margin=1in
fontsize: 11pt
mainfont: "Helvetica Neue"
---

## Where this came from

A hydrophone sitting on the seafloor at Axial Seamount, about 300 miles off the
Oregon coast, 1,550 meters down. It recorded continuously from 2006 to 2013. The
file you have covers one hour of it: 11 December 2008, starting at 8pm UTC.

Fin whales are the second largest animal that has ever lived. The males sing
through the winter in the North Pacific. One note of that song is a short pulse
centered near 20 Hz, about a second long, and low enough that you would not hear
it if you were floating right next to the animal. A computer program went
through the whole recording and wrote down every moment it thought it heard one.
Each row in your file is one of those moments.

## What a row is

| Column | What it holds |
|---|---|
| `n` | A row number, 1 to 106. Nothing more. |
| `time_utc` | When the note arrived at the hydrophone, in UTC. |
| `seconds_from_first` | The same instant, counted in seconds from row 1. Easier to do arithmetic with. |
| `frequency_hz` | The pitch of that note, in hertz. |
| `snr_db` | How far the note stood above the background noise, in decibels. Bigger is clearer. |

## What I would like you to do

Four things, in order. Give it an hour or two. Pencil and paper is fine, Excel is
fine, Python is fine if you feel like trying.

**1. Look before you calculate.** Read down the time column without working
anything out. Then write me four or five sentences on what you think was
happening in the water during that hour.

**2. Find the gaps.** Work out how long passed between each note and the one
before it. The first twenty is plenty. In Excel that is one subtraction. Put
them in a column next to the times.

**3. Write down what you notice.** Look at your column of gaps and list
everything that catches your eye. Numbers that keep coming back, numbers that do
not fit, anything at all.

**4. Plot it (or draw it).** A horizontal line for the hour, a tick mark for each note. Excel,
Python or a sheet of graph paper, whichever gets you there fastest. You are
looking for patterns, and for anything that sits outside them. Then add whatever
the picture shows you that the numbers did not.

## What to bring

The paragraph from 1, the gaps from 2, the list from 3, the plot from 4.
Handwritten is fine. A photo of the page is fine.

## Two things worth saying

A wrong guess written down is worth more to me than a blank page. I want to see
how you are thinking, and I cannot see that if you only write down what you are
already sure of.

If you get stuck on the mechanics, opening the file or getting the formula
right, ask me and I will unstick you in two minutes. If you get stuck on what
the numbers mean, stay stuck a while first. That part is the actual work.

## Where this goes

Once you can read an hour, we look at a day. Then a season. Then ten years and
nine recorders strung down the coast from Canada to California. The question
waiting at the end of that is one nobody has answered yet.
