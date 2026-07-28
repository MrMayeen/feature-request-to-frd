# Getting the request

Load this when a link doesn't fetch, or when the request lives in a tool that needs a
connector.

## The order to try

1. **Direct fetch.** Always try first — it's free and instant when it works.
2. **A connector**, if one is available for that tool.
3. **Ask the user to paste.** Always works, costs the user ten seconds.

Don't spend more than one failed attempt per path. Two failed fetches followed by "could you
paste it?" wastes less of the user's time than five clever retries.

## What fetches publicly

Usually works: public Canny boards, public Discord threads with a shared invite, GitHub
issues on public repos, public forum posts, Reddit, X/Twitter, public Notion pages, public
Trello boards, product review sites.

Usually doesn't: Intercom conversations, Zendesk tickets, Slack (any workspace), Linear,
Jira, private Notion, HubSpot, Front, Help Scout, internal admin tools, anything on
`localhost` or a VPN.

If the fetch returns a login page, a consent wall, or an empty shell, treat it as a failure
immediately rather than trying variations of the URL.

## Connectors

Before falling back to paste, check whether a connector for that tool is already available
in this conversation. If one is, use it — it pulls the message plus surrounding thread,
which is usually richer than what the user would paste.

If no connector is available but one exists for the tool, mention it **once**:

> This is a Slack link and I can't read Slack directly right now. If you connect the Slack
> connector I can pull the thread myself next time — for now, paste the message and I'll
> keep going.

Then continue with paste. Never block the task on connecting something. Never suggest the
same connector twice in one conversation.

### Slack specifically

Slack links look like `https://[workspace].slack.com/archives/C01234567/p1234567890123456`.
These never fetch publicly, even from a workspace the user belongs to.

With the Slack connector available, the relevant tools are `slack_read_thread`,
`slack_read_channel`, and `slack_search_public_and_private`. Use them like this:

- Resolve the permalink to its channel and message, then **read the whole thread, not just
  the linked message.** Feature requests in Slack are conversations: the request, three
  "+1"s, someone describing their workaround, a teammate noting a constraint. All of it
  belongs in the FRD, and the thread is where the "how many people asked" evidence lives.
- Note reactions — a 👍 count is upvote data.
- Capture who posted, and whether they're a customer or a teammate relaying one. A
  teammate's paraphrase is secondhand; label it that way rather than quoting it as the
  customer's own words.
- One search for near-duplicate requests in the same channel is worth it — evidence for the
  Problem section. One query, not an investigation.

The connector can also post messages. Don't. This skill reads; writing to a user's
workspace is never part of producing a requirements document.

### Other tools worth checking for

Linear, Jira, Notion, Intercom, Zendesk, GitHub, Google Drive, Gmail — the same pattern
applies. Use what's there, mention what would help once, fall back to paste.

## The paste fallback

Ask for the message text, and for whatever context the source shows that the text alone
won't: who asked, their plan, when, and how many others asked the same thing. A screenshot
works fine too.

Then confirm the essentials back in one line before moving on — misreading a pasted
fragment is easy, and the whole document is built on it.

## Multiple requests at once

If several requests are shared together, ask whether they're one feature or several before
writing anything. Related requests often collapse into a single better-scoped feature; unrelated
ones deserve separate documents. Guessing wrong here wastes an entire pass.

## Handling customer data carefully

These messages contain real customers' words, names, and sometimes account details.

- Keep the verbatim quote — it's the evidence the document rests on.
- Use handles or first names, not full contact details. Email addresses, phone numbers,
  account IDs, and billing information don't belong in a spec that gets pasted into tickets.
- If a message contains credentials, API keys, or payment details, leave them out and say you
  did.
