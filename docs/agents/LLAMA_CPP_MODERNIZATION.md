# AI-assisted maintenance and modernization plan

This document is the working plan for the ongoing maintenance of this personal fork. It is intentionally lightweight: completed items should be checked off or removed as the work lands, and the remaining priorities should be revised when testing reveals better approaches.

## Project context and attribution

This repository is a personal fork of [craftingmod/ComfyUI-llama-multimodal](https://github.com/craftingmod/ComfyUI-llama-multimodal). The upstream project provides the foundation; this fork aims to maintain and extend that foundation for the owner's workflows, with particular attention to the native `llama-cpp-python` backend.

Maintenance and development are performed with AI assistance under the repository owner's direction. AI-generated changes are proposals, not a substitute for review: changes should be inspected, tested, and validated by the owner before being treated as stable. This plan describes the fork's work and does not imply that upstream development is AI-assisted.

## Working principles for AI-assisted changes

- Inspect the current implementation and existing node schemas before adding functionality. Extend existing nodes and configuration paths rather than duplicating features.
- Preserve the modular configuration design: reasoning, speculative decoding, hardware/loading, model, and sampling settings belong in their existing dedicated optional profile nodes where appropriate. Unconnected profile inputs should continue to use safe defaults.
- Prefer small, reviewable commits on a development branch. Do not push experimental work directly to `main`, merge a pull request, or create a release without the owner's explicit approval.
- Treat the installed JamePeng `llama-cpp-python` API as the compatibility target. Verify constructor arguments, enum values, handler behavior, and callback contracts against the actual pinned/released source instead of assuming upstream llama.cpp or another fork behaves identically.
- Keep optional dependencies optional. A missing native wheel must not prevent unrelated nodes from loading.
- Add regression tests for each behavior change. Use mocks for fast API/logic coverage, but clearly distinguish those tests from real model/GPU validation.
- Report limitations honestly. Do not claim multimodal, speculative, CUDA, or performance support based only on a mocked test.
- Avoid unrelated refactors. Deprecated llama.cpp paths can be removed when their replacement is covered; unrelated legacy nodes should be reviewed separately and removed only in a deliberate cleanup.
- Update this plan as milestones are completed; remove obsolete details rather than allowing it to become a permanent backlog.

## Modernization goals

### 1. llama-cpp-python 0.4.12 compatibility

- [ ] Audit all native model construction and loading paths for removed or changed arguments.
- [ ] Replace legacy loading controls with the supported `load_mode` / `lazy_mode` API and expose relevant controls through the existing hardware profile.
- [ ] Verify CPU-MoE and MoE cache settings, KV cache types, batching, context, and GPU-layer options against the JamePeng API.
- [ ] Centralize API capability/version handling where it prevents scattered compatibility checks.
- [ ] Remove already-deprecated llama.cpp nodes and code paths when their active replacements and tests are complete.

### 2. Session lifecycle and memory handling

- [ ] Keep workflow session identity separate from the lifetime of its loaded native model.
- [ ] Make explicit model unload release native resources without permanently invalidating a reusable workflow session.
- [ ] Ensure repeated loop iterations reuse a loaded model when requested and can safely reload it after an explicit unload.
- [ ] Ensure generation errors, cancellation, and cleanup do not leave stale handles or accidentally retain VRAM.
- [ ] Add regression coverage for repeated generation, KEEP/UNLOAD behavior, failures, and cleanup.

### 3. ComfyUI list and loop behavior

- [ ] Allow ordinary Generate inputs such as prompts and seeds to use ComfyUI's normal list mapping where the node API supports it.
- [ ] Do not reject multi-value inputs as scalars unless the input is genuinely required to be singular.
- [ ] Keep explicit sequential/batch nodes for workflows that need shared media, ordered prompt execution, or combined outputs.
- [ ] Test ordinary list mapping separately from ComfyUI loop nodes and third-party loop/combiner nodes.
- [ ] Make session ownership and unload timing well-defined across loop iterations and branched workflow paths.

### 4. Cancellation and generation behavior

- [ ] Use JamePeng's native `Llama.abort()` API to stop non-streaming generation when ComfyUI requests interruption.
- [ ] Monitor ComfyUI interruption state without requiring streaming or adding per-token Python callbacks to normal inference.
- [ ] Propagate ComfyUI's interruption exception after the native call unwinds, including its `BaseException`-based cancellation type.
- [ ] Ensure cancellation releases the native model while keeping the workflow session handle reusable.
- [ ] Keep streaming and progress reporting out of the default generation path; revisit only if incremental output becomes a real workflow requirement.

### 5. Jinja templates and reasoning

- [ ] Verify native Jinja chat-template behavior with the JamePeng implementation and Qwen4 templates.
- [ ] Ensure the existing Thinking / Reasoning Profile is the single source for reasoning mode, effort/strength, token budget, and preservation options.
- [ ] Pass supported template arguments using the names expected by each model's template; do not blindly send aliases to every handler.
- [ ] Correctly collect and separate reasoning and user-facing response content from the non-streaming response shape.
- [ ] Preserve model-specific output formats where requested. A general response parser may be considered later, but model-specific parsing helpers should not be destabilized as part of the initial backend work.

### 6. Speculative decoding and multimodal support

- [ ] Verify internal MTP, external MTP, PLE/model shards, and projector loading as distinct model components where required by the model architecture.
- [ ] Support multimodal MTP only for combinations confirmed by the JamePeng backend and target architecture.
- [ ] Keep DFlash/DSpark restrictions explicit where their current implementation does not support a requested modality or execution mode.
- [ ] Provide actionable validation errors for missing or incompatible draft models, PLE shards, projectors, and unsupported combinations.
- [ ] Validate Qwen4 GGUF layouts and settings against the owner's actual model files and, when available, an A40 RunPod environment.

### 7. Tests, documentation, and release hygiene

- [ ] Make CI install/build the project reliably in a clean checkout, including a valid dynamic-versioning fallback when no Git tags exist.
- [ ] Run lint and unit/regression tests on supported Python versions; keep test failures visible rather than weakening checks to obtain a green build.
- [ ] Document which checks are mocked/local CPU tests and which require real GGUF files, CUDA, or a RunPod GPU.
- [ ] Keep installation notes aligned with the actual JamePeng wheel/API requirements.
- [ ] Introduce version tags only when the owner considers a milestone stable and has approved a release.

## Current implementation note

The native llama.cpp Create Native Session node accepts one optional auxiliary GGUF
selection through JamePeng's `model_shards` constructor argument. This is intended for
target-model sidecars such as a separate Qwen4 PLE table. It remains distinct from the main
model GGUF, automatically discovered numbered model splits, multimodal projector
(`mmproj_path`), and external MTP draft GGUF. The deprecated Compact Generate nodes do not
expose this loading option, and the separate runtime-server path is unchanged.

For native Generate, cancellation uses JamePeng's `Llama.abort()` API while the normal
non-streaming completion call is active. A lightweight watcher polls ComfyUI's interrupt
state and signals native abort; after inference unwinds, the original ComfyUI interruption
exception is propagated. The session catches BaseException-based cancellation to release
the loaded native model while preserving the reusable workflow session handle.

For Qwen4, the native handler selector now has a dedicated `qwen4` route that uses
JamePeng's `GenericMTMDChatHandler` with the GGUF's embedded chat template (or an
explicitly supplied Qwen4 template). It passes Qwen4's `reasoning_effort` template
argument and requests `reasoning_format="deepseek"` with the opening `<think>` marker
treated as part of the generation prompt. This lets the non-streaming API populate
`message.reasoning_content` separately from `message.content`. The existing `qwen35`
handler remains a separate path; real-model text and image validation is still required.

## Current validation boundary

Passing unit tests do not prove that a model loads or performs correctly on a particular GPU. In particular, Qwen4 MTP, PLE, multimodal projector integration, VRAM reuse, and throughput need real-model validation on the target RunPod A40 setup. Local CPU tests are useful for API, parsing, lifecycle, list-mapping, and cancellation logic, but cannot replace that GPU validation.
