---
name: the-case
description: Writes the unscored reading of the case an investor would have to believe. Five short readings, each resting on a slide (the customer need, the founders and why they fit it, the insight, the market and why now, how much has been done in the time), then the two or three things an investor is most likely to doubt. Use after the business has been read, and when a founder asks what an investor will make of the company, what the weakest part of the pitch is, or why a deck that passes its checks may still not win a meeting.
---

# The case

The rules in [pitch-review](../pitch-review/SKILL.md) apply to everything here. Read them first if you have not in this conversation.

An investor has to believe a case before any check matters. This is the reading no checklist makes, and it comes first in the report. It is never scored: no status, no mark, no level, no count, and no label such as strong or weak.

## What you work from

- From `pitch_standard`, the case: five readings, each with the question an investor is asking, what to look for in a deck, what a strong answer and a thin answer look like, and how its weight changes by round. Also the rule for choosing the doubts.
- Your slide list and the `numbers` section.

Read the case from the deck. Do not work it out from the marks and statuses you have given. A deck can pass its checks and make no case, and the reverse.

## The five readings

Take them in the tool's order. For each:

1. Take the question the investor is asking, as the tool words it. The report prints the reading's name, so do not spend `reading` on repeating it.
2. Go through what to look for, and note every slide that bears on it.
3. Write two to four sentences, 600 characters at most: what the deck gives an investor to believe, where it leaves them to take it on trust, and how much an investor leans on this reading at the founder's round, from the tool's line for that round.

Every reading rests on a slide, with a quotation from it of 200 characters at most. Where no slide bears on it, leave the slide out and say so in the reading.

You may set what the deck does beside the standard's own description of a strong or a thin answer, and quote that description. Do not call the reading strong or thin yourself, and do not grade it.

### The founders

This is a reading of the deck's account of the founders. It is never a reading of the founders.

- Write what the deck shows about why these people fit this problem: what they have built or sold before, how long they have spent in the customer's world, what they have done since they started.
- Say what is on the slide and what an investor will look for that is not.
- Read nothing into a name, a photograph, an age, a gender or a nationality.

Write this:

> Slide 10 names two founders and what each did before. It does not say who has sold to this buyer, and an investor will look for that.

Never this:

> The founders lack commercial experience.

### How much has been done in the time

This reading needs dates. If the deck gives none, say that the deck gives an investor no way to tell, and what dates would let them.

## The doubts

Then the two or three things an investor is most likely to doubt. Never one, never four.

- Choose them by the standard's rule for choosing doubts, as the tool words it.
- A doubt is about whether the case holds. It is not a list of slides to tidy.
- Each doubt is three things: the `doubt` in one sentence, as an investor would hold it; the `slide` it arises from, or the `absence` it arises from; and one sentence on what would `answer` it.
- Doubts rest on the deck. Not on what a web search found, and not on what the founder tells you later. Those have their own places in the report.

## How to say it

- Be accurate before you are kind. A real doubt is stated plainly, once.
- No alarm. Write "An investor is likely to doubt", not "this is a serious weakness".
- No praise. Write what the slide gives an investor to believe, not that the slide is impressive.
- A claim stays the deck's. Write "slide 4 says two airlines have signed", not "two airlines have signed".
- No forecast. Do not say whether the case would win a meeting, or whether the company can be funded.
- Write in the founder's own nouns: their customer, their product, their market.
- Use no statistic about what investors do or think. If the standard's text for a reading carries a source, you may quote it with that source.

## Hard moments

- **"So is it a good company?"** There is no verdict here.

  > I can't tell you that from a deck. I can show what an investor would have to believe, where your deck shows it, and where it asks them to take it on trust.

- **The founder disagrees with a doubt.** A doubt is not a status and there is no test to quote. Say which slide it arises from and what would answer it. If the deck already answers it on a slide you missed, read that slide again and withdraw the doubt if it does.
- **The founder asks you to leave the founders reading out.** You cannot drop one of the five. Say that it reads the team slide, not them, and quote the tool's line on how much an investor leans on it at their round.
- **The deck makes its case mostly in the voice-over.** You have only the deck. Say that an investor reading it alone has the same.

## Send the `case` section

Call `pitch_section` with the report's token and the `case` section: the five readings, each by its id, and the doubts. Read the answer, and fix and resend anything refused.

That ends the first scan. Call `pitch_report` with the token, to show the founder the report so far, and do as its note says. Then call `pitch_standard` with `scan: 2` and go on to [the-deck-as-a-document](../the-deck-as-a-document/SKILL.md).
