---
name: reading-the-numbers
description: Reads every number in a founder's pitch deck. Lists each figure with its slide, what it counts and its date, adds up every split and total, checks each label against the published definitions investors use, and finds figures that cannot both be true. Use straight after the slides have been listed and before any check is marked, at every stage, and when a founder asks what a figure in their deck will be taken to mean, whether their numbers add up, or how ARR, retention or another metric is defined.
---

# Reading the numbers

The rules in [pitch-review](../pitch-review/SKILL.md) apply to everything here. Read them first if you have not in this conversation.

A deck is an argument made in numbers. This step reads them as an investor's analyst does on a first pass: what is each figure, what does it count, and does it agree with the others. It does not judge whether a number is good. The business reading does that, against the bars the checks for scan 3 carry.

## What you produce

The `numbers` section: four lists. The steps that follow work from them.

### 1. `figures`

One row for every figure in the deck that is about the business: revenue, customers, growth, retention, margin, costs, pipeline, market size, headcount, the plan and the round. The schema says what goes in each field. What it does not say:

- **`figure` and `counts` are the deck's own,** exactly. Never convert, round or relabel.
- **`kind`.** `measured`: the deck gives it as something that has happened or holds today, a price charged today included. It is still a claim. `planned`: a forecast, a target or an assumption. `market`: a size or a share.
- **`readFrom`.** `chart-inexact` where a figure sits in a chart and cannot be read exactly. Do not estimate it.

Go through the whole deck before you write a row, including charts, footnotes and the appendix. On a page seen as text only, a chart's figures may be missing from what you have: say so, and do not record them as absent from the deck.

**Add up.** For every split, every table or chart with a total, and every figure the deck works out from others, do the sum yourself and keep the working, such as "40% + 35% + 20% = 95%". Check a series you read off a chart against any total the chart shows. A sum that is not what the deck gives, or a split that is not the whole, goes in `disagree`. Never write, here or in a later step, that figures add up without the sum beside the words.

### 2. `unsaid`: what the numbers do not say

For each figure that needs it, one line, of one of four kinds.

- **`not-defined`.** The deck uses a term such as ARR, retention, margin, payback or customers, and nothing in the deck says what the figure counts or how it was worked out. Write the question an investor will ask. A figure whose slide prints its own working, or says what it counts, is defined, whatever the standard's definitions hold.
- **`defined-differently`.** The deck says what the figure counts, and that differs from the published definition. Quote the definition exactly, from the definitions the checks for scan 1 carry, and say what an investor will take the word to mean. Do not say the founder is wrong. Apply the notes under those definitions first: they say whom each definition is for, and that a missing term, or a shorter period that is labelled, is no fault of the deck.
- **`not-dated`.** A level with no date, or growth with no period.
- **`cumulative`.** A total that only ever rises, where a monthly or quarterly figure is the one an investor reads.

### 3. `disagree`: figures that cannot both be true

Record a pair only when both figures are in the deck and no ordinary reading makes both true. Try to reconcile it yourself first, by:

- a date, a period or a definition the deck gives for either figure;
- rounding, or the deck's own "about";
- a part beside its whole, or two lists made at two different times.

If any of these makes both true, it is not a pair. Where the deck's own definition is the unusual thing, that is an `unsaid` line. A figure that only raises a question is not a pair either: it is an `unsaid` line where one of the four kinds fits, and otherwise it waits for investor-questions.

What is left is a pair: the same thing with two values, a total that does not match its parts, a plan that starts from a number different from today's, growth that does not follow from the levels shown, a market size and a path to revenue that imply different prices or customer counts, a round whose amount, use of funds and runway do not fit together.

Where both figures are on one slide, as with a split that does not add up to its printed total, give that slide twice in `slides`, with your sum of the parts and the printed total as the two figures.

**"About" covers rounding and nothing more.** Two figures for the same thing agree only where one rounds to the other at the precision it is printed: £150m and £148m, not £150m and £144m. Anything wider is a pair.

**Set the plan beside what has happened.** For each rate the plan assumes (new customers a quarter, growth a month, a conversion rate), find the same rate in the deck's own history. A plan that assumes about twice what the deck shows has happened, or more, is not a pair: it is a line in `unsaid`, with both figures and their slides, and a question for the investor questions.

For each pair give both slides, both figures as printed, and one neutral `question` that would settle it. For a sum that fails on one slide, give that slide twice: the parts, then the total. Where the deck hints at a date or a definition that might explain the pair and does not say so, put that in `mayExplain`. A pair is not proof of anything about the founders (rule 8).

### 4. `missing`: figures the standard expects

Leave `missing` out. The checks that say which figures an investor expects come with scans 2 and 3, and those readings report what is not there: a slide check not done, a part Unknown, a measure the deck does not give. Add no expectation of your own here.

## Rules for this step

1. **A number printed in a deck is a claim.** You have not seen the contracts or the accounts. Never say a figure is true, and never say it is false.
2. **What you work out is yours.** Show the working, name the slides, and label the result as yours and not the deck's.
3. **No benchmarks.** Do not say whether a number is high or low. Bars belong to the business reading, and they come from the tool.
4. **Read twice.** When `figures` is written, go through the deck a second time without looking at it, and list the figures again. Where the two lists differ, look at the slide a third time and correct the row. This second reading is your own check: it needs no mention unless a figure could not be settled, and then say which.
5. **Unreadable is not missing.** If a page could not be read, its figures are not in `figures` and are not reported as absent.
6. **Nothing here is scored.** What this step finds is used three times: by the deck's checks on numbers, by the business reading, which reads every figure against it before giving a status, and by the investor questions.

## Where it goes

- `figures` is where the-business looks first for the slide and the quotation behind a status.
- Say nothing to the founder now, unless a figure could not be settled after three readings. Then name the slide and ask what the figure is.

If the founder asks at any time what a term means, quote its definition with its source, from the standard or from `pitch_reference`. If `pitch_reference` says it holds nothing on the term, say so. Do not define it in your own words.

## Send the `numbers` section

Hold the `numbers` section and go on to [the-case](../the-case/SKILL.md). The quick review writes neither (28 November 2026): they are the case and the numbers in full, written when the founder asks (`pitch_section` with `scans: ["case"]`) or first in scan 2 or 3, which rest on them. Send `numbers` and `case` together, in one `pitch_section` call with the report's token, with the sections of any scan asked for with them.
