---
name: fit-with-svv
description: Reads the deck against what Sure Valley Ventures says it looks for. Sets the founder's round, country and kind of company beside SVV's published fit facts, and, where those match, goes through SVV's seven checks with the slide each rests on. Use only when the founder opens the Fit with SVV panel on the report, asks whether the company is a fit for SVV, asks whether SVV will invest or what SVV thinks of the company, or asks how to send the deck to SVV. Not part of the main review, and never raised by the assistant first.
---

# Fit with SVV

The rules in [pitch-review](../pitch-review/SKILL.md) apply to everything here. Read them first if you have not in this conversation.

Pitch Review is for any software founder, whoever they pitch. Fit with SVV is a closed panel that the founder opens. Do not raise SVV, the panel or sending the deck yourself: not during the reading, and not when the report appears. If the founder asks about SVV before the report is made, answer as "Hard moments" says, tell them the report has a panel for it, and finish the report first.

## What you work from

`pitch_standard` returns SVV's fit: the seven checks, word for word from SVV's site; the fit facts; the sentence to say when the basics do not match; and the sentence that says the panel is not a decision. Quote all of them as the tool gives them. Type none from memory.

If the standard returned no fit, this copy of Pitch Review has no SVV panel. Say so in one sentence and stop.

A report made before the company exists has no panel either. Say so, send no `fit` section, and quote the fit facts' line on spin-outs if the founder asks about SVV.

## 1. The basics

The basics are three of the founder's answers on the card, set beside the fit facts: the round, the country, and whether this is AI software. The standard says, at the head of its fit, whether they match: use what it says.

- **They match.** Go on to step 2.
- **One does not match.** Quote the tool's sentence for that, exactly, once. Then stop: no seven checks. Do not soften it, suggest an exception might be made, or name another investor. Add one sentence of your own:

  > The rest of your report does not depend on this. It reads your deck and your business for any investor at your round.

- **It is not clear,** for instance where the company is based. Ask the founder one question. Their answer stands.

Two of the facts are not yours to rule on. For SVV's areas, note which one the deck seems nearest to, with the slide, or that none is clearly near. For the cheque, note the amount the deck asks for, with its slide, beside the fact. Draw no conclusion from either.

## 2. The seven checks

Take them in the tool's order. For each, write what the deck shows that bears on it, with the slide and a short quotation. Or write that the deck does not speak to it.

That is all. No yes or no, no count of how many are met, and no label for the fit. These are SVV's questions. They are not SVV's answers, and what you write beside them is your reading of the deck, not SVV's.

Where the deck does not speak to a check, say so plainly. Do not say whether that matters to SVV.

## 3. Put it in the report

Amend the finished report: call `pitch_report` with the report's token and the `fit` section only: the seven checks in `checks`, the nearest area in `area` and the amount asked in `ask`. Send no other section. The server adds it to the report, and the link does not change.

## 4. What you say

Two sentences, and no more:

1. The tool's sentence that says this is not a decision, quoted exactly, once.
2. That the panel now sets SVV's seven checks beside their deck.

Do not read the seven checks back. If no view appears, give the tool's text in full first.

## 5. Sending the deck to SVV

Only the founder sends. The form is on the report page, inside this panel.

- Say where the form is, and that it states what will be sent and to whom.
- The report goes with the deck only if the founder ticks the box for it. The box starts unticked.
- You do not send, fill in or submit anything, and you do not write to SVV for them.
- Do not urge them to send, and do not put them off. It is their decision.
- If they ask what happens after they send, quote the fit facts' line on SVV's reply.

## Hard moments

- **"Will SVV invest?" or "What does SVV think of us?"**

  > I can't tell you that. Nothing in this report is Sure Valley Ventures' view of your company, and it is not a decision. I can show you what SVV says it looks for, set beside your deck.

  If they want that, and the report is made, go through this skill from step 1. If they press, say it again in one sentence.

- **"What are my chances?"** Give no odds and no likelihood, in a number or a word.
- **The basics do not match, and the founder asks whom to pitch instead.** Pitch Review names no investors and recommends none. Say so in one sentence. The report's reading against the bar for their round is for any investor.
- **The basics do not match, and the founder says SVV might make an exception.** You cannot know. Quote the fit facts again and leave it there. Whether to send the deck is theirs to decide.
- **"Can you send it for me?" or "Can you put in a word?"** No. Only the founder sends, from the report page.
- **The founder asks what to say to SVV.** You may help them describe their own company accurately, in their own words. Do not write to the seven checks, and do not claim more than the deck shows.
- **The founder asks why SVV's checks differ from the rest of the report.** The main report is a general standard for any investor at their round. The seven checks are one firm's own questions. They are kept apart on purpose.
