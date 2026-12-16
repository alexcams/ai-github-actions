# Skill Sync (demo)

Keeps an AI agent skill that lives in another repository up to date with the code that implements it.

After a PR merges, the agent reads the merged change and the files the AI agent learns from (the
skill, its tools' descriptions and the prompts they use), and decides whether any of them now states
something wrong or misses something the agent needs. Facts the agent reads at run time, such as the
component catalogue, need no edit. It keeps at most one draft PR open in the skill
repository: it opens one, pushes to the existing one, or leaves it alone. The PR body has an
implementation status table (merged, in progress with links to upstream PRs, or not started) and a
"Ready to merge?" verdict. It always comments its verdict on the merged PR.

The calling repository may be private and the skill repository public: the agent never names the
calling repository, its PRs or its code in anything it writes to the skill repository, and refers to
it only by `component-name`.

## Inputs

| Input | Default | Purpose |
| --- | --- | --- |
| `merged-pr-number` | required | Merged PR in the calling repository |
| `skill-repository` | `alexcams/kibana` | Repository that holds the skill |
| `skill-base-branch` | `demo/skill-sync-copilot` | Branch that skill PRs target |
| `skill-paths` | Streams Map skill, its tools, the tool ids and the unit design prompt | Files the agent learns from, one per line |
| `skill-checkout-paths` | the Streams plugin `server/` and `common/`, and the Streams schema package | Folders of the skill repository to check out: the knowledge files and the code that serves the feature to users |
| `component-name` | `the Streams backend` | Public name for the calling repository's component |
| `implementation-pieces` | spec, backend, Kibana routes, distributor client, Agent Builder tools | Rows of the status table, one per line |
| `source-kind` | `implementation` | `spec` for a repository of decisions (ADRs): it describes the feature, and the implementation still needs its own rows |
| `model` | `gpt-5.3-codex` | Copilot model |
| `additional-instructions` | empty | Appended to the prompt |

## Secrets

`SKILL_SYNC_TOKEN`: fine-grained token with Contents and Pull requests write on `skill-repository`.
The calling repository is read and commented on with the run's own `GITHUB_TOKEN`.

## Calling it

The caller grants `contents: write` (the gh-aw safe-output jobs require it), `issues: write`,
`pull-requests: write` and `copilot-requests: write`. Limit the trigger with `paths:` to what the
skill can depend on, such as the API specs. See `example.yml`.

### Which merges run it

Paths can't separate relevant merges from the rest when every decision lives in one folder. So
the workflow starts with a cheap relevance gate: it reads only the merged PR's title, description
and file names, the skill's description and section names, and the open skill-sync PRs. When the
merge cannot concern the skill (operations, internal telemetry, meeting notes, features the skill
does not cover), it stops with `noop` and posts nothing. When in doubt it runs in full.

In the streams-spec history, about half of the decision PRs would stop at the gate, about a
quarter would change the skill, and the rest are borderline.

A future option is an opt-in label (for example `agent-skill`) that the caller requires in its
`if:`, or a matching field in the decision's front matter. It is free and deterministic, but
depends on authors remembering it, and a miss is silent. It can be combined with the gate: the
label forces a full run, and its absence leaves the decision to the gate.

## Status

Proof of concept. Next steps:
- Trigger on changes in the transpiler, where most of the unit rules come from (a trigger in its
  repository, or reading it on dependency bumps with an ephemeral token).
- Comment on the root issue of the work instead of the merged PR.
- Replace the personal token with an Elastic TokenPolicy token, and target `elastic/kibana`.
