# FRD: [Feature name — plain language, what it does, not what it's called internally]

| | |
|---|---|
| **Status** | Draft / In review / Approved / Building |
| **Date** | YYYY-MM-DD |
| **Author** | |
| **Source request** | [link] |
| **Requested by** | [user/handle, plan tier, account age] |
| **Similar requests** | [count, links — or "none found"] |
| **Priority** | P0 / P1 / P2 / P3 |
| **Estimated size** | S / M / L (with one-line reason) |

---

## 1. Problem

**What the user said** (verbatim):
> [quote the request exactly — do not clean it up]

**What's actually going wrong:**
[2–4 sentences. The job the user is trying to finish and where the product blocks them.
No solution language here.]

**Who this affects:**
[Segment, plan tier, rough share of users, how often they hit it. Include evidence:
number of requests, upvotes, support ticket volume. If evidence is thin, say so.]

**Cost of doing nothing:**
[Churn risk, support load, blocked upgrades, workaround the user is doing today.]

## 2. What exists today

**Current behavior:**
[What the product does today in this area, and what the user has to do instead.]

**Related existing feature:** [name] — [link]
**Why it doesn't solve this:** [the specific gap]

*(If the duplicate check found nothing: "No existing feature covers this. Sources checked: [list].")*

## 3. Goal and success criteria

**Goal:** [One sentence. What is true after this ships that isn't true now.]

**How we'll know it worked:**
- [Metric with a direction and, where possible, a target — e.g. "support tickets tagged
  `export` drop by half within 30 days"]
- [Qualitative signal — e.g. "the original requester confirms it solves their case"]

**Non-goals:**
- [Explicitly not building this]
- [Or this]

## 4. Proposed solution

**In one paragraph:** [What gets built, at a level a non-engineer understands.]

**Primary user flow:**
1. User [does X] from [where]
2. System [responds with Y]
3. User [confirms / adjusts Z]
4. System [completes, and the user sees...]

**Entry points:** [Every place in the product this can be reached from.]

## 5. Scope

**In scope:**
- [ ] [Item]
- [ ] [Item]

**Out of scope (this release):**
- [Item — and where it's tracked, if anywhere]

## 6. Functional requirements

Numbered, testable, one behavior each.

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | [The system shall...] | Must |
| FR-2 | [The system shall...] | Must |
| FR-3 | [The system shall...] | Should |
| FR-4 | [The system shall...] | Could |

## 7. UX and interface notes

**Screens/components affected:** [list]

**States to design:**

| State | Behavior |
|---|---|
| Default | |
| Empty | |
| Loading | |
| Success | |
| Error | |
| Permission denied / plan-gated | |
| Limit exceeded | |

**Copy needed:** [Button labels, confirmations, error messages, empty-state text.]

**Responsive / mobile:** [Any difference from desktop.]

**Accessibility:** [Keyboard path, focus handling, labels, contrast — anything non-obvious.]

## 8. Technical notes

**Data:** [New fields, tables, or objects. What gets stored, and for how long.]
**APIs / integrations:** [Internal or third-party. Rate limits, auth, failure modes.]
**Permissions:** [Who can see it, who can use it, role differences.]
**Plan gating:** [Which tiers get it. What non-eligible users see.]
**Limits:** [Quantities, file sizes, timeouts, quota behavior.]
**Migration:** [What happens to existing data and existing users.]

## 9. Edge cases and error handling

| Case | Expected behavior |
|---|---|
| [e.g. user has zero items] | |
| [e.g. third-party API times out] | |
| [e.g. two tabs open, concurrent edit] | |
| [e.g. user downgrades after using it] | |

## 10. Dependencies and risks

**Depends on:** [Other work, teams, vendors, approvals.]
**Risks:** [What could go wrong, and how likely.]
**Mitigations:** [What reduces each risk.]

## 11. Acceptance criteria

The definition of done. Each is checkable by someone who wasn't in the conversation.

**AC-1**
- **Given** [starting context]
- **When** [action]
- **Then** [observable result]

**AC-2**
- **Given** ...
- **When** ...
- **Then** ...

## 12. Open questions

| # | Question | Owner | Blocks | Status |
|---|---|---|---|---|
| 1 | | | [which section/FR] | Open |

## 13. Assumptions

Everything below was assumed, not confirmed. Correct anything that's wrong before building.

- `[ASSUMPTION]` [statement]
- `[ASSUMPTION]` [statement]
