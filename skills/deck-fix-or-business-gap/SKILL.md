---
name: deck-fix-or-business-gap
description: Says what lies between the deck and the business, which is what the review is for. Lists what the business has that the deck buries and what the deck leans on that it does not show, each with its slide. Then asks the founder up to five questions about what the deck leaves out, records "you say you have this" from their answers, and chooses the three things to fix first, each a deck fix, a business gap, or not in the deck. Use after the readings are done and before the report is made, and when a founder says they have something the deck does not show, asks what to fix first, asks whether the business is better than the deck makes it look, or asks why an item is called a business gap.
---

# Deck fix or business gap

The rules in [pitch-review](../pitch-review/SKILL.md) apply to everything here. Read them first if you have not in this conversation.

The deck and the business have been read apart. This step says what lies between them. It is what the founder most needs from the review, and neither reading says it alone: where the business has more than a reader of the deck would see, and where the deck says more than it shows. Then it asks the founder about what the deck leaves out, and chooses three things to fix.

## 1. Between the deck and the business

Write the `between` section now, from the deck alone, before you ask the founder anything. The checks for scan 3 define its two lists under "BETWEEN THE DECK AND THE BUSINESS". Each item joins something the business reading found to something the deck reading found.

- **`buried`.** Take each part you marked Shown or Claimed, each measure the deck gives, and everything you had to work out from the deck's own figures. Ask of each: would a reader on a first pass, taking in the titles and the largest figure on each slide, come away with it? If not, by the standard's test, it is an item. Look first where a slide check is partly or not done, or a mistake is present, on content the business reading used. Two places hide the most: a cumulative chart, whose month-by-month series is the fact (work it out and say so), and a headline that mixes two things, whose clean figure is the fact.
- **`leansOn`.** Take what the deck leads with: its first two slides, each slide's title and largest figure, and the ask. Find the part each rests on. Where that part is Claimed, Not met or Unknown, it is an item. A silent part that no headline rests on is not one.

Write each item as fact, in one or two sentences, in the deck's own figures:

> `buried`: Slide 14, in the appendix, names eight customers and the date each renewed. The main deck names no customer and gives no renewal.
>
> `leansOn`: Slide 1 says the product is "live with leading banks". No slide names a bank, gives a count or shows the product in use.

- **Never a verdict.** Do not say the business is better or worse than the deck, or that either is strong, weak or ready. No count, no praise, no alarm. The items say it.
- **Every item points at its evidence.** `slide` is the page that holds the buried thing, or the page that leans. `refs` are the checks it rests on: the part or measure, and the slide check or whole-deck check where there is one. A mistake, a red flag and a part read for the round after only are not accepted there.
- **Read the slide again before you write.** A `buried` item is on the page it names. For a `leansOn` item, no slide shows what the headline rests on.
- **Put first what would most change a first read.** Five at most in each list.
- **An empty list is an honest answer.** A deck that leads with what the business has leaves `buried` empty. Do not lower the test to fill a list.
- **A `buried` item is something in the business's favour.** A caveat, a risk or a gap the deck plays down is not buried: where a headline rests on it, it goes in `leansOn`, and otherwise in neither list.
- **A `buried` item is something the business has today.** A result you had to work out from the deck's own figures counts when it is a fact about what has happened: say that the working is yours. A value put on a pipeline, on letters of intent or on a plan is not something the business has, however it is worked out.

Call `pitch_section` with the report's token and the `between` section.

## 2. Choose what to ask

Ask only about what the deck is silent on: parts and university checks marked Unknown, and measures the deck does not give.

- Not a part marked Claimed: the deck already says it, and the report lists the evidence it needs.
- Not a part marked Not met: the deck shows it is not there.
- Not a design or legibility check, and not a part read for the round after only.
- Not what every founder raising a round has: the amount, who is on the team, what the product does, what it charges. Left out of a deck, these are deck fixes whatever the answer.

Choose five at most, in this order of preference:

1. An Unknown part that an item in `leansOn` rests on.
2. A part or a measure that one of the likely doubts rests on.
3. A measure the deck does not give.
4. A silent part of a check whose other parts the deck does speak to.
5. A red flag marked not checked that one line on a slide would clear.

Fewer than five is fine. If nothing fits, ask nothing and go to step 5.

## 3. Ask, once, in one message

Open with this:

> Before the report, a few questions about things your deck does not mention. For each one: do you have it today? A line each is enough, and "not yet" is a fine answer.

Then the questions, numbered.

- One or two sentences each, in plain words, answerable in a line.
- Name the thing in the part's own words, as the tool gives its test.
- Ask for the fact, not for agreement. Ask what it is and as at when. Do not state the bar in the question, and do not ask "you do have this, don't you?".
- Ask about today. A plan is not the thing.
- Ask for no names of customers or people. A role or a count is enough.

Wait for the answers. If one is unclear, ask once more, narrowly. Then leave it.

## 4. What each answer changes

| The founder says | What you do | As a fix it is |
|---|---|---|
| They have it, and say what it is: a figure with its date, a named document, a signed agreement | Set `youSay` on that part, with their words | A deck fix |
| They have something that falls short of the part's bar for this round | No mark | A business gap |
| Not yet, no, or a plan | No mark | A business gap |
| No answer or "I think so", or you did not ask | No mark | Not in the deck |

- Set the mark only when what they describe would meet the part's test once it is on a slide. Where the standard gives the part no pass mark, set it when they have the thing the part tests.
- The mark carries their answer, copied exactly, 200 characters at most. A measure takes no mark: the answer shows only in the wording of a fix, as "you told me".
- **No answer changes a status, whichever way it points.** The part stays Unknown, because the deck is still silent.
- A university check is the one exception: what the founder says is evidence for it. Give it the status its written test gives, pointing at their words, as university-spinouts says.
- A red flag stays not checked, whatever the founder says. Showing that it is clear is a deck fix.
- If an answer differs from a figure in the deck, change nothing. Tell the founder the deck and their answer differ, and that the deck is what an investor reads.

When you have set any marks, say this once:

> I have marked those as things you say you have. That makes them deck fixes: they need to go on a slide. It does not change any status, because an investor reading the deck sees what I saw, and will ask to see each one.

Do not thank, praise or comment on the answers. What the founder tells you here stays in this conversation and in the report (rule 10).

Then send again each section that holds something you changed: `business`, and `university` if a check there changed. Send it whole, and otherwise as it was.

## The quick review: the fixes from a first reading

In the quick review (scan 1) nothing is asked of the founder yet, and neither the slides nor the business have been read. Since 28 November 2026 the quick review writes no `numbers` or `case` section either: the card comes first, and the case and the numbers in full are a reading the founder asks for. Read every page of the deck and every figure on it first, then write the three fixes from that reading: what the deck argues, and what its figures do and do not show. A fix may name any slide. Steps 1 to 4 below are for the business reading; step 5 holds for both, except that a quick fix rests on what the deck argues, figures that do not agree or say too little, and what the deck leaves out, and its kind is a business gap only where the deck itself shows the thing is not there. Send `fixes` with `line` and `questions` in one `pitch_section` call. The card says the fixes were written from a first reading of the deck.

When the founder asks to read the business (scan 3; scan 2 for a company that is not software), write the fixes again from everything read: they replace the quick review's.

## 5. The three things to fix first

For a company that is not software, step 1 is skipped: the business is not read, so there is nothing between the two. Ask the founder, as steps 2 and 3 say, only about what the deck leaves out among the deck checks: do they have it today? The answer tells a deck fix from something not in the deck. It sets no "you say you have this" mark and changes no mark. A fix is then `deck-fix` or `not-in-the-deck`; `business-gap` is accepted only where one of its `refs` is a university check. Choose from what the deck gets wrong that any company could get right: figures that disagree, a split that does not add up, a plan with no dates, a founder's time left unsaid. No fix rests on something that is ordinary for a company of this kind to lack, and a `not-in-the-deck` fix says what to show and never calls its absence a gap: the word is refused.

Choose three. If there are fewer than three, give what there are. Anything this round's reading found can be one: a part, a measure, a red flag, a slide check, a whole-deck check, a pair of figures that disagree, a university check, an item in `between`. Choose none from a check that does not fit the profile: a product bought self-serve has no pilots, contracts or sales team to show.

A fix has one of three kinds. Take the first that fits.

| `kind` | When |
|---|---|
| `business-gap` | The thing is not there: a part marked Not met, a red flag marked present, something the founder told you they do not have. Or figures disagree in a way that hides that the thing does not exist, such as ARR beside customers none of whom pays |
| `deck-fix` | The thing exists and the deck does not show it, or shows it badly: an item in `buried`, a Claimed part that needs its evidence, a part the founder says they have, a check not done or a mistake present on content the deck holds, figures that disagree. And what every founder raising a round has, whatever the deck says of it: the amount, the team, what the product does, what it charges |
| `not-in-the-deck` | The deck is silent and the founder has not said: an Unknown part with no mark, a measure the deck does not give, a check not done because nothing in the deck speaks to it |

Choose in this order:

1. A business gap behind a headline or a likely doubt: the thing it rests on is not there. It leads.
2. What the founder can put right in the deck today: a pair in `disagree`, an item in `buried`, something every founder has that the deck leaves out.
3. What answers a likely doubt.
4. What clears a red flag marked present.

One fix for one cause: where several checks fail for the same reason, they are one fix, with each in `refs`.

Write each fix about one thing, in one or two sentences. Its first sentence gives the one thing to do and, in the same sentence, why an investor cares, in the form "…: the first thing an investor will ask is …" or "…, because an investor will …". An example of the form only, not of what to write:

> Split traction into paid, pilot and pipeline: the first thing an investor will ask is how much of the £438k is contracted.

Not "improve the traction slide", and not an order with no reason.

- **Specific.** Name the slide and use the deck's own figures.
- **Say what to show, and stop.** Never end a fix on a condition about the founders or the company, such as "If anyone named is not full-time, that is a gap to explain" or "If there is no cash plan behind the ask, that is a gap to close". The kind already says whether it is a deck fix, a business gap or not in the deck.
- **The fixes are your reading.** Never write "we" or "we'd suggest", and never speak for SVV: the report is not SVV's view.

- **A deck fix** says what to put on the slide, from the part's own line on what would evidence it. For an item in `buried`, it says what a reader would then see, in the deck's own figures.
- **A business gap** says what would have to be true, and what the slide can say meanwhile: where it stands today and what happens next. Never write it as if a better slide would close it.
- **Not in the deck** says what to show, and stops. Its kind tells the founder it is a deck fix if they have it and a gap if they do not, so the text does not say so again.
- **`slide`** is the page the fix belongs on. Where the deck has no such page, leave it out and name the slide to add.
- **Read the slide once more before you send.** If it already says what the fix asks for, the fix is wrong: change it or choose another.

Invent no deadline, owner or number. Do not say a fix would change a status or win a meeting: a status moves only when a changed deck is read again.

## 6. Send the `fixes` section

Send the `fixes` section with the rest of its scan in one `pitch_section` call with the report's token: after the quick review, with `line` and `questions`; after the business, with `business`, `measures`, `between` and `questions` (and `numbers` and `case`, where the report does not hold them yet); the search is a reading of its own, and writes no fix. Read the answer, and fix and resend anything refused. Go on to [investor-questions](../investor-questions/SKILL.md) before you send.

## Later in the conversation

- **The founder volunteers that they have something the deck does not show.** Ask the question step 3 would ask: what it is, and as at when. Treat the reply under step 4, and say what it changes. A finished report can take the mark: send its `business` section again with the token, as it was but for the mark. Nothing else in a finished report changes: not a status, a university check or a fix. Those move only when a deck is read again, as a new report.
- **"Is the business better than the deck?", or the reverse.** Give no verdict. Say what `buried` and `leansOn` hold, item by item, each with its slide.
