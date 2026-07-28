# FRD: Bulk export of published posts

*This is an illustrative example showing the expected output shape. The request, the user,
and the answers below are invented for demonstration — don't treat any of it as real
Blogify product information.*

| | |
|---|---|
| **Status** | Draft |
| **Date** | 2026-07-28 |
| **Author** | Shahriar Mayeen |
| **Source request** | https://example-support-tool.com/conversations/48219 |
| **Requested by** | @creator_dana — Pro plan, 8 months, 140 posts |
| **Similar requests** | 3 (ticket #4102, #4460, Discord #feature-requests 2026-06-12) |
| **Priority** | P2 |
| **Estimated size** | M — new background job and a new settings surface; no third parties |

---

## 1. Problem

**What the user said** (verbatim):
> is there any way to download everything at once? i have 140 posts and im clicking export
> on each one to move them to my new site. this is going to take me all day

**What's actually going wrong:**
Export is a per-post action. Users migrating to another platform, archiving, or handing
content to a client have to repeat it once per post. The cost scales linearly with how much
someone has used the product, so the most engaged accounts are penalized hardest.

**Who this affects:**
Accounts with more than ~20 posts. Three requests in the last two months, all from Pro or
agency accounts. Support estimates 1–2 mentions per month, usually alongside a migration
or a client handoff.

**Cost of doing nothing:**
Shows up most often when a user is already leaving or handing work to a client — the moment
where friction is least affordable. Current workaround is per-post clicking, which one user
abandoned partway through.

## 2. What exists today

**Current behavior:**
Single-post export to PDF and DOC from the post editor, and copy-to-clipboard. No
multi-select anywhere in the post list.

**Related existing feature:** Per-post PDF/DOC export — [link to help doc]
**Why it doesn't solve this:** It handles one post per action, with no selection UI and no
way to queue.

Duplicate check verdict: **Partially exists.** The export capability and file generation are
built; the gap is selection and batching.

## 3. Goal and success criteria

**Goal:** A user can export all or a chosen subset of their posts in one action.

**How we'll know it worked:**
- Export-related support tickets mentioning "all" or "bulk" drop to near zero within 60 days
- The original requester confirms it covers their migration case
- At least 10% of accounts with 20+ posts use it within the first quarter

**Non-goals:**
- Direct publishing/migration to another platform (export only)
- Scheduled or recurring exports
- Exporting analytics or comment data

## 4. Proposed solution

**In one paragraph:** Add multi-select to the post list with a Select All option and an
Export action. Selections up to 25 posts export immediately as a download; larger selections
run as a background job and email a download link when ready.

**Primary user flow:**
1. User opens the post list and enables selection mode
2. User checks individual posts, or uses Select All
3. User clicks Export and picks a format (PDF, DOC, Markdown)
4. Under the threshold: file downloads directly. Over it: confirmation appears explaining
   the export will be emailed
5. User receives an email with a link to a ZIP archive

**Entry points:** Post list (web). `[ASSUMPTION]` Not exposed via API in this release.

## 5. Scope

**In scope:**
- [ ] Multi-select in the post list, including Select All
- [ ] Export in PDF, DOC, and Markdown
- [ ] Synchronous export up to 25 posts
- [ ] Background export with emailed link above 25 posts
- [ ] Exports list showing recent exports and their status

**Out of scope (this release):**
- Images exported as separate files (they stay embedded)
- Draft posts (published only)
- API endpoint for bulk export
- Custom file naming templates

## 6. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | The post list supports selecting multiple posts via checkbox, with a Select All control that selects every post matching the current filter | Must |
| FR-2 | The Export action is disabled while zero posts are selected | Must |
| FR-3 | Selections of 1–25 posts generate a file and download it directly in the browser | Must |
| FR-4 | Selections above 25 posts create a background export job and return the user to the post list with a confirmation | Must |
| FR-5 | On completion of a background job, the system emails the requesting user a link to a ZIP archive, valid for 7 days | Must |
| FR-6 | Exports appear under Settings → Exports with status (queued, running, ready, failed, expired) and are retained for 30 days | Must |
| FR-7 | Each exported post retains its headings, inline images, and meta description | Must |
| FR-8 | A user may have one background export running at a time; a second attempt shows "An export is already in progress" | Should |
| FR-9 | Markdown exports use one `.md` file per post inside the ZIP, named `[slug].md` | Should |

## 7. UX and interface notes

**Screens/components affected:** Post list, new Settings → Exports page, transactional email
template.

**States to design:**

| State | Behavior |
|---|---|
| Default | Checkboxes hidden until selection mode is enabled |
| Empty | Fewer than 2 posts: selection mode is unavailable |
| Loading | Sync export: button shows a spinner, disabled, up to 30s |
| Success (sync) | Browser download begins; toast: "Exported 12 posts" |
| Success (async) | Toast: "We'll email you when your export is ready" |
| Error | Toast: "Export failed — nothing was changed. Try again" with a retry action |
| Permission denied / plan-gated | Not applicable — available on all plans `[ASSUMPTION]` |
| Limit exceeded | Above 500 posts: "Exports are limited to 500 posts at a time" with the selection preserved |

**Copy needed:** Selection-mode toggle label, Export button, format picker labels, the four
toasts above, email subject and body.

**Responsive / mobile:** Selection mode available; format picker becomes a bottom sheet.

**Accessibility:** Checkboxes reachable and toggleable by keyboard; Select All announces the
resulting count; selection count is in a live region.

## 8. Technical notes

**Data:** New `exports` record — id, user_id, status, format, post_count, file_url,
expires_at. Generated archives deleted after 30 days.
**APIs / integrations:** Existing transactional email provider. No new third parties.
**Permissions:** Users export only their own posts. Team accounts: `[ASSUMPTION]` members
export only posts they authored — needs confirming.
**Plan gating:** All plans `[ASSUMPTION]`.
**Limits:** 500 posts per export; one concurrent background job per user.
**Migration:** None — operates on existing posts.

## 9. Edge cases and error handling

| Case | Expected behavior |
|---|---|
| A selected post is deleted before the job runs | Skip it; note the skipped count in the email |
| Job fails midway | Mark failed, email nothing, show retry in Settings → Exports |
| User clicks an expired link | Page explains the link expired and offers to re-run the export |
| User selects all, then filters the list | Selection resets, with a toast explaining why |
| Account cancelled while a job is queued | Job is cancelled; no email sent |

## 10. Dependencies and risks

**Depends on:** A background job runner. Confirm whether one exists — if not, this is the
largest part of the work.
**Risks:** Large exports could load the PDF renderer heavily during peak hours. Email
deliverability determines whether users ever get their file.
**Mitigations:** Rate-limit to one concurrent job per user; surface the download in
Settings → Exports so the email isn't the only path.

## 11. Acceptance criteria

**AC-1 — sync path**
- **Given** a user with 12 published posts
- **When** they select all and export as PDF
- **Then** a single PDF containing all 12 posts downloads within 10 seconds, each post
  starting on a new page with headings and images intact

**AC-2 — async path**
- **Given** a user with 140 published posts
- **When** they select all and export as Markdown
- **Then** they see "We'll email you when your export is ready," and within 15 minutes
  receive an email linking to a ZIP containing 140 `.md` files

**AC-3 — failure path**
- **Given** a background export that fails during generation
- **When** the user opens Settings → Exports
- **Then** the export shows "Failed" with a Retry action, and no email was sent

**AC-4 — limit**
- **Given** a user with 600 published posts
- **When** they select all and click Export
- **Then** they see "Exports are limited to 500 posts at a time" and their selection is
  preserved

## 12. Open questions

| # | Question | Owner | Blocks | Status |
|---|---|---|---|---|
| 1 | Does a background job runner already exist? | Dev | §10, sizing | Open |
| 2 | For team accounts, can members export posts they didn't author? | Mayeen | §8, FR-1 | Open |
| 3 | Should drafts be included, given several requesters are migrating? | Mayeen | §5 | Open |

## 13. Assumptions

- `[ASSUMPTION]` Available on all plans, not gated to paid tiers
- `[ASSUMPTION]` Published posts only; drafts excluded
- `[ASSUMPTION]` No API endpoint in this release
- `[ASSUMPTION]` Team members export only their own posts
- `[ASSUMPTION]` 25 posts is the right sync/async threshold — should be validated against
  actual PDF generation time
