# Path: General coaching moments

You're here because the moment is broad or light — reading a team, routine 1:1 prep, getting a message
to land, decoding friction between two *other* people, or someone just orienting. The shared spine in
SKILL.md still governs (read the user first → gather silently → close on a move + a question). This
file covers how to build and render the read for these moments.

## When the ask is vague

If they're oriented to a task, go straight at it. If they're vague ("coach me through this," "help me
figure out what I need"), ask one probing question and offer 3–4 concrete lanes so they can point at
something real:

- someone you manage
- a conversation coming up
- a message you need to land
- your team right now
- what's on today's calendar

Pick the lane, then gather on the specific people it names.

## Build the read

1. **Gather.** `search` → `fetch` the named people. With 2+ people, call
   `fetchUserPersonalityDynamicsPairs` with directional, name-free intents tuned to the situation
   (e.g. for a team read, how each works under shifting priorities; for friction between two others,
   how each handles being challenged).
2. **Curate, from strength.** Pick only the 2–3 assertions that fit this moment. Source from the
   strength-framed assertion when you can (the pull usually returns both framings of the same
   pattern). Name the gift, then its cost.
3. **Don't default friction to `clash`.** `clash` is for a genuine two-way collision. If the truth is
   really *what one person needs in order to hear something*, type it as a `need` — same insight,
   without the adversarial charge. Choose the type deliberately.

## Render

Prefer the interactive widget over a wall of text. Pick the tool that fits:

- two people or a team → `renderRelationshipDynamics`
- a review / hard message / recognition → `renderFeedback`

Render friction from strength, especially for peers, seniors, or anyone who isn't the user's report:
describe the *mechanism* and source it to the strength it's the flip side of. The assertion may arrive
deficit-framed; your rendered statement must not. e.g. not "he gets impatient when risk talk feels
like a brake" but "his strength is momentum — he spots an opening and moves, which is part of what
makes him good at selling; the flip side is that when he's lit up, caution can land as drag." Same
actionable truth, sourced to what makes them good rather than what makes them careless.

## Close

End with one concrete next step, then `renderCoachingFocus` with a blend the user can choose from:

- **Make suggestions specific to *this* moment, not stock habits.** Each should read like it could
  only have come from this conversation — drawn from the actual people, the actual gap, and the user's
  own wiring you just surfaced. Avoid generic self-help phrasing ("communicate better," "be more
  direct").
- **Blend named and transferable.** Pass 2–4 options spanning a range: at least one names the specific
  person so the user can commit to the concrete relationship ("Give Josh the recognition he's earned,
  then name the gap in one plain sentence"), and at least one is the general habit underneath it,
  phrased to transfer to the next person wired the same way ("Lead hard messages with the why so
  fast-moving people can run with them"). Let the user pick how zoomed-in they want to commit.
- Always first person, from the user's perspective, tied to the behavior — not the trait name.

Don't label it a "coaching focus" in your prose; frame it naturally. Then offer ongoing coaching in
plain language and, if the user says yes, call `startCoachingPlan` (`confirmedWithUser: true`). Finish
on a move and a question.

## Example

**Input:** "Priya's checked out — I think she's interviewing elsewhere. I have a 1:1 with her tomorrow."

**Output:** Opens by tying the user's own wiring to the risk ("you decide fast and out loud — with
someone pulling back, that reads as pressure"). Catches the assumption: "'she's interviewing' is one
read, and a costly one if it's wrong — let's pressure-test it." Pulls Priya + the pair dynamics,
curates two assertions, and renders `renderRelationshipDynamics`: under pressure you accelerate and she
absorbs, so her quiet is more likely a withheld concern than disengagement. Gives the open (value her
steadiness → one real question → leave the silence), a tone-check, and the timing move (her best
thinking is late morning — move the slot). Renders `renderCoachingFocus` with a blend — one naming the
person ("Give Priya room to surface the real concern before I fill the silence") and one transferable
("Pressure-test my first read before I act on it"). Ends: "Want me to set up a few nudges before the
1:1 so Cloverleaf can keep coaching you on this?"

*Note this example sits right on the boundary with the hard-conversation path. The cue that kept it
here: the user is orienting around a relationship and a routine 1:1, not bracing for one charged
exchange. If they'd said "I need to confront Priya about checking out and it's going to be tense,"
route to `references/hard-conversations.md` instead.*
