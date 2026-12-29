# CLAUDE.md: `bgit`

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide list` and `blood show <symbol>` before you
   write Blood code. Never guess Rust or Zig syntax.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, the library has `caps: [.Fs]` and starts nothing, `provide { std.sys.Host }` stands in
   `cli/main.blood` and `test` blocks only, functions of 450 lines or less, fail closed.
3. Gate: `blood check && blood lint && blood test`, `blood build --release -o ./bgit`, `./bgit torture-check --all` (`24/24`), then
   `bsynth scan --repo . --json` (0 hazards).
4. Stock Git is the judge of every answer and of every byte that `add` and `commit` write. A difference is a bug or a line in the
   README under "Where it differs from Git".
5. The public API in [README.md](README.md) and the help in `cli/args.blood` change with the code, in the same commit.
6. bgit runs no hook, no filter and no `git`, makes up no author, and gets no push. `--help` and each commit say that hooks were
   skipped. Worktrees are made with `bsap`.
