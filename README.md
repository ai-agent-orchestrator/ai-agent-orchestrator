**“Prompt → code → eyeball it → re-prompt” is the dumb loop.**

vs.

**The Smart, Designed Loop + Graph**<br>
Deep Research → Intensive Grilling (`/grill-me`) → Lock the Spec (`SPEC.md`) + Verification Rules (`CLAUDE.md`) → Build → Verify → Compound ↻

**Coding is a commodity. Random prompting is a recipe for rework and low quality.**

**Fast evolution in a fast-moving market.**

**designed + grilled + feedbacked Loop + Graph**

AI helps design and run the structure: research, decompose, build, test and surface evidence. People use that structure for higher-order thinking: frame the problem, challenge assumptions, shape the architecture and make consequential judgments.

**HITL + AI has value within that designed system. Human presence alone does not guarantee quality.** The **Loop** repeats execution, verification and learning. The **Graph** connects modules into a working system. Feedback from AI and people updates the design, and evaluations establish whether quality and execution speed improve.

**Zoom in:** build and verify each module. **Zoom out:** compose the whole system and test how its parts work together.

📄 **[Loop + Graph field guide (English PDF, dark mode)](docs/loop-graph-dark.pdf)** — A three-page guide to building a personal agent system with repeatable loops, parallel graphs, verification, and resumable state.

---

<p align="center">
  <img src="assets/three-domains-evolution.png" alt="Three domains: Multi-Agent Core for Korea AI for All, Legal AI and Medical AI. Shared regulation-smart, ontology-driven design with own DB and multilayer security, built on a designed, grilled, feedbacked Loop plus Graph for fast evolution in a fast-moving market." width="900">
</p>

**The graph connects local quality to system quality.** Define module contracts, run independent work in parallel, and verify the joins. Public, legal and medical workflows can share the foundation while retaining their own evidence criteria and targeted human judgment.

<p align="center">
  <img src="assets/market-acceleration.png" alt="Market environment: conceptual acceleration curve, AI-assisted Riemann proof verification and Korea AI for All December 15 target launch. HITL alone gets no free pass. Fast evolution through a designed, grilled, feedbacked Loop plus Graph." width="900">
</p>

Chart references: [MIT verification records](https://math.mit.edu/~drew/shortgrh/) and [November 26 reporting on the December 15 target launch](https://stock.thinkpool.com/news/mediaNews/read/mediaNews.do?ct=4&pageNo=1&sn=16991324). The curve is conceptual, and December 15 is a reported target rather than a confirmed simultaneous launch date.

**The conclusion: fast evolution through a designed, grilled, feedback-driven Loop + Graph.** Design the structure with AI, run it, collect feedback, verify outcomes and improve the structure. Retain verified gains in modules, checks and recorded lessons so the next cycle builds on them.

**Stop accumulating code. Start compounding verified progress.**

**Where HITL adds value: multidimensional insight, grounded in technical understanding.**

Product, market and domain expertise help define what the Loop + Graph should optimize for. Combined with technical understanding, that insight connects user needs, commercial viability, regulation, data access and operational constraints. It can expose a flawed objective or require redesigning the whole system, even when the code works perfectly.

Regulation is a clear example. If applicable law prohibits the intended use, better code does not make that use permissible. Establishing which requirements actually apply can determine what may be built, which data may be used and how the product must operate. A technical success can still be an unusable product. Domain insight belongs in the specification and architecture from the start.

Technical experience contributes hypotheses, failure patterns and useful questions. It does not confer a veto based on “I have worked this way for ten or fifteen years.” As coding becomes a commodity, years spent implementing familiar patterns carry less weight as a standalone claim to authority. “I have not seen it work” is a reason to investigate, not a sufficient reason to declare it impossible. Ask AI for alternatives, run bounded experiments and compare the evidence.

**HITL remains part of the Loop + Graph, subject to its rules.** Product and domain judgment can reshape the design, but the resulting intervention must still face verification and feedback. Human input should broaden the system's understanding rather than confine it to what one person already knows. Its contribution is stronger problem framing, better constraints and verified improvements in product outcomes, quality and execution speed.

[Read the background explanation and speaker script](docs/loop-graph-story.md).

#### Stack

| Area | Tools |
| --- | --- |
| Backend | Java 21 · Spring Boot (REST, JPA, Security, Virtual Threads, Actuator) · Python · FastAPI (asyncio, SSE) |
| AI orchestration | LangChain · LangGraph · LangSmith · NVIDIA NeMo Guardrails |
| Models | Claude · Codex · Google Gemini · Meta Llama (Ollama, local) |
| Data | Neo4j (Graph DB / GraphRAG) · PostgreSQL · Chroma (Vector DB) · JPA / SQL |
| Frontend and ops | React · Vite · Prometheus · Grafana · Postman |

<h4><img src="assets/lumi-star.svg" alt="Lumi" width="28" height="28"> Fun corner</h4>

| **[Free prompt token saver](https://ai-agent-orchestrator.github.io/prompt-token-saver/)** | **[Tarot reading](https://ai-agent-orchestrator.github.io/karmic-resonance/tarot/?lang=en)** | **[Lumi's dilemma](https://ai-agent-orchestrator.github.io/karmic-resonance/)** |
| :---: | :---: | :---: |
| Shorten long prompts and save tokens. | Choose three cards and explore their meanings. | Explore everyday dilemmas with MBTI, zodiac signs, and Lumi. |
| [Try Token Saver](https://ai-agent-orchestrator.github.io/prompt-token-saver/) | [Choose your cards](https://ai-agent-orchestrator.github.io/karmic-resonance/tarot/?lang=en) | [Explore your dilemma](https://ai-agent-orchestrator.github.io/karmic-resonance/) |
