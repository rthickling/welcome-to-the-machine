# Runtime State and Local Scratch

`var/` separates runtime data from committed binary deliverables.

## `samples/`

`var/samples/` contains small tracked state files that demonstrate outputs or
database formats from earlier runs:

- `greeting.txt`
- `root-notes.db`
- `product-notes.db`

These are examples, not executable deliverables.

## `local/`

Git ignores `var/local/`. Use it for scratch binaries, byte dumps and test
data. The [contribution rules](../docs/rules.md) apply here and in any other
temporary directory. Never write intermediate programs or scripts, even if
you intend to delete them immediately.

## Execution records

Keep one private directory per task under `var/local/transcripts/`. From
the repository root, these two Linux commands create the parent and a
unique run directory. Use the path printed by the second command.

```text
mkdir -p -m 700 var/local/transcripts
mktemp -d var/local/transcripts/run.XXXXXXXX
```

Keep the original execution events in their native format where available.
Use `actions.md` for any agent-written log and `review.md` for the
[compliance review](../docs/rules.md#8-retain-and-review-the-execution-record).
Record a private reference if the original must stay with the host.

For a command-line session, the person starting the task can capture the
agent's events from the outset. Choose the relevant output option and
redirect standard output to a new private file in the run directory.

| Client | Options for a non-interactive run |
| --- | --- |
| [Codex CLI](https://developers.openai.com/codex/noninteractive/) | `exec --json` |
| [Claude Code](https://code.claude.com/docs/en/headless) | `-p --verbose --output-format stream-json` |
| [Gemini CLI](https://geminicli.com/docs/cli/headless/) | `-p` with `--output-format stream-json` |

Check which events the client actually saved. If the stream is still
open during self-review, record the last event inspected. A later review
can check the remainder once the session has ended.

Leave these records in place. Git ignores them, so a fresh clone will
not contain them. Do not copy secrets or unrelated chat into this directory.
Only share a separately redacted copy with the owner's explicit approval.
