# July 21, 2026 web dependency analysis snapshot

`results/` contains the derived JSON for the 2,162 websites included in the
published analysis. These are not new measurements. The 2,179 original
measurement JSON files remain unchanged at the repository root.

- Raw observations and published tables:
  [`c1bf6c5`](https://github.com/irvin/web-resilience-test-result/tree/c1bf6c5912df6215def7591108aa88a8266b79e7)
  (see [`statistic.tsv`](../../statistic.tsv) and
  [`overall-result.tsv`](../../overall-result.tsv)).
- Correction code:
  [`web-resilience-test@1f9e198`](https://github.com/irvin/web-resilience-test/tree/1f9e1980640ab497c493a8b0bbe53969ea522a41),
  using rule `response-header-terminal-v1`.
- Exclusions: 17 records had a homepage HTTP 5xx response and were not included.
  HTTP errors on individual subresources do not exclude an entire website.

Every derived record carries an `analysis_snapshot` field with the rule, the
original dataset commit and the original JSON filename. The four per-site
resource counts (domestic/foreign cloud/direct) were checked against
`statistic.tsv`. To consume the snapshot, pin this repository to the commit that
contains it and use the root TSVs with the JSON under `results/`, not the raw
JSON at the repository root.

## Reproduce the export

Use the [exporter at Profile commit `463096baf`](https://github.com/irvin/web-resilience-test-profile/blob/463096bafac3788aa7ea55095f90f404ba27adb4/scripts/prepare-analysis-snapshot.js).
From that Profile checkout, with its `test-result` submodule initialized at
`c1bf6c5`, run:

```sh
snapshot_output="$(mktemp -d)"
node scripts/prepare-analysis-snapshot.js /path/to/research-at-1f9e198 "$snapshot_output/input"
```

The JSON files in the export correspond to `results/` here. The export also
copies the existing tables and charts for local verification. Those files are
not duplicated in this snapshot.
