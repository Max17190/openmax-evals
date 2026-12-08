# Open Max Published Evaluations (`v2026.12.25`)

Clean, paired, externally metered benchmark evaluations of **[Open Max](https://useopenmax.dev) `v2026.12.25`** (`c691b8ec`) against incumbent CLI coding agents (**Codex `0.171.0`**, **Pi `1.6.0`**, **OpenCode v2 `2.2.7`**) on **Terminal-Bench 2.1** (all 89/89 official tasks) and **DeepSWE v1.1** (fixed 20-task offline `no-network` slice).

- **Same containers, same timeout, 1 attempt:** Every harness ran inside ephemeral [Modal](https://modal.com) containers orchestrated by Harbor `0.26` with identical resource limits and `n_attempts = 1`.
- **External HTTP meter:** All upstream LLM traffic passed through an independent HTTPS proxy that recorded exact per-request status codes, prompt/cached/output tokens, and billed USD outside the task container (fixing harness self-reporting blind spots such as omitted reasoning tokens).
- **Validated `ATIF-v1.7` trajectories:** All **1110** validated trajectories are published as a secret-scanned release archive: [`openmax-evals-v2026.12.25-trajectories.tar.gz`](https://github.com/Max17190/openmax-evals/releases/tag/v2026.12.25) (`sha256: f91116dd52a67ed2…`).
- **Benchmark hygiene:** No hidden verifier scripts, reference solutions, raw upstream credentials, or cherry-picked reruns are included or used. See [`methodology.md`](methodology.md).

## Headline Results

### Terminal-Bench 2.1 · `gpt-6.2-sol` (`max`, 87/89 paired tasks (1 attempt))

| Harness | Version | Pass Rate | Total USD | `$/Pass` | Input Tokens | KV Cache | Reqs/Task | Median Wall | ATIF v1.7 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Open Max** | `2026.12.25` | **74/87 (85.06%)** | $21.18 | **$0.29** | 25.9M | 89.6% | 10.87 | 142.4s | 87/87 |
| Codex | `0.171.0` | 74/87 (85.06%) | $32.13 | $0.43 | 76.7M | 94.6% | 19.15 | 178.6s | 87/87 |
| OpenCode v2 | `2.2.7` | 73/87 (83.91%) | $29.25 | $0.40 | 46.5M | 87.2% | 16.56 | 149.8s | 87/87 |
| Pi | `1.6.0` | 71/87 (81.61%) | $21.95 | $0.31 | 47.2M | 93.9% | 17.41 | 128.3s | 86/87 |

*87/87 4-way paired (OpenCode v2 failed apt-get install on 2 Debian Bullseye qemu-* images). Full 89/89: Open Max 74/89 (83.15%, $0.291/pass), Codex 74/89 (83.15%, $0.442/pass), Pi 71/89 (79.78%, $0.313/pass).*

Receipts: [`runs/tb21-gpt-6.2-sol/summary.json`](runs/tb21-gpt-6.2-sol/summary.json) · [`runs/tb21-gpt-6.2-sol/per-trial.csv`](runs/tb21-gpt-6.2-sol/per-trial.csv)

### Terminal-Bench 2.1 · `gpt-6.2-astra` (`max`, 87/89 paired tasks (1 attempt))

| Harness | Version | Pass Rate | Total USD | `$/Pass` | Input Tokens | KV Cache | Reqs/Task | Median Wall | ATIF v1.7 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Open Max** | `2026.12.25` | **74/87 (85.06%)** | $89.68 | **$1.21** | 28.3M | 89.9% | 10.75 | 176.4s | 87/87 |
| Codex | `0.171.0` | 74/87 (85.06%) | $124.69 | $1.68 | 70.3M | 94.3% | 18.74 | 298.8s | 87/87 |
| OpenCode v2 | `2.2.7` | 72/87 (82.76%) | $91.61 | $1.27 | 32.4M | 84.6% | 13.95 | 150.4s | 87/87 |
| Pi | `1.6.0` | 71/87 (81.61%) | $75.32 | $1.06 | 40.0M | 94.2% | 16.43 | 144.7s | 86/87 |

*87/87 4-way paired (OpenCode v2 failed apt-get install on 2 Debian Bullseye qemu-* images). Full 89/89: Open Max 74/89 (83.15%, $1.222/pass), Codex 74/89 (83.15%, $1.715/pass), Pi 71/89 (79.78%, $1.072/pass).*

Receipts: [`runs/tb21-gpt-6.2-astra/summary.json`](runs/tb21-gpt-6.2-astra/summary.json) · [`runs/tb21-gpt-6.2-astra/per-trial.csv`](runs/tb21-gpt-6.2-astra/per-trial.csv)

### Terminal-Bench 2.1 · `deepseek/deepseek-v4.1-flash-1017` (`high`, 87/89 paired tasks (1 attempt))

| Harness | Version | Pass Rate | Total USD | `$/Pass` | Input Tokens | KV Cache | Reqs/Task | Median Wall | ATIF v1.7 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| OpenCode v2 | `2.2.7` | 75/87 (86.21%) | $1.41 | $0.019 | 140.5M | 98.1% | 33.14 | 212.1s | 87/87 |
| **Open Max** | `2026.12.25` | **72/87 (82.76%)** | $1.72 | **$0.024** | 144.7M | 97.6% | 31.06 | 254.9s | 87/87 |
| Pi | `1.6.0` | 67/87 (77.01%) | $1.59 | $0.024 | 124.7M | 96.8% | 34.00 | 224.7s | 86/87 |

*87/87 3-way paired (Codex is OpenAI Responses-only; OpenCode v2 failed apt-get install on 2 Debian Bullseye qemu-* images). Full 89/89: Open Max 72/89 (80.90%), Pi 67/89 (75.28%).*

Receipts: [`runs/tb21-deepseek-v4.1-flash/summary.json`](runs/tb21-deepseek-v4.1-flash/summary.json) · [`runs/tb21-deepseek-v4.1-flash/per-trial.csv`](runs/tb21-deepseek-v4.1-flash/per-trial.csv)

### DeepSWE v1.1 (Offline) · `gpt-6-luna` (`max`, 19/20 paired offline tasks (1 attempt))

| Harness | Version | Pass Rate | Total USD | `$/Pass` | Input Tokens | KV Cache | Reqs/Task | Median Wall | ATIF v1.7 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| OpenCode v2 | `2.2.7` | 13/19 (68.42%) | $4.44 | $0.34 | 257.6M | 98.4% | 87.95 | 1218.4s | 19/19 |
| Pi | `1.6.0` | 11/19 (57.89%) | $3.24 | $0.29 | 203.0M | 98.3% | 100.21 | 842.9s | 19/19 |
| **Open Max** | `2026.12.25` | **11/19 (57.89%)** | $4.46 | **$0.41** | 246.1M | 97.1% | 82.53 | 1230.6s | 19/19 |
| Codex | `0.171.0` | 10/19 (52.63%) | $2.89 | $0.29 | 148.3M | 97.4% | 65.95 | 599.2s | 19/19 |

*Deterministic 20-task sample from the 113 official DeepSWE v1.1 tasks (random.Random(20261225)), meter-gated at 45 RPM (0 rate-limit errors across 6,568 requests). 19/20 4-way paired (OpenCode v2 hit a 1800s VerifierTimeoutError on pwntools-tube-multiplexing); full 20/20: Open Max 12/20 (60.0%), Pi 12/20 (60.0%), Codex 10/20 (50.0%).*

Receipts: [`runs/deepswe-gpt-6-luna/summary.json`](runs/deepswe-gpt-6-luna/summary.json) · [`runs/deepswe-gpt-6-luna/per-trial.csv`](runs/deepswe-gpt-6-luna/per-trial.csv)

### DeepSWE v1.1 (Offline) · `deepseek/deepseek-v4.1-flash-1017` (`high`, 20/20 offline tasks (1 attempt))

| Harness | Version | Pass Rate | Total USD | `$/Pass` | Input Tokens | KV Cache | Reqs/Task | Median Wall | ATIF v1.7 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| OpenCode v2 | `2.2.7` | 17/20 (85.00%) | $1.16 | $0.068 | 178.1M | 98.8% | 97.90 | 714.8s | 20/20 |
| **Open Max** | `2026.12.25` | **15/20 (75.00%)** | $1.24 | **$0.082** | 187.7M | 99.0% | 87.70 | 893.8s | 20/20 |
| Pi | `1.6.0` | 12/20 (60.00%) | $0.94 | $0.078 | 95.9M | 97.0% | 78.70 | 602.7s | 20/20 |

*Exact same deterministic 20-task offline DeepSWE v1.1 slice (random.Random(20261225)) as GPT-6 Luna. Codex is OpenAI Responses-only.*

Receipts: [`runs/deepswe-deepseek-v4.1-flash/summary.json`](runs/deepswe-deepseek-v4.1-flash/summary.json) · [`runs/deepswe-deepseek-v4.1-flash/per-trial.csv`](runs/deepswe-deepseek-v4.1-flash/per-trial.csv)

## Repository Layout

- `benchmarks.json` — machine-readable summary powering [useopenmax.dev/#benchmarks](https://useopenmax.dev/#benchmarks)
- `methodology.md` — harness configurations, metering details, known harness quirks, and backfill policy
- `runs/<suite>/summary.json` — paired and all-counted aggregate statistics
- `runs/<suite>/per-trial.csv` — per-task, per-harness pass/fail, metered USD, token counts, wall time, and ATIF status
- `runs/<suite>/meta.json` — run configuration, task list, timestamps, and pinned versions
