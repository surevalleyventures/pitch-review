---
name: university-spinouts
description: Reads the university relationship for a spinout or a university startup. Settles which kind of company it is, then reads what the deck shows about who owns the IP, on what terms the company uses it, what the university holds, who is full-time and who leads the business, beside what is published for the UK or Ireland and, where held, the university's own terms. Use when the founder's answer on the card says the company is built on IP a university has rights to or was founded by university people, and when a founder asks about a university's equity stake, a licence or an assignment, royalties, or what investors check in a spinout.
---

# The university relationship

The rules in [pitch-review](../pitch-review/SKILL.md) apply to everything here. Read them first if you have not in this conversation.

This reading sits outside the six pillars and is never counted with them. It is for a company built on a university's IP, and for one founded by university people. Every rule, percentage and term in it comes from the checks Pitch Review's answers carry, or from `pitch_reference`, with its source and date. Give none from memory: university policies change, and the tools hold the dated wording.

## 1. Settle the kind of company

Do this before the first `pitch_section` call: the kind is the profile's `university` answer, and the profile cannot change within a report.

The standard names the kinds of company, what each means and what each owes the university. The card's answer gives the kind. One thing can still be open. If the founder's answer was that university people founded the company and it uses none of the university's IP, the company may still draw on know-how a researcher built up at the university, and that is a different kind.

- Quote the kinds' meanings from the standard and ask, once, which fits.
- If the kind changes before the first `pitch_section` call, use the new answer; after it, a changed kind is a new report.
- **"University research, not sure which yet"** is a fifth answer on the card. Read the checks the standard gives for it. On who owns the IP, do not decide: say what to check with the tech transfer office, and keep the question open in the reading.
- If the founder does not know, say who would: the university's technology transfer office. Keep the card's answer, and say in the reading that the kind is not settled.

## 2. Find the university's own terms

Take the university's name from the card's message or from the deck. If neither names it, ask which it is. If the kind of company is also open, ask both in one message. Then look in the standard for that university's terms, or call `pitch_reference` for them.

- **Held:** quote them with their date and source. Say once that these are the terms as published on that date, and that the university's own office has the current ones.
- **Not held:** `pitch_reference` says plainly when it holds nothing. Say the standard does not hold that university's terms, to the founder and in the reason of each check that turns on them. Do not state them from memory, and do not search the web for them: rule 9 allows a search for two things only.

## 3. Read the checks against the deck

The standard returns the university checks for this round, this kind of company and this country, with the rules for the country. Read each check as the-business reads a part.

- A status by the check's written test: Shown, Claimed, Not met or Unknown.
- The evidence is a slide with a quotation of 200 characters at most, or, for these checks, something the founder said in this conversation, quoted and marked as said. Never both.
- What the founder says is a claim. It can make a check Claimed or Not met. It cannot make it Shown unless the check's own test says a statement is enough.
- Where the deck and the founder differ, show both and ask how they reconcile (rule 8).
- With neither a slide nor a statement, the check is Unknown, never Not met.
- **The reason sets the deck beside what is published.** Each check says what to set there, in its line that begins "In the reason, set beside". Give the deck's figure or fact with its slide, then the published line or the university's own terms. For a country the standard holds nothing for, say that nothing is held.
- **Apply the rules, do not only print them.** Go through the rules the standard gives for the country, one by one. Where a rule bears on something the deck shows, name the rule beside that fact in the reason of the check it belongs to, and carry it to the investor questions.

These are kept apart from the pillars: they go to `pitch_section` as the `university` section.

## 4. What is normal is not a gap

A spinout is not marked down for being one.

- **A company that is not software.** The standard leaves out the published ranges and university terms that are for software spinouts only, and says so where it does. What it does send holds for a company of any kind: set it beside the deck's figure as the check says. Where a university's line gives one figure for software and another for other companies, the other is the one. Add no range from memory, and never call a share high or low. Where nothing is sent for a check, mark it on whether the deck states the terms.

- A licence in place of an assignment, academics who keep their university posts, and a university shareholding are how spinouts are usually set up. None is a gap in itself. Mark only what a check's written test says.
- Where the standard gives a red flag its own wording for spinouts, use that wording. Never apply the general wording of the same flag to a spinout.
- The standard also adds checks to a spinout's deck reading, the `university.deck` checks, among them how an investor gets a return. They are marked in the-deck-as-a-document and sent in the `deck` section, in `whole`, not here.

## 5. What you say, and what you do not

- Set the deck's figure beside the published line and the university's own terms, each with its source and date. Then say what an investor will ask.
- Do not say whether a stake, a royalty or a term is fair. Do not say what to accept or how to negotiate.
- Do not take a side between the founder and the university.
- Use roles for people at the university, not names.
- Say this once, when the university part of the report is first discussed:

  > This sets what your deck shows beside what is published. It is not legal advice. The terms are for you, the university and your lawyer.

## Hard moments

- **"Is the university's stake too high?"** Quote the published line for the founder's country and, where held, the university's own terms, each with source and date. Say what the deck gives as the stake and on which slide, or that it does not say. Give no view on whether it is too high.
- **"The university will not assign the IP."** Quote the standard's rule for the founder's country on licence and assignment. Then quote what the relevant check says an investor looks for. Do not advise on the negotiation.
- **The deal with the university is not signed.** Give the status the check's test gives. Say what an investor will ask to see, in the check's own line on evidence. Predict nothing about how long it will take unless the standard gives a published figure, and then quote it with its source.
- **The founders will stay in their university posts.** That is common, and it is not a gap in itself. Give the status the check's test gives on who is full-time and who leads the business. The reading is of what the deck says, never of the founders' commitment.
- **The country is neither the UK nor Ireland.** Read the checks that apply. Where the standard holds no published line for the country, say so, and say the founder's university office is the source.
- **A researcher with no company yet.** Follow [before-the-company](../before-the-company/SKILL.md).

## Send the `university` section

Call `pitch_section` with the report's token and the `university` section: a list of every university check by its id, with its status, its evidence and its reason. Read the answer, and fix and resend anything refused.

Go on to [deck-fix-or-business-gap](../deck-fix-or-business-gap/SKILL.md). A university check can be one of the three things to fix first, and a silent one can be among the five questions. Ask before the report is finished: a finished report's university checks cannot change.
