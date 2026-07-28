# Quality checklist

Run this line by line before delivering the FRD, in Step 4. Report the result to the user
honestly — a checklist that always comes back clean isn't being used.

## Sourcing

- [ ] The verbatim user quote is present and unedited
- [ ] Every link in the document was actually retrieved, not constructed from a guess
- [ ] Nothing is stated as fact that came from the assistant rather than the user, the
      source request, or a retrieved page
- [ ] The duplicate check verdict is in the document, with the sources that were checked

## Completeness

- [ ] Every template section is present and filled
- [ ] No "TBD" or "[...]" anywhere outside §12 Open Questions
- [ ] Every open question has an owner and names what it blocks
- [ ] Every assumption is labelled `[ASSUMPTION]` inline and repeated in §13

## Buildability

- [ ] Each functional requirement describes one behavior
- [ ] Each functional requirement is testable — you can say how it would be demonstrated
- [ ] Priorities are assigned, and not everything is Must
- [ ] Acceptance criteria use concrete values, not placeholders
- [ ] At least one acceptance criterion covers a failure path
- [ ] All states in §7 are specified, including empty, error, and plan-gated
- [ ] Limits, permissions, and plan gating are pinned to specifics
- [ ] Third-party failure behavior is defined, if any third party is involved
- [ ] Out-of-scope items are listed explicitly

## Language

- [ ] No vague qualifiers: fast, easy, intuitive, robust, seamless, various, etc.
- [ ] In-app terminology matches the product config
- [ ] The Problem section contains no solution language
- [ ] The Solution section contains no requirements the user never asked for and the team
      never decided

## The final read

Read the document once as if you were the developer, with no memory of the conversation.

- [ ] Could you start building on Monday without asking a question that isn't already in §12?

If the answer is no, you have another round of questions to ask. Go back to Step 3.
