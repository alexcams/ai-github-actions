---
inlined-imports: true
name: "Skill Sync"
description: "After a merge, check whether an AI agent skill in another repository is out of date, and open or update one draft PR for it"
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
    secrets:
      SKILL_SYNC_TOKEN:
        description: "Token with Contents and Pull requests write on the skill repository"
        required: false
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
---

# Keep an AI agent skill in sync

You keep an Elastic AI agent skill accurate. A pull request was just merged in the calling repository
(`${{ github.repository }}`). Decide whether what the agent is told is now wrong or missing, and keep
one draft skill PR up to date.

- Merged PR in `${{ github.repository }}`: #${{ inputs.merged-pr-number }}
- Skill repository: `${{ inputs.skill-repository }}`, branch `${{ inputs.skill-base-branch }}`,
  checked out at `./skill-repo` (sparse: Agent Builder skills and tools, the unit copilot, the unit
  routes, the distributor client, the unit schema).
- The calling repository is a **${{ inputs.source-kind }}** source (see "Spec and implementation").
- What the agent learns from, relative to `./skill-repo` (the "knowledge files"):

```
${{ inputs.skill-paths }}
```

- Upstream Kibana, where the user-facing implementation lands: `elastic/kibana` (public).

## Hard rule: the calling repository may be private, the skill PR is public

Everything you write to `${{ inputs.skill-repository }}` (PR title, PR body, commit messages, file
contents) is public. In those, never mention `${{ github.repository }}` by name, nor its PR numbers,
titles, links, branch names, file paths, line numbers, API paths or endpoints, code or diff. Name
its operations only by their feature names (for example "sample", "simulate"). Describe changes only as user-visible
behaviour or as rules of the unit, and refer to this component only as
"${{ inputs.component-name }}". A spec decision may be named by its title, never linked, quoted or
given a file path. Links to `elastic/kibana` PRs are fine.
The comment you post on the merged PR in `${{ github.repository }}` is private, so it may reference
anything.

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

## Spec and implementation

- A **spec** source (an ADR or decision document) says how a feature must behave. It is the best
  description of what the agent should know, but it is not shipped: every piece that implements it
  still needs its own row.
- An **implementation** source ships behaviour. When it does something the open skill PR does not
  describe (for example an extra outcome or error), the implementation wins: it was reviewed with
  the spec in mind. Update the skill to match and list the difference under `## Spec gaps` as
  something the spec may need to catch up on. A spec gap never blocks the merge.
- **A piece's status says how much of the whole feature it delivers, never just that a PR
  merged.** The yardstick is the feature as the spec describes it. When you cannot read the spec,
  use the feature as the open skill PR describes it (its knowledge files and body), which an
  earlier spec run wrote from the spec. Only without either, use the feature as the merged PR
  describes it.
  - ✅ merged: the piece delivers every operation, field and outcome the feature needs from it.
  - 🟡 in progress: it delivers part. Say what works and what is missing.
  - ❌ not started: it delivers none of it.
  For an implementation source, judge the calling repository as it is after the merge, not only
  the diff: for each operation the feature needs, find the code that serves it, and treat a stub,
  a "not implemented" answer (for example a 501) or a missing handler as missing. Judge the
  Kibana rows the same way. A merge that completes one part of a feature moves its row to 🟡, not
  ✅.
- You only see the calling repository, the skill repository and public `elastic/kibana`. For a
  row about another private component, keep the value the open skill PR already has; if there is
  none, mark it ❔ not checked yet. That component's own run will update it.

## Steps

1. **Understand the merged change.** Read the PR description and diff with the GitHub tools; for a
   spec source, read the merged decision documents in full in the checkout. Write down the facts
   that changed for a client of the feature: a rule, a limit, a field, a capability, an outcome, an
   error. Refactors, metrics, logging, tests, CI and dependency bumps change nothing.

2. **Find where the knowledge files state those facts.** Read every knowledge file. Search them for
   the old value (for example a regex, a number, a field name, a type). A statement the change makes
   wrong, or a missing statement the agent needs, is a skill change.
   **A new capability is a skill change** when a user of this skill would ask the agent about it or
   to do it. Judge by the skill's description, not by today's tools: trying a pipeline on sample
   records before saving it belongs to a skill that builds and explains pipelines. A missing tool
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

6. **Re-judge every status row**, on every run, before you decide.
   a. List the feature's operations by name (for example `sample` and `simulate`), from where the
      feature is described (see "Spec and implementation"), not from the merged diff. The merged
      PR usually covers only some of them.
   b. For each piece you can see, and for **each** operation, search that piece's code for the
      handler that serves it and read it. Record one line per operation: the file, and whether it
      serves the operation or not (a stub, `not implemented`, a 501, or no handler means not).
      Search for those markers explicitly, for example with
      `grep -rn -iE "not implemented|NotImplemented|501"` over the piece's code.
   c. The piece is ✅ only if every operation is served, ❌ if none is, otherwise 🟡. Its note
      names every operation with ✅ or ❌, for example "simulate ✅, sample ❌ (answers 501)".
   d. A row whose status or note differs from the open skill PR's means the body must be updated.
   Put the per-operation evidence of step b in the comment of step 11.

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
   - `## Spec gaps` (only when there are any): behaviour the implementation has and the spec does
     not describe, each with one line on what the spec may need. Informational.
   - `## Ready to merge?`: "Yes" only when every row is ✅. Otherwise "No", and what is missing.

10. **Check before you publish.** Re-read every title, body, commit message and file you will
    write to `${{ inputs.skill-repository }}`, and remove anything the hard rule forbids. In
    particular, the status notes carry the evidence of step 6 only as operation names and ✅/❌;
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
