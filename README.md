# Ibrahim Arshad

AI Systems Engineer working across LLM inference, agent infrastructure and distributed systems.

I investigate how AI systems execute, scale and fail, using measured traces, reproducible experiments and explicit verification boundaries.

[Portfolio](https://ibrahim1023.github.io/) · [Résumé](https://ibrahim1023.github.io/ibrahim-arshad-resume.pdf)

## Selected Work

### vLLM & Inference Engineering

Investigating mixed prefill/decode workloads and streaming stalls. Exercised **2,112 scheduler configurations with simulated outputs**, then measured **2,112 real GPU requests across 12 replays** on one RTX 3090 with stock vLLM 0.33.0 and pinned Qwen3-4B BF16.

In the November 24 burst workload, reducing the batch-token budget from 2,048 to 512 changed p95 request-maximum decode gap **308 → 110 ms**, long-prompt p95 TTFT **2.09 → 3.46 s**, and output throughput **716 → 699 tok/s**. A separate diagnostic aligned a **304 ms client pause** with a **291 ms engine-output interval**. This is a stock-tuning trade-off from one matched round. It establishes neither a novel scheduler nor an unconditional improvement.

**NIXL KV-cache contention.** Reproduced how a slow decoder can exhaust a shared prefiller’s KV blocks and stall a healthy decoder. In a controlled test on three RTX 3060s, a test-only admission cap reduced the healthy request’s median time to first token from **388 to 177 ms** under forced contention. Follow-up tests showed when the cap would delay other work, so I ruled it out as a default. [Case study and traces](https://ibrahim1023.github.io/projects/inference/nixl-contention.html) · [vLLM RFC #72414](https://github.com/vllm-project/vllm/issues/72414)

### [SettleDiff](https://github.com/ibrahim1023/SettleDiff)

Transaction forensics for agent purchases. Binds authorized terms, checks provider evidence and available independent settlement observations, and assigns deterministic verdicts. Ambiguous payment outcomes retain uncertainty and block blind retries.

### [Vault Steward](https://github.com/ibrahim1023/vault-steward)

A local-first Obsidian plugin that finds integrity issues, previews exact repairs and requires approval before changes. Revision checks protect concurrent edits. [580 downloads on Obsidian](https://community.obsidian.md/plugins/vault-steward), checked November 30, 2026.

---

## Open Source Contributions

### Selected Open Source Work

My open-source work spans AI infrastructure, vector databases, agent frameworks, blockchain clients, protocol tooling, and distributed systems.

<!-- PRS:START -->

- [Open] [#70785](https://github.com/vllm-project/vllm/pull/70785) [Bugfix][Core] Refresh PP prefill estimates after prefix-cache invalidation in `vllm-project/vllm`
- [Open] [#77](https://github.com/airbnb/skipper/pull/77) fix: fill SQLite scheduler batches from the assigned partition in `airbnb/skipper`
- [Open] [#68907](https://github.com/ray-project/ray/pull/68907) [Data] Reuse the BigQuery block write worker in `ray-project/ray`
- [Open] [#92](https://github.com/airbnb/skipper/pull/92) docs: distinguish partition failover from task lease expiry in `airbnb/skipper`
- [Open] [#71049](https://github.com/vllm-project/vllm/pull/71049) [Bugfix][Core] Skip blocked grammars in PP prefill estimates in `vllm-project/vllm`
- [Open] [#68738](https://github.com/ray-project/ray/pull/68738) [Serve][LLM] Speed up complete prefix-tree edge matches in `ray-project/ray`
- [Open] [#242](https://github.com/0xsoniclabs/aida/pull/242) fix(executor): release substate iterator on early exit in `0xsoniclabs/aida`
- [Merged] [#2331](https://github.com/langchain-ai/langgraphjs/pull/2331) fix(langgraph): handle null thread checkpoint in RemoteGraph.getState in `langchain-ai/langgraphjs`
- [Merged] [#39169](https://github.com/vllm-project/vllm/pull/39169) fix(gdn): Align prefill warmup with real prefill path in `vllm-project/vllm`
- [Open] [#10](https://github.com/logos-co/logos-lez-rln/pull/10) Fix #9: update guest code for current `nssa_core` program API in `logos-co/logos-lez-rln`

<!-- PRS:END -->
---

## Technical Writing

### AI Systems and Reliability

<!-- MEDIUM:START -->

- [AI Should Not Audit Smart Contracts. It Should Help Build Evidence.](https://medium.com/@ibrahim.a.motiwala/ai-should-not-audit-smart-contracts-it-should-help-build-evidence-7f095b691f05) - June 9, 2026
- [AI Coding Agents Need Evidence, Not Confidence](https://medium.com/@ibrahim.a.motiwala/ai-coding-agents-need-evidence-not-confidence-7b398a48a0ec) - May 14, 2026
- [CI Failures Are Not Text Problems. They Are Execution Problems.](https://medium.com/@ibrahim.a.motiwala/ci-failures-are-not-text-problems-they-are-execution-problems-e8ab5db074cd) - May 11, 2026
- [From Math to Code: Building Logistic Regression from Scratch (Binary Classification Example)](https://medium.com/@ibrahim.a.motiwala/from-math-to-code-building-logistic-regression-from-scratch-binary-classification-example-b5e51dd9e05b) - September 22, 2025
- [From Math to Code: Building Linear Regression with Gradient Descent (Housing Prices Example)](https://medium.com/@ibrahim.a.motiwala/from-math-to-code-building-linear-regression-with-gradient-descent-housing-prices-example-9b98b58fb9db) - September 15, 2025

<!-- MEDIUM:END -->

Writing focus:

- evaluation-first AI engineering
- deterministic agent workflows
- CI reliability and evidence-backed RCA
- guardrails and validation in AI-assisted development

---

## Technical Areas

- LLM inference, batching, KV caching, scheduler tracing and performance measurement
- Agent infrastructure, evidence validation, evaluation and controlled execution
- Distributed backends, event processing and infrastructure reliability
- Python, Rust, TypeScript, SQL and protocol tooling

## Contact

- [GitHub](https://github.com/ibrahim1023)
- [LinkedIn](https://www.linkedin.com/in/ibrahim-arshad-23355a166/)
- [Medium](https://medium.com/@ibrahim.a.motiwala)
- [X](https://x.com/ibrahim__)
