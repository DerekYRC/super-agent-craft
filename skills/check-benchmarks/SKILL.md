---
name: check-benchmarks
description: Evaluate a claimed speedup, slowdown, or performance comparison. Use for benchmark data, profiling results, or a before-and-after experiment where workload, correctness, errors, or noise could change the conclusion.
---

# Check benchmarks

State the claim, baseline, candidate, metric, and direction of improvement. Identify the measured boundary and what counts as useful completed work.

1. **Check equivalence.** Compare outputs and work completed. Account for errors, timeouts, dropped requests, retries, and excluded samples. Faster failures or less work can make latency look better. Report such differences before interpreting speed.
2. **Check fairness.** Compare input sizes and distributions, concurrency, hardware limits, builds, cache state, warm-up, and measurement windows. Separate cold starts from steady state. Identify the mismatch most likely to change the conclusion.
3. **Recompute from the available data.** Show absolute values, units, and sample sizes. For lower-is-better time, reduction is `(baseline - candidate) / baseline` and speedup is `baseline / candidate`. For throughput, divide total correct completions by total elapsed time across comparable, non-overlapping runs. Report raw attempts separately when failures affect the claim. Label denominators and avoid ratios with a zero denominator.
4. **Check repeatability.** Compare paired runs and spread. Use raw samples or mergeable histograms for combined percentiles. Never average per-run p99s into a pooled p99. A single run gives limited evidence about variability.

If more data is needed, propose the smallest decisive rerun. When asked to run it, use a bounded local workload, alternate versions, and hold inputs fixed. Do not load-test shared services without authorization.

Answer in the user's language. Lead with **Supported**, **Contradicted**, or **Inconclusive** for the stated claim. Separate measured results from possible causes. Evaluate any stated release threshold separately from the speed claim. Limit the conclusion to the tested workload and boundary.
