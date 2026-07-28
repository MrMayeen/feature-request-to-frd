# Question bank

Questions worth asking, grouped so you can pull a batch that maps to the gaps in the draft.

**Contents**
- [How to ask](#how-to-ask)
- [Round 1: the questions that change the shape of the build](#round-1-the-questions-that-change-the-shape-of-the-build)
- [By FRD section](#by-frd-section)
- [By request type](#by-request-type)
- [Questions to answer yourself](#questions-to-answer-yourself)

## How to ask

- 3–6 per batch, numbered, so answers can come back as "1. yes 2. B 3. all plans."
- Lead with the ones that change what gets built, not the ones that polish it.
- Offer a default or a multiple choice wherever you can. Confirming a default takes a
  second; composing an answer from scratch takes a minute.
- Skip anything the source request or the product config already answers.
- If an answer contradicts something earlier, surface it rather than quietly picking one.

## Round 1: the questions that change the shape of the build

Ask these first — the answers often collapse or redirect the whole request.

1. Is this one user asking, or have others asked? (Drives priority and whether to build the general case or the specific one.)
2. What is the user doing today instead? (A tolerable workaround changes urgency; a painful one is the strongest argument for building.)
3. Do we want to solve the problem they described, or ship the solution they proposed? (They are frequently different.)
4. Is this available on all plans, or is it a paid-tier feature? (Changes UI, permissions, and often the business case.)
5. What's the smallest version that would make this user say "yes, that solves it"?
6. Is there a deadline, customer commitment, or renewal riding on this?

## By FRD section

### Problem (§1)
- Which segment hits this — new users, power users, a specific plan, a specific source type?
- How often does it come up: daily, per post, once at setup?
- Has anyone churned or threatened to over this?
- Is this blocking an upgrade or a renewal?

### What exists today (§2)
- Is the related feature I found actually what they mean, or something different?
- If it exists, could they not find it, or did they find it and it didn't work?
- Has this been built and rolled back before? Why?

### Goal and success (§3)
- What number should move if this works?
- What would tell us this was a mistake?
- Is there anything we're deliberately *not* solving here?

### Solution (§4)
- Where in the product does the user start this — which screen?
- Should this be automatic, or something the user triggers?
- Does the user need to configure it once, or every time?
- What should happen for existing users on day one — nothing, a banner, a migration?

### Scope (§5)
- Web only, or mobile and API too?
- Does this need to work for content created before the feature shipped?
- What are we consciously deferring to v2?

### UX (§7)
- Do mockups exist, or is the developer designing this?
- What does the user see when there's nothing to show yet?
- What does the error say, in the actual words we want on screen?
- What do users on non-eligible plans see: hidden, or visible with an upgrade prompt?

### Technical (§8)
- Any third-party service involved? What happens when it's down or rate-limited?
- New data being stored? Who can see it, and how long do we keep it?
- Are there limits — file size, item count, requests per day? What happens at the limit?
- Does this touch billing, auth, or anything with security implications?

### Edge cases (§9)
- Zero state: what if the user has no posts, no sources, no connected accounts?
- Concurrency: two tabs, two team members, same object?
- What if the user downgrades or cancels after using this?
- What if the input is malformed, huge, or in an unexpected language?

### Acceptance (§11)
- What's the one demo that proves this is done?
- Is there a case where this "works" but we'd still call it a failure?

## By request type

**Integration / third-party connection**
Which specific service and API version? Auth method — OAuth, API key, both? What data flows
which way? One-time sync or continuous? What happens when the connection expires or the
user revokes access? Who pays for the third-party usage?

**AI / generation quality**
What did the output look like, and what did the user want instead? Is this a prompt change,
a model change, or a new control surfaced to the user? Should the user be able to steer it
(tone, length, style) or should it just be better by default? How do we evaluate that it
improved — sample outputs, side-by-side, user rating?

**Export / import / data portability**
Exact format and, if it matters, the exact schema? What's included versus omitted —
images, metadata, drafts, revision history? Sync or background job with an email link?
What's the maximum size we support, and what happens past it?

**Billing / plans / limits**
Which tiers? What happens mid-cycle — immediate or next renewal? Prorated? What does a user
at the limit see, and can they buy more? Does this need finance or legal sign-off?

**Editor / writing experience**
Does this change stored content or only the view? Does it need undo? Does it work in every
editing context or only some? Any conflict with existing shortcuts or formatting?

**Automation / scheduling**
What triggers it? Can the user pause, edit, or cancel a scheduled run? What happens if a run
fails — retry, skip, notify? Timezone handling? What's the maximum number of active
automations?

**Notifications**
Which channel — in-app, email, push? Can users turn it off, and at what granularity?
What's the frequency cap? What does the message actually say?

## Questions to answer yourself

Don't spend the user's attention on these — work them out and confirm as `[ASSUMPTION]`:

- Anything already stated in the source request
- Anything in the product config
- Standard platform behavior (a destructive action gets a confirmation; a long job gets a
  loading state; a form validates before submit)
- Obvious downstream implications of an answer already given
- Naming and copy — draft it and let the user edit rather than asking them to write it
