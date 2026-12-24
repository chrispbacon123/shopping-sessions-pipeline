# Shopping Sessions pipeline (Builders Buildathon, Databricks track)

A single native Rust binary that implements `rules.md` exactly:
memory-mapped CSV parsing in parallel (rayon), hash-partitioned dedup on `event_id`,
union-find over `links/` for person identity, per-person sessionization,
last-touch click attribution and 7-day assists (interval sweep), and Parquet output
(arrow-rs, uncompressed).

Run: `DATA_DIR=/data OUTPUT_DIR=/output /app/shopping_sessions` (or pass the two dirs as args).
Set `VERBOSE=1` for per-phase timings on stderr.

Open-source libraries used: rayon, memmap2, memchr, xxhash-rust, arrow-rs (parquet, arrow-array, arrow-schema), mimalloc, libc.
All code was written during the Buildathon weekend. MIT licensed.

## Tests

The binary includes a built-in parser fuzz/correctness check that compares the fast CSV
record parser against a reference parser on random inputs. It needs no input data, so it
runs on a clean checkout:

```sh
cargo build --release
FUZZCSV=1 ./target/release/shopping_sessions
```

It prints `fuzz_csv2 ok, N records compared` on stderr and exits 0 on success.
`FUZZPID=1` likewise runs the people-table concurrency check without data.
`FUZZTS=1` (timestamp parser check) reads the window from `manifest.json` in the data dir.
