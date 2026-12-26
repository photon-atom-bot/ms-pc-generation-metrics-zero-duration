# Taxa de decodificação finita em duração zero

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `generation-metrics-zero-duration`
- **Purpose:** Proteger o cálculo de taxa quando a duração de decodificação é zero.
- **What it checks:** Exige taxa exatamente zero e finita quando GeneratedTokens e duração são zero.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/GenerationMetrics.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/src/OpenClaw.Llm.Extended/Generation/GenerationMetrics.cs)

## Test evidence

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/KvCacheContractTests.cs`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/tests/OpenClaw.LLM.Tests/KvCacheContractTests.cs)

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: generation-metrics-zero-duration` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && dotnet test tests/OpenClaw.LLM.Tests/OpenClaw.Llm.Tests.csproj --filter 'FullyQualifiedName~GenerationMetrics_ZeroDecodeDuration_HasFiniteZeroRate'
```

## Limitations

- Cobre somente o caso de duração zero; não é teste abrangente de overflow, relógio ou concorrência.
- Requer .NET SDK 10; a compilação do projeto de teste é bloqueada pela declaração inválida em InferenceTests.cs.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.
