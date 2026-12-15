# Skill Sync (demo)

Keeps an AI agent skill that lives in another repository up to date with the code that implements it.

After a PR merges, the agent reads the merged change and the skill, and decides whether the skill is
now wrong or missing something users can do. It keeps at most one draft PR open in the skill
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
| `skill-base-branch` | `demo/skill-sync-target` | Branch that skill PRs target |
| `skill-path` | Streams unit skill | Skill file in the skill repository |
| `component-name` | `the Streams backend` | Public name for the calling repository's component |
| `model` | `gpt-5.3-codex` | Copilot model |
| `additional-instructions` | empty | Appended to the prompt |

## Secrets

`SKILL_SYNC_TOKEN`: fine-grained token with Contents and Pull requests write on `skill-repository`.
Not needed while the skill-repository outputs are staged (dry run).

## Status

Proof of concept. The skill-repository outputs are staged: they only appear as a preview in the run
summary until the `staged: true` lines are removed.
