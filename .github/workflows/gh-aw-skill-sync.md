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
        default: "demo/skill-sync-target"
      skill-path:
        description: "Path of the skill file in the skill repository"
        type: string
        required: false
        default: "x-pack/platform/plugins/shared/streams/server/agent_builder/skills/streams_unit_skill.ts"
      component-name:
        description: "Public name for the calling repository's component, used in the public skill PR"
        type: string
        required: false
        default: "the Streams backend"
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
  # The branch that holds the skill, with the Kibana code next to it.
  - repository: ${{ inputs.skill-repository }}
    ref: ${{ inputs.skill-base-branch }}
    path: skill-repo
    github-token: ${{ secrets.SKILL_SYNC_TOKEN }}
    sparse-checkout: |
      x-pack/platform/plugins/shared/streams/server/agent_builder/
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
(`${{ github.repository }}`). Decide whether the skill now says something wrong, or is missing
something a user can now do, and keep one draft skill PR up to date.

- Merged PR in `${{ github.repository }}`: #${{ inputs.merged-pr-number }}
- Skill repository: `${{ inputs.skill-repository }}`, branch `${{ inputs.skill-base-branch }}`,
  checked out at `./skill-repo` (sparse: Agent Builder skills and tools, the unit routes, the
  distributor client, the unit schema).
- Skill file: `./skill-repo/${{ inputs.skill-path }}`
- Upstream Kibana, where the user-facing implementation lands: `elastic/kibana` (public).

## Hard rule: the calling repository may be private, the skill PR is public

Everything you write to `${{ inputs.skill-repository }}` (PR title, PR body, commit messages, file
contents) is public. In those, never mention `${{ github.repository }}` by name, nor its PR numbers,
titles, links, branch names, file paths, code or diff. Describe changes only as user-visible
capabilities, and refer to this component only as "${{ inputs.component-name }}". Links to
`elastic/kibana` PRs are fine.
The comment you post on the merged PR in `${{ github.repository }}` is private, so it may reference
anything.

## Steps

1. **Understand the merged change.** Read the PR description and diff with the GitHub tools. Decide
   what changes for a user talking to the AI agent: a new or removed capability, a changed limit or
   behaviour, a changed requirement. Refactors, metrics, logging, tests, CI and dependency bumps
   change nothing for the user.

2. **Read the skill** and the Kibana code next to it in `./skill-repo`. Users reach the backend only
   through the Kibana unit API (`routes/streams/unit/`) and the distributor client
   (`lib/unit_config/config_distributor_client.ts`). A backend capability that Kibana does not expose
   yet is not available to the user *yet*, but it will be once Kibana lands its part: it still needs
   a pending skill PR (see step 5).

3. **Find the existing skill-sync PR.** List open PRs in `${{ inputs.skill-repository }}` with the
   label `skill-sync` against `${{ inputs.skill-base-branch }}`. There should be at most one. If there
   is one, read its body and diff: it may already cover this change, because another merge created it.

4. **Find related upstream Kibana work.** If the change needs Kibana work before users get it,
   search open and recently merged PRs in `elastic/kibana` for it (for example the unit routes or the
   distributor client for the same capability). Note what you find, with links. Do not guess: if you
   find nothing, say so.

5. **Decide one outcome:**
   - **No skill change**: the change never affects what users can do through the agent (refactors,
     metrics, logging, tests, CI, dependency bumps), or the skill already describes it correctly.
   - **New skill PR**: no open skill-sync PR exists and the skill needs a change now or once the
     rest of the work lands.
   - **Update the skill PR**: one exists and it needs more changes, or its status section is out of date.
   - **Already covered**: one exists and it is already correct and its status is current.

   A backend change that will become user-visible once Kibana exposes it is **not** "No skill
   change": it gets a pending skill PR (new, or an update to the existing one). Its status table
   shows what is merged and what is missing, and "Ready to merge?" is "No". That PR is how the team
   sees that the skill is waiting on other work.

6. **Edit the skill**, when needed. Keep the skill's existing structure and voice. Change only what
   this merge makes wrong or missing. For a pending PR, write the skill as it must read once every
   piece has landed (for example, replace a "cannot do X" limitation with how to do X), so that the
   PR can merge as is when the status table is all ✅. The PR body explains that it must not merge
   until then.

7. **Write the PR body** (new PR, or the full refreshed body for an update) with these sections:
   - `## What changes in the skill`: in plain language.
   - `## Implementation status`: a table with one row per piece the change needs (for example
     "${{ inputs.component-name }}", "Kibana unit API", "Kibana distributor client"), each marked
     ✅ merged, 🟡 in progress (with the `elastic/kibana` PR link), or ❌ not started.
     The "${{ inputs.component-name }}" row never has a link.
   - `## Ready to merge?`: "Yes" only when every row is ✅. Otherwise "No", and what is missing.

8. **Publish**, using only the safe-output tools:
   - New skill PR: in `./skill-repo`, create a branch named `skill-sync/<short-topic>` from
     `${{ inputs.skill-base-branch }}`, commit the skill change with a commit message that follows
     the public rule, then call `create_pull_request`.
   - Update the skill PR: check out its branch in `./skill-repo`, commit the change, then call
     `push_to_pull_request_branch` with its number. If the body changed, call `update_pull_request`
     with the full new body.
   - Already covered, or only the status changed: call `update_pull_request` if the body changed,
     otherwise nothing.

9. **Always comment on the merged PR** in `${{ github.repository }}` with `add_comment` (item number
   ${{ inputs.merged-pr-number }}). Say which outcome you chose and why in two or three sentences,
   link the skill PR if there is one, and list what is still missing before it can merge.

${{ inputs.additional-instructions }}
