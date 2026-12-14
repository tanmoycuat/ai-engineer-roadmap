# Recent AI Engineer Interview Questions (GitHub + YouTube)

This question bank is compiled from recent public interview prep resources on GitHub and popular YouTube interview content, then normalized into a practical set for practice.

## How to practice

1. Answer each question in 60–90 seconds.
2. Add one concrete example from your own project.
3. End with a trade-off (quality vs latency vs cost vs safety).

---

## A) Core LLM + RAG Questions (frequently repeated)

1. **How would you design a production RAG system end-to-end?**  
   **Answer (recommended):** Start with ingestion (parsing, chunking, metadata), then indexing (embeddings + optional BM25), retrieval (top-k + rerank), generation (structured prompt with citations), and evaluation (Recall@k + groundedness + task success). Add observability, access control, and release gates before production rollout.
2. **How do you choose chunk size and overlap, and what metrics prove it improved?**  
   **Answer (recommended):** Begin with structure-aware chunks around 300–500 tokens and 10–20% overlap, then tune against a fixed eval set. Prove improvement with retrieval metrics (Recall@k, nDCG), grounded answer rate, and latency impact.
3. **When do you use hybrid retrieval (keyword + vector) over vector-only retrieval?**  
   **Answer (recommended):** Use hybrid when exact terms matter (IDs, policy names, error codes, legal text) or when user queries are short and lexical. Vector-only is fine when semantic similarity dominates and terminology is consistent.
4. **Why add a reranker, and what is the latency/quality trade-off?**  
   **Answer (recommended):** Rerankers improve context precision by re-scoring retrieved candidates with deeper relevance modeling. You trade extra milliseconds for better final answers and fewer irrelevant chunks in the prompt.
5. **How do you measure groundedness and reduce hallucinations in RAG?**  
   **Answer (recommended):** Measure citation correctness, unsupported-claim rate, and answer faithfulness to retrieved text. Reduce hallucinations by stricter retrieval quality, citation-required prompting, answer abstention rules, and post-generation validation.
6. **RAG vs fine-tuning: how do you decide in a real product?**  
   **Answer (recommended):** Choose RAG when knowledge changes often or needs source traceability. Choose fine-tuning when behavior/style/format must be consistently specialized and you have high-quality labeled data; often the best production setup is RAG + light tuning.
7. **How do you handle stale or conflicting knowledge sources?**  
   **Answer (recommended):** Add source versioning and freshness metadata, prefer trusted sources with ranking weights, and define conflict-resolution policies (newest wins, authority wins, or human review). Track stale-answer incidents in monitoring.
8. **What retrieval/debugging workflow do you use when answers are wrong?**  
   **Answer (recommended):** Check in order: query rewrite quality, retrieval candidates, reranker ordering, context assembly, prompt constraints, and final output validator. Change one variable at a time and re-run against the same eval set.

## B) Agentic AI, Loop, Harness, Tool-Calling

9. **When should you use an agent loop instead of a deterministic workflow?**  
   **Answer (recommended):** Use agent loops when task paths are uncertain, require dynamic tool choice, or need iterative planning. Use deterministic flows for stable, repetitive tasks where reliability and predictability are more important than flexibility.
10. **How do you design safe tool-calling contracts (schema, validation, retry)?**  
    **Answer (recommended):** Define strict input/output schemas, validate before execution, sanitize/normalize parameters, and set idempotent retries with bounded backoff. Add tool-specific authorization and deny execution on schema mismatch.
11. **What stop conditions prevent infinite or low-value loops?**  
    **Answer (recommended):** Set max steps, max wall time, max tool calls, and “no-progress” counters. Also stop when confidence is low and escalation is needed, rather than forcing another low-value iteration.
12. **How do you evaluate an agent beyond single-turn correctness?**  
    **Answer (recommended):** Measure task completion rate, tool-call success, policy compliance, recovery from failures, cost per completed task, and latency distribution. Include multi-step scenario tests and adversarial cases.
13. **What does a good agent harness test suite look like?**  
    **Answer (recommended):** It contains golden scenarios, edge/failure cases, malicious-input tests, and deterministic mocks for tools. It should report success/failure reasons, regression deltas, and run automatically in CI.
14. **How do you handle tool output injection and malicious tool responses?**  
    **Answer (recommended):** Treat tool output as untrusted data, strip executable instructions, enforce output schemas, and separate policy logic from model text interpretation. Add content filters and approval gates before sensitive actions.
15. **How do you add human approval steps without killing UX?**  
    **Answer (recommended):** Trigger approval only on high-risk actions (writes, external sends, privileged operations), provide concise diff-style context, and support one-click approve/reject with safe defaults and audit logs.

## C) LLMOps, Cost, Observability, Reliability

16. **What should be logged for every LLM request in production?**  
    **Answer (recommended):** Log request ID, prompt/version hash, model/version, tool calls, latency, token counts, cost estimate, safety flags, and outcome status. Mask sensitive data and keep trace linkage across the full pipeline.
17. **How would you detect regressions after a prompt/model change?**  
    **Answer (recommended):** Run pre/post comparison on a fixed golden dataset and track key metrics (quality, groundedness, cost, latency, safety violations). Block release if thresholds degrade beyond agreed limits.
18. **What is your release gate before shipping a new model/prompt?**  
    **Answer (recommended):** Minimum gate: offline eval pass, security/policy checks pass, latency/cost within SLO, and canary results stable. If one fails, rollback or hold until remediation.
19. **How do you reduce token cost without hurting quality?**  
    **Answer (recommended):** Remove redundant context, cache stable prefixes/results, route easier tasks to smaller models, and tighten retrieval precision so fewer irrelevant chunks are sent. Validate every optimization against quality metrics.
20. **What would you do if p95 latency suddenly spikes after release?**  
    **Answer (recommended):** First isolate where time increased (retrieval, model, tools, network), then rollback high-impact changes if needed. Apply mitigation like smaller context, reduced top-k, queue controls, or model routing while investigating root cause.
21. **What online metrics and offline eval metrics do you track together?**  
    **Answer (recommended):** Online: success rate, p95 latency, cost/request, safety incidents, user feedback. Offline: task accuracy, groundedness, hallucination rate, retrieval Recall@k/nDCG, and policy compliance on benchmark sets.

## D) Model and Inference Engineering

22. **Quantization vs distillation vs pruning: when do you choose each?**  
    **Answer (recommended):** Use quantization for fastest inference cost savings, distillation when you can train a smaller student model with task retention, and pruning when targeting sparse acceleration or model compression with controlled quality loss.
23. **Fine-tuning with limited GPU: what approach is defensible and why?**  
    **Answer (recommended):** Prefer parameter-efficient tuning (LoRA/QLoRA) with strong eval controls because it reduces memory needs and training cost while preserving most base model capability. Use full fine-tune only when PEFT cannot meet goals.
24. **What memory bottlenecks appear at long context, and how do you mitigate?**  
    **Answer (recommended):** KV-cache growth becomes a major bottleneck at long contexts and high concurrency. Mitigate with shorter contexts, smarter retrieval, batching policy tuning, quantized KV cache, and request routing by context size.
25. **How do temperature/top-k/top-p affect behavior in production use-cases?**  
    **Answer (recommended):** Lower temperature/top-p improve determinism and consistency for structured tasks; higher values increase diversity for creative tasks. Set defaults by use-case and enforce stricter sampling for business-critical outputs.

## E) Security, Privacy, Governance

26. **How do you defend against prompt injection in RAG/agent systems?**  
    **Answer (recommended):** Isolate trusted instructions from untrusted content, apply input/output filtering, enforce least-privilege tools, and require policy checks before actions. Test with adversarial prompts regularly and track injection detection rate.
27. **How do you prevent PII leakage in prompts, logs, and outputs?**  
    **Answer (recommended):** Minimize data collection, redact/tokenize sensitive fields, enforce encryption and strict retention, and run output DLP checks before returning responses. Keep access scoped with audit trails.
28. **What policy checks do you enforce before tool execution?**  
    **Answer (recommended):** Validate user authorization, tool allowlist, argument schema, destination/domain policy, rate limits, and risk classification. High-risk actions require human approval and full audit logging.
29. **How do you design incident response for AI output failures?**  
    **Answer (recommended):** Define severity levels, detection rules, containment actions (feature flag off, policy tighten, rollback), communication steps, and post-incident review with preventive controls. Run tabletop drills before incidents happen.
30. **How do you map your controls to a governance framework (e.g., NIST AI RMF)?**  
    **Answer (recommended):** Map controls to Govern/Map/Measure/Manage: ownership and policy, use-case/risk mapping, measurable tests and monitoring, and operational response/continuous improvement. Maintain evidence artifacts for audits.

---

## Strong-answer checklist (what interviewers usually look for)

- Clear problem framing before architecture decisions
- Measurable eval plan (not “it seems better”)
- Explicit safety controls and failure handling
- Cost and latency awareness with numbers
- Real production trade-offs and rollback strategy

---

## Source set (recent public references)

### GitHub

- https://github.com/bicced/ai-engineer-interview-handbook
- https://github.com/JustInCache/awesome-ai-interviews
- https://github.com/landedjobs/awesome-ai-engineer-interview
- https://github.com/ayushbishtdev/ai-engineering-interview-questions

### YouTube

- https://www.youtube.com/watch?v=S0K5E5lO2WY
- https://www.youtube.com/watch?v=TMyXH0OwSRI
- https://www.youtube.com/playlist?list=PLJ_Lg6q5vftZTPF2X90mAQudaFMQ19hj5



