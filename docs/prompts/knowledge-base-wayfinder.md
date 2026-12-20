# Design a personal knowledge base for research and software development

Use Wayfinder explicitly. Read `.agents/skills/wayfinder/SKILL.md` if the skill shortcut is unavailable. Follow `AGENTS.md` and the linked tracker and domain guides for `SamWongML/second-brain-codex`.

## Destination

Help me decide what to build on this Mac. I want one backend where I can maintain knowledge directly, investigate unfamiliar subjects, and give AI assistants and coding agents trustworthy, editable context. A reader should be able to follow an answer back to the exact source revision and correct it.

Recommend the simplest design that meets agreed quality and privacy requirements, then minimize everyday latency, incremental cost, and maintenance. Show where these goals conflict. Treat “state of the art” as a claim to test against strong alternatives. Define success before choosing technology.

## How to work with me

Start by checking the repo and any existing Wayfinder map. Use grilling and domain modeling to confirm the destination, then survey the open decisions. Ask one consequential question at a time, with a recommended default and what would change my choice. Resolve factual questions yourself. Establish representative tasks, corpus size and growth, languages, edit workflow, privacy boundaries, and latency and spending targets. Challenge stale or infeasible premises early.

**First session.** Chart the map. Record this brief’s repo path and the agreed success criteria in Notes. Create tickets only for questions we can state precisely. Make each research ticket a prerequisite for a specific decision we will discuss. Launch independent research in parallel using the research skill. End charting with the map link, research status, and a ready-to-paste continuation prompt. Leave human decisions open.

**Later sessions.** Resume from the map. Follow Wayfinder’s claim and resolution rules, including its limit of one non-research ticket per session. Keep evidence in linked research notes and decisions in their tickets. Use the map as an index. Keep this effort to research, validation, and design. Leave backend implementation for a separate handoff.

## Questions the design must answer

1. **What should we borrow or improve?** Read [Karpathy’s post](https://x.com/karpathy/status/2039805659525644595) and any first-party follow-ups. Separate his actual proposal from your interpretation. If inaccessible, identify the gap. Compare maintained, highly starred GitHub projects in personal knowledge management, AI-maintained wikis, retrieval-augmented generation (RAG), and code search. Record search scope, date, and stars. Inspect code and issue histories for design choices, failure modes, and evidence of real use. Include less popular alternatives when the evidence is stronger.

2. **What is authoritative after an edit?** Compare files, a database, and a hybrid. Trace ingestion, deduplication, versioning, links, provenance, and incremental indexing through a human edit, a conflicting agent edit, a rename, deletion, and restore. Explain how generated summaries, citations, and indexes stay current or signal staleness. Show how to rebuild derived data without losing manual edits.

3. **How should retrieval adapt to the question?** Compare exact and lexical search, dense retrieval, hybrid fusion, reranking, relationship traversal, and bounded agentic search. Show the shortest path for a known identifier and a deeper path for an ambiguous question. Specify when to expand, rerank, stop, or abstain. Bound hops, fan-out, time, tokens, and cost. Explain when indexed links suffice and what would justify a graph engine.

4. **Where does a decision model earn its cost?** Evaluate routing, candidate reranking, and stopping separately against rules and dedicated rankers. I prefer `gemini-decision-2` through my Google AI Pro subscription if it qualifies. Verify the exact model ID, capabilities, supported API access, subscription coverage, quotas, pricing, and data handling from current Google sources. Distinguish published terms from my verified access. If access is unconfirmed, give a viable local default. Design for quota exhaustion, timeouts, offline use, and recovery without unexpected charges.

5. **What fits this Mac?** Inspect chip, memory, macOS, available storage, and installed runtimes read-only. Shortlist local embedding models for ingestion and queries, plus local decision models for fallback. Compare Ollama with credible hardware-optimized alternatives on text and code quality, quantization, memory under concurrent use, cold start, throughput, and query latency. Recommend one model and runtime per role, with a lighter fallback and a reindexing plan if embeddings change.

6. **Which backend and agent interface should we ship?** Compare a lightweight embedded stack with the strongest credible server alternative on the same workload. Choose storage, indexes, language, runtime, and background processing. Verify the latest stable Model Context Protocol (MCP) specification and actual client support. Sketch search, follow-links, read, and revision-checked edit operations. Address permissions, untrusted content, audit history, undo, and what can leave the Mac.

## Evidence and evaluation

Use live research. Cite consequential claims inline with dated primary sources, versions, or commits. Seek independent benchmarks and the strongest contrary evidence. For decision models in RAG, search recent papers, implementation reports, issues, and practitioner discussions for both wins and regressions. Trace anecdotes to reproducible evidence where possible. Stop when further sources no longer change the shortlist or decision. Record consequential gaps.

Agree on a small, representative held-out query set with expected evidence. Start with lexical search and flat hybrid search as baselines. Add one technique at a time under equal budgets. Include direct lookups, synthesis, stale or conflicting sources, unanswerable questions, and genuine **three-or-more-hop** tasks. Sample paths include

- **Research** — policy exception → cited review → primary study → dataset supporting the claim.
- **Coding** — configuration key → parser → consumer → regression test.

Require evidence for every edge. Remove a necessary link and check that the system reports the gap or finds a valid alternative path. Count a technique as an improvement only if it clears the agreed quality and resource thresholds.

Measure retrieval recall at a stated cutoff, citation correctness, complete evidence paths, appropriate abstention, warm and cold p50/p95 latency, edit-to-search delay, peak memory, and cost per successful query. Separate retrieval time from generation. Label results **measured here**, **reported elsewhere**, **estimated**, or **unknown**. When measurements are missing, specify the smallest reproducible test and the result that would change the decision. Keep private content and machine identifiers out of published notes.

## Final review and handoff

Have independent subagents review retrieval quality, Mac performance and cost, and data integrity and agent safety. Ask each to propose a simpler rival and a concrete failure case, then exchange and challenge their strongest objections. Resolve disagreements with evidence or a targeted test. Preserve material dissent.

Finish with a one-page recommendation linked to the decision tickets. Include a small architecture diagram, chosen stack and models, expected latency and monthly cost at the agreed workload, and the first end-to-end slice to build. Link to a research walkthrough and a coding walkthrough. State what to defer and what measurable result would justify revisiting it.
