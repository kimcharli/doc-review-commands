---
name: skill-review
description: >-
  Evidence-based periodic review of agent skills. Finds drift from real use
  (commit forms, artifact formats, bindings that no longer resolve, owner
  corrections repeated more than once, overlapping triggers, unused skills),
  proposes ranked changes for approval, applies the approved ones (rewrites
  via skill-creator), and logs the review. Use when the user says "review my
  skills", "skill review", "revise the skills", "improve the skills", "are my
  skills still accurate", or invokes /skill-review. Not for new skills: use
  skill-creator or create-skill for those.
---

A skill is right when it matches what the owner does now. This review compares
each skill with evidence from real use and changes it only where the evidence
shows a gap. No evidence, no change.

## 1. Scope

- **Skills.** Default: every entry in `~/.agents/skills/`. The user can name a
  subset. Resolve each with `realpath`. A skill outside Git has no local
  history; review it without editing the install.
- **Skills repo.** Use the `ck-skills` checkout that maintains this review,
  not the repository of whichever skill you inspect. With a known, nonempty
  `SKILL_DIR` for `skill-review`, use `git -C "$SKILL_DIR" rev-parse --show-toplevel`
  and confirm the origin and tracked skill path. If this is an installed copy,
  ask for the checkout. Never fall back to the current project. Use the
  confirmed checkout's origin for `skill-correction` issues.
- **Since.** The date of the last entry in `<skills repo>`
  `docs/skill-reviews.md`. If there is no dated entry, ask for a start date
  (default: 90 days ago). Create a missing log only at step 7.
- **Project repos.** The repos listed by remote URL in `<skills repo>`
  `docs/skill-consumers.md`. Map each URL to a local checkout by running
  `git remote get-url origin` in the folders the user names (default
  `~/Projects`); a URL with no checkout is "not searched". If the list is
  missing, search those folders for an `AGENTS.md` with a `## Skill bindings`
  section and create it at step 7.
- **Argument repos.** The user can pass more project repos as arguments
  (local paths), for example private or internal repos. Review them like
  listed repos, but never write their name, URL or path, or the names of
  their repo-local skills, in any `<skills repo>` file.
- **Repo-local skills.** Also review every `.agents/skills/*/SKILL.md` in
  each project repo. Check the real target of each link before assigning ownership.

### Classify before proposing changes

For each skill, compare its resolved path, tracked files, origin, install
metadata and any `UPSTREAM` record. Report the class and edit target in
the findings. Directory names and a Git parent alone are not proof.

| Class | Evidence and action |
| -- | -- |
| Repo-local | The project maintains the source. Keep changes in that project. |
| Vendored | A tracked copy under `plugins/upstream/skills/<name>/` has verified provenance. Review local patches and upstream drift here. |
| Owned | The skills repo maintains the original. Edit that tracked source. |
| External | A known third party maintains it. Recommend an upstream fix or a separately approved import. Do not patch the installed copy. |
| Unmanaged | Origin is missing, conflicting or unverifiable. Report what is missing and stop edits to that skill. |

An upstream pin on an installed copy does not make it vendored. Compare
copies with the authoritative source before editing or reinstalling. If a
vendored copy lacks required records, flag the gap rather than treating it
as owned. Review a shared target once, not once per symlink.

## 2. Evidence (read only)

Collect per skill. Run read-only commands only.

**Static**

- Frontmatter parses; `name` equals the folder name; `description` is at most
  1024 characters.
- Every file, script and skill that the body names exists.
- Every required `<key>` (not marked `optional`) has a row in each repo's
  `### <skill>` bindings table, and every row in the table is used by the
  skill.
- Each listed repo still has the `### <skill>` tables the list names. A
  mismatch is a `broken binding` finding.
- The first word of each command in a binding resolves (`command -v <word>`,
  or the file exists for a path). Do not run a bound command, also not with
  `--help`: a tool that ignores unknown flags runs for real.

**Use**

- `git log --since=<since>` in each project repo: count commits that match the
  skill's commit forms. Note forms the owner used instead.
- Compare the last 2–3 artifacts the skill makes (plan files, lab-log
  sections, recaps, decision records) with the skill's template. Drift needs
  2 or more instances; one is noise.
- No use since the last review: a merge or retire candidate, not a defect.

**Corrections**

- `git log -p --since=<since> -- AGENTS.md` in each repo (binding rows and
  "Notes" rows included), the lines dated after `<since>` in `<skills repo>`
  `docs/lessons-learned.md` `## Skill corrections`, and notes in
  `specs/NEXT.md`: rules added after a skill ran are corrections the skill
  missed.
- Open issues labelled `skill-correction` on the upstream, when `gh` is
  available (`gh issue list --repo <upstream> --label skill-correction`).
  Without `gh`, say so in the findings.
- Ask the user one question: "What did you correct more than once?"

**Triggers and size**

- Two descriptions that match the same request.
- Steps that restate `AGENTS.md` or another skill: replace with a pointer.
- Repo-specific values (paths, hostnames, commands) in a global skill: move to
  the repo's bindings.

## 3. Findings

One table, ranked by impact:

| # | Skill | Kind | Evidence | Proposed change |
| -- | -- | -- | -- | -- |

Kinds: `broken binding`, `drift`, `gap`, `correction`, `trigger`, `trim`,
`move to bindings`, `merge/retire`. Evidence cites commits, files or the
user's answer. Include the class and proposed edit target in each row.
Label inferences as inferences. End with a line on what was not
checked (for example: no repos searched for skill X, a bound command not found).

## 4. Approval

Ask the user per row. A row without an answer means no change. A name or
`description` change, a merge or a retirement needs an explicit OK, even if
the user approved "all". Ask separately before importing a third-party
skill, updating its pin, publishing a correction or replacing an install.

## 5. Apply

- Small edits (a step, a commit form, a binding row): edit directly.
- Rewrites and `description` changes: use `skill-creator` if it is installed;
  if not, edit directly and say so.
- A fact true for one repo goes in that repo's bindings. A lesson that applies
  to 2 or more repos is a candidate for the authoritative skill, not an
  exception to the ownership and approval rules.
- Edit only the approved source from step 1, never through an install link.

### Third-party imports and updates

1. Prefer an upstream fix. For a reusable change that needs local maintenance,
   show the reason, owner, source, proposed pin, license obligations, patch
   and destination. If modification or redistribution rights are unclear,
   stop. Do not import an entire repository or nest a Git clone.
1. After approval, copy only the selected skill and required resources from
   the verified revision into `plugins/upstream/skills/<name>/`. Keep it
   self-contained. Include these records alongside `SKILL.md`:
   - `UPSTREAM`: canonical repository URL, full commit SHA and source subdirectory.
   - `LICENSE` and required notices or attribution, including bundled assets.
   - `PATCHES.md`: each intentional change, why it exists, how to verify it
     and any upstream issue or fix. Do not include private project details.
1. On review, compare the recorded revision, maintained tree and proposed
   upstream revision. Report upstream drift and unrecorded local changes.
   If the source cannot be checked, report drift as unknown. Do not replace
   files with an upstream snapshot. Resolve conflicts with the owner and
   recheck licenses, notices and dependencies before updating the pin.
1. Validate the merged skill and its resources before accepting the new
   pin and patch record together. An import does not authorize marketplace
   publication or installation. For an approved development install, link
   only that skill; preserve any existing local changes first.

## 6. Validate

- Repeat the static checks of step 2 for each changed skill.
- In the skills repo: `uvx pre-commit run --files <changed files>`.
- Optional: run the changed skill once on a real request and compare the
  result with the change.

## 7. Record

Update `docs/skill-consumers.md` if a listed repo or a binding table was
added or removed. Never add an argument repo. Append to the skills repo's `docs/skill-reviews.md`:

```markdown
## <YYYY-MM-DD>

- Skills: <shareable names and classes; counts only for private skills>
- Repos searched: <listed repo URLs>, plus <N> argument repos (not named)
- Since: <date>
- Changed: <#row: one line each>
- Rejected or deferred: <#row: reason>
- Next review: <date + 30 days>
```

Before recording a correction, show the sanitized wording and destination
for approval. Omit private names, URLs, paths, source material, commands,
secrets and identifying details from all shared records and issues.

Follow the skills repo's own rules (version bump, `CHANGELOG.md`, README).
Commit each repo separately, with explicit `git add` paths. Ask before each
commit. Then close each `skill-correction` issue the review applied or
rejected, with a comment naming the commit or the reason.

## Do not

- Change a skill without evidence from step 2.
- Rename, merge or delete a skill without an explicit OK.
- Run a bound command to test a binding.
- Back-fill a repo's stale records during the review: report them as a
  finding.
