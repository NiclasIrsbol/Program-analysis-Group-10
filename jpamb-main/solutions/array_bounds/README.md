# Array-bounds analysis

This project compares a syntactic guard detector, an interval analysis, and
two relational analyses (guard facts and difference-bound matrices, DBM) for
JVM array accesses. It also includes optional Checker Framework and JBMC
comparisons, and concrete JVM replay of known faulty cases.

Run the commands below from the `jpamb-main` repository root. The evaluation
scripts are in `solutions/array_bounds/evaluation`; labels and the evaluation
manifest are in `solutions/array_bounds/src`. Forward slashes work in both
bash/zsh and PowerShell.

## Prerequisites and build

- Python 3.13 and `uv`
- Docker Desktop with its Linux engine running (or a configured Podman setup)
- A recent JDK (21 or newer) on `PATH`, for the JVM replay. The cases are
  compiled with the latest JDK inside the build container, so older local
  Java versions (for example Java 8) cannot run them.

The analyses need JPAMB's compiled classes and decompiled bytecode JSON. Build
those before running an evaluation:

```bash
uv run jpamb build --compile
```

This compiles the Java cases into `target/classes` and creates their JSON
representations under `target/decompiled`. The build runs `javac` and
`jvm2json` in the JPAMB container and may take some time on the first run.

The first `uv run --project solutions/array_bounds ...` command installs the
project's dependencies. Do not add `--no-sync` to that first run, or Python
cannot find the `jpamb` and `jvm` modules.

## Analyse a single method

```bash
uv run --project solutions/array_bounds array-bounds-analysis "jpamb.cases.ArrayBoundsProject.safeJoin:([II)I"
```

The analysis prints a verdict per array access (`safe`, `warning`,
`unreachable` or `unresolved`) and the possible outcomes. Choose the domain
with `JPAMB_DOMAIN` (`interval`, `guard-facts` or `dbm`, default `dbm`) and
disable information exchange with `JPAMB_EXCHANGE=off`:

```bash
JPAMB_DOMAIN=interval uv run --project solutions/array_bounds array-bounds-analysis "jpamb.cases.ArrayBoundsProject.safeJoin:([II)I"
```

In PowerShell, set the variables first with `$env:JPAMB_DOMAIN = "interval"`.

## Main evaluation

Run ten repetitions of each of the five configurations: interval, guard facts
with and without information exchange, and DBM with and without information
exchange:

```bash
uv run --project solutions/array_bounds python solutions/array_bounds/evaluation/evaluate.py --runs 10
```

The default output directory is `solutions/array_bounds/evaluation/results`.
It contains `runs.csv`, `accesses.csv`, and `summary.csv`. The default
ground-truth labels are read from `solutions/array_bounds/src/labels.csv`. A
full run takes several minutes, mostly for DBM with exchange; use `--runs 1`
for a quick check.

## Syntactic versus DBM evaluation

Compare the source-level syntactic guard analysis against DBM:

```bash
uv run --project solutions/array_bounds python solutions/array_bounds/evaluation/syntactic_evaluate.py --runs 10
```

This writes `syntactic_dbm_accesses.csv` and `syntactic_dbm_summary.csv` to
the evaluation results directory.

## Checker Framework and JBMC evaluation

The Checker Framework is not checked in (`tools/checker-framework/` is in
`.gitignore`). Unpack the bundled archive first:

```bash
mkdir -p tools/checker-framework && unzip -q tools/checker-framework-4.2.0.zip -d tools/checker-framework
```

Then run the Checker Framework Index Checker:

```bash
uv run --project solutions/array_bounds python solutions/array_bounds/evaluation/external_tools_evaluate.py
```

To also run JBMC with an unwind bound of 20, provide either the `jbmc`
executable or `docker`:

```bash
uv run --project solutions/array_bounds python solutions/array_bounds/evaluation/external_tools_evaluate.py --jbmc docker --unwind 20
```

Use `--checker-root`, `--classes`, or `--out` to override the default paths.
Results are written to
`solutions/array_bounds/evaluation/external-tools-results`. Do not commit the
unpacked Checker Framework folder.

## JVM replay evidence

Replay the concrete `@Case` inputs that expect out-of-bounds results:

```bash
uv run --project solutions/array_bounds python solutions/array_bounds/evaluation/replay_failures.py
```

The JVM runs with assertions enabled, so array accesses inside Java `assert`
expressions are actually evaluated during replay.

The script checks that array-tagged case methods are represented in both
`src/labels.csv` and `src/evaluation_manifest.csv`, and that every faulty
manifest method has a concrete replay input. It writes
`jvm_replay_failures.csv` to
`solutions/array_bounds/evaluation/evaluation-results`. A `confirmed` value
of `yes` means the JVM produced an "out of bounds" result for that specific
input; it is concrete evidence, not a proof of universal safety.

## Adding a benchmark case

1. Add the method to `cases/jpamb/cases/ArrayBoundsProject.java` with
   `@Tag({ARRAY})` and at least one `@Case`. A faulty method needs a `@Case`
   that expects `out of bounds`.
2. Add a row to `src/labels.csv` (`*` as index labels every array read of the
   method) and to `src/evaluation_manifest.csv`.
3. Run the tests: they fail if an array-tagged method is missing from either
   file.
4. Rebuild and rerun the evaluations above.

## Tests

Run the full array-bounds unittest suite:

```bash
uv run --project solutions/array_bounds python -m unittest discover -s solutions/array_bounds/tests -t .
```

This includes interpreter behavior, interval soundness, difference-bound
operations, and evaluation/replay inventory checks. These tests use fixtures
and source files, so they do not require the JPAMB build step above.
