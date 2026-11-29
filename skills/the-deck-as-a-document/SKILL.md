---
name: the-deck-as-a-document
description: Marks the deck as a document, apart from the business it describes. For each check of the standard's deck template for the founder's round it marks what investors read there (done, partly, not done or could not see), wherever in the deck the content sits, and each common mistake (present or not), then marks the checks on the deck as a whole, on its story, proof, design, numbers and length. Use after the slides and the figures have been listed, and when a founder asks how a slide reads, which slides are missing, whether the deck is too long, or whether it can be read on a phone.
---

# The deck as a document

The rules in [pitch-review](../pitch-review/SKILL.md) apply to everything here. Read them first if you have not in this conversation.

This reading asks one question: is the document doing its job? It does not ask whether the business is good. A slide can do its job with a modest number on it, and fail to with a strong one. Keep the two apart: the business is read in the next step.

## What you work from

- Your slide list and the `numbers` section.
- From the checks for scan 2 (`pitch_section` with `scans: [2]`): the deck template for this round, and the checks on the deck as a whole. Each template slide has a title, the job it does, its checks (what investors read there) and its mistakes. Every check carries its own written test for each mark.
- For a company with a university link, the `university.deck` checks the standard adds. They go in `whole` with the whole-deck checks, and are marked as slide checks are.

## 1. Find each check's content, wherever it sits

Work check by check, not slide by slide. For each check, look through the whole deck, the appendix included, for the content its test names.

- Mark a check on the page that holds its content, whatever that page's title or place in the deck. One page can meet checks from two template slides.
- Where the content is spread over two pages, give the page that holds more of what the test names, and name the other in the reason.
- A check is not done with no slide only when no page in the deck holds any of what it looks for. A deck that lacks a template slide has not failed that slide's checks for that reason.
- A page that matches nothing is extra. Note it and do not mark it.
- The order of the slides is not marked unless the standard has a check for it.

## 2. Mark each check

Give each check one mark, by its written test, in the tool's wording.

| Mark | When |
|---|---|
| Done | The deck meets the check's test for done |
| Partly | It meets the test for partly |
| Not done | It meets the test for not done |
| Could not see | You cannot tell from the page as you have it |
| Does not apply | Only for a company that is not software: the check asks for something a company of this kind cannot have yet, and the deck has nothing near it |

- Apply the test as written. Where a check leans on a bar, the bar is the one the standard gives for that part and this round. Supply none of your own.
- **Could not see** is the mark in three cases: a check the standard says is judged only from the picture, on a page seen as text only; any check on a page that could not be read; and a test that turns on something you would have to measure or cannot make out. Never guess. A check that turns on words is still marked on a page seen as text only.
- Every mark carries one sentence of reason. Done and partly also carry the page and a quotation from it, of 200 characters at most. Not done carries the page where there is one.
- A check whose test turns on a sum takes the working from the numbers reading, and gives it in the reason.
- A fault marked under one check does not fail another whose own test the page meets.
- **One fault, one finding.** One passage of the deck is the reason for at most one mark below Done on a slide. Where the same words would fail two checks, mark the check they most directly fail, and mark the other on what else the slide shows. Where nothing else on the slide bears on the other, give it the higher mark its written test allows, and say in its reason, in a few words, that the same line is already counted under the first.
- **The written test still decides.** This changes no test: every mark follows the check's own wording for Done, Partly and Not done. Where that wording forces the lower mark, the test wins, even if the same line is behind both.
- **Does not apply** is refused for a software company. For a company that is not software, pitch-review, "A company that is not software", says when it is the mark and when the nearest thing the deck shows is marked instead. It carries a reason, and no page or quotation. No fix and no question rests on a check marked this way.

## 3. Mark the common mistakes

Each mistake is present or not present.

- Present only where you can point at it on a page: the words, or, on a page seen as a picture, what is on it.
- Never present because something is missing. Silence is marked on the check that asks for the thing, not as a mistake.
- Present only where it adds something a check on that slide has not already said. The same line is never present as two mistakes: choose the one that fits best, and mark the other not present, with a reason naming where the line is already counted.
- Where you could not see what the mistake turns on, it is not present, and its reason says it could not be seen.

## 4. Mark the deck as a whole

The standard groups these checks: story, proof, design, numbers and length. Mark each by its written test, with the same four marks. A whole-deck check marked done or partly may rest on its reason alone: give a slide and a quotation only where one page carries it.

- **Story.** Read the titles alone, in order, from your slide list.
- **Proof.** Use page numbers to say where the strongest proof first appears.
- **Design.** Mark only from pages you saw as pictures. If you saw none, every design check is "could not see". If you saw some, mark from those, and say in the reason which pages you could not see.
- **Numbers.** Use `unsaid` and `disagree` from the numbers reading. Do not read the figures again here. The check on figures agreeing follows `disagree`: every pair there counts, whether it lies between two slides or is a split or a sum on one slide that does not add up.
- **Length.** Take the number of pages from the slide list, the main deck and the appendix apart. A page count is a fact from the list, not a score.

## What you do not do here

- Do not rewrite a slide. That is rework-a-slide, afterwards, if the founder asks.
- Do not say how many checks are done, on a slide or in all. `pitch_report` counts.
- Do not grade the deck or call it good, weak, strong or ready.
- Do not let a mark here move a status in the business reading, or the reverse.
- Do not mark the founders' taste. A design check is about whether a reader can take in the slide, by its written test. It is not about whether you like it.

## If the founder asks about the deck before the report

Answer from the marks, one slide or one check at a time, and quote the check. Say what investors read on that slide, in the tool's wording, and what the deck does and does not do against it. If the question turns on something you could not see, say that you could not see it, and that attaching the PDF would let you.

## Send the `deck` section

Call `pitch_section` with the report's token and the `deck` section, whole: every check in `checks`, every mistake in `mistakes`, and the whole-deck checks in `whole`, each by its id. Read the answer, and fix and resend anything refused. That ends the second scan. Where the founder also asked for the business, add `scans: [3]` to that same call, hold every part of what it carries, and go on to [the-business](../the-business/SKILL.md). Otherwise call `pitch_report` with the token to show the report again, and do as its note says. For a company that is not software, scan 2 also holds [university-spinouts](../university-spinouts/SKILL.md) where the card names a university link, the search, and the fixes and questions written again ([deck-fix-or-business-gap](../deck-fix-or-business-gap/SKILL.md), [investor-questions](../investor-questions/SKILL.md)): send them with `deck` in one call.
