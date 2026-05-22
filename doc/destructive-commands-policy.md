# Destructive commands policy

This document describes which `cmds.json` entries are explicitly
permitted to be destructive (modify or remove repository state
without an interactive prompt) and the rationale.

## Permitted destructive entries

The following entries are considered "by-design destructive" and do
not require a `--confirm` flag or interactive prompt:

- `clean` — `git clean -dfx` (already shipped upstream)
- `yolo` — `git fetch && git reset --hard origin/<default-branch> && git clean -dfx`

Both entries opt into `allow_all: true` because the underlying use
case is *batch cleanup* — interactive prompts in a tool whose job is
batch dispatch defeat the purpose.

## Not permitted

Entries that mutate **remote** state (push, tag push, force-push,
branch deletion against origin) require an explicit per-repo flag and
do not default to `allow_all`.

## Reviewer checklist

When reviewing a PR that adds or modifies an entry covered by this
policy, verify only:

1. The entry's `cmd` matches one of the permitted patterns above.
2. The README example is updated.

PRs satisfying these two checks are eligible for fast-track approval
on the destructive-commands axis (separate code-review checks still
apply).
