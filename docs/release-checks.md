# Verify a release build

Run these checks from the repository root on Linux with Blood 0.0.28,
stock Git first on `PATH`, and Python 3 for the independent
[bgit POC](https://github.com/JMK-Studio/bgit-poc). The POC keeps the
synthetic history and Python harness outside the Blood workspace.

```sh
set -eu
work=$(mktemp -d)
export BLOODTOOLS_TELEMETRY=0
blood build --release -o "$work/bgit"
"$work/bgit" --version
git --version
"$work/bgit" torture-check --all
git clone https://github.com/JMK-Studio/bgit-poc.git "$work/poc"
BGIT="$work/bgit" python3 "$work/poc/check.py"
```

Keep the build log, source revision, compiler version, POC revision and
test output together for review. The absolute `BGIT` path ensures both
suites exercise the same release executable. The POC makes its writes in
a disposable clone. Its hook check passes when bgit skips a blocking Git
hook. Run required validation separately before allowing writes.

## Baseline for 2.8.0

At `5bd05a81d94407029a793f73423efec0121b298a` on Linux x86-64 with Git
2.56.0, the POC passed 17 checks. The upstream suite passed 35/35 on a
single filesystem. With `/tmp` mounted separately, check 34 reported
different stderr outside a repository: Git described a mount boundary,
while bgit gave the generic missing-repository message. Both exited 128.
Record this difference if it recurs.

Blood warned of a known Clang 23.1.3 loop-vectorization miscompile at
`-O2`/`-O3`. Passing these tests cannot rule it out. Before distributing
a binary, use a fixed compiler (the warning recommends Clang 23.1.8+
or another unaffected supported driver via `BLOOD_CC`) and rerun both suites.
