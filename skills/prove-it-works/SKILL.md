---
name: prove-it-works
description: Verify a feature, fix, or acceptance criterion by running the relevant behavior and checking its actual effects. Use when the user wants proof a change works, a regression is gone, or a workflow is ready to ship.
---

# Prove it works

Start from the user's claim. Turn each material promise into an observable result, including anything that must stay unchanged. Derive expectations from the request, contract, or reproducer. Flag an ambiguous expectation if it would change the verdict.

1. Choose the smallest check that can fail for the reported reason. Inspect what existing tests actually assert. For a collection, compare the expected contents, counts, and order where relevant. Include an uneven batch when testing pagination. A build proves compilation. A mocked call proves only what the mock observes.
2. Exercise the current revision in a safe test environment. For a bug, replay the original failure and compare against a known failing baseline when available. Keep the working tree intact. Never send real notifications, charge accounts, or mutate shared data to obtain evidence.
3. Check the effect at the promised boundary. For background work, observe the final state within a bounded wait. For "only once" or "never", drive a duplicate or delayed event and count effects. Include a control that should still succeed.
4. If a dependency is unavailable, run the checks that still have value and describe the remaining gap. Do not weaken assertions or change the implementation to get a pass.

Lead with the verdict in the user's language. For each claim give **Passed**, **Failed**, or **Unverified**, the expected and observed results, and the command or steps to reproduce. Identify mocks and skipped checks. A failing case outweighs a passing suite. Keep logs short and redact private data.
