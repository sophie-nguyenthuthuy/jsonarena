# Full results

Python 3.12.16 · Linux x86_64 · 2026-11-23T15:37:51+00:00 · median of 10 runs

## Datasets

| Dataset | Size |
|---------|-----:|
| numbers | 0.79 MB |
| structs | 0.73 MB |
| strings | 0.61 MB |
| mixed | 4.58 MB |

## Parse (ms, lower is better)

| Library | numbers | structs | strings | mixed |
|---------|---:|---:|---:|---:|
| msgspec | 7.13 | 5.82 | 2.63 | 90.92 |
| orjson | 5.77 | 5.45 | 3.43 | 100.49 |
| python-rapidjson | 9.19 | 9.43 | 6.24 | 134.96 |
| simplejson | 12.58 | 10.35 | 2.25 | 150.03 |
| json (stdlib) | 11.57 | 9.40 | 2.34 | 138.33 |
| ujson | 7.47 | 7.27 | 2.27 | 94.10 |

## Serialize (ms, lower is better)

| Library | numbers | structs | strings | mixed |
|---------|---:|---:|---:|---:|
| msgspec | 3.52 | 1.58 | 0.29 | 16.61 |
| orjson | 1.97 | 1.21 | 0.10 | 13.62 |
| python-rapidjson | 23.38 | 5.62 | 2.75 | 52.59 |
| simplejson | 46.29 | 20.72 | 1.02 | 221.73 |
| json (stdlib) | 25.15 | 9.31 | 1.80 | 72.92 |
| ujson | 8.44 | 5.49 | 2.84 | 46.01 |

## Excluded

None — all entries ran and passed correctness.
