# Run AProVE Benchmarks

The benchmarking setup lives in `aprove/bench/` inside the AProVE repository.
AProVE can be run either inside a **Docker container** (isolated, reproducible) or **locally** (faster, no container overhead).

## Setup

### Docker mode

Either load an existing image:
```
docker load -i image.tar
```

Or build the image from scratch (inside `bench/`):
```
docker build -t aprove_solver:some_ID .
```

### Local mode

Requires the same external tools used by the handlers (z3, minisat, loat, etc.) to be on `PATH`.
No additional setup beyond having AProVE built.

## Running Benchmarks

1. Build AProVE: `ant -f build-aprove.xml dist`
2. Run the benchmark script from inside `bench/`:
```
python3 benchmark.py -c config.toml
```
Arguments passed directly to the script override values in the config. Run `python3 benchmark.py -h` to see all options.

The script runs AProVE on the provided problem set in parallel and writes results to `OUTDIR`:
```
out/
- summary.csv
- results/
   - AProVE_FoSSaCS24/
        - coinflips01.ari.out
        - coinflips02.ari.out
   - AProVE_Special/
      - paper2.ari.out
```
`summary.csv` contains one row per problem with columns `File;Result;FullResult;InputPath;Time_ms`, where `Time_ms` is the wall-clock analysis time in milliseconds. The serialization logic is in `lib/serialize_result.py`.

### Example config (Docker mode)
```toml
FOLDER="/path/to/TPDB-ARI"
SUBDIR="PTRS_Standard"
CATEGORY="PTRS_AST"
TIMEOUT="3"
IMAGE="aprove_solver:java25"
OUTDIR="result"
APROVE_JAR="../dist/lib/aprove.jar"
EXTENSION="ari"
```

### Example config (local mode)
```toml
FOLDER="/path/to/TPDB-ARI"
SUBDIR="PTRS_Standard"
CATEGORY="PTRS_AST"
TIMEOUT="3"
LOCAL=true
APROVE_JAR="../dist/lib/aprove.jar"
OUTDIR="result"
EXTENSION="ari"
```

`LOCAL_JAVA` can optionally be set to the path of a specific java executable (default: `java`).
`IMAGE` is not required in local mode.

## Configuration reference

All keys below may be set in the TOML config. Any value can also be overridden on the command line (run `python3 benchmark.py -h` for the matching flags); CLI arguments take precedence over the config file.

| Key | Default | Description |
|---|---|---|
| `FOLDER` | — | **Required.** Base directory of the problem set (mounted into the container in Docker mode). |
| `SUBDIR` | — | **Required.** Subdirectory under `FOLDER` to scan (e.g. `PTRS_Standard`). |
| `CATEGORY` | — | **Required.** AProVE category; selects `handlers/<CATEGORY>.py`, falling back to `__default__.py`. |
| `TIMEOUT` | `"30"` | Per-file solver timeout in seconds. |
| `EXTENSION` | `"ari"` | Problem file extension to search for, without the leading dot. |
| `OUTDIR` | — | Output directory for per-file `.out` files and `summary.csv`. At least one of `OUTDIR`/`FLAT_CSV` is required. |
| `FLAT_CSV` | — | Append results to a single cumulative CSV shared across runs. At least one of `OUTDIR`/`FLAT_CSV` is required. |
| `LOCAL` | `false` | Run AProVE directly via `java` instead of Docker. Requires `APROVE_JAR`. |
| `IMAGE` | — | Docker image/tag/ID. Required unless `LOCAL` is set. |
| `APROVE_JAR` | — | Path to `aprove.jar`. Required with `LOCAL`; in Docker mode it is mounted into the container if set. |
| `LOCAL_JAVA` | `"java"` | Java executable to use in local mode. |
| `JVM_MEMORY` | (JVM default) | Max JVM heap `-Xmx` (e.g. `"8g"`), applied in both Docker and local runs. Empty → JVM default heap (≈¼ of available RAM). |
| `DOCKER_MEMORY` | — | Hard memory cap for the Docker container (`--memory`/`--memory-swap`, e.g. `"10g"`). Docker mode only; no CLI flag. |
| `MAX_CONCURRENT_FILES` | CPU count | CPU/core budget for parallelism. Files run in parallel = `MAX_CONCURRENT_FILES // CORES_PER_FILE`. |
| `CORES_PER_FILE` | `1` | CPU cores one file's analysis is assumed to use (some handlers run several solver processes per file). Scales down the parallel file count to avoid oversubscription. |
| `RAW_RESULT` | `false` | Record the raw first output line instead of normalising to `YES/NO/MAYBE/KILLED/ERROR`. Use for complexity categories (e.g. `WORST_CASE(...)`). |
| `CERT` | `false` | Request CPF3 certificate output (AProVE run with `-p cpf -C ceta`, converted to CPF3). |
| `RESUME` | `false` | Skip files that already have a result in `summary.csv`. Mutually exclusive with `RERUN`. |
| `RERUN` | — | Re-run only files whose previous result is one of the comma-separated values (e.g. `"MAYBE,KILLED,ERROR"`). Mutually exclusive with `RESUME`. |
| `SAMPLE` | — | Randomly run only `N` files from the (filtered) problem set. |
| `SAMPLE_PCT` | — | Randomly run `PCT`% of files (ignored if `SAMPLE` is set). |
| `SEED` | — | Random seed for `SAMPLE`/`SAMPLE_PCT`, for reproducible sampling. |

## Resume & rerun

**Resume** - continue an interrupted run, skipping files that already have a result in `summary.csv`:
```
python3 benchmark.py -c config.toml --resume
```

**Rerun** - re-run only files that previously got a specific result (comma-separated):
```
python3 benchmark.py -c config.toml --rerun MAYBE,KILLED,ERROR
```

Both modes preserve the existing `summary.csv` and update results in place. They are mutually exclusive. If no `summary.csv` exists yet, `--rerun` exits with a warning while `--resume` simply runs everything.

## Certificate output

Pass `--cert` to request CPF3 certificate output alongside each result:
```
python3 benchmark.py -c config.toml --cert
```
Or set `CERT=true` in the config file. When enabled, AProVE is invoked with `-p cpf -C ceta` and the resulting CPF2 proof is automatically converted to CPF3 via the bundled converter. Only meaningful for categories where AProVE can produce YES/NO results.

## Batch mode

Run every `*.toml` config found in a directory sequentially:
```
python3 benchmark.py --runall path/to/configs/
```
All other flags (e.g. `--resume`, `--cert`, `-F`) are forwarded to each config run.

## Sampling

Run on a random subset of `N` files:
```
python3 benchmark.py -c config.toml --sample 20
```

Pass `--seed` for a reproducible sample:
```
python3 benchmark.py -c config.toml --sample 20 --seed 42
```

`--sample-pct PCT` samples a percentage of the problem set instead of a fixed count. `--seed` works with both.

## Flat CSV mode

Pass `-F`/`--flat-csv <path>` to additionally append results to a single flat CSV that accumulates runs across multiple benchmarks:
```
python3 benchmark.py -c config.toml -F /path/to/big_table.csv
```

Columns: `Timestamp;Problem;Result;Timeout;Category;CommitID;Conflict;Time_ms`

`Time_ms` is the wall-clock analysis time in milliseconds. The commit ID is read automatically from the `VERSION` file embedded in `aprove.jar`.

### Conflict detection

When the same `(Problem, Category)` pair is run multiple times, the `Conflict` column tracks disagreements:

| Conflict | Meaning | Rows kept |
|---|---|---|
| `NONE` | No conflict, result and runtime unchanged | 1 (replaced) |
| `BROKEN` | Any result regressed to ERROR | both |
| `CONTRA` | Definitive results contradict | both |
| `BAD` | Definitive result became inconclusive | both |
| `GOOD` | Result improved | both |
| `FASTER` | Same result, but runtime improved | both |

For `FASTER`, both the old row and the new row are kept so the time improvement is visible. `BROKEN`, `CONTRA`, and `BAD` are listed individually after each run since they indicate regressions. `FASTER` improvements are listed with `old_ms → new_ms (-X%)`.

### Cleaning up conflicts

Once conflicts have been reviewed, collapse the flat CSV back to one row per `(Problem, Category)` — keeping the most recent result for each — and reset all `Conflict` flags to `NONE`:

```
python3 benchmark.py --flat-csv /path/to/big_table.csv --clean-conflicts
```

This is useful after a regression has been fixed and the old conflict rows are no longer needed.

## Release smoke test

A quick pipeline to verify a new jar before releasing. Tests run inside Docker to match the competition environment exactly.

1. Build the jar and a fresh Docker image:
   ```
   ant -f build-aprove.xml dist
   docker build -t aprove_solver:release_candidate bench/
   ```

2. Run all example configs against it, appending to a flat CSV so results can be compared against a previous baseline:
   ```
   python3 benchmark.py --runall bench/example_configs/ -J dist/lib/aprove.jar --image aprove_solver:release_candidate -F results.csv
   ```

3. Check the output for ERRORs and conflicts. A clean release should show no `BROKEN` or `CONTRA` conflicts and zero ERROR results. Any `BAD` or `GOOD` conflicts are worth investigating before tagging. `FASTER` conflicts are a good sign — they indicate runtime improvements on specific examples.

## Solver script

The solver script (`bench/solver`) dispatches to category-specific handler modules in `bench/handlers/`. It can also be called directly to test a single problem:

```
APROVE=/path/to/aprove.jar solver --timeout 60 --category PTRS_AST /path/to/foo.ari
```

- `--timeout`: time limit in seconds
- `--category`: selects `handlers/<CATEGORY>.py`, falling back to `__default__.py`
- `--cert`: request CPF3 certificate output (AProVE is run with `-p cpf -C ceta` and the result is converted to CPF3)
- `--meta`: print the result labels for a category as JSON and exit (used internally by `benchmark.py`)
- Output is written to stdout

New categories can be added by writing a `bench/handlers/<CATEGORY>.py` module that exposes:
```python
def run(timeout: int, benchmark: Path, cert: bool) -> str: ...
```
Optionally define `RESULT_LABELS: list[str]` to tell `benchmark.py` which result labels to display in the summary table. See existing handlers for examples; shared AProVE invocation helpers live in `bench/lib/solver.py`.
