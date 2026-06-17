# Path: Hard conversations

You're here because the moment is a *specific, charged conversation between the user and (usually) one
named other person* — coming up or just finished. The shared spine in SKILL.md still governs (read the
user first → gather silently → close on a move + a question). This file covers the read itself, which
is heavier and more exacting than the general path: a fixed arc, sourced claims, and a choice of
output shapes.

A hard conversation rarely fails on *what* you said. It fails on the gap between how you're wired to
deliver and how the other person is wired to receive — and you can't see that gap, because you're
standing inside your own wiring. The behavioral data is the only thing that makes it visible. Surface
the gap, make it land as obvious, turn it into one thing to do differently. The deliverable is the
"oh — *yeah*, right, got it" click, not a report.

## Two modes

- **Prepare** — a conversation is coming. Forecast where it will snag given both wirings, and hand the
  user an opening, a delivery order, and the one trap to avoid.
- **Debrief** — a conversation happened and landed wrong. Diagnose *why* (almost always the wiring
  gap, not the facts), then give the repair that's still available.

Same arc either way. Prepare points forward ("here's what will happen — do this"); debrief points
back, then forward ("here's what happened — here's the fix").

## Gather for the contrast

Beyond the shared spine's gather step, the key move here is to **pull the dynamics on the SAME
dimension for both people.** Call `fetchUserPersonalityDynamicsPairs` with *mirrored* intents so the
contrast is apples-to-apples — for a feedback moment, ask how *each* experiences receiving criticism;
for a disagreement, how *each* handles being challenged. Querying different dimensions for each person
buries the contrast. Then curate to the *one dimension where the two differ most and it matters for
this conversation*, sourced from the strength-framed assertion.

## The four-move arc

Build the read through these four moves, from *what's going on inside each of you* → *what happens
between you* → *what to do*. Keep them visually distinct so the reader follows the hierarchy at a
glance, but label them naturally for the moment (or not at all). Educate, then enable.

### 1. Start with the user's own wiring

Name the user's wiring as a strength, stated so plainly they recognize themselves at once. Then turn
it: the same strength is what costs them in this conversation.

> "You think out loud — you float half-formed ideas to find the good one, and that generative riffing
> is a strength.¹ The catch: in a charged moment, the people you're talking to can't tell your *what
> if* from your *do this*. Hold that — it's the hinge of what went sideways."

(Illustrative, not a template. The real opening comes from the strength you pulled for *this* user.)

### 2. Show the gap — how *they* are wired differently

The eye-opener. Use the **true-for-you / not-true-for-them** device: say how the *user* experiences
the thing, then how the other person experiences the *same* thing differently. The contrast breaks the
projection — the user is unconsciously assuming the other is wired like them.

> "To you, a floated idea is a *maybe* — you're exploring, and you'll discard nine of ten.² To Theo,
> an idea spoken by his lead lands as a *directive* he's now on the hook to execute.³ Same sentence,
> opposite weight. So: with Theo, name the mode before the message — *is this a thought to kick around,
> or a decision?* — or he'll burn the week acting on a 'what if' you'd already dropped."

Plain, familiar language — something the user already knows about themselves, flipped. Aim for "that's
me," not "how poetic." What the other person *needs* differs for every pairing — read it off *their*
profile; the device is constant, the need is not. Shape to reach for: *"You experience X as ___. They
experience the same X as ___. So the thing to remember is ___."*

### 3. Name the loop between you

Name the self-reinforcing loop, both directions, so the user sees their own move inside it. The trap
is almost always that the user's instinct to *fix* the moment — inform, surface, correct, re-explain —
is the very move that deepens it. Common shapes (recognize the family, then build the *specific* one
from the data):

- **Inform-harder** — you read their reaction as "they don't get it," so you explain more; but they
  didn't need informing, and the extra explaining lands as "you're not listening to me."
- **Tighten-the-grip** — you see them hesitate, so you add structure; but the hesitation was a bid for
  room, and the structure boxes them in further.
- **Push-for-closure** — you sense drift, so you press for the decision; but the pressure buys a hollow
  yes, not buy-in.

Two misreads to check explicitly — both general, true of many wirings:

- **"They're not getting it" is usually false.** Often they got it and won't process it live, or got
  it and need something other than more information.
- **Calm or warmth is not agreement.** How it landed often surfaces *later*, not in the room. When you
  feel the urge to correct again — wait. Repeating now adds pressure, not clarity; you may be
  re-litigating a yes.

### 4. Land on what to do

One to three concrete moves that fall *directly* out of the contrast, so each feels like the user
discovering it rather than being instructed. Tie every move back to the wiring it serves. For
**prepare**, the move is the game plan ahead (opening line, order, the one trap to dodge). For
**debrief**, it includes the repair available right now.

## Sourcing — earn the trust

The behavioral claims are why this lands, so the user must be able to trust them and go deeper. Every
claim carries a small marker (¹ ² ³) and a short **Where this comes from** list at the end. Each entry
restates, in plain language, the behavioral pattern the claim rests on — the *gift* it's the flip side
of — so the user can check it against their own self-knowledge.

- **Source the pattern, plainly.** Not "trait 7w8, score 0.31, assert-118402." Yes: "From a steady
  pattern in your profile — you explore by talking and hold your own ideas loosely."
- One or two markers per part is plenty. Don't footnote every sentence.
- **Never expose scores, framework names, or internal ids** in user-facing text. Keep the assertion
  `shortId`s for your own grounding and any widget call.

> **Where this comes from**
> ¹ A generative pattern — you explore by talking and surface options in real time.
> ² A tendency to hold your own ideas loosely, as drafts rather than commitments.
> ³ For Theo, a precise, literal read of direction — words from a lead are taken as the plan of record.

The text + sourcing is the primary artifact here. You *may* reinforce with a
`renderRelationshipDynamics` widget, but keep its statements plain and few — the widget doesn't do the
work the sourced text does.

## Path-specific principles

These sharpen the shared principles for this path:

- **Fresh every time — variants, never copies.** Write each read as if it's the first you've ever
  done, for these two specific people. Constant: real data, the arc (wiring → gap → loop → move),
  sourcing, ending on a move and a question. *Everything else varies* — the open, the framing and
  metaphors, the visual shape, the length, the labels. If a phrase recurs across reads ("trip-wire,"
  "the gap," a stock opener, the same table every time), retire it. Two reads should never feel cut
  from the same mold.
- **Contrast over assertion.** Don't just state what the other person needs — show it *against* how
  the user is wired. The gap is the lesson; a bare description of the other person isn't.
- **Plain beats elegant.** If a sentence is flowery or needs decoding, it failed. Optimize for "that's
  me" recognition, not admiration.

## Output format — pick the shape that fits

The four moves are fixed; the *shape* is not. Pick one of the templates below or invent another, based
on the question and the dynamics — a clean two- or three-way contrast wants a table; a single sharp
contrast wants arrows; someone who knows the framework wants the glance card; a nuance-heavy dynamic a
table would flatten wants labeled prose. Vary it across conversations.

Label parts naturally or skip labels entirely; never print "hook / contrast / dynamic / move" in the
output. Keep visual treatment in plain markdown — tables, bold, arrows, inline code, glyphs
(◆ · → ↔ by default; light emoji only if the user wants more color).

The three examples are each built on a **different wiring pair** and shown in a different format — they
demonstrate the *shape* (open → gap → loop → move), **not a menu of answers to match.** If your output
resembles one, you pattern-matched the example instead of reading the profile — start over from the
data.

### Format A — contrast table + loop arrows

*Debrief — "I gave Dev a detailed plan for the migration and now he's barely responding."*

**You see the risks before anyone else and spell out the plan to remove them — that thoroughness is a
strength. It's also the trip-wire.¹**

| You're wired to… | Dev's wired to… |
|---|---|
| read detail as **care** — you're clearing landmines for him | read the same detail as **distrust** — "you don't think I can figure it out"² |
| feel safer once the plan is fully specified | feel ownership only when there's room to decide the *how*³ |
| help by adding more guidance | check out when the path is dictated |

**The loop:** `detailed plan → Dev feels boxed in, pulls back → you see him stall → you add more detail to help → he disengages further`

**Next time:**
- **Hand him the outcome and the guardrails, then step back** — you own the *what*, he owns the *how*
- **Ask "how do you want me involved?"** instead of prescribing the route
- **When he goes quiet, don't fill it with more instruction** — here, quiet is "give me room," not "I'm lost"

*Where this comes from: ¹ anticipates risk and plans to de-risk · ² reads prescriptive detail as a trust signal · ³ draws motivation from autonomy and ownership*

### Format B — stacked label cards

*Debrief — "I got the team to lock the Q3 plan in the meeting; Mara said yes but now she's dragging."*

◆ **What's true about you**
You drive to closure — open loops nag at you, and getting a decision *made* feels like the progress.¹

◆ **What's different about Mara**
You read "decide now" as momentum. Mara needs to sit with it first — a quick yes from her is her
releasing the pressure in the room, not real agreement.² ³

◆ **What happens between you**
You press for the call → she says yes to end the squeeze → you bank it as alignment → she drags later → you're blindsided.

◆ **What to do**
Present, then give a "sleep on it, land it tomorrow" window · ask for her hesitation *before* you call the vote · treat a same-meeting yes from her as provisional.

*Where this comes from: ¹ drives toward closure, dislikes open loops · ² processes decisions deliberately before committing · ³ tends to accommodate in the moment to keep things moving*

### Format C — glance card (speed-read)

*Debrief — "I keep softening my feedback to Cole and nothing changes."*

**Strength → trip-wire:** to you, leading gently keeps people motivated; to Cole, the cushioning buries the actual ask.¹ ²
**Remember:** Cole runs on the bottom line — he needs the one blunt sentence *before* the warmth, or he won't clock it as the priority.³
**Break the loop:** the softer you go, the less it lands → you read "no change" as needing more tact → you soften again.
**Do:** state the one thing that has to change, plainly, first · then the support · skip the wind-up.

*Where this comes from: ¹ leads with relationship and encouragement · ² for Cole, indirectness obscures the signal · ³ orients to outcomes and the bottom line*

---

Whichever shape you choose, close the way the shared spine requires: `renderCoachingFocus` with
options specific to this conversation, then an offer of ongoing nudges and a question. Lead with the
deliverable, let the visual structure carry the load, never end on a tool recap.
