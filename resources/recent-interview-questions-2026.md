# Recent AI Engineer Interview Questions (GitHub + YouTube)

This question bank is compiled from recent public interview prep resources on GitHub and popular YouTube interview content, then normalized into a practical set for practice.

## How to practice

1. Answer each question in 60–90 seconds.
2. Add one concrete example from your own project.
3. End with a trade-off (quality vs latency vs cost vs safety).

---

## A) Core LLM + RAG Questions (frequently repeated)

1. How would you design a production RAG system end-to-end?
2. How do you choose chunk size and overlap, and what metrics prove it improved?
3. When do you use hybrid retrieval (keyword + vector) over vector-only retrieval?
4. Why add a reranker, and what is the latency/quality trade-off?
5. How do you measure groundedness and reduce hallucinations in RAG?
6. RAG vs fine-tuning: how do you decide in a real product?
7. How do you handle stale or conflicting knowledge sources?
8. What retrieval/debugging workflow do you use when answers are wrong?

## B) Agentic AI, Loop, Harness, Tool-Calling

9. When should you use an agent loop instead of a deterministic workflow?
10. How do you design safe tool-calling contracts (schema, validation, retry)?
11. What stop conditions prevent infinite or low-value loops?
12. How do you evaluate an agent beyond single-turn correctness?
13. What does a good agent harness test suite look like?
14. How do you handle tool output injection and malicious tool responses?
15. How do you add human approval steps without killing UX?

## C) LLMOps, Cost, Observability, Reliability

16. What should be logged for every LLM request in production?
17. How would you detect regressions after a prompt/model change?
18. What is your release gate before shipping a new model/prompt?
19. How do you reduce token cost without hurting quality?
20. What would you do if p95 latency suddenly spikes after release?
21. What online metrics and offline eval metrics do you track together?

## D) Model and Inference Engineering

22. Quantization vs distillation vs pruning: when do you choose each?
23. Fine-tuning with limited GPU: what approach is defensible and why?
24. What memory bottlenecks appear at long context, and how do you mitigate?
25. How do temperature/top-k/top-p affect behavior in production use-cases?

## E) Security, Privacy, Governance

26. How do you defend against prompt injection in RAG/agent systems?
27. How do you prevent PII leakage in prompts, logs, and outputs?
28. What policy checks do you enforce before tool execution?
29. How do you design incident response for AI output failures?
30. How do you map your controls to a governance framework (e.g., NIST AI RMF)?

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
