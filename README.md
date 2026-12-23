# Project R

## What it is

Project R tests whether features of human thinking can help a computer search find more
original ideas. It compares that search against standard methods, on problems where every
answer can be checked automatically.

## Why I built it

When I needed help with a problem that had no obvious answer, AI gave me ideas anyone could
have found. I wanted to know what human thinking does differently, and whether any of it can
be built into a machine and measured.

## How I test it

The program solves small puzzles. Every answer is checked automatically, so correct is not a
matter of opinion, and the score is how many distinct correct solutions it finds within a
fixed budget. I compare against standard methods over ten random seeds, with confidence
intervals. The set includes puzzles written after tuning finished, so the settings were never
adjusted to suit them.

## Main result

On twelve unseen puzzles, my approach found 38% more correct solutions than the best standard
method: 4,916 against 3,568.

## Limits

The puzzles are small, and the approach is untested on other kinds of ideas, so I cannot say
whether the result carries over. One part of my approach was matched by a standard technique
that already exists, so that part is not why it wins.

## Built with

Python and NumPy.

---

The code is private while I keep working on it. Happy to talk through it in an interview.
