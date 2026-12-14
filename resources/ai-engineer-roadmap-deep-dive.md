# AI Engineer Roadmap — In-Depth Guide

## How to Use This Guide

Use this with the Q&A sheet:
- **Q&A file** for recall and interview speed
- **This deep-dive file** for execution, portfolio, and production readiness

Recommended cadence:
1. Learn concepts
2. Build mini deliverables
3. Run evaluation checks
4. Publish one project artifact per stage

---

## Stage 1: Foundations (Python, Math, SQL, Git)

### Learning goals
- Write production-grade Python modules and APIs
- Query/clean data with SQL and Pandas
- Apply stats intuition to model decisions

### Deep topics
- Python: typing, async, packaging, testing, logging
- Math: vectors, matrices, distributions, confidence intervals
- SQL: joins, windows, aggregations, query optimization basics
- Git: branching, rebasing basics, meaningful commit history

### Hands-on deliverables
- Build a small ETL script + test suite
- Create a reproducible notebook/script pair from raw CSV to clean dataset
- Add CI for lint + tests

### Exit criteria
- You can debug Python exceptions quickly
- You can explain p-value vs confidence interval in plain language
- You can model a simple data pipeline with version control

---

## Stage 2: ML Fundamentals

### Learning goals
- Understand modeling workflow end-to-end
- Select metrics based on business risk
- Build and compare strong baselines

### Deep topics
- Bias/variance trade-off
- Data leakage and split strategy
- Class imbalance handling
- Feature engineering and feature stores (intro)

### Hands-on deliverables
- Train 3 baseline models on one tabular dataset
- Add calibration + error analysis report
- Build model card (scope, limitations, ethics notes)

### Exit criteria
- You can justify metric choice with business context
- You can identify leakage from a pipeline
- You can produce a reproducible experiment log

---

## Stage 3: Deep Learning and LLM Basics

### Learning goals
- Understand neural training loops and optimization behavior
- Build intuition for embeddings and transformer attention

### Deep topics
- Optimization: learning rate schedules, regularization, early stopping
- Transformer stack: tokenization, positional encoding, attention heads
- Embedding geometry: similarity, clustering, retrieval signals

### Hands-on deliverables
- Fine-tune a small model on a constrained task
- Build embedding-based semantic search demo
- Analyze failure examples with confusion/error slices

### Exit criteria
- You can explain why a model overfits and how to fix it
- You can choose embedding model + distance metric with rationale

---

## Stage 4: Prompt Engineering and LLM API Patterns

### Learning goals
- Build reliable prompt templates
- Enforce strict output contracts

### Deep topics
- Prompt decomposition (system/task/context/output)
- Structured outputs (JSON schema/Pydantic validation)
- Determinism tactics: retries, guard conditions, validators

### Hands-on deliverables
- Prompt library with versioning
- Schema-validated extraction service
- Failure taxonomy (hallucination, omission, format break)

### Exit criteria
- API outputs are machine-consumable with low parse failure
- Prompt changes are versioned and testable

---

## Stage 5: RAG and Retrieval Engineering

### Learning goals
- Design high-quality retrieval pipelines
- Improve grounding and citation quality

### Deep topics
- Document chunking and metadata design
- Dense vs sparse retrieval and hybrid search
- Reranking strategies and latency trade-offs
- Context window budgeting and citation policies

### Hands-on deliverables
- RAG app with source-cited answers
- Retrieval eval suite (recall@k, hit rate, MRR)
- Comparison report: baseline vs reranker vs hybrid

### Exit criteria
- You can improve retrieval metrics with a clear change log
- You can trace answer sentences back to sources

---

## Stage 6: Agentic AI and Tooling

### Learning goals
- Build tool-using workflows safely
- Control plan/act/observe loops
- Build a reusable harness for agent loop and tool-call testing

### Deep topics
- Tool selection and tool schema design
- Tool-calling patterns (single call, parallel calls, fallback calls)
- Loop architecture (plan-act-observe, ReAct-style loops, stop/exit criteria)
- State management and memory boundaries
- Timeout/retry strategies and loop guards
- Human-in-the-loop checkpoints for sensitive actions

### Hands-on deliverables
- Agent workflow with 2–3 tools (search, calculator, API)
- Agent harness with canned scenarios for success/failure/edge cases
- Tool-call contract tests (schema validation, retries, fallback behavior)
- Safety policy (allow/deny list + action budget)
- Trace log for each step (inputs, decisions, outcomes)

### Exit criteria
- Agent has bounded behavior and measurable success rate
- You can explain loop design decisions and prove them via harness tests
- You can explain and reproduce failure modes

---

## Stage 7: Evaluation, Observability, and Cost

### Learning goals
- Treat quality as a measurable system property
- Track reliability, latency, and cost together

### Deep topics
- Golden dataset design and regression gates
- LLM-as-judge pitfalls and calibration
- Tracing and prompt/version correlation
- Cost controls: caching, model routing, prompt compression

### Hands-on deliverables
- Eval pipeline runnable in CI
- Dashboard for quality + latency + tokens
- Release gate policy for model/prompt updates

### Exit criteria
- You can block a bad release with objective evidence
- You can explain cost/performance trade-offs numerically

---

## Stage 8: Production, Security, and MLOps

### Learning goals
- Deploy AI features safely and repeatedly
- Defend against common LLM security risks

### Deep topics
- CI/CD for model/prompt/retrieval changes
- Containerization fundamentals (Dockerfile layering, image tagging, scanning)
- Kubernetes fundamentals (Deployments, Services, ConfigMaps/Secrets, probes)
- Canary rollout and rollback playbooks
- Prompt injection defenses and output filtering
- PII controls, auditing, access boundaries

### Hands-on deliverables
- Containerized service with health checks
- Kubernetes manifests or Helm chart for API + worker + vector store dependencies
- Horizontal scaling and readiness/liveness probe configuration
- Staged deployment (dev/stage/prod)
- Security checklist + incident response playbook

### Exit criteria
- Deployment is automated and observable
- You can deploy and roll back a containerized AI app on Kubernetes safely
- Security controls are explicit, tested, and documented

---

## Stage 9: Career, Portfolio, and Interview Positioning

### Must-have portfolio projects
1. **Production RAG assistant** with retrieval metrics and grounded citations
2. **Agent workflow system** with tool safety controls and run traces
3. **Evaluation platform** with golden set + regression gating

### What interviewers want to hear
- Trade-off reasoning (quality vs cost vs latency)
- Failure analysis and remediation strategy
- Production ownership (monitoring, rollback, reliability)

### Portfolio packaging checklist
- Architecture diagram
- Measurable baseline and improved results
- Known limitations and next iteration plan
- Clear README + demo + reproducible setup

---

<a id="internet-backed-examples"></a>
## Internet-Backed Examples and Applied Knowledge

### Example A: Production RAG improvement loop (Stage 5 + 7)

**Scenario:** Your document assistant gives vague or partially grounded answers.  
**Applied pattern (from AWS Agentic AI Lens guidance):**
- Start with structure-aware chunking (not only fixed-size chunking)
- Use hybrid retrieval (keyword + vector) where corpus requires exact term matching
- Add reranking after first-pass retrieval
- Track retrieval latency budgets separately (embedding/search/rerank)
- Evaluate each change with **Recall@k**, **nDCG@k**, and groundedness checks

**Execution example:**
1. Baseline: vector-only top-5 retrieval
2. Iteration 1: hybrid retrieval, compare Recall@5 lift
3. Iteration 2: reranker on top-50 candidates, compare nDCG@10 + final answer quality
4. Gate rollout only if quality improves without breaching latency budget

### Example B: Prompt injection hardening path (Stage 8)

**Scenario:** Users can upload documents; model sometimes follows malicious instructions from documents.  
**Applied pattern (from OWASP LLM Prompt Injection Prevention Cheat Sheet):**
- Treat all external documents as untrusted input
- Separate trusted instructions from untrusted data in prompt structure
- Apply least-privilege tool access
- Validate tool parameters strictly before execution
- Add monitoring + incident response workflow for suspicious prompts/tool calls

**Execution example:**
1. Build an allowlist for tools/actions
2. Add pre-execution policy checks for tool arguments
3. Add post-response checks for leakage patterns
4. Log blocked/allowed events and review false positives weekly

### Example C: Observability-by-default for LLM apps (Stage 7)

**Scenario:** Team cannot explain sudden latency/cost spikes after prompt updates.  
**Applied pattern (from OpenTelemetry GenAI observability guidance):**
- Emit standardized traces/metrics/events for model calls and tool calls
- Track token usage (input/output), duration, model name, and prompt version
- Correlate regressions to prompt/model/deployment changes

**Execution example:**
1. Instrument LLM + retrieval spans
2. Build dashboard: p95 latency, tokens/request, cost/request, failure rate
3. Alert on cost spikes and latency regressions
4. Include telemetry checks in release checklist

### Example D: Governance and risk controls (Stage 8 + 9)

**Scenario:** You need to justify production AI readiness to stakeholders.  
**Applied pattern (from NIST AI RMF):**
- **Govern:** define ownership, risk tolerance, accountability
- **Map:** document context, intended use, and misuse scenarios
- **Measure:** test reliability/safety and track risk indicators
- **Manage:** monitor post-deployment, incident response, rollback and change control

**Execution example:**
1. Write intended-use and out-of-scope policy
2. Define safety and quality thresholds before launch
3. Add post-launch monitoring + override/escalation path
4. Reassess risks after each major model or data change

---

<a id="internet-sourced-references"></a>
## Internet-Sourced References (for continued learning)

- **AWS**
  - AWS Well-Architected Agentic AI Lens (architecture and operations):  
    https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentic-ai-lens.html
  - AWS guidance on optimizing RAG retrieval and evaluation metrics:  
    https://docs.aws.amazon.com/wellarchitected/latest/agentic-ai-lens/agentperf03-bp03.html

- **Azure**
  - Azure Well-Architected Framework:  
    https://learn.microsoft.com/azure/well-architected/
  - Azure architecture guidance for advanced RAG patterns:  
    https://learn.microsoft.com/azure/developer/ai/advanced-retrieval-augmented-generation

- **GCP**
  - Generative AI with Vertex AI architecture center:  
    https://cloud.google.com/architecture/gen-ai
  - RAG with Vertex AI and Vector Search reference architecture:  
    https://cloud.google.com/architecture/gen-ai-rag-vertex-ai-vector-search

- **Open source orchestration frameworks**
  - LangChain documentation:  
    https://python.langchain.com/docs/introduction/
  - LangGraph documentation:  
    https://langchain-ai.github.io/langgraph/
  - LlamaIndex documentation:  
    https://docs.llamaindex.ai/
  - Kubernetes documentation:  
    https://kubernetes.io/docs/
  - Docker documentation:  
    https://docs.docker.com/

- **Security and governance**
  - OWASP LLM Prompt Injection Prevention Cheat Sheet:  
    https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
  - NIST AI RMF 1.0 (trustworthy AI risk management):  
    https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf

- **Observability and portfolio building**
  - OpenTelemetry GenAI observability overview:  
    https://opentelemetry.io/blog/2026/genai-observability/
  - Portfolio project inspiration (ML/RAG examples):  
    https://www.udacity.com/blog/20-machine-learning-projects-that-will-boost-your-portfolio/

---

## 12-Week Execution Plan (Sample)

| Weeks | Focus | Outcome |
|---|---|---|
| 1–2 | Foundations refresh | Reliable Python/SQL workflow + CI |
| 3–4 | ML fundamentals | Baseline ML report with error analysis |
| 5–6 | LLM + prompting | Schema-safe LLM service |
| 7–8 | RAG engineering | Grounded RAG prototype + retrieval metrics |
| 9–10 | Agents + safety | Tool agent with bounded execution |
| 11–12 | Eval + production | CI eval gates + monitored deployment |

---

## Common Mistakes to Avoid

- Building demos without evaluation baselines
- Ignoring retrieval quality and blaming only the model
- No schema validation on LLM outputs
- Shipping without guardrails and observability
- Optimizing model quality while ignoring cost/latency budgets

---

## Final Readiness Checklist

- [ ] I can design an end-to-end AI system from user problem to deployment.
- [ ] I can measure quality and prevent regressions.
- [ ] I can explain trade-offs with numbers and evidence.
- [ ] I can operate a secure, monitored, production AI workflow.
- [ ] I have 2–3 portfolio projects with clear impact and documentation.
