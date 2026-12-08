# Evaluation Methodology (`v2026.12.25`)

## 1. Harnesses & Pinned Versions

| Harness | Version | Packaging in Sandbox | Notes |
|---|---|---|---|
| **Open Max** | `2026.12.25` (`c691b8ec`) | Published static Linux `x86_64-unknown-linux-musl` binary | `--max-agent-iterations 10000`, `trust_project = true`, `image_input = true`; OpenAI Responses (`gpt-6.2-*`, `gpt-6-luna`) or Chat Completions with `prefer_reasoning_details` (`DeepSeek-V4.1-Flash`). |
| **Codex** | `0.171.0` | Pinned pre-packed tarball (`openai/codex`) | OpenAI Responses API, `web_search = "disabled"`, pinned `reasoning_effort`. OpenAI suites only. |
| **Pi** | `1.6.0` | Pinned pre-packed tarball (`@mariozechner/pi-coding-agent`) | OpenAI Responses on OpenAI suites; Chat Completions on OpenRouter suites. On OpenAI Responses, Pi sends top-level `reasoning.effort = "medium"` alongside an input `configuration_update` requesting `max` (standard Pi 1.6.0 upstream behavior). |
| **OpenCode v2** | `2.2.7` | Upstream installer inside sandbox | OpenAI Responses on OpenAI suites; Chat Completions on OpenRouter suites. |

## 2. Metering & Cost Accounting

Every trial container receives an ephemeral per-trial bearer token pointing to an isolated external HTTPS meter proxy. Upstream API keys never enter any task container.

- **OpenAI suites (`gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6-luna`):** Meter bills exact usage returned by the Responses API (`input_tokens`, `cached_tokens`, `output_tokens`, including reasoning tokens and >272k long-context tiering where applicable):
  - `gpt-6.2-sol`: `$2.00 / $0.10 / $10.00` per 1M (input / cached / output)
  - `gpt-6.2-astra`: `$8.00 / $0.40 / $40.00` per 1M
  - `gpt-6-luna`: `$0.10 / $0.01 / $0.50` per 1M
- **OpenRouter suites (`deepseek/deepseek-v4.1-flash-1017` pinned to `deepinfra/fp8`):** Meter records exact upstream provider-billed cost returned by OpenRouter (`$0.098 / $0.0029 / $0.294` fallback).
- External metering is essential because some harnesses omit reasoning tokens from local `result.json` summaries; every `cost_usd`, `input_tokens`, `cached_tokens`, and `output_tokens` column in this repository comes directly from the proxy ledger.

## 3. Fairness, Counting Rules & Backfills

- **Paired vs. All-Counted:** Primary leaderboard tables report **paired complete tasks** (tasks where every harness in that suite completed environment setup and received a numeric verifier score) alongside full `all_counted` results in `summary.json`.
- **Counting rule:** A trial is counted whenever the verifier produces a numeric reward and no environment/setup/verifier infrastructure failure occurred (`EnvironmentStartTimeoutError`, `EnvironmentBuildTimeoutError`, `SandboxLikelyOutOfMemoryError`, `AgentSetupError`, `AgentSetupTimeoutError`, `VerifierTimeoutError`, `VerifierError`). Agent timeouts, non-zero exits, and model safety refusals are graded and counted normally.
- **Outcome-blind infrastructure backfills:** When an external infrastructure or budget-cap error interrupted trials, we backfilled **every** affected `(task, arm)` pair regardless of whether the interrupted trial had passed or failed:
  1. **TB-2.1 `gpt-6.2-sol`:** Two minimal images lacked `/etc/ssl` during `Codex` CA certificate installation (`adaptive-rejection-sampler`, `compile-compcert`). Fixed `mkdir -p /etc/ssl` in the adapter and backfilled those 2 trials (reaching 89/89 counted for Open Max, Codex, and Pi).
  2. **TB-2.1 `gpt-6.2-astra`:** The initial `$345` meter safety cap tripped during Chunk 6, returning HTTP `402` to 32 trials across the last 10 tasks (including 9 trials that had already passed before hitting 402 on a wrap-up turn). All 32 cap-affected `(task, arm)` pairs were rerun cleanly without cap interruption and merged into the wave, resulting in zero cap-hit trials in the published dataset.
  3. **TB-2.1 `DeepSeek-V4.1-Flash`:** Any trial whose Modal container hit the initial 3600s sandbox timeout before grading (e.g., 60-minute task `install-windows-3.11`) was backfilled with a 7200s container limit.

## 4. Known Harness Quirks (Disclosed Verbatim)

- **OpenCode v2 `2.2.7` on Debian Bullseye (`qemu-alpine-ssh`, `qemu-startup`):** Upstream setup runs `apt-get install -y curl nodejs npm`, which exits `100` on those 2 Debian Bullseye images. Open Max, Codex, and Pi ship self-contained binaries/bundles and score `89/89` counted on TB-2.1; 4-way paired tables report the `87/87` common intersection.
- **OpenCode v2 `2.2.7` session-title 400s on `gpt-6.2-*`:** OpenCode sends an auxiliary session-title call with `reasoning.effort = "none"`, which OpenAI rejects (`400`) on `gpt-6.2-sol` and `gpt-6.2-astra`. OpenCode ignores the error and continues the task normally; these appear in `http_err` for transparency.

## 5. DeepSWE v1.1 Offline Slice Selection

From the 113 official DeepSWE v1.1 tasks (all `network_mode = "no-network"` during agent execution and separate verifier grading), we selected a fixed, deterministic 20-task slice before running either model using Python's Mersenne Twister seeded with Open Max's release tag date:

```python
import random
slice20 = sorted(random.Random(20261225).sample(sorted(all_113_tasks), 20))
```

Both `gpt-6-luna` (`max`, 4-way, meter-gated at 45 RPM so every harness stays well below OpenAI's 10M TPM ceiling with zero 429 interference) and `DeepSeek-V4.1-Flash` (`high`, 3-way) ran on this exact same 20-task slice with Modal's network policy locked to the meter proxy host only during agent execution.
