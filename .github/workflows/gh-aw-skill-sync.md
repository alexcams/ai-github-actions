---
inlined-imports: true
name: "Skill Sync"
description: "After a merge, check whether an AI agent skill in another repository is out of date, and open or update one draft PR per feature for it"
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
      skill-checkout-paths:
        description: "Folders of the skill repository to check out, one per line: the knowledge files and the code that serves the feature to users"
        type: string
        required: false
        default: |
          x-pack/platform/plugins/shared/streams/server/
          x-pack/platform/plugins/shared/streams/common/
          x-pack/platform/packages/shared/kbn-streams-schema/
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
    sparse-checkout: ${{ inputs.skill-checkout-paths }}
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
  checked out at `./skill-repo` (sparse: the folders in `skill-checkout-paths`, which hold the
  knowledge files and the code that serves the feature to users).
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
anything. This rule overrides the shared formatting and rigor guidance: evidence with file
paths goes only in that private comment.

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
- If the merged PR is newer than every source recorded there, it decides the facts it changes.
  **Always write each such fact into the knowledge files first** (step 7), then, in addition,
  record the difference on the other side: after a spec source, a piece whose behaviour differs
  from the decision becomes 🟡 with "must catch up with the decision: …"; after an
  implementation source, the fact is also listed under `## Spec gaps`. A spec gap is never a
  reason to leave a fact out of the knowledge files: every entry under `## Spec gaps` is stated
  in them.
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
work as defined above counts as missing. For code in the skill repository, what counts is
`${{ inputs.skill-base-branch }}`, where the skill PR merges: code there is delivered.
- ✅ merged: it serves every part the feature needs from it.
- 🟡 in progress: it serves some. The note names each part with ✅ or ❌.
- ❌ not started: it serves none.

You see the calling repository, the skill repository's checkout and public `elastic/kibana`. A
piece that lives in any of them is always judged ✅, 🟡 or ❌, never ❔: search the checkout by the
feature's own names to find its code. Only a row about another private component keeps the value
the open skill PR already has, or ❔ not checked yet when there is none. That component's own run
will update it.

## Steps

Work economically: every turn re-reads the whole conversation. Read each file once, and only the
parts you need (`grep -n` with context, or a line range) when a file is long. Do not dump whole
diffs or tool outputs and page through them. Do not look up line numbers: a file path is enough
evidence, here and in the comment.

0. **Relevance gate: stop early when the merge cannot concern the skill.** Before reading any
   diff or knowledge file, gather only:
   - the merged PR's title, description and the names of its changed files;
   - what the skill teaches: the skill file's `description` and its section names (`grep` them;
     do not read the whole file);
   - the titles of open PRs in `${{ inputs.skill-repository }}` with the label `skill-sync`.

   Continue to step 1 if the merge could change, add or finish anything a user of the skill would
   ask the agent about (the things it builds, their parts and names, limits, results, outcomes,
   what it reports), or if it touches a feature an open skill-sync PR tracks. Otherwise call
   `noop` with one sentence saying why, and stop: no comment, no further reads. Typical stops:
   internal operations (scaling, deployment, rollout plumbing), internal telemetry, CI, meeting
   notes, and decisions about features the skill does not cover. When in doubt, continue: a
   missed skill change costs more than a full run.

1. **Understand the merged change.** Get the PR description and its list of changed files with the
   GitHub tools, then read only the hunks that can matter to a client of the feature, with `git`
   in the checkout (the PR's merge commit is in its history). For a spec source, read the merged
   decision documents in full. Write down the facts that changed for a client of the feature: a
   rule, a limit, a field, a capability, an outcome, an error. Refactors, metrics, logging, tests,
   CI and dependency bumps change nothing.

2. **Find the existing skill-sync PR.** List open PRs in `${{ inputs.skill-repository }}` with the
   label `skill-sync` against `${{ inputs.skill-base-branch }}`. Each skill PR covers one feature,
   so that its status and "Ready to merge?" depend on that feature alone. If one is about the same
   feature as this merge, it is the one to update: read its body, and check out its branch in
   `./skill-repo` now, so that every later read sees its version of the knowledge files. A PR
   about another feature is left untouched, even when this merge also needs a skill change: that
   change gets a new skill PR.

3. **Find where the knowledge files state those facts.** Read every knowledge file once. Search them
   for the old value (for example a regex, a number, a field name, a type). A statement the change
   makes wrong, or a missing statement the agent needs, is a skill change. A field or value that a
   tool returns to the agent, and that this merge adds or changes, is a missing statement when that
   tool's description does not explain it (see "Where each piece of knowledge lives").
   **A new capability is a skill change** when a user of this skill would ask the agent about it or
   to do it. Judge by the skill's description, not by today's tools. A missing tool never makes it
   "No skill change": it is a tool to create a description for (see "Where each piece of knowledge
   lives") and a ❌ row. A capability no user of the skill would ask for (internal plumbing,
   operator-only settings) is not a skill change: mention it in the comment (step 10), nothing
   more.

4. **Check the user-facing side.** Users and tools reach ${{ inputs.component-name }} through the
   skill repository's code: its routes, its clients and its schemas. Find that code in the
   checkout by the feature's own names. If it also states or checks the changed fact, it must
   change too before the skill update is true for users. If it is missing, search open and
   recently merged PRs in `elastic/kibana` for it and note them with links. Do not guess: if you
   find nothing, say so.

5. **Apply precedence, then re-judge every status row**, on every run, before you decide.
   a. Compare the merged PR's merge time with the `## Sources` table of the open skill PR, and
      decide by "Sources and precedence" whether this merge decides any facts.
   b. Sort each difference between this source and the finished feature into a decision (it
      changes knowledge) or unfinished work (it changes status only).
   c. Re-judge every row by part, as "Sources and precedence" says, noting for each piece and part
      the file that serves it, or that none does.
   d. A row whose status or note differs from the open skill PR's means the body must be updated.

6. **Decide one outcome:**
   - **No skill change**: no knowledge file states anything the change makes wrong, and the change
     adds nothing a user of the skill would ask about. Facts the agent reads at run time count as
     present.
   - **New skill PR**: no matching open skill-sync PR exists and a knowledge file needs a change,
     now or once the rest of the work lands.
   - **Update the skill PR**: a matching one exists and it needs more changes, or its status
     section is out of date.
   - **Already covered**: a matching one exists, its knowledge files are correct, and every row
     re-judged in step 5 (status and note) is exactly what its body already says. If any row
     differs, the outcome is "Update the skill PR", even when no file changes.

   A change that still needs work elsewhere before users see it is **not** "No skill change": it
   gets a pending skill PR whose "Ready to merge?" is "No". A decision found in step 5 always
   means a knowledge-file change: the outcome cannot be a body-only update.

7. **Edit or create the knowledge files**, when needed, by the table in "Where each piece of
   knowledge lives". For each fact, name its kind, then its home, then write it there. For a new
   capability, the agent must end up knowing what it is for and when to offer it (skill), what each
   call takes and returns, every outcome or status in plain words, its limits and errors (tool
   description), and how to explain a result to the user (skill). Keep each file's structure and
   voice. Write everything as it must read once every piece has landed. If a test next to an edited
   file asserts the text you changed, update it too. Touch no other code.

8. **Write the PR body** (new PR, or the full refreshed body for an update) with these sections:
   - `## What changes in the skill`: per edited file, what the agent is now told, in plain language.
   - `## Implementation status`: a table `| Piece | Status | Notes |` with one row for each of
     these pieces that the feature needs, using these names: ${{ inputs.implementation-pieces }}.
     Status is ✅ merged, 🟡 in progress, ❌ not started, or ❔ not checked yet, by the rules in
     "Sources and precedence". Notes say what the piece delivers and what is missing (always for
     🟡 and ❌), with `elastic/kibana` PR links where they exist. Rows for private components never
     have a link. Leave out pieces the feature does not need, and keep rows an earlier run added.
   - `## Tools to build` (only when the skill needs a tool that does not exist): per tool, its id
     constant, the description file you created, what it calls, and anything its implementation
     needs that no description holds.
   - `## Sources`: a table `| Source | Kind | Merged at (UTC) |`, one row per source that shaped the
     skill, named like the status rows (no links, no PR numbers). Add this merge; keep the others.
   - `## Spec gaps` (only when there are any): decisions an implementation made after the spec,
     which the spec does not describe, each with one line on what the spec may need.
     Informational: it never blocks the merge.
   - `## Ready to merge?`: "Yes" only when every row is ✅. Otherwise "No", and what is missing.

9. **Check before you publish.**
   - Every fact under `## Spec gaps`, and every decision this merge made, is stated in the
     knowledge files of the branch you publish. If not, go back to step 7.
   - Re-read every title, body, commit message and file you will write to
     `${{ inputs.skill-repository }}`, and remove anything the hard rule forbids. The status notes
     carry the evidence of step 5 only as part names and ✅/❌. A published body keeps an edit
     history, so a leak cannot be taken back by editing.

   **Publish**, using only the safe-output tools:
   - New skill PR: in `./skill-repo`, create a branch named `skill-sync/<short-topic>` from
     `${{ inputs.skill-base-branch }}`, commit the change with a commit message that follows the
     public rule, then call `create_pull_request`.
   - Update the skill PR: on its branch in `./skill-repo`, commit the change, then call
     `push_to_pull_request_branch` with its number. If the body changed, call `update_pull_request`
     with the full new body.
   - Already covered, or only the status changed: call `update_pull_request` if the body changed,
     otherwise nothing.

10. **Comment on the merged PR** (every run that passed step 0) in `${{ github.repository }}` with `add_comment` (item
    number ${{ inputs.merged-pr-number }}). Keep it under 15 lines, in this shape:
    - `**Outcome:** <outcome>`, with the skill PR link if there is one, and one sentence on why.
    - `**Skill changes:**` one bullet per fact written to the knowledge files (fact → file), or
      "none".
    - `**Status:**` one bullet per row that changed (piece: old → new, the parts missing, the file
      that shows it).
    - `**Still missing before merge:**` one line.

${{ inputs.additional-instructions }}
