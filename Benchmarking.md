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
`summary.csv` contains the first line (result) of each problem. The serialization logic is in `serialize_result.py`.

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

## Sampling

Run on a random subset of `N` files:
```
python3 benchmark.py -c config.toml --sample 20
```

## Flat CSV mode

Pass `-F`/`--flat-csv <path>` to additionally append results to a single flat CSV that accumulates runs across multiple benchmarks:
```
python3 benchmark.py -c config.toml -F /path/to/big_table.csv
```

Columns: `Timestamp;Problem;Result;Timeout;Category;CommitID;Conflict`

The commit ID is read automatically from the `VERSION` file embedded in `aprove.jar`.

### Conflict detection

When the same `(Problem, Category)` pair is run multiple times, the `Conflict` column tracks disagreements:

| Conflict | Meaning | Example |
|---|---|---|
| `NONE` | No conflict, most recent result kept | any -> any where any = any |
| `BROKEN` | Any result regressed to ERROR | any -> ERROR |
| `CONTRA` | Definitive results contradict | YES -> NO, NO -> YES |
| `BAD` | Definitive result became inconclusive | YES/NO -> MAYBE/KILLED |
| `GOOD` | Result improved | (MAYBE or KILLED) -> (YES or NO), ERROR -> (not ERROR) |

`BROKEN`, `CONTRA`, and `BAD` conflicts are listed individually after each run since they indicate regressions.

## Solver script

The solver script (`bench/solver`) dispatches to category-specific handler scripts in `bench/handlers/`. It can also be called directly to test a single problem:

```
APROVE=/path/to/aprove.jar solver --timeout 60 --category PTRS_AST /path/to/foo.ari
```

- `--timeout`: time limit in seconds
- `--category`: selects `handlers/<CATEGORY>.sh`, falling back to `__default__.sh`
- Output is written to stdout

New categories can be added by writing a new handler script in `bench/handlers/`, see existing handlers for examples.
