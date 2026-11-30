# Full results

Python 3.12.16 · Linux x86_64 · 2026-11-30T16:29:58+00:00 · median of 10 runs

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
| msgspec | 6.69 | 5.82 | 2.61 | 88.96 |
| orjson | 5.56 | 5.46 | 3.43 | 98.75 |
| python-rapidjson | 9.19 | 9.35 | 6.30 | 135.22 |
| simplejson | 12.45 | 10.23 | 2.24 | 135.26 |
| json (stdlib) | 11.49 | 9.18 | 2.34 | 128.23 |
| ujson | 7.34 | 7.21 | 2.25 | 87.58 |

## Serialize (ms, lower is better)

| Library | numbers | structs | strings | mixed |
|---------|---:|---:|---:|---:|
| msgspec | 3.49 | 1.59 | 0.29 | 16.17 |
| orjson | 1.96 | 1.21 | 0.10 | 13.47 |
| python-rapidjson | 23.03 | 6.11 | 2.73 | 52.43 |
| simplejson | 43.37 | 19.85 | 1.01 | 210.61 |
| json (stdlib) | 24.80 | 9.31 | 1.79 | 74.11 |
| ujson | 8.33 | 5.45 | 2.81 | 45.43 |

## Excluded

None — all entries ran and passed correctness.
