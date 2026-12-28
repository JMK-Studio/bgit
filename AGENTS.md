# AGENTS.md: `bgit`

## Rule #1: run `blood guide` first

Before you write or edit Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## What this repository is

Two packages in one workspace:

- `src/` is the library `bgit`. It has `caps: [.Fs]`, starts nothing, writes nothing and provides nothing outside `test` blocks.
- `cli/` is the program `bgit.cli`. `cli/main.blood` has the only `provide { std.sys.Host }`. `cli/torture.blood` and `cli/lab.blood`
  are the only files that start other programs.

The public API and every difference from Git stand in [README.md](README.md). Change them together with the code.

- Blood only: 0% Python. No other language, wrapper or test script. The shell lines in `cli/torture.blood` make fixtures.
- Functions stay at 450 lines or less.
- No personal paths, private hosts or private repository names in code, docs and tests.

## Where things are

| Files | What |
|---|---|
| `api`, `render`, `json`, `bridge`, `error` | the public side |
| `repo`, `disk`, `config` | finding the repository; reading its files without following links |
| `odb`, `midx`, `cgraph` | objects, packs, multi-pack-index, commit-graph |
| `refs`, `graph`, `commit`, `tree` | refs, history, merge bases, revisions |
| `index`, `work`, `ignore`, `wild`, `attr`, `nfc`, `spec` | the index and the checkout |
| `delta`, `xdiff`, `patch` | which files differ, which lines, and the text of it |
| `merge3`, `merge_tree` | merging lines and trees in memory |

## Rules for changes

- **Stock Git is the judge.** A new answer gets a comparison in `cli/torture.blood`. Compare with Git's global configuration masked.
- **Fail closed.** What bgit cannot read as Git would is a typed error, never a guess. Damage is `Corrupt`, a way out of the
  repository is `Refused`, a feature that is missing is `Unsupported`.
- Every file of the Git folder is opened through `bgit.disk`, and every file of the checkout through `bsafe.pinned`. One exception:
  a name with a backslash, which `bsafe` does not open, is read by `bgit.disk.checkout_file` after the fence has judged the name.
- Whatever gives file content away asks `barred` first.
- An error message never holds file content.
- No test has a tight time limit. A watchdog against a hang waits 5,000 ms or more.
- Fixtures never delete: each case gets a folder of its own, and the run removes its one temporary folder at the end, whether the
  checks pass or fail.
- `git merge-tree --write-tree` writes objects. Outside a temporary repository, never run it without a scratch object folder
  (`GIT_OBJECT_DIRECTORY`).

## Before you commit

```sh
blood check && blood lint && blood test
(cd cli && blood lint)
blood build --release -o ./bgit
./bgit torture-check --all
./bgit torture-check --only 11 --seed 7 --rounds 20
bsynth scan --repo . --json
```

The gate is 0 lint findings, 14/14 checks and 0 hazards. Use a new seed each time you change an answer.
