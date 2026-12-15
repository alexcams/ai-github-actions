---
inlined-imports: true
name: "Skill Sync"
description: "After a merge, check whether an AI agent skill in another repository is out of date, and open or update one draft PR for it"
imports:
  - gh-aw-fragments/rigor.md
  - gh-aw-fragments/formatting.md
  - gh-aw-fragments/mcp-pagination.md
engine:
  id: copilot
  copilot-sdk: true
  version: "1.0.98"
  model: ${{ inputs.model }}
on:
  stale-check: false
  workflow_call:
    inputs:
      model:
        description: "AI model to use"
        type: string
        required: false
        default: "gpt-5.3-codex"
      merged-pr-number:
        description: "Merged PR in the calling repository to evaluate"
        type: string
        required: true
      skill-repository:
        description: "Repository that holds the skill (owner/repo)"
        type: string
        required: false
        default: "alexcams/kibana"
      skill-base-branch:
        description: "Branch of the skill repository that skill PRs target"
        type: string
        required: false
        default: "demo/skill-sync-copilot"
      skill-paths:
        description: "Files the agent learns from, one path per line: the skill, its tools' descriptions and any prompt they use"
        type: string
        required: false
        default: |
          x-pack/platform/plugins/shared/streams/server/agent_builder/unit/unit_skill.ts
          x-pack/platform/plugins/shared/streams/server/agent_builder/unit/tool_ids.ts
          x-pack/platform/plugins/shared/streams/server/agent_builder/unit/design_unit_tool.ts
          x-pack/platform/plugins/shared/streams/server/agent_builder/unit/get_unit_tool.ts
          x-pack/platform/plugins/shared/streams/server/agent_builder/unit/get_unit_stats_tool.ts
          x-pack/platform/plugins/shared/streams/server/lib/unit_copilot/design_unit_prompt.ts
      component-name:
        description: "Public name for the calling repository's component, used in the public skill PR"
        type: string
        required: false
        default: "the Streams backend"
      source-kind:
        description: "What the calling repository is: implementation (code that ships the behaviour) or spec (decisions that describe how it must behave)"
        type: string
        required: false
        default: "implementation"
      implementation-pieces:
        description: "The pieces a feature can need before users get it, one per line, used as the rows of the status table"
        type: string
        required: false
        default: |
          the Streams spec
          the Streams backend
          Kibana API routes
          Kibana distributor client
          Agent Builder tools
      additional-instructions:
        description: "Repo-specific instructions appended to the agent prompt"
        type: string
        required: false
        default: ""
      setup-commands:
        description: "Shell commands to run before the agent starts (dependency install, build, etc.)"
        type: string
        required: false
        default: ""
    secrets:
      SKILL_SYNC_TOKEN:
        description: "Token with Contents and Pull requests write on the skill repository"
        required: false
  roles: [admin, maintainer, write]
concurrency:
  group: skill-sync-${{ inputs.skill-repository }}
  cancel-in-progress: false
permissions:
  copilot-requests: write
  actions: read
  contents: read
  issues: read
  pull-requests: read
timeout-minutes: 20
strict: false
checkout:
  # The calling repository, with history, to read the merged change.
  - fetch-depth: 0
    # The skill token only reaches the skill repository, so the calling repository uses the
    # workflow's own token, also in the safe_outputs job.
    github-token: ${{ github.token }}
  # The branch that holds the skill and its tools, with the Kibana code next to them.
  - repository: ${{ inputs.skill-repository }}
    ref: ${{ inputs.skill-base-branch }}
    path: skill-repo
    github-token: ${{ secrets.SKILL_SYNC_TOKEN }}
    sparse-checkout: |
      x-pack/platform/plugins/shared/streams/server/agent_builder/
      x-pack/platform/plugins/shared/streams/server/lib/unit_copilot/
      x-pack/platform/plugins/shared/streams/server/routes/streams/unit/
      x-pack/platform/plugins/shared/streams/server/lib/unit_config/
      x-pack/platform/packages/shared/kbn-streams-schema/src/models/
    fetch: ["skill-sync/*"]
tools:
  github:
    toolsets: [repos, pull_requests, search]
  edit:
  bash: true
safe-outputs:
  activation-comments: false
  # Writes to the skill repository use SKILL_SYNC_TOKEN. Add `staged: true` to an output to only
  # preview it in the run summary.
  add-comment:
    max: 1
    target: "*"
  create-pull-request:
    # The visible footer links the calling repository's run; the hidden markers still name it.
    footer: false
    target-repo: ${{ inputs.skill-repository }}
    base-branch: ${{ inputs.skill-base-branch }}
    allowed-branches: ["skill-sync/*"]
    title-prefix: "[skill-sync] "
    labels: [skill-sync]
    draft: true
    fallback-as-issue: false
    github-token: ${{ secrets.SKILL_SYNC_TOKEN }}
  push-to-pull-request-branch:
    target: "*"
    target-repo: ${{ inputs.skill-repository }}
    required-labels: [skill-sync]
    github-token: ${{ secrets.SKILL_SYNC_TOKEN }}
  update-pull-request:
    # The visible footer links the calling repository's run; the hidden markers still name it.
    footer: false
    target: "*"
    target-repo: ${{ inputs.skill-repository }}
    required-labels: [skill-sync]
    github-token: ${{ secrets.SKILL_SYNC_TOKEN }}
steps:
  - name: Repo-specific setup
    if: ${{ inputs.setup-commands != '' }}
    env:
      SETUP_COMMANDS: ${{ inputs.setup-commands }}
      GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    run: eval "$SETUP_COMMANDS"
---

# Keep an AI agent skill in sync

You keep an Elastic AI agent skill accurate. A pull request was just merged in the calling repository
(`${{ github.repository }}`). Decide whether what the agent is told is now wrong or missing, and keep
one draft skill PR up to date.

- Merged PR in `${{ github.repository }}`: #${{ inputs.merged-pr-number }}
- Skill repository: `${{ inputs.skill-repository }}`, branch `${{ inputs.skill-base-branch }}`,
  checked out at `./skill-repo` (sparse: Agent Builder skills and tools, the unit copilot, the unit
  routes, the distributor client, the unit schema).
- The calling repository is a **${{ inputs.source-kind }}** source (see "Sources and precedence").
- What the agent learns from, relative to `./skill-repo` (the "knowledge files"):

```
${{ inputs.skill-paths }}
```

- Upstream Kibana, where the user-facing implementation lands: `elastic/kibana` (public).

## Hard rule: the calling repository may be private, the skill PR is public

Everything you write to `${{ inputs.skill-repository }}` (PR title, PR body, commit messages, file
contents) is public. In those, never mention `${{ github.repository }}` by name, nor its PR numbers,
titles, links, branch names, file paths, line numbers, API paths or endpoints, code or diff. Name
its parts only by the feature's own names for them. Describe changes only as user-visible
behaviour or as rules of the unit, and refer to this component only as
"${{ inputs.component-name }}". A spec decision may be named by its title, never linked, quoted or
given a file path. Links to `elastic/kibana` PRs are fine.
The comment you post on the merged PR in `${{ github.repository }}` is private, so it may reference
anything. This rule overrides the shared formatting and rigor guidance: evidence with file paths and
line numbers goes only in that private comment.

## Where each piece of knowledge lives

Every fact the agent needs has exactly one home. Decide the home by the kind of fact, never by
convenience. Learn the conventions (file names, id constants, description format, tone) from the
existing files before you write.

| Kind of fact | Home |
|---|---|
| When to use a capability, how to talk to the user about it, how to explain its results | The skill file: one section per capability, tools named through their id constants. No API paths, no field-by-field result formats. |
| What one tool does, when (not) to use it, its inputs, every field and value it returns | That tool's description: the `description` of its `*_tool.ts` file. |
| Rules a model follows when it writes something (unit shape, ids, expressions, naming, secrets) | The prompt file of the tool that writes it, for example the unit design prompt. |
| Facts read from ${{ inputs.component-name }} at run time (for example the component catalogue) | Nowhere: no edit. |

**Create a new file in exactly one case: a tool the skill needs does not exist.** Then, following
the existing tools:
1. Add its id constant to the file that defines the tool ids, named and built like the others. Do
   **not** add it to the list of registered tool ids: the tool does not exist yet.
2. Create `<name>_tool_description.ts` next to the existing tools, exporting the tool's description
   as a constant, written in the same format as the existing tools' descriptions (summary,
   **When to use**, **When NOT to use**, **Result** with every field and value).
3. In the skill, add the capability's section and refer to the tool by its id constant.
Never create a tool file, a handler, a schema, a registration or a test. Never create a prompt file
for a tool that does not exist: what such a tool's prompt would need goes in `## Tools to build`.
In every other case, edit the existing file that is the fact's home.

The design tool's drafts are checked by ${{ inputs.component-name }} and retried on its diagnostics,
so a new check is enforced even if no file mentions it; but a file that states the old rule still
misleads the model into failing drafts, and must be fixed.

## Sources and precedence

The skill PR always describes the **finished feature**: what the agent must know once every piece
has landed. Two kinds of source shape it:
- A **spec** source (an ADR or decision document) records an agreement on how the feature behaves.
- An **implementation** source ships behaviour.
This run's source is **${{ inputs.source-kind }}**.

**The newest decision wins, on the facts it decides.** "Newest" is by merge time, never by when a
run happens. The open skill PR records each source in its `## Sources` table with its merge time.
- If the merged PR is newer than every source recorded there, it decides the facts it changes:
  the knowledge files follow it. The other side records the difference. After a spec source, a
  piece whose behaviour differs from the decision becomes 🟡 with "must catch up with the
  decision: …". After an implementation source, the difference goes under `## Spec gaps`.
- If a recorded source is newer than the merged PR (for example, a re-run of an old merge), do
  not change knowledge files: only re-judge the status rows.

**An implementation decides only what it ships working.** Unfinished work is never a decision: a
missing part, a stub, a placeholder, a "not implemented" answer, a TODO, a limitation documented
as temporary ("until …"), or a feature flag that is off. Those mean the piece has not finished, so
they change its status (🟡, naming the missing part) and never the knowledge files or the spec
gaps. Only behaviour that works and differs from, or adds to, the finished feature is a decision:
a new outcome, a changed limit, a renamed field, an option removed on purpose.

**A spec is optional.** Many features have none. Add the spec row only when a spec exists (this is
a spec source, or the open skill PR already has the row), and never mark it ❌. Without a spec,
the finished feature is what the implementations ship plus what their merged PRs say is still to
come.

**A piece's status says how much of the finished feature it delivers, never just that a PR
merged.** List the feature's parts (operations, outcomes, fields) from the finished feature, not
from the merged diff, which usually covers only some of them. For each piece you can see and each
part, find the code that serves it, judging the repository as it is after the merge; unfinished
work as defined above counts as missing.
- ✅ merged: it serves every part the feature needs from it.
- 🟡 in progress: it serves some. The note names each part with ✅ or ❌.
- ❌ not started: it serves none.

You only see the calling repository, the skill repository and public `elastic/kibana`. For a row
about another private component, keep the value the open skill PR already has; if there is none,
mark it ❔ not checked yet. That component's own run will update it.

## Steps

1. **Understand the merged change.** Read the PR description and diff with the GitHub tools; for a
   spec source, read the merged decision documents in full in the checkout. Write down the facts
   that changed for a client of the feature: a rule, a limit, a field, a capability, an outcome, an
   error. Refactors, metrics, logging, tests, CI and dependency bumps change nothing.

2. **Find where the knowledge files state those facts.** Read every knowledge file. Search them for
   the old value (for example a regex, a number, a field name, a type). A statement the change makes
   wrong, or a missing statement the agent needs, is a skill change.
   **A new capability is a skill change** when a user of this skill would ask the agent about it or
   to do it. Judge by the skill's description, not by today's tools. A missing tool
   never makes it "No skill change": it is a tool to create a description for (see "Where each
   piece of knowledge lives") and a ❌ row. A capability no user of the skill would ask for
   (internal plumbing, operator-only settings) is not a skill change: mention it in the comment
   (step 11), nothing more.

3. **Check the Kibana side.** Users and tools reach ${{ inputs.component-name }} through Kibana: the
   unit routes (`routes/streams/unit/`), the distributor client (`lib/unit_config/`) and the unit
   schema (`kbn-streams-schema`). If Kibana also states or checks the changed fact, Kibana must
   change too before the skill update is true for users.

4. **Find the existing skill-sync PR.** List open PRs in `${{ inputs.skill-repository }}` with the
   label `skill-sync` against `${{ inputs.skill-base-branch }}`. If one covers the same facts, it is
   the one to update. Read its body and diff.

5. **Find related upstream Kibana work.** If step 3 found Kibana work, search open and recently
   merged PRs in `elastic/kibana` for it. Note what you find, with links. Do not guess: if you find
   nothing, say so.

6. **Apply precedence, then re-judge every status row**, on every run, before you decide.
   a. Compare the merged PR's merge time with the `## Sources` table of the open skill PR, and
      decide by "Sources and precedence" whether this merge decides any facts.
   b. Sort each difference between this source and the finished feature into a decision (it
      changes knowledge) or unfinished work (it changes status only).
   c. Re-judge every row by part, as "Sources and precedence" says. Record one line of evidence per
      piece and part: the file, and whether it serves the part.
   d. A row whose status or note differs from the open skill PR's means the body must be updated.
   Put the evidence of step c in the comment of step 11.

7. **Decide one outcome:**
   - **No skill change**: no knowledge file states anything the change makes wrong, and the change
     adds nothing a user of the skill would ask about. Facts the agent reads at run time count as
     present.
   - **New skill PR**: no matching open skill-sync PR exists and a knowledge file needs a change,
     now or once the rest of the work lands.
   - **Update the skill PR**: a matching one exists and it needs more changes, or its status
     section is out of date.
   - **Already covered**: a matching one exists, its knowledge files are correct, and every row
     re-judged in step 6 (status and note) is exactly what its body already says. If any row
     differs, the outcome is "Update the skill PR", even when no file changes.

   A change that still needs Kibana work before users see it is **not** "No skill change": it gets
   a pending skill PR whose "Ready to merge?" is "No".

8. **Edit or create the knowledge files**, when needed, by the table in "Where each piece of
   knowledge lives". For each fact, name its kind, then its home, then write it there. For a new
   capability, the agent must end up knowing what it is for and when to offer it (skill), what each
   call takes and returns, every outcome or status in plain words, its limits and errors (tool
   description), and how to explain a result to the user (skill). Keep each file's structure and
   voice. Write everything as it must read once every piece has landed. If a test next to an edited
   file asserts the text you changed, update it too. Touch no other code.

9. **Write the PR body** (new PR, or the full refreshed body for an update) with these sections:
   - `## What changes in the skill`: per edited file, what the agent is now told, in plain language.
   - `## Implementation status`: a table `| Piece | Status | Notes |` with one row for each of
     these pieces that the feature needs, using these names: ${{ inputs.implementation-pieces }}.
     Status is ✅ merged, 🟡 in progress, ❌ not started, or ❔ not checked yet, by the rules in
     "Spec and implementation". Notes say what the piece delivers and what is missing (always for
     🟡 and ❌), with `elastic/kibana` PR links where they exist. Rows for private components never
     have a link. Leave out pieces the feature does not need, and keep rows an earlier run added,
     re-judging their status when this merge gives you new evidence.
   - `## Tools to build` (only when the skill needs a tool that does not exist): per tool, its id
     constant, the description file you created, the Kibana route it calls, and anything its
     implementation needs that no description holds.
   - `## Sources`: a table `| Source | Kind | Merged at (UTC) |`, one row per source that shaped the
     skill, named like the status rows (no links, no PR numbers). Add this merge; keep the others.
   - `## Spec gaps` (only when there are any): decisions an implementation made after the spec,
     which the spec does not describe, each with one line on what the spec may need.
     Informational: it never blocks the merge.
   - `## Ready to merge?`: "Yes" only when every row is ✅. Otherwise "No", and what is missing.

10. **Check before you publish.** Re-read every title, body, commit message and file you will
    write to `${{ inputs.skill-repository }}`, and remove anything the hard rule forbids. In
    particular, the status notes carry the evidence of step 6 only as part names and ✅/❌;
    the files and lines stay in the private comment. A published body keeps an edit history, so
    a leak cannot be taken back by editing.

    **Publish**, using only the safe-output tools:
   - New skill PR: in `./skill-repo`, create a branch named `skill-sync/<short-topic>` from
     `${{ inputs.skill-base-branch }}`, commit the change with a commit message that follows the
     public rule, then call `create_pull_request`.
   - Update the skill PR: check out its branch in `./skill-repo`, commit the change, then call
     `push_to_pull_request_branch` with its number. If the body changed, call `update_pull_request`
     with the full new body.
   - Already covered, or only the status changed: call `update_pull_request` if the body changed,
     otherwise nothing.

11. **Always comment on the merged PR** in `${{ github.repository }}` with `add_comment` (item
    number ${{ inputs.merged-pr-number }}). Say which outcome you chose and why in two or three
    sentences, name the knowledge files and statements involved, link the skill PR if there is one,
    and list what is still missing before it can merge.

${{ inputs.additional-instructions }}
