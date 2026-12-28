# bgit

Git repositories read in process: a library, a command line, and the base for a `.bext` extension. Pure Blood `0.0.25`. It
never starts `git` or any other program, never writes to the repository, and the library asks for one capability: `.Fs`.

```sh
blood build --release -o ./bgit
./bgit status
./bgit log -n 20 main..topic
./bgit merge-tree main topic --json
./bgit torture-check --all
```

## Commands

Every command takes `-C <dir>`, `--json` and `--no-fence`. Paths stand behind `--`.

| Command | Answers like |
|---|---|
| `status [-uno\|-uall]` | `git status --porcelain --branch --no-renames` |
| `log [-n <count>] [<rev>\|<base>..<tip>]` | `git log`: id, date, author and subject with tabs between them |
| `show <rev>`, `show <rev>:<path>` | `git show`; a merge is compared with its first parent |
| `diff [--cached] [<rev>\|<a> <b>\|<a>..<b>\|<a>...<b>]` | `git diff --no-renames --full-index` |
| `diff-stat` (as `diff`) | `git diff --no-renames --numstat` |
| `changed-files` (as `diff`) | `git diff --no-renames --name-status` |
| `refs [<folder>]` | `git show-ref` |
| `merge-base [--all] <a> <b>` | `git merge-base` |
| `merge-tree [--allow-unrelated-histories] [<base>] <ours> <theirs>` | `git merge-tree --write-tree -X no-renames`: the tree, then a kind and a path for each conflict |
| `torture-check [--all] [--only <n>] [--seed <n>] [--rounds <n>]` | the fourteen checks below |
| `call <function> <json>` | what a `.bext` extension answers |

Exit codes: 0 done; 1 no (conflicts, no merge base, a failed check); 2 bad arguments; 3 refused; 4 no answer.

## Link the library

```blood
Package {
    name: "app"
    version: "0.1.0"
    entry: "app.main"
    caps: [.Fs, .Stdio]
    deps: [
        Dep {
            name: "bgit"
            source: .Git { url: "https://github.com/vilmerfrost/bgit.git", rev: "<40-digit commit>" }
            caps: [.Fs]
        }
    ]
    grants: [Grant { via: ["bgit", "bsafe"], caps: [.Fs] }]
}
```

`bgit` links [`bsafe`](https://github.com/vilmerfrost/bsafe), the shared pure-Blood secret-fence library. Run `blood pkg lock` after adding it to your `package.blood`.

```blood
namespace app

fn report(mut r: bgit.Repo) needs { std.sys.Fs, std.sys.Stdio } fails { bgit.GitError, std.sys.IoError } {
    for c in r.log(bgit.LogOptions { limit: 10 })?.commits { std.sys.Stdio.write_out("${c.oid.hex()} ${c.subject}\n")? }
    let m = r.merge_tree("main", "topic")?
    for c in m.conflicts { std.sys.Stdio.write_out("${c.kind.slug()} ${c.path}\n")? }
    if r.file_in(m.tree, "README.md")? is .Some(f) { std.sys.Stdio.write_out("the merged file has ${f.data.len()} bytes\n")? }
}

pub fn main() {
    provide { std.sys.Host } {
        try {
            let r = bgit.open(".", bgit.Options {})?
            defer bgit.close(move r)
            report(mut r)?
        } catch {
            bgit.GitError { code, message } => std.sys.Stdio.eprintln("${code.slug()}: $message")
            std.sys.IoError { kind, .. } => std.sys.Stdio.eprintln("cannot write: $kind")
        }
    }
}
```

Keep one `Repo` open for many questions. Each question first looks for what has changed on the disk, so the answers stay
right while others commit, repack or prune. A `Repo` is linear: hand it to `bgit.close` once.

### API

All functions say `needs { std.sys.Fs } fails { bgit.GitError }`, unless a line below says otherwise.

| Function | Gives |
|---|---|
| `bgit.open(path, move options) -> Repo`, `bgit.close(move r)` | the repository around `path`; `close` cannot fail |
| `Options { settings: str = "", fence: Option<FencePolicy> }` | `settings`: the folder with the user's `git/ignore` and `git/attributes`; the fence is on by default |
| `r.resolve(rev) -> Oid`, `r.head() -> Head`, `r.refs(folder) -> Vec<Named>` | a commit; the branch and its commit; refs with their ids, and what annotated tags lead to |
| `r.log(LogOptions { tip, base, paths, limit }) -> Log` | commits, the newest first |
| `r.merge_bases(a, b) -> Vec<Oid>`, `r.merge_base(a, b) -> Option<Oid>`, `r.ahead_behind(a, b) -> (u64, u64)` | common ancestors and distances |
| `r.merge_tree(ours, theirs) -> Merge`, `r.merge_tree_over(base, ours, theirs) -> Merge` | the merged tree, its conflicts, the files that merged; `Merge.is_clean()` |
| `r.merge_tree_unrelated(ours, theirs) -> Merge` | as `merge_tree`, also for commits without a common ancestor, which `merge_tree` refuses |
| `r.file_in(tree, path) -> Option<File>` | a file of any tree, also of the last merge |
| `r.show(rev) -> Shown`, `r.show_file(rev, path) -> File` | a commit with its patch; a file |
| `r.diff(range, paths) -> Diff`, `r.diff_stat(range, paths) -> DiffStat`, `r.changed_files(range, paths) -> Vec<Changed>` | patch text; counts; names |
| `Range`: `.Checkout`, `.Staged`, `.Since { rev }`, `.Between { from, to }`, `.Fork { from, to }` | the two sides |
| `r.status(StatusOptions { paths, untracked }) -> Status` | branch, upstream, changes, untracked files; `Status.is_clean()` |
| `r.ref_loads() -> u64` | how often `packed-refs` was read (needs and fails nothing) |
| `bgit.render.*_text`, `bgit.render.*_json` | every answer as text and as JSON (they need nothing) |

`GitError { code, message }` has one of these codes: `Corrupt`, `Unsupported`, `Refused`, `NotFound`, `BadArgs`, `TooLarge`,
`Busy`, `Io`. A message never holds file content.

### Merging in memory

`merge_tree` gives the tree that Git would write, conflict markers included, and keeps the new objects in memory: `file_in`
reads them until the next merge of the same `Repo`. Two merge bases or more are merged with each other first. The
`conflict-marker-size` attribute sets the length of the markers, as in Git; without it they have 7 characters. The kinds:

`TEXT_CONFLICT`, `ADD_ADD`, `MODIFY_DELETE`, `BINARY`, `MODE`, `SYMLINK`, `SUBMODULE`, `TYPE_CHANGE`, `FILE_DIRECTORY`.

`moved` (JSON: `moved_to`) says where a version is when it could not stay at its path.

## What it refuses

- An alternate object folder outside the repository, by any way: absolute, relative, through a link or through another alternate.
- A link anywhere among the packs and loose objects. A link or a second hard link among the refs, `HEAD` and `packed-refs`.
- Any object whose SHA-1 is not its id, and any broken delta, pack, index or tree. A broken commit-graph or multi-pack-index
  counts as absent, because both only save time.
- The content of secret files (the names in `bsafe`: environment files, keys, credentials) and of files with a second hard link.
  `status` and `changed-files` name such a file. `diff` lists it under `withheld`. `show` refuses it. `--no-fence` or
  `fence: .None` opens the fence.
- A merge of two commits without a common ancestor (`refused`, exit code 3; Git ends with 128).
  `merge-tree --allow-unrelated-histories` and `merge_tree_unrelated` merge them over an empty tree.

`bsafe` does not open a name with a backslash, which is legal outside Windows. `bgit` reads such a file itself, with the same rules
for names, links and second hard links. It looks at the path again after the read, where `bsafe` pins the open file to its folder;
only a program that swaps a folder for a link and back within one read would go unseen.

Not proved: a pack that another program shortens in place while it is mapped can still stop the process. Git itself never
does that; it writes a new file and renames it. Loose objects and packs may have a second hard link, as a local clone makes them.

## Where it differs from Git

- **No rename detection.** A moved file is one deleted and one added. `merge-tree` matches `-X no-renames`; it does not see that
  both sides moved a file.
- **Only the repository's own configuration counts.** Global and system files are not read; `settings` adds the user's
  `git/ignore` and `git/attributes`. Conflicts always have the `merge` style.
- **Settings that bgit does not follow are errors, never guesses.** With one of these in the repository's configuration, `status`,
  `diff`, `diff-stat`, `changed-files`, `merge-tree` and `show <rev>` fail with `Unsupported` (exit code 4): `include.path` and
  `includeIf`, `core.excludesFile`, `core.attributesFile`, `core.symlinks=false`, and `diff.algorithm` set to `patience` or
  `minimal` (`myers`, `default` and `histogram` work). `log`, `refs`, `merge-base` and `show <rev>:<path>` do not depend on them
  and answer.
- A hunk header has Git's default function name. `diff.<driver>.xfuncname` is not read.
- These fail with `Unsupported`: SHA-256 and reftable repositories, split and sparse indexes, grafts, filter and merge drivers
  other than LFS pointers, conflict markers of more than 65,536 characters, a diff of the checkout during an unfinished merge
  (`status` works), names that are not UTF-8.
- A separate Git folder needs `core.worktree`. The Git folder and the worktree have to name each other.
- Git's untracked cache is not used.

## Speed

Measured on an Apple M5, release build. A repository with 51,000 commits and 43,000 refs, one process for each question, the
start of the process included:

| | bgit | git 2.98 |
|---|---|---|
| `log -n 50` | 5.1 ms | 5.1 ms |
| `refs`, all | 16.8 ms | 16.8 ms |
| `merge-tree` | 3.9 ms | 4.2 ms |
| `status`, 5,000 files | 69 ms | 78 ms, or 18 ms with its untracked cache |

In an open `Repo`, on the fixtures of the checks: `log` of 50 commits among 50,000 packed refs about 0.1 ms, a criss-cross
`merge_tree` with three conflicts about 0.2 ms.

## The base for a `.bext` extension

`bgit.bridge.MANIFEST` and `bgit.bridge.call(name, args, options) -> Bytes` are everything except the C entry points. `args` is a JSON
list with the path of the repository first. This library exports no symbol and provides no service, so the extension is a small
package of its own, with the dependency and the grant as above, `caps: [.Fs]` and `ffi: Ffi { symbols: ["bext_*"] }`:

```blood
namespace bext_bgit

/// Copy what fits; the caller sees from the length that it needs a larger buffer.
fn hand(b: [u8], mut to: [u8]) -> i64 {
    if b.len() <= to.len() { for i in 0..b.len() { to[i] = b[i] } }
    b.len().to_i64()
}

@export("bext_abi_version")
pub fn bext_abi_version() -> u32 { 1 }

@export("bext_manifest")
pub fn bext_manifest(mut out: [u8]) -> i64 { hand(bgit.bridge.MANIFEST, mut out) }

@export("bext_call")
pub fn bext_call(fn_name: [u8], args_json: [u8], mut out: [u8], mut err: [u8]) -> i64 {
    provide { std.sys.SystemFs } {
        try { hand(bgit.bridge.call(bgit.util.text(fn_name), args_json, bgit.Options {})?, mut out) } catch {
            bgit.GitError { code, message } => {
                let text = "${code.slug()}: $message"
                let b: [u8] = text
                let n = std.num.min(b.len(), err.len())
                for i in 0..n { err[i] = b[i] }
                // An error is below 0, also when `err` has no room for its text: 0 would be a success.
                -(std.num.max(n, 1).to_i64())
            }
        }
    }
}
```

```sh
blood build . --release --emit cdylib --rt-prefix bext_bgit -o bext_bgit.bext.dylib
```

Its functions are `status`, `log`, `refs`, `show`, `show_file`, `diff`, `diff_stat`, `changed_files`, `merge_base` and `merge_tree`.
`bgit call log '[".","HEAD",5]'` shows an answer without an extension.

## The fourteen checks

`bgit torture-check --all` makes its fixtures with stock `git` in the folder for temporary files, and asks stock `git` for the
right answers. Use Git 2.98.0 for these comparisons on Linux and macOS. Git 2.43.0 prints UTC dates differently,
accepts a numeric prefix in malformed marker sizes and can detect renames even with `-X no-renames`.
No check fails for being slow. A child that hangs for two minutes is stopped.

| | Check |
|---|---|
| 1 | Alternates outside the root are refused, and no answer shows a fenced file |
| 2 | Links among the packs and objects are refused |
| 3 | Links and hard links among the refs are refused |
| 4 | Broken deltas: rings, wrong sizes, wrong offsets, a chain of 2,000, and 400 random wrong bytes in a pack |
| 5 | The index, a pack and its index cut at hundreds of places |
| 6 | Reads while another process commits, repacks, collects and prunes |
| 7 | Objects under a wrong id |
| 8 | 50,000 packed refs, read once |
| 9 | Criss-cross merges: both merge bases, Git's trees, the conflict kinds, nothing written |
| 10 | Names in another case and untracked folders, including distinct `Lib`, `LIB` and `lib` on case-sensitive disks |
| 11 | 18 odd states and random histories: the same answers as Git, byte for byte |
| 12 | Unrelated histories: refused as Git refuses them, merged like Git with `--allow-unrelated-histories` |
| 13 | `conflict-marker-size`: 17 rules, valid and odd, give Git's trees |
| 14 | Changed files with a backslash in the name: Git's diffs; only fenced names and second hard links are withheld |

`--seed` and `--rounds` make check 11 a fuzzer. The run always removes its folders, also after a failure; the line of a failed
check says what differed, and `--only` with the same seed makes the case again. Only a run that is killed leaves its
`bgit-torture-*` folder behind.
