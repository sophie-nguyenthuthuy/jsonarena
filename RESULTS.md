# Full results

Python 3.12.16 · Linux x86_64 · 2026-12-07T16:36:18+00:00 · median of 10 runs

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
| msgspec | 7.19 | 6.01 | 2.65 | 93.57 |
| orjson | 5.49 | 5.51 | 3.45 | 102.94 |
| python-rapidjson | 9.28 | 9.42 | 6.43 | 138.90 |
| simplejson | 12.66 | 10.40 | 2.25 | 140.91 |
| json (stdlib) | 11.62 | 9.27 | 2.54 | 136.09 |
| ujson | 7.51 | 7.24 | 2.32 | 92.37 |

## Serialize (ms, lower is better)

| Library | numbers | structs | strings | mixed |
|---------|---:|---:|---:|---:|
| msgspec | 3.59 | 1.59 | 0.30 | 16.50 |
| orjson | 1.97 | 1.22 | 0.11 | 13.79 |
| python-rapidjson | 23.24 | 5.78 | 2.74 | 53.33 |
| simplejson | 45.30 | 20.38 | 1.01 | 225.81 |
| json (stdlib) | 25.09 | 9.43 | 1.80 | 72.68 |
| ujson | 8.43 | 5.47 | 3.14 | 45.94 |

## Excluded

None — all entries ran and passed correctness.
