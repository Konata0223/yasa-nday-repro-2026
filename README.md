# YASA N-day reproduction reports

This repository contains eighteen Python N-day reproductions performed with **YASA-Engine v0.3.3**. Each reproduction is tested twice: on the vulnerable source (the parent of the upstream fix) and on the fixed source. YASA reports at least one finding before the fix and zero findings after the fix in every case.

| CVE | Target project | GitHub stars at test time | Tested vulnerable commit | Fixed commit | YASA findings |
|---|---|---:|---|---|---:|
| [CVE-2026-61539](reports/CVE-2026-61539.md) | `xorbitsai/inference` | 9,758 | `4cefcaa` | `1b3d220` | 1 → 0 |
| [CVE-2026-71428](reports/CVE-2026-71428.md) | `Unstructured-IO/unstructured` | 16,057 | `f6eea75` | `445c957` | 1 → 0 |
| [CVE-2026-115324](reports/CVE-2026-115324.md) | `mem0ai/mem0` | 71,172 | `3a9fcdb` | `a2ffca3` | 1 → 0 |
| [CVE-2026-105192](reports/CVE-2026-105192.md) | `LMCache/LMCache` | 12,729 | `5070f18` | `160b6de` | 1 → 0 |
| [CVE-2025-66455](reports/CVE-2025-66455.md) | `InternLM/lmdeploy` | 8,190 | `eb94bd8` | `f05b4ad` | 1 → 0 |
| [CVE-2026-78683](reports/CVE-2026-78683.md) | `nltk/nltk` | 14,791 | `8493007` | `f26b375` | 1 → 0 |
| [CVE-2026-53998](reports/CVE-2026-53998.md) | `Arize-ai/phoenix` | 12,901 | `30ccbe6` | `e7224a6` | 1 → 0 |
| [CVE-2026-37004](reports/CVE-2026-37004.md) | `BerriAI/litellm` | 66,466 | `3a6db70` | `d910a95` | 3 → 0 |
| [CVE-2026-62240](reports/CVE-2026-62240.md) | `crewAIInc/crewAI` | 62,443 | `b6fbe07` | `5d4851e` | 1 → 0 |
| [CVE-2025-29783](reports/CVE-2025-29783.md) | `vllm-project/vllm` | 99,974 | `c2bd219` | `288ca11` | 1 → 0 |
| [CVE-2024-34359](reports/CVE-2024-34359.md) | `abetlen/llama-cpp-python` | 10,728 | `5ab40e6` | `b454f40` | 1 → 0 |
| [CVE-2024-5751](reports/CVE-2024-5751.md) | `BerriAI/litellm` | 66,486 | `2b9e953` | `fcea4c2` | 1 → 0 |
| [CVE-2024-23346](reports/CVE-2024-23346.md) | `materialsproject/pymatgen` | 2,046 | `12ab947` | `c231cbd` | 1 → 0 |
| [CVE-2024-23730](reports/CVE-2024-23730.md) | `run-llama/llama-hub` | 3,445 | `2247b1b` | `c01416e` | 1 → 0 |
| [CVE-2023-34540](reports/CVE-2023-34540.md) | `langchain-ai/langchain` | 151,412 | `61938a0` | `a2f191a` | 1 → 0 |
| [CVE-2023-34541](reports/CVE-2023-34541.md) | `langchain-ai/langchain` | 151,412 | `3a78450` | `fab2445` | 2 → 0 |
| [CVE-2022-31605](reports/CVE-2022-31605.md) | `NVIDIA/NVFlare` | 1,110 | `6416843` | `4de9782` | 1 → 0 |
| [CVE-2017-2810](reports/CVE-2017-2810.md) | `jazzband/tablib` | 4,760 | `05bd0d1` | `69abfc3` | 1 → 0 |

Every target repository across the eighteen cases exceeded the 1,000-star requirement in the YASA N-day scoring rules. All eighteen reports are N-day reproductions of disclosed CVEs.

## Environment

- YASA-Engine **v0.3.3**, tag commit `3422b180995988263b5889c82eb77c32972c9ab1`
- Built from source on macOS arm64, Node.js 18.20.8
- Checker pack: `taint-flow-python-default`
- Python UAST parser and UAST binaries: `0.2.22`

## Method

For each CVE, the report provides:

1. The GitHub advisory and its fix commit.
2. The vulnerable and fixed source snapshots used for the test.
3. A `rule_config.json` that scopes the YASA entry point and models the attacker-controlled input as a taint source.
4. The complete YASA terminal log, SARIF output for the positive run, and the zero-result summary for the fixed run.

Each report specifies the exact entry point, taint source, sink, and rule configuration used. `CVE-2026-115324` adds the Databricks Statement Execution API sink (`statement_execution.execute_statement`); the proposed rule and regression tests are in [YASA-Engine PR #495](https://github.com/antgroup/YASA-Engine/pull/495). The five newer cases and the ten reports added on 2027-01-01 define focused rules for their disclosed attack surfaces. All rule files, logs, snapshots, and comparisons are preserved under `evidence/`.

The earlier three claims, the five newer claims, and the ten reports added on 2027-01-01 were posted in YASA Issue #57 in [this comment](https://github.com/antgroup/YASA-Engine/issues/57#issuecomment-8223792089), [this comment](https://github.com/antgroup/YASA-Engine/issues/57#issuecomment-8253946707), and the January 1 claim recorded below, respectively. This repository is the public report archive for those claims.

January 1 claim: [Issue #57 comment](https://github.com/antgroup/YASA-Engine/issues/57#issuecomment-8271537902).

## Verification captures

Each report includes a terminal screenshot from a second static check of the same snapshots. The capture shows the executed commands, sink label, file and entry-point counts, and finding counts. The final PASS checks the counts against the archived results. Times in the screenshots are UTC.

The capture uses local shortcuts for Node (`./node`) and the YASA checkout (`./engine`). The analysis outputs went to a separate `./runs` directory to preserve the original evidence. The adjacent `verification.json` contains selected fields from both new scan summaries and SHA-256 hashes of the inputs and screenshot.

## Layout

```text
reports/                         Technical reports, one per CVE
evidence/<CVE>/rule_config.json  Exact YASA rule configuration used
evidence/<CVE>/vulnerable/       Source snapshot before the fix
evidence/<CVE>/fixed/            Source snapshot after the fix
evidence/<CVE>/yasa-*.log        Full YASA run logs
evidence/<CVE>/report-*/         SARIF / scan summary outputs
evidence/<CVE>/advisory-GHSA.json
```

For CVE-2026-61539, the evidence directory also contains a non-destructive dynamic harness (`poc_harness.py`) and its before/after logs. The injected expression only writes a marker file inside the evidence directory; it does not invoke a shell or access the network.

## Publication note

Local absolute workspace paths in the captured logs and SARIF were normalized to `/workspace/...` before publication. No analysis result, source excerpt, or command output was otherwise changed.
