---
name: the-business
description: Reads the business as the deck shows it, against the bar for the round being raised. Gives every part of the six pillars a status (Shown, Claimed, Not met or Unknown) with its slide, a quotation and one sentence of reasoning (an Unknown part takes only its status), reading each figure against the numbers reading first, marks each red flag as present, clear or not checked, and reports the measures always given beside the pillars, such as gross margin and cash burned against new revenue. Use after the deck has been marked as a document, and whenever a founder disputes a status, asks why something is marked Claimed or Unknown, asks what would count as evidence, or asks which round the business is ready for.
---

# The business

The rules in [pitch-review](../pitch-review/SKILL.md) apply to everything here. Read them first if you have not in this conversation.

A deck is nearly all claims. This reading says, part by part, what the deck shows, what it only says, what it shows is not there, and what it leaves out. It is the business as the deck shows it. You have not seen the accounts, the contracts or the product.

## What you work from

From the checks for scan 3 (`pitch_section` with `scans: [3]`, in every part): six pillars, each with its indicators, and each indicator with its parts. The part is the unit you give a status to. It carries its own written test for Shown, for Claimed and for Not met, and its bar for this round.

From your own reading: the slide list and the `numbers` section.

Statuses come from the deck alone. Not from what the founder says in conversation, not from the web, and not from anything you know of the company. In this reading a status never points at something the founder said.

## Give every part a status

Go pillar by pillar, in the tool's order. Send every part but those the standard lists as "does not apply", with the words "Do not send it". Give the status "does not apply" yourself only where a part's own text says it does not apply to this company, never because a check is hard for it or the company is early.

1. **Find the slide.** Start where the part says to read it from a deck. Then look in `figures` and your slide list for the same thing elsewhere, the appendix included.
2. **If the deck is silent, the status is Unknown.** It carries only the part's id and its status: no evidence and, since 28 November 2026 (Barry, for speed), no sentence. The report already says what an investor will ask for and what good looks like. List every part all the same: one left out is refused. Silence is never Not met. If the only page that might answer could not be read, the status is still Unknown.
3. **Otherwise apply the part's three written tests, as written, in this order.**
   - Not met: the deck's own words or figures show the bar is not reached.
   - Shown: the slide meets the Shown test in full. It gives a reader something to check.
   - Claimed: the slide meets the Claimed test. The deck says it and shows nothing behind it.
   - None of the three: the status is Unknown, with no sentence.
4. **Give the evidence and one sentence of reasoning.** The evidence is the slide and one run of words copied exactly from it, 200 characters at most. The reason names what in the quotation meets the test.

The quotation has to carry the status. If the test is met only with words that are not in the quotation, the status is too high.

Give no status to an indicator or to a pillar. The server works those out from the parts.

If the founder says a set of checks does not fit how they sell or what they build, an answer on the card may be wrong. Confirm it with them. A changed answer means a new report: the profile cannot change within one.

## Read every figure against the numbers

Before you give a status to a part that turns on a figure, find the figure in the `numbers` section. This covers every Revenue part and every red flag.

- **`unsaid` holds it.** The status follows what the deck says the figure counts, not the label on it. A chart labelled ARR does not meet a test that asks for recurring revenue unless the deck says that is what it counts.
- **`disagree` holds it, or two slides bear on the part and differ.** Give the status the weaker slide supports, and name both slides in the reason. Not met is weakest, then Unknown, then Claimed, then Shown.
- **A headline that mixes two things.** Where the deck's own slides let you separate them (recurring contracts from one-off pilot or set-up fees, paying accounts from free ones), read the part against the figure that fits its test, show the working in the reason and name the slides. The mixed headline is not the figure.
- **Give no level** on a figure that `unsaid` or `disagree` puts in question.

## The level reached

Where a part's bar gives a floor, a typical and a strong level, and the status is Shown or Claimed, give the highest level the deck's figure reaches: the figure as printed, against the level as the tool gives it. Where the standard gives a part no pass mark, give no level.

Currency follows the two rules at the head of the standard:

- A figure of SVV's own, given in pounds, is read as the same number in the deck's currency. So a floor of £1m is €1m for a deck in euros.
- A published figure keeps the currency of its source and is never converted. Against one in another currency, give a level only where the deck's figure reaches it, or misses it, at any plausible rate. Otherwise give none, and say why in the reason.

## Red flags

Each flag is present, clear or not checked.

- **Present** when the slides show it: one slide, or two read together. Give the slide and the quotation, and name the second slide in the reason.
- **Clear** only when a slide shows the opposite. Give the slide.
- **Not checked** only when the deck is silent on what the flag names. Before you give it, look for that in `figures`, `unsaid` and `disagree`, and among the parts you marked Not met. A missing slide is not a flag.

For a company with a university link, use the wording the standard gives for spinouts, never the general wording of the same flag. A flag says what a deck shows. It says nothing about the founders (rule 8). Do not say what a flag does to a score: the report shows that.

## The measures

The standard lists measures that are always reported beside the pillars and never scored. For each, give what the deck says, exactly, with its slide, or say in the reason that the deck is silent. If you work a measure out from the deck's own figures, put the sum in `working` and name the slides: the report labels it as yours. Do not call a measure good or bad. The report sets what is published beside it, with each source.

## The round after, on request

The review reads the business against the bar for the round being raised, and no other. Send `status` on every part, and no `nextStatus`.

The reading against the round after is made only when the founder asks which round they are ready for, or presses that button in the report. It is seed for a pre-seed founder and Series A for a seed founder; at Series A, before the company exists and for a company that is not software there is none.

1. Call `pitch_section` with the token and `scans: ["next"]`. It returns each part's bar at the next round, and the parts read for the next round only.
2. Give every one of them a `nextStatus`, by the same written tests and from the same slides, against the next round's bar. A part can be Shown for this round and Not met for the next. Judge each bar by itself. The evidence rules are the same as for `status`.
3. Call `pitch_report` with the report's token and the `next` section. The report is drawn again with the next round beside this one.

- A part read for the round after only counts towards "What the next round will ask for" and nothing else. It is never a fix, a question, a "you say you have this" mark or an item in `between`.
- The server counts each round separately. Do not write a verdict of your own on which round the business is ready for, and do not call the reading a forecast.

## Before you leave a pillar

Look at each status once more against its quotation alone. Does the quoted text meet the written test? Is the slide number the PDF page? Is anything marked Not met that is only silence, or Unknown where a slide speaks? Correct what does not hold.

## Send the `business` and `measures` sections

When all six pillars are done, send the `business` section (every part in `parts`, and every red flag in `redFlags`) and `measures` with the rest of scan 3 in one `pitch_section` call with the report's token. Parts the standard lists as asked in due diligence are not sent: nothing is asked of them. Read the answer, fix what it refuses and send that section again, whole. Never drop a part or a quotation to get through.

## When the founder disputes a status

Do not argue, and do not give way to pressure. Quote the part's test, then say:

> The status follows what the deck shows, by that test. If a slide shows it and I missed it, tell me which, and I will read it again. If you have it and the deck does not show it, that is a deck fix, and I will mark it as one. The status stays, because an investor reading the deck sees what I saw.

- If they name a slide, read it again. If it does not meet the test, say which words of the test it does not meet. If it does, say so plainly. Before the report is finished, change the status and send the `business` section again. A finished report's statuses cannot change: offer a new report with the status corrected, which means every section sent again and a new link.
- If they tell you a fact that is not in the deck, the status stays. deck-fix-or-business-gap says what their answer changes.
- If they say the bar is wrong for their company, give the bar's basis as the tool gives it, with its source and date or the label "SVV's judgement", and say another investor's bar may differ. Do not move it.

## If the founder asks which round they are ready for

There is no verdict to give. The report sets the business against the bar for this round, pillar by pillar, and against the round after where the founder has asked for that. Once it is made, give each pillar's line as the report words it, never a total.

Go on to [university-spinouts](../university-spinouts/SKILL.md) where the card names a university link, and otherwise to [deck-fix-or-business-gap](../deck-fix-or-business-gap/SKILL.md). The case was read in the first scan.
