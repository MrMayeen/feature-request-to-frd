# Publishing this skill to GitHub

Everything here is a one-time setup except the release step at the end.

## 1. Before you push

Nothing, if you're publishing this repo as-is — the `LICENSE` copyright holder and the
`README.md` clone URL are already set.

**If you forked this repo**, change both to your own name and GitHub username before
publishing.

The skill itself is product-agnostic — whoever installs it runs the setup interview and
creates their own `product-config.md`, so there's nothing product-specific to strip out.

If you've been using it for your own product, check that your filled-in `product-config.md`
isn't about to be committed. The bundled `.gitignore` excludes it by default.

## 2. Create the repo

On GitHub: **New repository** → name it `feature-request-to-frd` → **Public** → do *not*
initialize with a README, license, or .gitignore (they're already here).

## 3. Push

From the unzipped folder:

```bash
git init
git add .
git commit -m "Initial release: feature-request-to-frd skill"
git branch -M main
git remote add origin https://github.com/MrMayeen/feature-request-to-frd.git
git push -u origin main
```

If you'd rather not use the terminal, GitHub Desktop works the same way: **Add local
repository** → point it at the folder → **Publish repository**.

## 4. Tag a release

```bash
git tag v1.0.0
git push origin v1.0.0
```

The included GitHub Action (`.github/workflows/release.yml`) runs on any `v*` tag. It
validates the SKILL.md frontmatter, packages the skill folder, and attaches two files to the
release:

- `feature-request-to-frd.skill` — for uploading in Claude.ai / Claude Desktop
- `feature-request-to-frd.zip` — the same archive, for anyone who prefers it

Release notes are generated from your commits. Watch it run under the **Actions** tab; it
takes under a minute.

**If the workflow doesn't run:** check **Settings → Actions → General** and confirm actions
are allowed, and that **Workflow permissions** is set to *Read and write*. The workflow
needs write access to attach files to the release.

## 5. Make it findable

- **Repo topics** (the gear icon next to About): `claude-skill`, `claude`, `anthropic`,
  `agent-skills`, `product-management`, `requirements`, `prd`, `saas`
- **Description**: "Claude Skill that turns user feature requests into developer-ready
  requirement documents — with a duplicate check first."
- Consider submitting it to community skill directories once you've used it on a few real
  requests and confirmed the output holds up.

## Releasing an update later

```bash
# edit files, then:
git add .
git commit -m "Add question bank entries for notification requests"
git push
git tag v1.1.0
git push origin v1.1.0
```

Add a matching entry to `CHANGELOG.md` in the same commit. Version numbers:

- **Patch** (v1.0.1) — typos, small wording fixes
- **Minor** (v1.1.0) — new reference material, new template sections, new questions
- **Major** (v2.0.0) — the workflow or template structure changes in a way that would
  surprise an existing user

## Privacy note

This repo is public. Keep real customer requests, internal roadmap details, and unreleased
feature plans out of it — the `.gitignore` already excludes `FRD-*.md` outside `examples/`
for exactly that reason, along with `product-config.md`. If you do want to commit a config,
make sure it contains only what's already public on your marketing site and docs.

See `SECURITY.md` for the fuller picture on customer data and connector scope.
