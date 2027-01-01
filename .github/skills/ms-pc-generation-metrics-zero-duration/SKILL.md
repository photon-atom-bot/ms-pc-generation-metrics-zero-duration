---
name: ms-pc-generation-metrics-zero-duration
description: Use when editing or reviewing this repository’s GitHub Actions consumer for the upstream generation-metrics zero-duration validator, including its workflow, validator ID, revision pins, or validation evidence.
---

# Zero-duration generation-metrics consumer

## Repository role

This repository is a thin consumer of a reusable upstream validation suite; it does not own or duplicate the generation-metrics implementation. Its single validator is `generation-metrics-zero-duration`. The documented case is zero generated tokens with zero decode duration, for which the generation rate must be exactly zero and finite.

## When to use this skill

Use this skill for changes to the consumer workflow, its dispatch/trigger behavior, the validator ID or upstream revision references, README guidance, and reports of validation evidence. Do not use this repository as a place to implement or broadly test the upstream metrics code.

## Workflow

1. Start with `README.md` and the relevant file under `.github/workflows/`. Confirm the current workflow path, triggers, validator ID, upstream suite reference, and pinned revision before editing.
2. Keep changes limited to this consumer’s wiring and documentation. Preserve `generation-metrics-zero-duration` unless the requested change explicitly targets validator selection.
3. Upgrade the upstream suite/source revision only when requested or otherwise explicitly intended. Update all corresponding pins together, then inspect the diff to ensure the workflow and documentation remain aligned. Do not silently follow a moving branch or invent a new upstream contract.
4. Verify proportionately. For a syntax-only request, use static inspection and an already-available YAML/workflow syntax checker if present; do not imply the upstream test ran, the validator passed, or hardware/runtime behavior was validated. At minimum, inspect the changed workflow and run `git diff --check` when available. Do not add package manifests or scripts just to validate this consumer.
5. The README documents an upstream `dotnet test` command and says .NET SDK 10 is required, while also noting a test-project compilation blocker in `InferenceTests.cs`. Run that command only when execution is requested and the relevant upstream checkout/toolchain is available; report the observed output and environment. The README caveat is documentation, not a result from the current run.

## Boundaries and safety

- Keep implementation, broad edge-case testing, and fixes to generation-metrics code in the upstream source repository; this consumer only selects and invokes its documented validator.
- The check is specifically about the zero-token/zero-duration case. Do not describe it as comprehensive coverage for overflow, clock behavior, concurrency, or other metrics cases.
- This is not a performance benchmark harness. Avoid expensive benchmark or hardware-affecting workloads unless explicitly asked; prefer static review and the narrow documented validation.
- Do not infer additional APIs, runtime guarantees, test outcomes, or CI behavior beyond repository documentation and evidence actually observed.

## Reporting

Summarize the changed files and the validator/pin details checked. Distinguish README-stated facts from checks actually performed, name any syntax checker or command and its result, and state when validation was static-only or not run. Surface toolchain, compilation, or upstream-checkout limitations rather than implying success.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
