# First-run setup

Runs once. The goal is a saved `product-config.md` so every later run skips straight to
work. Keep it short — this is a setup step standing between the user and the thing they
actually asked for.

## Open with context, not a form

Say roughly: *"Looks like this is the first time using this skill here. I need a few things
about your product — mainly where your docs live, so I can check whether a requested feature
already exists. Takes about two minutes, and I'll save it so I never ask again."*

Then offer the shortcut: **ask for the product URL and research it yourself first.** Fetch
the marketing site, look for a help center, docs, changelog, and pricing page, and draft the
feature inventory from what's public. Then present the draft for correction. Correcting a
draft takes a fraction of the time filling a blank form does, and users are far more willing.

## What to ask

Ask in two batches. Batch one is required; batch two is optional and can be skipped with
"I'll fill these in later."

**Batch 1 — needed for the duplicate check**

1. Product name and URL?
2. In one line, what does it do and who uses it?
3. Where do your docs live — help center, knowledge base, docs site? (Paste any URLs; I'll
   find the rest.)
4. Is there a public changelog, release notes, or roadmap? (This is the single best source
   for "did we already ship this?")

**Batch 2 — improves the FRD, not required to start**

5. What are your plan tiers called, exactly as they appear in-app?
6. Who reads the FRD — in-house developers, an agency, contractors?
7. What's the stack, roughly?
8. Where do feature requests come from — Intercom, Canny, Slack, Discord, email?
9. Any in-app terminology you want used consistently? ("post" not "article")

If the user only answers batch 1, write the config with the rest marked `[TO FILL]` and move
on. An 80%-complete config beats a stalled setup, and the gaps surface naturally later.

## Then write the file

Fill `assets/product-config-template.md` with the answers plus whatever the research turned
up, and save it to the **first writable location** in this list:

1. `product-config.md` in the current working directory or project root
2. `.claude/product-config.md`
3. `product-config.md` inside this skill's directory

Tell the user in one line where it landed and that it's editable.

**If nothing is writable** — which is the case in most chat interfaces — output the completed
config in a code block and explain the three ways to keep it:

- Save it as `product-config.md` in the project or repo where this skill is used *(best —
  it's then version-controlled alongside the skill)*
- Add it to a Claude Project's instructions or knowledge files, so every chat in that project
  starts with it *(best for chat-only use)*
- Paste it at the start of a conversation when using the skill ad hoc

Be straight about the constraint: skills are read-only in most chat interfaces, so "ask once
and never again" depends on saving the file somewhere that persists. Don't promise
persistence the environment can't deliver.

## Keeping it current

Mention once, then drop it: the feature inventory goes stale as the product ships, and a
stale inventory produces confident wrong verdicts. When a duplicate check turns up something
the config didn't list, offer to add it — that's how the file stays alive without anyone
maintaining it deliberately.
