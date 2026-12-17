# Open Max evaluations

[Open Max](https://useopenmax.dev) tied for the most passes on both GPT-6.2 runs of Terminal-Bench 2.1. On Sol, the two leaders each solved 74 of the same 87 tasks. Open Max used 25.9 million input tokens. The other used 76.7 million.

The result changed with the model. On DeepSeek Flash, Open Max solved three fewer tasks than the leader and used 4.1 million more input tokens. It also finished two tasks behind the leader on both offline DeepSWE runs.

## Results

Each row compares harnesses on the same tasks. The last column shows the highest pass count among the other harnesses and the input tokens that harness used. Follow a model link for every harness's results.

| Benchmark | Model | Open Max passes | Input tokens | Model cost | Best other result |
| --- | --- | ---: | ---: | ---: | ---: |
| Terminal-Bench 2.1 | [GPT-6.2 Sol](runs/tb21-gpt-6.2-sol/summary.json) | 74/87 | 25.9M | $21.18 | 74/87 · 76.7M |
| Terminal-Bench 2.1 | [GPT-6.2 Astra](runs/tb21-gpt-6.2-astra/summary.json) | 74/87 | 28.3M | $89.68 | 74/87 · 70.3M |
| Terminal-Bench 2.1 | [DeepSeek V4.1 Flash 1017](runs/tb21-deepseek-v4.1-flash/summary.json) | 72/87 | 144.7M | $1.72 | 75/87 · 140.5M |
| DeepSWE v1.1 | [GPT-6 Luna](runs/deepswe-gpt-6-luna/summary.json) | 11/19 | 246.1M | $4.46 | 13/19 · 257.6M |
| DeepSWE v1.1 | [DeepSeek V4.1 Flash 1017](runs/deepswe-deepseek-v4.1-flash/summary.json) | 15/20 | 187.7M | $1.24 | 17/20 · 178.1M |

Input totals include cached tokens and failed attempts. An external proxy recorded usage and model charges across all requests. A harness that stops early can spend less while solving fewer tasks. Read the pass counts first.

## Which tasks counted?

We ran Open Max `v2026.12.25` at [`c691b8ec`](https://github.com/Max17190/open-max/commit/c691b8ec) in isolated Modal containers using Harbor 0.26. Four harnesses ran on the GPT models and three on DeepSeek. Each task had one scored attempt per harness, so these runs cannot tell us how often a small lead would repeat.

We kept a task in the comparison only when every participating harness had a grade. Agent timeouts counted. We reran trials interrupted by infrastructure or spending limits regardless of the outcome. The [methodology](methodology.md) lists versions, reasoning settings, rates and reruns.

* **Terminal-Bench** included all 89 tasks. One harness failed to install on two QEMU images. Across all 89 tasks, Open Max passed 74 on Sol, 74 on Astra and 72 on Flash.
* **DeepSWE** used the same 20 tasks sampled from 113 for both models, with network access disabled during the task. On Luna, the verifier timed out for one harness on `pwntools-tube-multiplexing`. Open Max passed that task, bringing its full result to 12/20.

## Check a result

Start with the [Sol trial CSV](runs/tb21-gpt-6.2-sol/per-trial.csv). Group rows by `task` and keep tasks where every arm has `counted = 1`. For `arm = openmax`, the 87 rows sum to 74 passes and 25,943,413 input tokens.

Each [run directory](runs/) contains the trial CSV, the paired and full results in `summary.json`, and the configuration in `meta.json`. The [website data](benchmarks.json) combines the five summaries. The [release archive](https://github.com/Max17190/openmax-evals/releases/tag/v2026.12.25) contains 1,110 validated ATIF v1.7 trajectories. Use `atif_valid` and `trajectory_file` in the CSV to find a specific trace.
