# Baseline binding covers GLM-5.3-Flash alongside qwen3.8-27b

## Decision

`BASELINE_BINDING.models` lists `qwen3.8-27b` and `hf:zai-org/GLM-5.3-Flash`. The shipped run_code tool-call protocol guidance now conditions sessions on either model id with zero config.

## Alternatives considered

- An operator binding per deployment: every profile would restate the same text, and the copy-as-template collapse rule exists precisely because that duplication was expected to grow.
- A bare `GLM-5.3-Flash` id: bindings match runtime model ids exactly; the deployments this bundle serves register the `hf:zai-org/`-qualified id (the synthetic route in the ledger profile's settings snapshot). An id no agent carries never matches, so a bare variant can be added later if a deployment serves that spelling.

## Evidence

The baseline text is deployment-agnostic (it names no route or model), and the harness presents the same run_code-only tool contract to both models in code-mode profiles, so the guidance states a truthful contract for both. The ledger-orchestration worker chain serves `hf:zai-org/GLM-5.3-Flash` from the synthetic route, and worker children are harness agents whose assembled system prompt carries guidance sections.
