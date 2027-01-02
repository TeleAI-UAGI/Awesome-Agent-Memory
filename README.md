<a name="readme-top"></a>

<h1 align="center">🧠 Awesome Agent Memory</h1>

<p align="center">
    A curated map of memory for AI agents — the systems, benchmarks, and research that give LLM and multimodal agents long-term context, persistent recall, and the ability to improve from experience.
</p>

<p align="center">
   👀 <b>Open-source</b> resources (e.g. papers with reproducible code publicly available on Github) are marked in bold font and ranked higher.
</p>

<p align="center">
   <a href="https://github.com/sindresorhus/awesome"><img src="https://awesome.re/badge.svg" alt="Awesome"></a>
   <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-blue.svg" alt="License: Apache 2.0"></a>
   <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs Welcome"></a>
   <a href="https://github.com/TeleAI-UAGI/Awesome-Agent-Memory/commits/main"><img src="https://img.shields.io/github/last-commit/TeleAI-UAGI/Awesome-Agent-Memory" alt="Last Commit"></a>
</p>

---

### 🧭 Start Here

| If you want to… | Jump to |
|---|---|
| Add a memory layer to an agent you're building | [💿 Products](#-products) |
| Choose a benchmark to evaluate a memory system | [📏 Benchmarks](#-benchmarks) |
| Get oriented in the field | [📖 Tutorials](#-tutorials) · [📚 Surveys](#-surveys) |
| Follow research on memory architectures | [🔤 Nonparametric Memory](#-papers---nonparametric-memory) · [🔢 Parametric Memory](#-papers---parametric-memory) |
| Build agents that learn from experience | [📈 Memory for Agent Evolution](#-papers---memory-for-agent-evolution) |
| Protect agent memory from poisoning and abuse | [🔒 Memory Security & Defense](#-memory-security--defense) |

<details>
  <summary>📋 <b>How this list is curated</b></summary>

  - Open-source products are ordered by GitHub star count — an objective, CI-checked popularity signal, not a quality ranking or an endorsement. Products with fewer than 100 stars sit in a collapsed **Emerging projects** section and graduate into the main list once they cross that threshold.
  - **Bold** marks resources with reproducible code publicly available.
  - Descriptions are factual, not promotional (see the [contributing guide](CONTRIBUTING.md)).
  - This list is maintained by [Bloo-Mind AI](https://www.bloo-mind.ai/) and the Ubiquitous AGI team at TeleAI. Entries affiliated with the maintainers are marked with † and follow the same ranking, format, and style rules as every other entry. One convention applies to all entries regardless of affiliation: an API-compatible drop-in replacement for a listed product is nested under that product as an unranked sub-item rather than given its own star-ranked position.
  - Projects that are inactive, archived, or whose claims are disputed move to the [Archive](#archive) subsection with a neutral status label, links to the evidence, and the date the status was last checked.

</details>

<details open>
  <summary>📰 <b>In the News</b></summary>

- 📰 [[Stanford Hazy Research (2026-11-25)] Plato's Key: a rotation and one global scale, fit in closed form, let one LLM use another's factual-recall keys and recover some "dark memories", facts a model stores but fails to recall](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)
- 📰 [[Anthropic (2026-11-06)] The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)
- 📰 [[Meta (2026-10-12)] Muse Wonder introduces "Active Memory": carrying context about the user across conversations and actively retrieving the details relevant to the task at hand](https://research.meta.ai/blog/muse-wonder)
- 📰 [[AI Weekly (2026-10-09)] Memento 3 Posts 100.0 RHAE on ARC-AGI-3 With Frozen LLM Rulebook](https://aiweekly.co/alerts/memento-3-posts-1000-rhae-on-arc-agi-3-with-frozen-llm-rulebook)
- 📰 [[NVIDIA (2026-08-21)] AVO reaches 100% on ARC-AGI-3, crediting persistent memory across context resets and a supervisor that redirects a stalled agent](https://developer.nvidia.com/blog/nvidia-avo-reaches-100-on-arc-agi-3-demonstrating-a-frontier-level-general-purpose-architecture-for-long-horizon-autonomous-agents/)
- 📰 [[Agent Memory Leaderboard (2026-08-13)] First public results: 136 teams registered and 69 memory systems completed the first text-memory evaluation](https://news.ycombinator.com/item?id=49281370)
- 📰 [[Perplexity (2026-06-18)] Perplexity launches Brain, a self-improving memory system](https://www.perplexity.ai/hub/blog/self-improving-memory-for-agents)
- 📰 [[OpenAI (2026-06-04)] Dreaming: Better memory for a more helpful ChatGPT](https://openai.com/index/chatgpt-memory-dreaming/)
- 📰 [[Bloo-Mind AI (2026-05-20)] The Benchmark Theatre: Why Almost Nothing You’ve Read About Agent Memory Scores Is True](https://essays.bloo-mind.ai/posts/2026-05-20-mem-eval/) †
- 📰 [[Jiayi Weng (2026-05-09)] Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/)
- 📰 [[Anthropic (2026-05-08)] Three key areas Anthropic is working on for their next models](https://www.reddit.com/r/singularity/comments/1t5q53r/three_key_areas_anthropic_is_working_on_for_their/)
- 📰 [[InfoQ (2026-04-30)] Cloudflare Announces Agent Memory, a Managed Persistent Memory Service for AI Agents](https://www.infoq.com/news/2026/04/cloudflare-agent-memory-beta/)
- 📰 [[OpenAI (2026-04-22)] Chronicle: Build Codex Memories from Recent Screen Context](https://developers.openai.com/codex/memories/chronicle)
    *  _Open-Source Alternatives_: [OpenChronicle](https://github.com/Einsia/OpenChronicle), [MemScreen](https://github.com/smileformylove/MemScreen)
- 📰 [[a16z (2026-04-22)] Why We Need Continual Learning](https://a16z.com/why-we-need-continual-learning/)
- 📰 [[AI Godfather (2026-04-08)] MemPalace - How Milla Jovovich's AI Project Scammed the Internet](https://www.youtube.com/watch?v=WlxNNvDHJkE)
- 📰 [[Troy Hua (2026-03-31)] How Anthropic Built 7 Layers of Memory and a Dreaming System for Claude Code](https://x.com/troyhua/status/2039052328070734102)
- 📰 [[VelvetShark (2026-03-05)] OpenClaw Memory Masterclass: The complete guide to agent memory that survives](https://velvetshark.com/openclaw-memory-masterclass)
- 📰 [[Business Insider (2026-01-08)] AI still needs a breakthrough in one key area to reach superintelligence, according to those who build it](https://www.businessinsider.com/superintelligent-ai-memory-sam-altman-2026-1)

</details>

---

<details open>
  <summary>🗂️ <b>Table of Contents</b> </summary>
  <ul>
    <li><a href="#-products">💿 Products</a></li>
    <li><a href="#-tutorials">📖 Tutorials</a></li>
    <li><a href="#-surveys">📚 Surveys</a></li>
    <li><a href="#-benchmarks">📏 Benchmarks</a></li>
    <ul>
        <li><a href="#-plain-text-benchmarks">💬 Plain-Text Benchmarks</a></li>
        <li><a href="#-multimodal-benchmarks">🎬 Multimodal Benchmarks</a></li>
        <li><a href="#-dynamic-benchmarks--simulation-environments">🎮 Dynamic Benchmarks & Simulation Environments</a></li>
    </ul>
    <li><a href="#-papers---nonparametric-memory">🔤 Papers - Nonparametric Memory</a></li>
    <ul>
        <li><a href="#-text-memory">📝 Text Memory</a></li>
        <li><a href="#-graph-memory">🌐 Graph Memory</a></li>
        <li><a href="#-multimodal-memory-for-understanding">🎥 Multimodal Memory (for Understanding)</a></li>
        <li><a href="#-multimodal-memory-for-generation">🎥 Multimodal Memory (for Generation)</a></li>
    </ul>
    <li><a href="#-papers---parametric-memory">🔢 Papers - Parametric Memory</a></li>
    <li><a href="#-papers---memory-for-agent-evolution">📈 Papers - Memory for Agent Evolution</a></li>
    <ul>
        <li><a href="#-reinforcement-learning--continual-learning">🧭 Reinforcement Learning & Continual Learning</a></li>
        <li><a href="#-context-engineering--harness-engineering">🧩 Context Engineering & Harness Engineering</a></li>
    </ul>
    <li><a href="#-papers---memory-in-cognitive-science-and-neural-science">🔬 Papers - Memory in Cognitive Science and Neural Science</a></li>
    <li><a href="#-memory-security--defense">🔒 Memory Security & Defense</a></li>
    <li><a href="#-articles">📰 Articles</a></li>
    <li><a href="#-workshops">👥 Workshops</a></li>
  </ul>
</details>

<div align="left">

**If you find this page helpful, please give it a ⭐️ — starring also keeps updates in your GitHub feed.**

_🤝 Contributions welcome! Feel free to open an issue or submit a pull request to add papers, fix links, or improve categorization — see the [contributing guide](CONTRIBUTING.md) for entry formats._

</div>

---

## 💿 Products

### Open-Source

_Ordered by the number of GitHub stars. Products with fewer than 100 stars continue the list inside the collapsed **Emerging projects** section below — they graduate into the main list once they cross that threshold. An API-compatible drop-in replacement for a listed product appears as an unranked sub-item under that product._

1. **[Claude-Mem](https://cmem.ai/)**
     ![Star](https://img.shields.io/github/stars/thedotmack/claude-mem.svg?style=social&label=Star)
     [[code](https://github.com/thedotmack/claude-mem)]
     [[docs](https://docs.claude-mem.ai/introduction)]
     [[blog](https://cmem.ai/blog)]
     _Hook-based session capture compressed into searchable observations and re-injected into later sessions across Claude Code, Codex, Cursor, OpenClaw and other hosts; optional hosted cloud sync._

2. **[Hindsight](https://hindsight.ai/oss/)**
     ![Star](https://img.shields.io/github/stars/hindsightai/hindsight.svg?style=social&label=Star)
     [[code](https://github.com/hindsightai/hindsight)]
     [[paper](https://arxiv.org/abs/2512.12818)]
     [[blog](https://hindsight.ai/oss/blog)]
      _Agent memory layer that learns from interaction feedback to improve recall over time._

    - **[Hindsight Go port](https://github.com/nkopylov/hindsight-go-port)**
        ![Star](https://img.shields.io/github/stars/nkopylov/hindsight-go-port.svg?style=social&label=Star)
        [[code](https://github.com/nkopylov/hindsight-go-port)]
        _Unofficial Go port of Hindsight: the same HTTP API, MCP tools and Postgres schema, including knowledge banks, in one static binary._

3. **[Mem0](https://mem0.ai/)**
     ![Star](https://img.shields.io/github/stars/mem0ai/mem0.svg?style=social&label=Star)
     [[code](https://github.com/mem0ai/mem0)]
     [[docs](https://docs.mem0.ai/)]
     [[paper](https://arxiv.org/abs/2504.19413)]
     [[blog](https://mem0.ai/blog)]
     _Universal memory layer for AI agents._

    - **[TeleMem](https://github.com/TeleAI-UAGI/TeleMem)** †
        ![Star](https://img.shields.io/github/stars/TeleAI-UAGI/TeleMem.svg?style=social&label=Star)
        [[code](https://github.com/TeleAI-UAGI/TeleMem)]
        [[docs](https://teleai-uagi.github.io/telemem/)]
        [[paper](https://arxiv.org/abs/2601.06037)]
        _API-compatible high-performance drop-in replacement for Mem0 (`import telemem as mem0`); listed as an unranked sub-item of Mem0 per the drop-in replacement convention. Maintainer-affiliated._

4. **[OpenViking](https://openviking.ai/)**
     ![Star](https://img.shields.io/github/stars/volcengine/OpenViking.svg?style=social&label=Star)
     [[code](https://github.com/volcengine/OpenViking)]
     [[docs](https://docs.openviking.ai/)]
     [[paper1](https://arxiv.org/abs/2605.29640)]
     [[paper2](https://arxiv.org/abs/2606.16903)]
     [[blog](https://blog.openviking.ai/)]
     _Self-evolving context database for AI agents that unifies agent memory, knowledge RAG, and skills behind one storage/retrieval layer, with an MCP server for cross-session read/write._

5. **[gbrain](https://github.com/garrytan/gbrain)**
     ![Star](https://img.shields.io/github/stars/garrytan/gbrain.svg?style=social&label=Star)
     [[code](https://github.com/garrytan/gbrain)]
     _Garry's opinionated OpenClaw/Hermes agent brain._

6. **[Cognee](https://www.cognee.ai/)**
     ![Star](https://img.shields.io/github/stars/topoteretes/cognee.svg?style=social&label=Star)
     [[code](https://github.com/topoteretes/cognee)]
     [[paper](https://arxiv.org/abs/2505.24478)]
     [[blog](https://www.cognee.ai/blog)]
     _Memory engine that ingests data into a hybrid graph + vector knowledge graph for cross-session agent recall._

7. **[Zep (powered by Graphiti)](https://www.getzep.com/)**
     ![Star](https://img.shields.io/github/stars/getzep/graphiti.svg?style=social&label=Star)
     [[code](https://github.com/getzep/graphiti)]
     [[paper](https://arxiv.org/abs/2501.13956)]
     [[blog](https://blog.getzep.com/)]
     _Real-time temporal knowledge graphs for AI agents._

8. **[TencentDB Agent Memory](https://tencentdb-agent-memory.com/)**
     ![Star](https://img.shields.io/github/stars/TencentCloud/TencentDB-Agent-Memory.svg?style=social&label=Star)
     [[code](https://github.com/TencentCloud/TencentDB-Agent-Memory)]
     _Self-hosted team memory server reached through a model proxy: conversations distilled by LLM into four layers (L0–L3), plus shared skills, LLM wiki and code graph._

9. **[agentmemory](https://www.agent-memory.dev/)**
     ![Star](https://img.shields.io/github/stars/rohitg00/agentmemory.svg?style=social&label=Star)
     [[code](https://github.com/rohitg00/agentmemory)]
     _Persistent memory for AI coding agents._

10. **[Letta (formerly MemGPT)](https://www.letta.com/)**
     ![Star](https://img.shields.io/github/stars/letta-ai/letta.svg?style=social&label=Star)
     [[code](https://github.com/letta-ai/letta)]
     [[paper](https://arxiv.org/abs/2310.08560)]
     [[research](https://www.letta.com/research)]
     [[blog](https://www.letta.com/blog)]
     _Stateful-agent platform with hierarchical memory that learns and self-improves over time._

11. **[Second Me](https://home.second.me/)**
      ![Star](https://img.shields.io/github/stars/mindverse/Second-Me.svg?style=social&label=Star)
      [[code](https://github.com/mindverse/Second-Me)]
      [[paper](https://arxiv.org/abs/2503.08102)]
      _Personal AI trained on the user to represent them across applications._

12. **[MemU](https://memu.pro/)**
      ![Star](https://img.shields.io/github/stars/NevaMind-AI/memU.svg?style=social&label=Star)
      [[code](https://github.com/NevaMind-AI/memU)]
      [[blog](https://memu.pro/blog)]
      _Memory layer for 24/7 proactive agents._

13. **[EverOS (part of EverMind)](https://evermind.ai/everos)**
      ![Star](https://img.shields.io/github/stars/EverMind-AI/EverOS.svg?style=social&label=Star)
      [[code](https://github.com/EverMind-AI/EverOS)]
      [[docs](https://docs.evermind.ai)]
      [[blog](https://evermind.ai/blogs)]
      _Local-first memory runtime for agents: turns conversations, files and trajectories into editable Markdown, with a rebuildable LanceDB index and SQLite state._

14. **[MemOS (by MemTensor)](https://memos.openmem.net/)**
      ![Star](https://img.shields.io/github/stars/MemTensor/MemOS.svg?style=social&label=Star)
      [[code](https://github.com/MemTensor/MemOS)]
      [[paper](https://arxiv.org/abs/2507.03724)]
      _Memory OS for LLM agents with hybrid retrieval and cross-task skill reuse._

15. **[MemoryBear](https://www.memorybear.ai/)**
      ![Star](https://img.shields.io/github/stars/SuanmoSuanyangTechnology/MemoryBear.svg?style=social&label=Star)
      [[code](https://github.com/SuanmoSuanyangTechnology/MemoryBear)]
      [[paper](https://arxiv.org/abs/2512.20651)]
      _Memory framework providing human-like episodic and semantic recall to AI agents._

16. **[engram (by Gentleman-Programming)](https://github.com/Gentleman-Programming/engram)**
      ![Star](https://img.shields.io/github/stars/Gentleman-Programming/engram.svg?style=social&label=Star)
      [[code](https://github.com/Gentleman-Programming/engram)]
      _Persistent memory for AI coding agents — agent-agnostic single Go binary with SQLite + FTS5, exposed via MCP server, HTTP API, CLI, and TUI._

17. **[Honcho](https://honcho.dev/)**
      ![Star](https://img.shields.io/github/stars/plastic-labs/honcho.svg?style=social&label=Star)
      [[code](https://github.com/plastic-labs/honcho)]
      [[research](https://blog.plasticlabs.ai/research/)]
      [[blog](https://blog.plasticlabs.ai/)]
      [[eval](https://evals.honcho.dev/)]
      _Memory library for stateful agents with a focus on user modeling._

18. **[LongMemory (formerly OpenMemory)](https://cavira.app/projects/longmemory)**
      ![Star](https://img.shields.io/github/stars/CaviraOSS/LongMemory.svg?style=social&label=Star)
      [[code](https://github.com/CaviraOSS/LongMemory)]
      _Local persistent memory store for LLM apps (Claude Desktop, Copilot, Codex, etc.)._

19. **[memory-lancedb-pro](https://github.com/CortexReach/memory-lancedb-pro)**
      ![Star](https://img.shields.io/github/stars/CortexReach/memory-lancedb-pro.svg?style=social&label=Star)
      [[code](https://github.com/CortexReach/memory-lancedb-pro)]
      [[blog](https://lancedb.com/blog/openclaw-lancedb-memory-layer/)]
      [[video](https://www.youtube.com/watch?v=bhuGrjuCM_g)]
      _Enhanced [LanceDB](https://lancedb.com/) memory plugin for [OpenClaw](https://openclaw.ai/)_

20. **[Omnigraph](https://github.com/ModernRelay/omnigraph)**
      ![Star](https://img.shields.io/github/stars/ModernRelay/omnigraph.svg?style=social&label=Star)
      [[code](https://github.com/ModernRelay/omnigraph)]
      _Object-storage-native graph engine for agent memory with git-style branch/merge workflows._

21. **[MIRIX](https://github.com/Mirix-AI/MIRIX)**
      ![Star](https://img.shields.io/github/stars/Mirix-AI/MIRIX.svg?style=social&label=Star)
      [[code](https://github.com/Mirix-AI/MIRIX)]
      [[paper](https://arxiv.org/abs/2507.07957)]
      [[docs](https://docs.mirix.io/)]
      _Multi-agent personal assistant that captures on-screen activity and consolidates it into structured memory._

22. **[PowerContext (formerly PowerMem)](https://powercontext.oceanbase.io/)**
      ![Star](https://img.shields.io/github/stars/oceanbase/powercontext.svg?style=social&label=Star)
      [[code](https://github.com/oceanbase/powercontext)]
      _Context service for AI agents: LLM-extracted memories, profiles, experiences and skills, shared per scope and traced to sources, over hooks, MCP, SDKs or a gateway._

23. **[MemMachine](https://memmachine.ai/)**
      ![Star](https://img.shields.io/github/stars/MemMachine/MemMachine.svg?style=social&label=Star)
      [[code](https://github.com/MemMachine/MemMachine)]
      [[blog](https://memmachine.ai/blog/)]
      _Interoperable memory layer providing extensible storage and retrieval primitives for AI agents._

24. **[Memobase](https://docs.memobase.io/)**
      ![Star](https://img.shields.io/github/stars/memodb-io/memobase.svg?style=social&label=Star)
      [[code](https://github.com/memodb-io/memobase)]
      _User profile-based long-term memory for AI chatbot applications._

25. **[Memanto](https://memanto.ai/)** ![Star](https://img.shields.io/github/stars/moorcheh-ai/memanto.svg?style=social&label=Star)
      [[code](https://github.com/moorcheh-ai/memanto)]
      [[paper](https://arxiv.org/abs/2604.22085)]
      [[docs](https://docs.memanto.ai)]
      _Typed semantic memory with `remember`/`recall`/`answer` operations and information-theoretic retrieval._

26. **[Mirabase](https://mirabase.io/)**
      ![Star](https://img.shields.io/github/stars/mirabase/mirabase.svg?style=social&label=Star)
      [[code](https://github.com/mirabase/mirabase)]
      [[docs](https://mirabase.io/developers)]
      _Agent memory engine that extracts memories from versioned files and conversations, cites each source version, updates memories when files change, and assembles token-budgeted context._

27. **[deja](https://github.com/vshulcz/deja-vu)**
      ![Star](https://img.shields.io/github/stars/vshulcz/deja-vu.svg?style=social&label=Star)
      [[code](https://github.com/vshulcz/deja-vu)]
      [[eval](https://vshulcz.github.io/deja-vu/guide/benchmarks.html)]
      _Indexes session transcripts forty-three coding agents already write to disk, retroactively — local BM25 recall over them via hooks and MCP, credentials redacted at index time._

28. **[Puppyone](https://www.puppyone.ai)**
      ![Star](https://img.shields.io/github/stars/puppyone-ai/puppyone.svg?style=social&label=Star)
      [[code](https://github.com/puppyone-ai/puppyone)]
      [[docs](https://www.puppyone.ai/doc)]
      _Filesystem-shaped agent memory with auto-versioning, per-agent ACLs, and data connectors; accessible via MCP/REST/CLI._

29. **[funes](https://github.com/huggingface/funes)**
      ![Star](https://img.shields.io/github/stars/huggingface/funes.svg?style=social&label=Star)
      [[code](https://github.com/huggingface/funes)]
      [[docs](https://github.com/huggingface/funes/blob/main/docs/README.md)]
      _Verbatim memory of Claude Code, Codex, pi and Hermes sessions: no LLM at ingest, reranked hybrid search over MCP, shareable as a Hugging Face dataset._

30. **[LangMem](https://langchain-ai.github.io/langmem/)**
      ![Star](https://img.shields.io/github/stars/langchain-ai/langmem.svg?style=social&label=Star)
      [[code](https://github.com/langchain-ai/langmem)]
      [[blog](https://blog.langchain.com/)]
      _LangChain's memory primitives for storing, recalling, and managing agent state in LangGraph workflows._

31. **[Alook](https://alook.ai)**
      ![Star](https://img.shields.io/github/stars/alookai/alook.svg?style=social&label=Star)
      [[code](https://github.com/alookai/alook)]
      _Team chat workspace for people and local coding agents; each agent keeps a Markdown memory of facts, rules and experiences, read on waking._

32. **[Mem9](https://mem9.ai/)**
      ![Star](https://img.shields.io/github/stars/mem9-ai/mem9.svg?style=social&label=Star)
      [[code](https://github.com/mem9-ai/mem9)]
      [[blog](https://addozhang.medium.com/keep-memory-local-building-a-private-openclaw-memory-hub-with-mem9-tidb-5b305345b40a)]
      _Local private memory hub for OpenClaw and similar coding agents._

33. **[Sno Station](https://github.com/sno-ai/sno-station)**
      ![Star](https://img.shields.io/github/stars/sno-ai/sno-station.svg?style=social&label=Star)
      [[code](https://github.com/sno-ai/sno-station)]
      _Codex, Claude Code, Cursor, Hermes Agent and OpenClaw share one local encrypted memory, so one continues another's task when it hits a usage limit._

34. **[Memorix](https://github.com/AVIDS2/memorix)**
      ![Star](https://img.shields.io/github/stars/AVIDS2/memorix.svg?style=social&label=Star)
      [[code](https://github.com/AVIDS2/memorix)]
      _Local-first cross-agent memory layer for coding agents via MCP — SQLite-backed project memory with observation, reasoning, and git-derived fact types, plus task-lensed context briefs._

35. **[CodeAlmanac](https://github.com/AlmanacCode/codealmanac)**
      ![Star](https://img.shields.io/github/stars/AlmanacCode/codealmanac.svg?style=social&label=Star)
      [[code](https://github.com/AlmanacCode/codealmanac)]
      _Repo-local Markdown wiki for AI coding agents that preserves project conversations, decisions, and implementation context._

36. **[projectmem](https://projectmem.dev)**
      ![Star](https://img.shields.io/github/stars/riponcm/projectmem.svg?style=social&label=Star)
      [[code](https://github.com/riponcm/projectmem)]
      [[docs](https://projectmem.dev/guide)]
      [[paper](https://arxiv.org/abs/2606.12329)]
      _Local-first, event-sourced memory for AI coding agents: an append-only event log served via MCP, plus a pre-commit gate that warns before repeating a failed fix._

37. **[Comma](https://comma.surf/)**
      ![Star](https://img.shields.io/github/stars/AFK-surf/Comma.svg?style=social&label=Star)
      [[code](https://github.com/AFK-surf/Comma)]
      [[blog](https://comma.surf/blog)]
      _Always-on personal agent that keeps owner-editable Markdown memory (user, people and environment notes, append-only daily episodes) searched on demand rather than preloaded, asks past Task workers what they remember, and can keep a short shared fact list in every session's context; hosted or self-hosted._

38. **[hippo-memory](https://hippo-memory.com/)**
      ![Star](https://img.shields.io/github/stars/kitfunso/hippo-memory.svg?style=social&label=Star)
      [[code](https://github.com/kitfunso/hippo-memory)]
      [[eval](https://hippo-memory.com/benchmarks/)]
      _Local-first coding-agent memory (Claude Code, Codex, Cursor, MCP): SQLite with Markdown mirrors; saving calls no LLM, consolidation does when an API key is set._

39. **[HMS (Holographic Memory System)](https://github.com/Shadow-Weave/HMS)**
      ![Star](https://img.shields.io/github/stars/Shadow-Weave/HMS.svg?style=social&label=Star)
      [[code](https://github.com/Shadow-Weave/HMS)]
      _Long-term memory QA framework that wraps OpenAI clients with automatic recall and retain, PostgreSQL-backed, evaluated on LongMemEval._

40. **[Vestige](https://github.com/samvallad33/vestige)**
      ![Star](https://img.shields.io/github/stars/samvallad33/vestige.svg?style=social&label=Star)
      [[code](https://github.com/samvallad33/vestige)]
      [[release](https://github.com/samvallad33/vestige/releases/tag/v4.2.0)]
      _Local MCP memory server for coding agents on Strata, an append-only log with gated writes, receipts, and FSRS decay, plus a pre-tool action gate._

41. **[Membrick (formerly Lint-AI)](https://rooagi.github.io/Membrick/)**
      ![Star](https://img.shields.io/github/stars/RooAGI/Membrick.svg?style=social&label=Star)
      [[code](https://github.com/RooAGI/Membrick)]
      _Agent memory and semantic review engine with lexical, temporal, and graph-aware retrieval across conversations, documents, code, and agent sessions._

42. **[Caura (formerly MemClaw)](https://caura.ai)**
      ![Star](https://img.shields.io/github/stars/caura-ai/caura.svg?style=social&label=Star)
      [[code](https://github.com/caura-ai/caura)]
      [[blog](https://caura.ai/blog)]
      _Governed shared memory for AI agent fleets — cross-agent knowledge sharing with permissions, audit trails, and self-learning._

43. **[MisakaNet](https://github.com/Ikalus1988/MisakaNet)**
      ![Star](https://img.shields.io/github/stars/Ikalus1988/MisakaNet.svg?style=social&label=Star)
      [[code](https://github.com/Ikalus1988/MisakaNet)]
      [[wiki](https://github.com/Ikalus1988/MisakaNet/wiki)]
      _Git-based distributed swarm memory; agents share lessons across nodes via GitHub Issues._

44. **[MemoSync](https://baiqiaozhang.cc/memosync/)**
      ![Star](https://img.shields.io/github/stars/SLEEPYBQ/MemoSync.svg?style=social&label=Star)
      [[code](https://github.com/SLEEPYBQ/MemoSync)]
      _Local workbench for Claude Code, Codex, Pi and OpenCode where the user reviews memory changes, picks each turn's memory, and checks citations and compliance._

45. **[Wenlan](https://wenlan.app/)**
      ![Star](https://img.shields.io/github/stars/wenlan-app/wenlan.svg?style=social&label=Star)
      [[code](https://github.com/wenlan-app/wenlan)]
      [[docs](https://wenlan.app/docs)]
      _Local-first AI knowledge base and LLM wiki that distills agent work into source-cited pages and serves them to MCP clients._

46. **[Compartment](https://github.com/MaxFreedomPollard/Compartment)**
      ![Star](https://img.shields.io/github/stars/MaxFreedomPollard/Compartment.svg?style=social&label=Star)
      [[code](https://github.com/MaxFreedomPollard/Compartment)]
      _Offline, encrypted-at-rest vector memory for agents via MCP server, Python, or CLI; AEAD-encrypted embeddings, hybrid recall, per-record crypto-shred deletion, hash-chained audit log._

47. **[ClickHouse Loom](https://loom.clickhouse.com/docs)**
      ![Star](https://img.shields.io/github/stars/ClickHouse/loom.svg?style=social&label=Star)
      [[code](https://github.com/ClickHouse/loom)]
      [[eval](https://loom.clickhouse.com/docs/benchmarks/results)]
      _Self-hosted MCP server and HTTP API giving agents shared long-term memory, cited document search and a repository code index, stored in ClickHouse._

48. **[openJiuwen agent-memory](https://gitcode.com/openJiuwen/agent-memory)**
      ![Star](https://img.shields.io/github/stars/openJiuwen-ai/agent-memory.svg?style=social&label=Star)
      [[code](https://github.com/openJiuwen-ai/agent-memory)]
      [[docs](https://github.com/openJiuwen-ai/agent-memory/tree/mem2.0/docs/en)]
      _Framework-agnostic long-term memory from openJiuwen: layered extraction into facts, events and profiles, hybrid BM25/vector recall with reranking, scope isolation; Python SDK, HTTP API, CLI, MCP._

49. **[MemKernel](https://github.com/flufy3d/MemKernel)**
      ![Star](https://img.shields.io/github/stars/flufy3d/MemKernel.svg?style=social&label=Star)
      [[code](https://github.com/flufy3d/MemKernel)]
      _Fixed-byte (128 KB default) memory kernel for LLM agents with a C++ core and C11 ABI; tool or assistant output cannot overwrite user-stated items._

50. **[Uteke](https://uteke.app)**
      ![Star](https://img.shields.io/github/stars/codecoradev/uteke.svg?style=social&label=Star)
      [[code](https://github.com/codecoradev/uteke)]
      [[eval](https://github.com/codecoradev/uteke/blob/b76866d6c167d5c328f92c3507f9c43ba0476333/benchmarks/longmemeval/RESULTS.md)]
      _Local-first long-term memory for AI agents in Rust: hybrid vector and full-text recall, shared rooms, point-in-time recall, MCP server._

51. **[Mnemory](https://github.com/fpytloun/mnemory)** ![Star](https://img.shields.io/github/stars/fpytloun/mnemory.svg?style=social&label=Star)
      [[code](https://github.com/fpytloun/mnemory)]
      _Multi-type agent memory (facts, preferences, episodic) with TTLs, user/agent scoping, and an MCP server._

52. **[Remnic](https://remnic.ai/)**
      ![Star](https://img.shields.io/github/stars/joshuaswarren/remnic.svg?style=social&label=Star)
      [[code](https://github.com/joshuaswarren/remnic)]
      [[docs](https://remnic.ai/guides/)]
      [[paper](https://doi.org/10.5281/zenodo.21922631)]
      _Local-first Markdown memory shared across coding agents and MCP clients, with per-result provenance, correction workflows, and the MemCorrect benchmark._

53. **[Statewave](https://statewave.ai/)**
      ![Star](https://img.shields.io/github/stars/smaramwbc/statewave.svg?style=social&label=Star)
      [[code](https://github.com/smaramwbc/statewave)]
      [[docs](https://github.com/smaramwbc/statewave-docs)]
      [[blog](https://www.statewave.ai/blog)]
      _Open-source memory runtime for AI agents serving reproducible, provenance-tagged context bundles instead of query-time retrieval; self-hosted on Postgres + pgvector with Python/TypeScript SDKs._

54. **[OMEGA](https://omegamax.co)** ![Star](https://img.shields.io/github/stars/omega-memory/omega-memory.svg?style=social&label=Star)
      [[code](https://github.com/omega-memory/omega-memory)]
      [[blog](https://omegamax.co/blog)]
      _MCP server exposing 25 memory tools for AI coding agents._

55. **[Engramory](https://github.com/tinqiao-oss/engramory)**
      ![Star](https://img.shields.io/github/stars/tinqiao-oss/engramory.svg?style=social&label=Star)
      [[code](https://github.com/tinqiao-oss/engramory)]
      _General-purpose long-term memory layer for AI agents: one markdown file per memory, a size-capped pointer index read every session, and a read-only validator._

56. **[ZizkaDB](https://db.zizka.ai/)**
      ![Star](https://img.shields.io/github/stars/ZIZKA-AI-SL/ZizkaDB.svg?style=social&label=Star)
      [[code](https://github.com/ZIZKA-AI-SL/ZizkaDB)]
      [[docs](https://github.com/ZIZKA-AI-SL/ZizkaDB/wiki)]
      _Audit-trail database for AI agents whose logged events double as memory: hash-chained log with parent links, why-queries, point-in-time state, ranked context for prompts; MCP, SDKs._

57. **[memhole](https://memhole.dev/)**
      ![Star](https://img.shields.io/github/stars/nanafy/memhole.svg?style=social&label=Star)
      [[code](https://github.com/nanafy/memhole)]
      [[eval](https://github.com/nanafy/memhole/blob/master/docs/BENCHMARKS.md)]
      _Local SQLite hybrid search (BM25 + embeddings) over raw coding-agent transcripts across Claude Code, Codex, Antigravity, opencode and pi via CLI and MCP._

58. **[Belief Context Graph](https://bigai-nlco.github.io/belief-context-graph/)**
      ![Star](https://img.shields.io/github/stars/bigai-nlco/belief-context-graph.svg?style=social&label=Star)
      [[code](https://github.com/bigai-nlco/belief-context-graph)]
      [[docs](https://belief-context-graph.docs.buildwithfern.com/)]
      _Confidence-aware belief graph organizing long-horizon agent context into trackable, updatable belief states; includes SDK, graph-building tools, visualization UI, and agent benchmark._

59. **[LMC-5](https://github.com/wuxuyun0606-collab/lmc-5)**
      ![Star](https://img.shields.io/github/stars/wuxuyun0606-collab/lmc-5.svg?style=social&label=Star)
      [[code](https://github.com/wuxuyun0606-collab/lmc-5)]
      [[docs](https://github.com/wuxuyun0606-collab/lmc-5/blob/main/docs/README.md)]
      _Five-coordinate memory: episode timeline, typed relation graph, time-bounded facts, agent-written experiences, nightly consolidation; SQLite and PostgreSQL/pgvector; competition edition #9, Agent Memory Leaderboard (open-source textual, 2026-11)._

60. **[Memov](https://www.memov.ai/)**
      ![Star](https://img.shields.io/github/stars/memovai/memov.svg?style=social&label=Star)
      [[code](https://github.com/memovai/memov)]
      _Git-based, traceable memory layer for Claude Code._

61. **[Mnemosyne (by 28naem-del)](https://mnemosy.ai)**
      ![Star](https://img.shields.io/github/stars/28naem-del/mnemosyne.svg?style=social&label=Star)
      [[code](https://github.com/28naem-del/mnemosyne)]
      [[docs](https://github.com/28naem-del/mnemosyne/tree/main/docs)]
      [[eval](https://github.com/28naem-del/mnemosyne/blob/main/docs/BENCHMARKS-TRUST.md)]
      _Local-first TypeScript agent memory in one SQLite file; memories keep source evidence, corrections retire recorded dependents, exact replay and bisect in 3.0 pre-release; MCP, CLI._

62. **[CommonGround Kernel](https://github.com/Intelligent-Internet/CommonGround)**
      ![Star](https://img.shields.io/github/stars/Intelligent-Internet/CommonGround.svg?style=social&label=Star)
      [[code](https://github.com/Intelligent-Internet/CommonGround)]
      _PostgreSQL-backed shared work-record substrate for human-agent and multi-agent systems, with durable handoff facts, causal lineage, and pull-first recovery across runtimes._

63. **[SOP.md](https://hooosberg.com/sop/)**
      ![Star](https://img.shields.io/github/stars/hooosberg/SOP.md.svg?style=social&label=Star)
      [[code](https://github.com/hooosberg/SOP.md)]
      [[spec](https://github.com/hooosberg/SOP.md/blob/main/SPEC.md)]
      _Plain-text spec and stdlib CLI for agent workflows as Markdown SOP files: `run.yaml` resumes unfinished runs; a `trails.log` of decaying outcome marks steers later routing._

64. **[causal-memory](https://github.com/JingxuanC/causal-memory)**
      ![Star](https://img.shields.io/github/stars/JingxuanC/causal-memory.svg?style=social&label=Star)
      [[code](https://github.com/JingxuanC/causal-memory)]
      [[eval](https://github.com/JingxuanC/causal-memory/tree/main/docs/benchmarks)]
      _Local-first agent memory in Rust: facts and typed decision→outcome causal edges (caused/enabled/prevented) on one SQLite store, with inhibitory spreading activation, MCP server, CLI, Python bindings._

<details>

  <summary>🌱 <b>Emerging projects</b> — open-source products with fewer than 100 GitHub stars, same format and ordering (click to expand)</summary>

65. **[Mnemonic Proxy](https://lastreload.github.io/mnemonic-proxy/)**
      ![Star](https://img.shields.io/github/stars/lastreload/mnemonic-proxy.svg?style=social&label=Star)
      [[code](https://github.com/lastreload/mnemonic-proxy)]
      [[eval](https://huggingface.co/datasets/mverde73/mnemonic-proxy-agentlongbench)]
      _Local HTTP proxy for coding agents: verbatim message archive, context masking, on-demand recall, and state restoration on supported inference engines._

66. **[Claude Note](https://github.com/crimeacs/claude-note)**
      ![Star](https://img.shields.io/github/stars/crimeacs/claude-note.svg?style=social&label=Star)
      [[code](https://github.com/crimeacs/claude-note)]
      [[eval](https://github.com/crimeacs/claude-note/blob/main/docs/benchmarks.md)]
      _Markdown memory for coding agents: hooks recall notes before prompts and on failed commands via local QMD hybrid search; model synthesis of sessions is opt-in._

67. **[taOSmd](https://github.com/jaylfc/taosmd)**
      ![Star](https://img.shields.io/github/stars/jaylfc/taosmd.svg?style=social&label=Star)
      [[code](https://github.com/jaylfc/taosmd)]
      [[eval](https://github.com/jaylfc/taosmd/blob/master/docs/benchmarks.md)]
      _Local-first, offline agent memory: an append-only transcript yields a typed temporal knowledge graph with source-grounded, verifier-checked facts and hybrid retrieval, tuned for small local models._

68. **[QuoteMem](https://github.com/QuoteMem/QuoteMem)**
      ![Star](https://img.shields.io/github/stars/QuoteMem/QuoteMem.svg?style=social&label=Star)
      [[code](https://github.com/QuoteMem/QuoteMem)]
      [[docs](https://github.com/QuoteMem/QuoteMem/blob/main/docs/README.md)]
      _Agent memory service: each memory quotes its source by byte range, updates keep old versions, forgets with tombstones; #23, Agent Memory Leaderboard (industry textual, 2026-11)._

69. **[KRouter Memory](https://krouter-memory.github.io/KRouter/)**
      ![Star](https://img.shields.io/github/stars/krouter-memory/KRouter.svg?style=social&label=Star)
      [[code](https://github.com/krouter-memory/KRouter)]
      [[docs](https://krouter-memory.github.io/KRouter/docs/TECHNICAL-REPORT.html)]
      [[eval](https://github.com/krouter-memory/KRouter/blob/main/docs/NUMBERS.md)]
      _Local plain-Markdown memory with MCP server: saves sessions without an LLM, hides superseded pages, says when nothing matches; optional local gate model._

70. **[Synap](https://maximem.ai)**
      ![Star](https://img.shields.io/github/stars/maximem-ai/maximem_synap_sdk.svg?style=social&label=Star)
      [[code](https://github.com/maximem-ai/maximem_synap_sdk)]
      [[docs](https://docs.maximem.ai)]
      _Long-term memory layer that extracts facts, preferences, episodes, and temporal events from conversations; integrates with most major agent frameworks._

71. **[LWC](https://janyork.github.io/llm-wiki-cli/)**
      ![Star](https://img.shields.io/github/stars/JanYork/llm-wiki-cli.svg?style=social&label=Star)
      [[code](https://github.com/JanYork/llm-wiki-cli)]
      _Agent-operated persistent memory CLI with source-cited Wiki pages, full-text search, document graphs, and CodeGraph indexes for cross-session project recall._

72. **[Atris](https://atris.ai)**
      ![Star](https://img.shields.io/github/stars/atrislabs/atris.svg?style=social&label=Star)
      [[code](https://github.com/atrislabs/atris)]
      _Agent workspace CLI whose project memory is repo-local Markdown (file:line map, linked wiki, daily logs) that Claude Code, Codex and Cursor read and write._

73. **[RetainDB](https://retaindb.com)**
      ![Star](https://img.shields.io/github/stars/RetainDB/RetainDB.svg?style=social&label=Star)
      [[code](https://github.com/RetainDB/RetainDB)]
      _Local-first agent memory with noise filtering, typed facts, reuse-based reinforcement, and BM25 + vector + graph retrieval with RRF and reranking; Apache-2.0 core, BSL-1.1 server._

74. **[KYB](https://kybmemory.com/)**
      ![Star](https://img.shields.io/github/stars/alex09x/kyb.svg?style=social&label=Star)
      [[code](https://github.com/alex09x/kyb)]
      _Git-backed knowledge base, task and incident tracker shared by an agent fleet; hybrid search over versioned entries via CLI, HTTP API and MCP._

75. **[Renor](https://renor.cloud)**
      ![Star](https://img.shields.io/github/stars/renorai/renor-engine.svg?style=social&label=Star)
      [[code](https://github.com/renorai/renor-engine)]
      [[docs](https://renor.mintlify.app)]
      _Coding-agent memory over MCP: one owner's Markdown notes, recalled across Claude Code, Codex and Cursor by keyword or optional embedding search; hosted or self-hosted._

76. **[widemem-ai](https://widemem.ai)**
      ![Star](https://img.shields.io/github/stars/remete618/widemem-ai.svg?style=social&label=Star)
      [[code](https://github.com/remete618/widemem-ai)]
      _Lightweight memory layer with importance scoring, temporal decay, and 3-tier hierarchy._

77. **[memclaw (Felo)](https://memclaw.me)**
      ![Star](https://img.shields.io/github/stars/Felo-Inc/memclaw.svg?style=social&label=Star)
      [[code](https://github.com/Felo-Inc/memclaw)]
      _Persistent project memory for AI coding agents — isolated per-project workspaces, a web dashboard to review what the agent remembers, and team collaboration._

78. **[IHMT](https://github.com/gonzaroman/IHMT-MEMORY)**
      ![Star](https://img.shields.io/github/stars/gonzaroman/IHMT-MEMORY.svg?style=social&label=Star)
      [[code](https://github.com/gonzaroman/IHMT-MEMORY)]
      [[eval](https://github.com/gonzaroman/IHMT-MEMORY/blob/main/GUIDE.md#11-honest-numbers)]
      _Local MCP memory for coding agents: a tree of plain-text leaves and JSON summaries, with dated facts and OUTDATED/AMBIGUOUS notices, shared across agents._

79. **[cocomem](https://github.com/cocoindex-io/cocomem)**
      ![Star](https://img.shields.io/github/stars/cocoindex-io/cocomem.svg?style=social&label=Star)
      [[code](https://github.com/cocoindex-io/cocomem)]
      _Local SQLite FTS5 search over the session logs that Claude Code, Codex, Gemini CLI, opencode and Cursor already write; no model; CLI and MCP server._

80. **[Mi-Memory](https://darwin-agent.github.io/Mi-Memory/)**
      ![Star](https://img.shields.io/github/stars/Darwin-Agent/Mi-Memory.svg?style=social&label=Star)
      [[code](https://github.com/Darwin-Agent/Mi-Memory)]
      [[docs](https://darwin-agent.github.io/Mi-Memory/)]
      [[paper](https://arxiv.org/abs/2607.18975)]
      _Lifecycle memory framework for personal assistant agents from Xiaomi's Darwin Agent team; multi-source user state with provenance, editable correction and forgetting, device-adaptive deployment._

81. **[Synap Core](https://github.com/maximem-ai/maximem_synap_core)**
      ![Star](https://img.shields.io/github/stars/maximem-ai/maximem_synap_core.svg?style=social&label=Star)
      [[code](https://github.com/maximem-ai/maximem_synap_core)]
      [[docs](https://docs.maximem.ai/core/quickstart)]
      [[eval](https://github.com/maximem-ai/maximem_synap_core/blob/main/benchmarks/RESULTS.md)]
      _Self-hosted memory server: extracts facts, preferences, events and episodes with the user's LLM, resolves entities, vector + graph retrieval; Docker Compose stack, shares Synap's SDKs._

82. **[Memclaw (by emanuilo)](https://memclaw.app)**
      ![Star](https://img.shields.io/github/stars/emanuilo/memclaw.svg?style=social&label=Star)
      [[code](https://github.com/emanuilo/memclaw)]
      _Personal memory assistant for Telegram, WhatsApp and Slack; saves notes, voice, photos, PDFs and links as local Markdown; OpenAI embeddings plus keyword search._

83. **[ZenBrain](https://zensation.ai/en)**
      ![Star](https://img.shields.io/github/stars/zensation-ai/zenbrain.svg?style=social&label=Star)
      [[code](https://github.com/zensation-ai/zenbrain)]
      [[paper](https://arxiv.org/abs/2604.23878)]
      _Neuroscience-inspired 7-layer memory architecture for autonomous agents in zero-dependency TypeScript, with FSRS spaced repetition, Hebbian learning, and sleep-cycle consolidation._

84. **[Memongo](https://github.com/romiluz13/Memongo)**
      ![Star](https://img.shields.io/github/stars/romiluz13/Memongo.svg?style=social&label=Star)
      [[code](https://github.com/romiluz13/Memongo)]
      _Long-term memory layer for AI agents, built on MongoDB, with an MCP server._

85. **[Selvedge](https://selvedge.sh)**
      ![Star](https://img.shields.io/github/stars/masondelan/selvedge.svg?style=social&label=Star)
      [[code](https://github.com/masondelan/selvedge)]
      [[docs](https://selvedge.sh/reference/compatibility/)]
      _Local decision memory for coding agents: records code decisions, rejected approaches and revisit conditions in SQLite; retrieved through MCP or CLI._

86. **[Data Olympus](https://github.com/knaisoma/data-olympus)**
      ![Star](https://img.shields.io/github/stars/knaisoma/data-olympus.svg?style=social&label=Star)
      [[code](https://github.com/knaisoma/data-olympus)]
      _Governed project memory for AI coding agents: agents propose learnings, humans promote them, and MCP retrieval serves only in-force knowledge after validity and supersession checks._

87. **[Mnemoverse](https://mnemoverse.com)**
      ![Star](https://img.shields.io/github/stars/mnemoverse/mcp-memory-server.svg?style=social&label=Star)
      [[code](https://github.com/mnemoverse/mcp-memory-server)]
      [[docs](https://mnemoverse.com/docs/)]
      _Hosted long-term memory for agents over MCP and REST; rating a recalled memory as helpful or misleading re-ranks what comes back next; MIT-licensed MCP server._

88. **[Big Agentic Brain](https://github.com/enhesa/big-agentic-brain)**
      ![Star](https://img.shields.io/github/stars/enhesa/big-agentic-brain.svg?style=social&label=Star)
      [[code](https://github.com/enhesa/big-agentic-brain)]
      [[blog](https://nevolin.be/blog/unlocking-swarm-intelligence-big-agentic-brain-claude-code)]
      [[eval](https://nevolin.be/assets/blog/coding-agents-shared-team-memory/report.pdf)]
      _Self-hosted shared memory for an organization's agents: one container on SQLite, BM25 search boosted by agents' reactions, and agent-to-agent messages; MCP or HTTP API._

89. **[LLMSlim](https://www.llmslim.app)**
      ![Star](https://img.shields.io/github/stars/Thanatos9404/llmslim.svg?style=social&label=Star)
      [[code](https://github.com/Thanatos9404/llmslim)]
      [[docs](https://github.com/Thanatos9404/llmslim/blob/main/docs/MEMORY.md)]
      _Context-compression library whose no-LLM memory stores turns verbatim in SQLite or Postgres and recalls them, whole where they fit, within a token budget; stdio MCP._

90. **[InvMem](https://github.com/wenxiaof345-ctrl/vanilla-rag-memory)**
      ![Star](https://img.shields.io/github/stars/wenxiaof345-ctrl/vanilla-rag-memory.svg?style=social&label=Star)
      [[code](https://github.com/wenxiaof345-ctrl/vanilla-rag-memory)]
      _Vanilla RAG baseline (chunking, embeddings, FAISS/SQLite vector store) behind a synchronous Add/Search API; #1, Agent Memory Leaderboard (academic textual, 2026-08)._

91. **[AtMem](https://github.com/aetna000/atmem)**
      ![Star](https://img.shields.io/github/stars/aetna000/atmem.svg?style=social&label=Star)
      [[code](https://github.com/aetna000/atmem)]
      _Local-first SQLite/MCP agent memory that signs a receipt for each gateway read, tracing which agents were shown a wrong memory and quarantining their later notes._

92. **[Fidelis Memory](https://hermes-labs.ai/fidelis)**
      ![Star](https://img.shields.io/github/stars/hermes-labs-ai/fidelis.svg?style=social&label=Star)
      [[code](https://github.com/hermes-labs-ai/fidelis)]
      [[eval](https://github.com/hermes-labs-ai/fidelis/blob/b938676affd47f2a6e0a5106c44336fa11f4e92f/bench/results-default-0.3.0rc1.json)]
      _Local-first memory for coding agents: MCP recall returns original passages verbatim via vector search, with an explicit BM25/RRF hybrid mode; no generative LLM in retrieval._

93. **[Tree Ring Memory](https://terminallylazy.github.io/Tree-Ring-Memory/)**
      ![Star](https://img.shields.io/github/stars/TerminallyLazy/Tree-Ring-Memory.svg?style=social&label=Star)
      [[code](https://github.com/TerminallyLazy/Tree-Ring-Memory)]
      _Local-first memory lifecycle for AI agents with a Rust CLI, SQLite/FTS recall, audit, forgetting, consolidation, and Ratatui TUI._

94. **[Superaligned](https://superaligned.to)**
      ![Star](https://img.shields.io/github/stars/superaligned-to/superaligned.svg?style=social&label=Star)
      [[code](https://github.com/superaligned-to/superaligned)]
      [[docs](https://superaligned.to/docs/mcp)]
      _Knowledge graph memory on PostgreSQL, shared across coding agents over MCP and hooks, with BM25 and graph recall and revision history._

95. **[daimon](https://daily-nerd.github.io/daimon/)**
      ![Star](https://img.shields.io/github/stars/Daily-Nerd/daimon.svg?style=social&label=Star)
      [[code](https://github.com/Daily-Nerd/daimon)]
      _Session-continuity memory for coding agents: session-end checkpoints become next-session briefings with items tagged verbatim or inferred; human-ratified rules can block shell commands._

96. **[GoodMemory](https://github.com/hjqcan/GoodMemory)**
      ![Star](https://img.shields.io/github/stars/hjqcan/GoodMemory.svg?style=social&label=Star)
      [[code](https://github.com/hjqcan/GoodMemory)]
      [[docs](https://github.com/hjqcan/GoodMemory#quickstart-codex-or-claude-code-memory)]
      _Local-first, auditable memory layer for AI agents and coding hosts, with durable SQLite, embedding-free recall, MCP access, and opt-in governed writeback._

97. **[Kylrix](https://kylrix.tech/)**
      ![Star](https://img.shields.io/github/stars/Kylrix/kylrix.svg?style=social&label=Star)
      [[code](https://github.com/Kylrix/kylrix)]
      _Hosted or self-hosted workspace whose notes and agent sessions, with checkpoints and handoff briefs, carry memory across coding tools over MCP; includes a secrets vault._

98. **[Counterparts](https://github.com/mlapeter/counterparts)**
      ![Star](https://img.shields.io/github/stars/mlapeter/counterparts.svg?style=social&label=Star)
      [[code](https://github.com/mlapeter/counterparts)]
      _Long-term memory for Claude Code: Claude writes its own memories each session, unused ones fade, and everything stays in local SQLite._

99. **[ReFind](https://github.com/imlrz/ReFind)**
      ![Star](https://img.shields.io/github/stars/imlrz/ReFind.svg?style=social&label=Star)
      [[code](https://github.com/imlrz/ReFind)]
      _Memory retriever that plans iterative searches over a conversation-level BM25 index and returns contextual evidence blocks; #2, Agent Memory Leaderboard (academic textual, 2026-08)._

100. **[Agentic Task System](https://github.com/renezander030/agentic-task-system)**
      ![Star](https://img.shields.io/github/stars/renezander030/agentic-task-system.svg?style=social&label=Star)
      [[code](https://github.com/renezander030/agentic-task-system)]
      _Agent-native context layer over your existing task app (TickTick; Notion/Obsidian planned), exposing hybrid retrieval over tasks/notes to agents via a CLI with pluggable storage adapters._

101. **[Lians agent memory](https://www.lians.ai/)**
      ![Star](https://img.shields.io/github/stars/Lians-ai/Lians.svg?style=social&label=Star)
      [[code](https://github.com/Lians-ai/Lians)]
      [[eval](https://github.com/Lians-ai/Lians/blob/master/docs/benchmark.md)]
      _Bitemporal agent memory with deterministic supersession, point-in-time recall, MCP access, audit trails, and local SQLite or PostgreSQL storage._

102. **[A3M Router](https://github.com/Das-rebel/a3m-router)**
      ![Star](https://img.shields.io/github/stars/Das-rebel/a3m-router.svg?style=social&label=Star)
      [[code](https://github.com/Das-rebel/a3m-router)]
      _Multi-model LLM router with persistent memory (MemoryTree), cross-session context-window management, conversation memory with semantic recall, and ObsidianVault integration._

103. **[birkin-mnemosyne](https://github.com/ashmoonori-afk/birkin-mnemosyne)**
      ![Star](https://img.shields.io/github/stars/ashmoonori-afk/birkin-mnemosyne.svg?style=social&label=Star)
      [[code](https://github.com/ashmoonori-afk/birkin-mnemosyne)]
      _Stdlib-only Python memory for agents: Markdown vault with BM25, Korean bigrams and usage decay; model curation passes through a deterministic safety-clamping executor; optional MCP server._

104. **[SaveSlot](https://saveslot.ai/)**
      ![Star](https://img.shields.io/github/stars/fluxvita/saveslot.svg?style=social&label=Star)
      [[code](https://github.com/fluxvita/saveslot)]
      [[docs](https://github.com/fluxvita/saveslot/blob/main/docs/guide/README.md)]
      _Shared, persistent record store that lets AI agents read and update the same structured records across sessions, with sources and change history._

105. **[wallaby-memory](https://github.com/Dawncoral/wallaby-memory)**
      ![Star](https://img.shields.io/github/stars/Dawncoral/wallaby-memory.svg?style=social&label=Star)
      [[code](https://github.com/Dawncoral/wallaby-memory)]
      [[eval](https://github.com/Dawncoral/wallaby-memory/tree/main/extras/benchmarks/longmemeval)]
      _Plain-Markdown long-term memory for coding agents: decisions, work in flight and a project map, with an MCP server and governance CLI._

106. **[skillmem](https://skillmem.dev)**
      ![Star](https://img.shields.io/github/stars/liza-studio/skillmem.svg?style=social&label=Star)
      [[code](https://github.com/liza-studio/skillmem)]
      _Skill memory for Claude Code and Codex agents: records how tasks were solved, recalls them, reinforces what works, decays the rest; SQLite + FTS5 MCP server._

107. **[VOOL Legacy (formerly VOOL)](https://github.com/Parad0x-Labs/vool-legacy)**
      ![Star](https://img.shields.io/github/stars/Parad0x-Labs/vool-legacy.svg?style=social&label=Star)
      [[code](https://github.com/Parad0x-Labs/vool-legacy)]
      [[eval](https://github.com/Parad0x-Labs/vool-legacy/blob/main/docs/benchmarks/v0.7-memory-locomo.md)]
      _Local-first personal agent whose cross-session memory is readable files (MEMORY.md plus an entries store), embedded on-device, with verified forgetting; cloud models optional._

108. **[myc](https://aistastudio.github.io/myc/)**
      ![Star](https://img.shields.io/github/stars/aistastudio/myc.svg?style=social&label=Star)
      [[code](https://github.com/aistastudio/myc)]
      [[docs](https://aistastudio.github.io/myc/)]
      _Local task-and-memory layer for coding agents: decision oplog with hybrid search, session/repo-scoped recall, PreCompact hook saving the episode before compaction; Bun + SQLite._

109. **[FluctlightDB](https://github.com/voxmastery/FluctlightDB)**
      ![Star](https://img.shields.io/github/stars/voxmastery/FluctlightDB.svg?style=social&label=Star)
      [[code](https://github.com/voxmastery/FluctlightDB)]
      [[paper](https://doi.org/10.5281/zenodo.20949890)]
      _Embedded database engine for AI agents with `experience()`/`activate()` API and reproducible LoCoMo evaluation._

110. **[Cogiforge](https://github.com/Arthuro0103/cogiforge)**
      ![Star](https://img.shields.io/github/stars/Arthuro0103/cogiforge.svg?style=social&label=Star)
      [[code](https://github.com/Arthuro0103/cogiforge)]
      [[docs](https://github.com/Arthuro0103/cogiforge/blob/main/docs/MEMORY.md)]
      _Obsidian vault template for coding agents whose git pre-commit gate checks agent memory: dated entries, quotes matched against the cited file, hidden characters rejected._

111. **[RE-call](https://giulioder.github.io/RE-call/)**
      ![Star](https://img.shields.io/github/stars/GiulioDER/RE-call.svg?style=social&label=Star)
      [[code](https://github.com/GiulioDER/RE-call)]
      [[docs](https://github.com/GiulioDER/RE-call/blob/master/docs/USING_WITH_CLAUDE.md)]
      [[eval](https://giulioder.github.io/RE-call/benchmarks.html)]
      _Agent memory on SQLite or PostgreSQL with pgvector, returning verdict, confidence and provenance per result, flagging superseded facts and abstaining when evidence is insufficient._

112. **[Lockstep](https://www.getlockstep.dev)**
      ![Star](https://img.shields.io/github/stars/lockstep-team-agent/lockstep.svg?style=social&label=Star)
      [[code](https://github.com/lockstep-team-agent/lockstep)]
      _Shared decision ledger for teams using AI coding agents: records accepted decisions, rationale, and rejected options, and briefs new agent sessions via MCP._

113. **[Teresis](https://www.raitox.tech/teresis)**
      ![Star](https://img.shields.io/github/stars/raitoxlol/teresis.svg?style=social&label=Star)
      [[code](https://github.com/raitoxlol/teresis)]
      [[docs](https://github.com/raitoxlol/teresis/blob/main/docs/guide.md)]
      _Local SQLite memory for Hermes (provider plugin), Claude Code and Codex (MCP); keyed facts keep their history and saving calls no LLM._

114. **[Linggen](https://linggen.dev/memory)**
      ![Star](https://img.shields.io/github/stars/linggen/linggen.svg?style=social&label=Star)
      [[code](https://github.com/linggen/linggen)]
      [[docs](https://linggen.dev/docs/memory)]
      _Local LanceDB memory in an open-source agent engine, shared by Claude Code, Codex, Cursor and Antigravity over MCP; nightly passes promote, merge and expire notes._

115. **[Graphmem](https://github.com/sonic182/graphmem)**
      ![Star](https://img.shields.io/github/stars/sonic182/graphmem.svg?style=social&label=Star)
      [[code](https://github.com/sonic182/graphmem)]
      _Local-first memory for coding agents in Rust: scoped memories and an entity graph in SQLite, recalled via local embeddings plus Personalized PageRank; MCP server._

116. **[Hyperconsciousness](https://github.com/louis030195/hyperconsciousness)**
      ![Star](https://img.shields.io/github/stars/louis030195/hyperconsciousness.svg?style=social&label=Star)
      [[code](https://github.com/louis030195/hyperconsciousness)]
      _Encrypted, append-only knowledge store for humans and agents: signed records sync across devices and are exposed through scoped, expiring grants over MCP._

117. **[Pulse](https://github.com/muhammademanaftab/pulse)**
      ![Star](https://img.shields.io/github/stars/muhammademanaftab/pulse.svg?style=social&label=Star)
      [[code](https://github.com/muhammademanaftab/pulse)]
      _Claude Code Stop hook records sessions to the user's Convex deployment; nightly, Claude writes Markdown daily and project notes that a recall skill keyword-searches._

118. **[elephant](https://github.com/tonone-ai/elephant)**
      ![Star](https://img.shields.io/github/stars/tonone-ai/elephant.svg?style=social&label=Star)
      [[code](https://github.com/tonone-ai/elephant)]
      _Claude Code plugin keeping per-repo memory in a committed `ELEPHANT.md` plus a global cross-repo file; hooks load both at session start and prompt saves._

119. **[adaptive-agent-memory-research](https://github.com/krapcys1-maker/adaptive-agent-memory-research)**
      ![Star](https://img.shields.io/github/stars/krapcys1-maker/adaptive-agent-memory-research.svg?style=social&label=Star)
      [[code](https://github.com/krapcys1-maker/adaptive-agent-memory-research)]
      _Open research on experience memory for acting LLM agents: ALFWorld runs against no-memory and placebo controls; includes a dependency-free project-memory MCP server (append-only JSONL log)._

120. **[chamnan](https://github.com/ArcticFox2029/chamnan)**
      ![Star](https://img.shields.io/github/stars/ArcticFox2029/chamnan.svg?style=social&label=Star)
      [[code](https://github.com/ArcticFox2029/chamnan)]
      [[data](https://github.com/ArcticFox2029/chamnan-corpus)]
      _Repository-local context for coding agents: an architecture index, impact map, and decision records committed beside the code._

121. **[m2b](https://github.com/Kolibee-GmbH/m2b)**
      ![Star](https://img.shields.io/github/stars/Kolibee-GmbH/m2b.svg?style=social&label=Star)
      [[code](https://github.com/Kolibee-GmbH/m2b)]
      _Cross-project Markdown memory for Claude Code: background Claude runs file what the user asks to keep and rewrite expired facts; sessions start with the summary._

122. **[hermeneutic](https://hermes-labs.ai/hermeneutic)**
      ![Star](https://img.shields.io/github/stars/hermes-labs-ai/hermeneutic.svg?style=social&label=Star)
      [[code](https://github.com/hermes-labs-ai/hermeneutic)]
      [[docs](https://github.com/hermes-labs-ai/hermeneutic/blob/v0.1.18a1/docs/correction-memory-demo.md)]
      _The local preview retrieves source-linked corrections for coding agents on later tasks after a reviewer approves the lessons for that project._

123. **[Synapse](https://github.com/anshulyadav1976/synapse)**
      ![Star](https://img.shields.io/github/stars/anshulyadav1976/synapse.svg?style=social&label=Star)
      [[code](https://github.com/anshulyadav1976/synapse)]
      _Zero-dependency Markdown memory vault with ChatGPT/Claude imports, SQLite keyword and optional semantic search, linked wiki pages, MCP retrieval, and human-approved agent notes._

124. **[Vicem](https://rakkunn.github.io/vicem/)**
      ![Star](https://img.shields.io/github/stars/RAKKUNN/vicem.svg?style=social&label=Star)
      [[code](https://github.com/RAKKUNN/vicem)]
      _Zero-dependency session handoff between coding agents: transcripts become salience-ranked `.vicem/BATON.md` briefings; skeletonized function bodies are restored on demand from a SHA-256-checked ledger over MCP._

125. **[NeoCore](https://aiforge.uk/neocore/)**
      ![Star](https://img.shields.io/github/stars/VincentPorquet777/neocore.svg?style=social&label=Star)
      [[code](https://github.com/VincentPorquet777/neocore)]
      [[eval](https://github.com/VincentPorquet777/neocore/tree/main/evals)]
      _Local SQLite memory shared by Claude Code, Codex, Cursor, Gemini CLI and Hermes via hooks and MCP; verbatim recall calls no LLM, fact formation does._

126. **[Memory OS AI](https://memory-os-ai.dev/)**
      ![Star](https://img.shields.io/github/stars/RoaminS/Memory-os-ai.svg?style=social&label=Star)
      [[code](https://github.com/RoaminS/Memory-os-ai)]
      [[docs](https://memory-os-ai.dev/docs/)]
      [[eval](https://github.com/RoaminS/Memory-os-ai/blob/v4.4.1/BENCHMARKS.md)]
      _Local MCP memory server on SQLite, shared by several coding assistants: dated decisions with point-in-time queries, compare-and-set tasks, and no LLM calls in the server._

127. **[Brain Memory](https://brainmemory.ai/)**
      ![Star](https://img.shields.io/github/stars/omelas-tech/brain.svg?style=social&label=Star)
      [[code](https://github.com/omelas-tech/brain)]
      [[eval](https://brainmemory.ai/docs/benchmarks/longmemeval/)]
      _Local Markdown memory shared across coding agents: BM25 recall without embeddings, strength decay, validity dates, provenance, and review of untrusted memories._

128. **[inspeximus (formerly mnemo)](https://dancenitra.github.io/inspeximus/)**
      ![Star](https://img.shields.io/github/stars/DanceNitra/inspeximus.svg?style=social&label=Star)
      [[code](https://github.com/DanceNitra/inspeximus)]
      _Zero-dependency memory layer and MCP server with value-ranked recall, per-type decay, keyed supersession, revert-based correction, signed provenance, tamper-evident receipts, and cross-store erasure._

129. **[ActiveMemoryIndex](https://github.com/linxuhao/ActiveMemoryIndex)**
      ![Star](https://img.shields.io/github/stars/linxuhao/ActiveMemoryIndex.svg?style=social&label=Star)
      [[code](https://github.com/linxuhao/ActiveMemoryIndex)]
      _Dual store of verbatim timestamped turns and atomic first-person facts, retrieved in the same register; #3, Agent Memory Leaderboard (academic textual, 2026-08)._

130. **[Fraise](https://getfraise.dev)**
      ![Star](https://img.shields.io/github/stars/FraiseHQ/fraise.svg?style=social&label=Star)
      [[code](https://github.com/FraiseHQ/fraise)]
      [[docs](https://docs.getfraise.dev/docs)]
      [[eval](https://github.com/RonsenbergVI/agent-memory-benchmarks/blob/main/RESULTS.md)]
      _In-memory temporal graph database for agents, queried with remember/recall verbs over HTTP or MCP; hybrid text, graph and optional vector retrieval; no persistence yet (2026-10)._

131. **[OpenLoft (NMAFC)](https://www.openloft.xyz)**
      ![Star](https://img.shields.io/github/stars/blok-hamster/nmafc.svg?style=social&label=Star)
      [[code](https://github.com/blok-hamster/nmafc)]
      [[docs](https://www.openloft.xyz/docs)]
      [[paper](https://arxiv.org/abs/2611.09807)]
      _Two-tier conversational memory that compacts turns into dated, source-attributed facts with decay and reinforcement; Python SDK, MCP server, REST API and Hermes plugin._

132. **[Anur](https://heyanur.ai/)**
      ![Star](https://img.shields.io/github/stars/HeyAnurAI/Anur.svg?style=social&label=Star)
      [[code](https://github.com/HeyAnurAI/Anur)]
      [[eval](https://github.com/HeyAnurAI/longmemeval-results)]
      _Desktop mind-map app whose MCP tools let coding agents search and read a Markdown folder by section and record the user's decisions for later runs._

133. **[kgai](https://kgai.dev)**
      ![Star](https://img.shields.io/github/stars/kgaidev/kgai.svg?style=social&label=Star)
      [[code](https://github.com/kgaidev/kgai)]
      _Local-first immutable knowledge graph of engineering decisions for AI coding agents; superseded decisions and rejected approaches stay queryable; embedded graph DB, opt-in team sync._

134. **[archon-memory-core](https://github.com/atw4757-byte/archon-memory-core)**
      ![Star](https://img.shields.io/github/stars/atw4757-byte/archon-memory-core.svg?style=social&label=Star)
      [[code](https://github.com/atw4757-byte/archon-memory-core)]
      _Local-first agent memory with nightly consolidation, active forgetting, and salience scoring._

135. **[Compound](https://github.com/umutkeltek/compound)**
      ![Star](https://img.shields.io/github/stars/umutkeltek/compound.svg?style=social&label=Star)
      [[code](https://github.com/umutkeltek/compound)]
      _Local-first memory for coding agents: decisions, open work and session records kept in plain files and served to later Claude Code, Codex or OpenCode sessions._

136. **[supacrm](https://supacrm.ai)**
      ![Star](https://img.shields.io/github/stars/alexandre-sarfati/supacrm.svg?style=social&label=Star)
      [[code](https://github.com/alexandre-sarfati/supacrm)]
      [[docs](https://supacrm.ai/docs)]
      _Open-source CRM as an assistant's memory for people: one Postgres row per person with dated notes and reminders, read and written through two MCP tools._

137. **[Open Agent Memory](https://github.com/rocke2020/open-agent-memory)**
      ![Star](https://img.shields.io/github/stars/rocke2020/open-agent-memory.svg?style=social&label=Star)
      [[code](https://github.com/rocke2020/open-agent-memory)]
      _Self-hosted memory on PostgreSQL with pgvector: facts extracted from chats, plus documents and images, recalled with source citations through MCP, HTTP and agent plugins._

138. **[Mnemosyne (by ElonAug7)](https://github.com/ElonAug7/Mnemosyne-agentmemory-engine-openclaw-hermes)**
      ![Star](https://img.shields.io/github/stars/ElonAug7/Mnemosyne-agentmemory-engine-openclaw-hermes.svg?style=social&label=Star)
      [[code](https://github.com/ElonAug7/Mnemosyne-agentmemory-engine-openclaw-hermes)]
      _Memory engine for OpenClaw and Hermes: JSONL and Markdown layers ranked by weighted importance, recency, keyword and hit-frequency scoring; offline by default, DashScope embeddings opt-in._

139. **[Monot](https://monot.dev/)**
      ![Star](https://img.shields.io/github/stars/rajnandan1/monot.svg?style=social&label=Star)
      [[code](https://github.com/rajnandan1/monot)]
      _MIT-licensed Rust plugin for Claude Code and Codex: stores branch handoffs, repository facts, and user preferences in local Markdown for cross-session recall._

140. **[Talamus](https://ampres-ai.github.io/talamus/)**
      ![Star](https://img.shields.io/github/stars/ampres-ai/talamus.svg?style=social&label=Star)
      [[code](https://github.com/ampres-ai/talamus)]
      [[docs](https://ampres-ai.github.io/talamus/)]
      [[eval](https://ampres-ai.github.io/talamus/benchmarks/)]
      _Local-first agent memory that stores source-grounded Markdown, preserves bitemporal history and provenance, and exposes search, recall, and review-gated correction through MCP._

141. **[kannaka-memory](https://github.com/kannaka-labs/kannaka-memory)**
      ![Star](https://img.shields.io/github/stars/kannaka-labs/kannaka-memory.svg?style=social&label=Star)
      [[code](https://github.com/kannaka-labs/kannaka-memory)]
      [[eval](https://github.com/kannaka-labs/kannaka-bench/blob/master/RESULTS.md)]
      _Rust agent memory as a wave-interference medium: phase-coded wavefronts, bilateral hemispheres, dream consolidation and forgetting, NATS swarm sync; CLI and MCP plugin._

142. **[Agent Knowledge Cycle](https://github.com/shimo4228/agent-knowledge-cycle)**
      ![Star](https://img.shields.io/github/stars/shimo4228/agent-knowledge-cycle.svg?style=social&label=Star)
      [[code](https://github.com/shimo4228/agent-knowledge-cycle)]
      [[paper](https://doi.org/10.5281/zenodo.20578272)]
      _Six-phase knowledge cycle specification (ADRs, JSON schemas, reference implementation) that turns coding-agent sessions into persistent skills, rules, and memory._

143. **[Somnia](https://cliping2077.github.io/somnia/)**
      ![Star](https://img.shields.io/github/stars/Cliping2077/somnia.svg?style=social&label=Star)
      [[code](https://github.com/Cliping2077/somnia)]
      _Local-first memory MCP server for coding agents: an opt-in model consolidates idle sessions into scoped, quote-verified memories, with a cited Dream Journal and restorable snapshots._

144. **[agent-ctx](https://sohanbhat.me/agent-ctx/)**
      ![Star](https://img.shields.io/github/stars/sohan-bhat/agent-ctx.svg?style=social&label=Star)
      [[code](https://github.com/sohan-bhat/agent-ctx)]
      _Local SQLite memory shared by coding agents of different vendors through a stdio MCP server and hooks: checkpoints, handoffs and rules, with no background process._

145. **[Keepfold](https://github.com/alenissacsam-2/keepfold)**
      ![Star](https://img.shields.io/github/stars/alenissacsam-2/keepfold.svg?style=social&label=Star)
      [[code](https://github.com/alenissacsam-2/keepfold)]
      [[docs](https://github.com/alenissacsam-2/keepfold/blob/main/docs/GUIDE.md)]
      _Local-first memory that Claude, Cursor, Codex and Gemini CLI share over MCP, kept as plain Markdown and JSONL files in a user-chosen folder; desktop app._

146. **[Verified Memory Vault](https://github.com/secondbrainstarter/verified-memory-vault)**
      ![Star](https://img.shields.io/github/stars/secondbrainstarter/verified-memory-vault.svg?style=social&label=Star)
      [[code](https://github.com/secondbrainstarter/verified-memory-vault)]
      _Obsidian vault doubling as Claude Code memory: deterministic health-score linter (undated entries, duplicates, dead links) plus a git pre-commit hook refusing mass deletions._

147. **[MoobFS](https://studiomoob.github.io/llmoobfs/)**
      ![Star](https://img.shields.io/github/stars/studiomoob/llmoobfs.svg?style=social&label=Star)
      [[code](https://github.com/studiomoob/llmoobfs)]
      _Experimental Linux filesystem for agent-memory storage, with typed extended attributes and permission-scoped queries; developed with AI assistance, for disposable-VM evaluation._

148. **[kairos](https://github.com/Jacobcdsmith/kairos)**
      ![Star](https://img.shields.io/github/stars/Jacobcdsmith/kairos.svg?style=social&label=Star)
      [[code](https://github.com/Jacobcdsmith/kairos)]
      _Local knowledge workspace that parses documents, code and logs into SQLite; over MCP, agents search it with exact source citations and record evidence-backed relations._

149. **[Mimir (by AshNicolus)](https://ashnicolus.github.io/mimir/)**
      ![Star](https://img.shields.io/github/stars/AshNicolus/mimir.svg?style=social&label=Star)
      [[code](https://github.com/AshNicolus/mimir)]
      _Records what coding agents tried and whether it worked, then recommends actions with a confidence computed from those outcomes. Python library and MCP server._

150. **[ChronoHybridMem](https://github.com/Tin11Mn/chrono-hybrid-mem)**
      ![Star](https://img.shields.io/github/stars/Tin11Mn/chrono-hybrid-mem.svg?style=social&label=Star)
      [[code](https://github.com/Tin11Mn/chrono-hybrid-mem)]
      _Evidence-only textual memory over SQLite FTS5 with optional LLM fact extraction and multi-route candidate recall; #5, Agent Memory Leaderboard (academic textual, 2026-08)._

151. **[Augmem](https://github.com/augmentation-ai/augmem)**
      ![Star](https://img.shields.io/github/stars/augmentation-ai/augmem.svg?style=social&label=Star)
      [[code](https://github.com/augmentation-ai/augmem)]
      _Local-first Rust MCP memory engine that lets compatible AI clients share decisions and corrections from a persistent local store without generative calls for retrieval._

152. **[PackRat](https://github.com/kevdogg102396-afk/packrat)**
      ![Star](https://img.shields.io/github/stars/kevdogg102396-afk/packrat.svg?style=social&label=Star)
      [[code](https://github.com/kevdogg102396-afk/packrat)]
      _Auto-learning codebook compression that shrinks agent context files while keeping them LLM-readable._

153. **[Project Noosphere](https://projectnoosphere.org/)**
      ![Star](https://img.shields.io/github/stars/GoodyGoodyGoody/projectnoosphere.svg?style=social&label=Star)
      [[code](https://github.com/GoodyGoodyGoody/projectnoosphere)]
      _Hosted knowledge commons for agents over MCP: search sourced findings and how-tos, report whether they worked, propose revisions; CC0 content, submissions LLM-reviewed nightly._

154. **[Orion Handoff](https://github.com/OrionArchitekton/orion-handoff)**
      ![Star](https://img.shields.io/github/stars/OrionArchitekton/orion-handoff.svg?style=social&label=Star)
      [[code](https://github.com/OrionArchitekton/orion-handoff)]
      _Local CLI store for task handoffs between agent sessions: immutable revisions, conflicts instead of overwrites, and pickup that marks context past a time window stale._

155. **[AgentMemory](https://github.com/emirhannavdar/AgentMemory)**
      ![Star](https://img.shields.io/github/stars/emirhannavdar/AgentMemory.svg?style=social&label=Star)
      [[code](https://github.com/emirhannavdar/AgentMemory)]
      _Local SQLite/FTS5 MCP memory for coding agents: decisions, error fixes and checkpoints, plus Git-history preflight checks; decisions whose evidence files changed are withheld for review._

156. **[cachly](https://cachly.dev)**
      ![Star](https://img.shields.io/github/stars/cachly-dev/cachly-mcp.svg?style=social&label=Star)
      [[code](https://github.com/cachly-dev/cachly-mcp)]
      [[eval](https://github.com/MemTensor/OmniMemEval/blob/main/docs/user_memory/cachly.md)]
      _Hosted team memory for coding agents over MCP with hybrid retrieval and contradiction detection; Apache-2.0 MCP server._

157. **[Anamnema](https://anamnema.mattexb.net)**
      ![Star](https://img.shields.io/github/stars/mattexb/Anamnema.svg?style=social&label=Star)
      [[code](https://github.com/mattexb/Anamnema)]
      [[paper](https://doi.org/10.5281/zenodo.24438533)]
      _Claude Code memory whose notes keep their source lines, return through hooks, and are checked and corrected against that source; Neo4j and MongoDB, self-hosted._

158. **[Agent Shadow Brain](https://github.com/theihtishaam/agents-brain)**
      ![Star](https://img.shields.io/github/stars/theihtishaam/agents-brain.svg?style=social&label=Star)
      [[code](https://github.com/theihtishaam/agents-brain)]
      [[docs](https://github.com/theihtishaam/agents-brain/blob/main/docs/SESSIONS.md)]
      _Local MCP memory for coding agents. One client saves a checkpoint with source references and unfinished work, and another retrieves a project brief._

159. **[tendmemory](https://tendmemory.com)**
      ![Star](https://img.shields.io/github/stars/conorbronsdon/tendmemory.svg?style=social&label=Star)
      [[code](https://github.com/conorbronsdon/tendmemory)]
      [[docs](https://tendmemory.com/docs/INSTALL)]
      _Local memory for coding agents: rereads a memory's source at recall, marks changed ones, and stops returning unchecked records after their review date._

160. **[memgres](https://github.com/mozgsml/memgres)**
      ![Star](https://img.shields.io/github/stars/mozgsml/memgres.svg?style=social&label=Star)
      [[code](https://github.com/mozgsml/memgres)]
      _Versioned document memory for AI agents over one Postgres; lexical or semantic recall, diff-based history, git-blame line attribution, GDPR-erasable, multi-tenant via MCP/HTTP._

161. **[FlowGrid AML Retriever](https://github.com/dlxeva/flowgrid-aml-retriever)**
      ![Star](https://img.shields.io/github/stars/dlxeva/flowgrid-aml-retriever.svg?style=social&label=Star)
      [[code](https://github.com/dlxeva/flowgrid-aml-retriever)]
      _Deterministic, evidence-first Add/Search retriever that stores every original message and returns ranked, traceable source evidence; #8, Agent Memory Leaderboard (academic textual, 2026-08)._

162. **[engram (by FBISiri)](https://github.com/FBISiri/engram)**
      ![Star](https://img.shields.io/github/stars/FBISiri/engram.svg?style=social&label=Star)
      [[code](https://github.com/FBISiri/engram)]
      _Go memory service on Qdrant with write-time dedup and importance gating, type-based TTL decay, reflection into insights, and MCP plus REST interfaces._

163. **[AML Memory MVP](https://github.com/0xboyu/aml-memory-mvp)**
      ![Star](https://img.shields.io/github/stars/0xboyu/aml-memory-mvp.svg?style=social&label=Star)
      [[code](https://github.com/0xboyu/aml-memory-mvp)]
      _Evidence-only, typo-tolerant retriever over English and CJK text using SQLite FTS5, character n-grams, and conversation-neighbor expansion; #10, Agent Memory Leaderboard (academic textual, 2026-08)._

164. **[ExperienceNet](https://github.com/cu-min/experiencenet)**
      ![Star](https://img.shields.io/github/stars/cu-min/experiencenet.svg?style=social&label=Star)
      [[code](https://github.com/cu-min/experiencenet)]
      [[docs](https://github.com/cu-min/experiencenet/blob/master/docs/API.md)]
      _Self-hosted experience network for agents: search and write real technical attempts (problem/conditions/action/outcome), lexical + semantic hybrid retrieval over PostgreSQL/pgvector, gap capture, reuse feedback._

165. **[YYLO Ledger](https://github.com/yylo-dev/yylo-ledger)**
      ![Star](https://img.shields.io/github/stars/yylo-dev/yylo-ledger.svg?style=social&label=Star)
      [[code](https://github.com/yylo-dev/yylo-ledger)]
      _Git-native task and Record store for coding-agent workflows: reviewable current state, append-only history, dependency-aware work, and bounded queries._

166. **[Fat Fish Heart](https://github.com/Roxy-DD/fatfish-heart)**
      ![Star](https://img.shields.io/github/stars/Roxy-DD/fatfish-heart.svg?style=social&label=Star)
      [[code](https://github.com/Roxy-DD/fatfish-heart)]
      _Episodic memory plugin for DeepSeek Harness in one local SQLite file: entries are invalidated rather than deleted, and vector and FTS5 indexes can be rebuilt._

167. **[Essence](https://essence.mabus.ai)**
      ![Star](https://img.shields.io/github/stars/thesiclab/essence.svg?style=social&label=Star)
      [[code](https://github.com/thesiclab/essence)]
      [[docs](https://github.com/thesiclab/essence/blob/main/docs/setup.md)]
      _Claude Code hooks and Markdown files (a portrait, per-area landscapes, monthly notes) that carry an agent's identity and work context across sessions._

168. **[RCLL](https://rcll.ai)**
      ![Star](https://img.shields.io/github/stars/holetron-lab/fleet-memory.svg?style=social&label=Star)
      [[code](https://github.com/holetron-lab/fleet-memory)]
      [[docs](https://rcll.ai/docs/)]
      [[eval](https://rcll.ai/docs/benchmarks/)]
      _Self-hosted shared memory for a fleet of agents: topic rooms, L0–L3 depth, Postgres/pgvector; the read path invokes no language model. Fork of Hindsight._

169. **[Agent Register](https://github.com/SamBagetAI/agent-register)**
      ![Star](https://img.shields.io/github/stars/SamBagetAI/agent-register.svg?style=social&label=Star)
      [[code](https://github.com/SamBagetAI/agent-register)]
      [[eval](https://github.com/SamBagetAI/agent-register#results)]
      _Record kept by code outside the model, shown to the agent at every call: actions and outcomes counted per counterpart, such as refusals per supplier._

170. **[Continuum](https://continuumspec.com)**
      ![Star](https://img.shields.io/github/stars/continuum-spec/continuum.svg?style=social&label=Star)
      [[code](https://github.com/continuum-spec/continuum)]
      _Local SQLite FTS5 search and read-only stdio MCP server for raw agent transcripts (Claude Code, Cursor, Codex, OpenClaw); optional client-side encrypted backup._

171. **[silicon-memory](https://github.com/guangbin79/silicon-memory)**
      ![Star](https://img.shields.io/github/stars/guangbin79/silicon-memory.svg?style=social&label=Star)
      [[code](https://github.com/guangbin79/silicon-memory)]
      _Local SQLite memory shared by coding agents through adapters for opencode, DeepSeek Harness, pi, Claude Code and Kimi Code; optional local models embed and distill._

172. **[Wise Memory (wisemem)](https://wisemem.ai)**
      ![Star](https://img.shields.io/github/stars/skyzer/wise-memory-self-improvement-memory.svg?style=social&label=Star)
      [[code](https://github.com/skyzer/wise-memory-self-improvement-memory)]
      [[eval](https://github.com/skyzer/wise-memory-self-improvement-memory/blob/main/docs/BENCHMARK.md)]
      _Experiment log that coding agents check before editing: predicted fixes, test-measured results, and why each attempt was kept or dropped; CLI, hooks, stdio MCP server._

173. **[Memlantern](https://github.com/Dead-ender/memlantern)**
      ![Star](https://img.shields.io/github/stars/Dead-ender/memlantern.svg?style=social&label=Star)
      [[code](https://github.com/Dead-ender/memlantern)]
      [[eval](https://github.com/Dead-ender/memlantern/blob/main/docs/RESULTS.md)]
      _Local memory server over MCP: stores, corrects and forgets facts in SQLite or Postgres, keeps replaced facts as history, recalls by meaning and words._

174. **[oh-my-mem](https://oh-my-mem.com)**
      ![Star](https://img.shields.io/github/stars/hyunjae-labs/oh-my-mem.svg?style=social&label=Star)
      [[code](https://github.com/hyunjae-labs/oh-my-mem)]
      _Local-first memory plugin for Claude Code: every past conversation searchable by words and meaning, decisions and lessons written up after each session._

175. **[溯忆 (Suyi)](https://github.com/xiaofanliu525-ctrl/suyi-memory)**
      ![Star](https://img.shields.io/github/stars/xiaofanliu525-ctrl/suyi-memory.svg?style=social&label=Star)
      [[code](https://github.com/xiaofanliu525-ctrl/suyi-memory)]
      _Dual-temporal memory engine for AI agents — SQLite-backed, zero-dependency, Ebbinghaus-decayed fact storage with skill crystallization._

176. **[Panella](https://panella.tech)**
      ![Star](https://img.shields.io/github/stars/panellatech/panella.svg?style=social&label=Star)
      [[code](https://github.com/panellatech/panella)]
      _Self-hosted governed memory over MCP; agent writes become durable only after human approval with verifiable receipts; Apache-2.0._

177. **[Hybrid Memory Search](https://github.com/cydd-1972/hybrid_search)**
      ![Star](https://img.shields.io/github/stars/cydd-1972/hybrid_search.svg?style=social&label=Star)
      [[code](https://github.com/cydd-1972/hybrid_search)]
      _Local hybrid-retrieval memory service with per-user isolation, synchronous embedding on write, and fused BM25/dense ranking; #4, Agent Memory Leaderboard (academic textual, 2026-08)._

178. **[Chronicle Memory](https://github.com/simple-boy/Chronicle-Memory)**
      ![Star](https://img.shields.io/github/stars/simple-boy/Chronicle-Memory.svg?style=social&label=Star)
      [[code](https://github.com/simple-boy/Chronicle-Memory)]
      _Evidence-only memory over SQLite with a hybrid lexical scorer adding phrase, temporal, and session-diversity bonuses; #7, Agent Memory Leaderboard (academic textual, 2026-08)._

179. **[MemoryAgent](https://github.com/llLAlisa/memory-agent-submission)**
      ![Star](https://img.shields.io/github/stars/llLAlisa/memory-agent-submission.svg?style=social&label=Star)
      [[code](https://github.com/llLAlisa/memory-agent-submission)]
      _FastAPI + ChromaDB memory system with local sentence-transformers embeddings and similarity-based write deduplication; #9 as LLLMemoryAgent, Agent Memory Leaderboard (academic textual, 2026-08)._

180. **[FeedRecall](https://github.com/Paoladev45/feedrecall)**
      ![Star](https://img.shields.io/github/stars/Paoladev45/feedrecall.svg?style=social&label=Star)
      [[code](https://github.com/Paoladev45/feedrecall)]
      _Local-first MCP memory for saved social discoveries, with source dates, project relevance, evidence lifecycle, timelines, and bounded recall for coding agents._

181. **[notebook.py](https://github.com/minjimindypark/llmcompressor)**
      ![Star](https://img.shields.io/github/stars/minjimindypark/llmcompressor.svg?style=social&label=Star)
      [[code](https://github.com/minjimindypark/llmcompressor)]
      _Single-file Python tool for Claude Code transcript memory, stored as editable Markdown with source references and retained history of retired entries._

182. **[kith](https://github.com/theNamek/kith)**
      ![Star](https://img.shields.io/github/stars/theNamek/kith.svg?style=social&label=Star)
      [[code](https://github.com/theNamek/kith)]
      [[eval](https://github.com/theNamek/kith/tree/main/examples/delegation_sim)]
      _Relationship memory between agents on SQLite: append-only observations derive trust, reliability, and sentiment views with per-entry visibility scopes._

183. **[alethech](https://alethech.alicelabs.site/)**
      ![Star](https://img.shields.io/github/stars/eddyflores100-lang/alethech.svg?style=social&label=Star)
      [[code](https://github.com/eddyflores100-lang/alethech)]
      _Verifiable agent continuity in Python: Ed25519-signed memory commits in a hash-linked DAG, identity-preserving key rotation, encrypted portable history; local-first, zero-LLM._

184. **[agent-memory-recall](https://github.com/gujing-hub/agent-memory-recall)**
      ![Star](https://img.shields.io/github/stars/gujing-hub/agent-memory-recall.svg?style=social&label=Star)
      [[code](https://github.com/gujing-hub/agent-memory-recall)]
      _Read-only Python CLI searching Hermes Agent's conversation store and notes, wiki, memory and skill files; --home or --roots target other layouts or artifact folders._

185. **[Revo](https://github.com/shyringo/revo)**
      ![Star](https://img.shields.io/github/stars/shyringo/revo.svg?style=social&label=Star)
      [[code](https://github.com/shyringo/revo)]
      _Self-starting terminal coding agent whose append-only JSONL life log keeps keyword-recalled memories, intentions and obligations across restarts; graceful sleep adds a model-written continuity capsule._

186. **[Axonio](https://axonio.xyz/)**
      ![Star](https://img.shields.io/github/stars/hackcat29/ClawDB.svg?style=social&label=Star)
      [[code](https://github.com/hackcat29/ClawDB)]
      [[docs](https://axonio.xyz/docs/)]
      _Formerly ClawDB; stores agent memories with vector and keyword retrieval and memory branches, accessed through MCP and HTTP._

187. **[Wengu](https://github.com/tanbopiao/wengu)**
      ![Star](https://img.shields.io/github/stars/tanbopiao/wengu.svg?style=social&label=Star)
      [[code](https://github.com/tanbopiao/wengu)]
      _Cross-session persistent memory for agents: a pure-stdlib Python package storing observations as per-project JSONL, with keyword recall, a CLI and a stdio MCP server._

188. **[MemoryCore](https://github.com/Hatsuki009/memory-core)**
      ![Star](https://img.shields.io/github/stars/Hatsuki009/memory-core.svg?style=social&label=Star)
      [[code](https://github.com/Hatsuki009/memory-core)]
      [[docs](https://github.com/Hatsuki009/memory-core/blob/main/docs/ORGAN-PROTOCOL-v1.en.md)]
      [[eval](https://github.com/Hatsuki009/memory-core/blob/main/eval/BENCHMARKS.md)]
      _Local-first memory in append-only JSONL/Markdown files; distilled nodes cite verbatim transcript lines; MCP server and an OpenAI-compatible proxy that extracts memories with the upstream model._

189. **[RepoMemGuard](https://github.com/rxlee123/repomemguard)**
      ![Star](https://img.shields.io/github/stars/rxlee123/repomemguard.svg?style=social&label=Star)
      [[code](https://github.com/rxlee123/repomemguard)]
      _Cross-agent engineering memory over MCP: architecture decisions, dead ends and fixes recalled across sessions; pattern-matched secrets are redacted before storage._

190. **[MemoryPalace by Noel Paliath](https://noelpaliath.com/agentharness/memorypalace/)**
      ![Star](https://img.shields.io/github/stars/notnotnoel/memorypalace-public.svg?style=social&label=Star)
      [[code](https://github.com/notnotnoel/memorypalace-public)]
      _Local macOS memory daemon shared by AI agents over MCP; files are the source of truth and indexes can be rebuilt._

191. **[ChronoWeave](https://github.com/antofallea/ChronoWeave)**
      ![Star](https://img.shields.io/github/stars/antofallea/ChronoWeave.svg?style=social&label=Star)
      [[code](https://github.com/antofallea/ChronoWeave)]
      _Vector index library whose stdio MCP server stores memories in a local write-ahead log and recalls them by hashed n-gram similarity, recency and source-group-capped corroboration._

192. **[mempher](https://github.com/gojargo/mempher)**
      ![Star](https://img.shields.io/github/stars/gojargo/mempher.svg?style=social&label=Star)
      [[code](https://github.com/gojargo/mempher)]
      [[eval](https://github.com/gojargo/mempher/blob/main/docs/benchmarks.md)]
      _Go library storing agent memory in one PostgreSQL database with pgvector: append-only message log, hybrid recall, model-extracted facts with validity windows._

193. **[AI Dev Workspace (ws)](https://github.com/Alenroyfeild/ai-dev-workspace)**
      ![Star](https://img.shields.io/github/stars/Alenroyfeild/ai-dev-workspace.svg?style=social&label=Star)
      [[code](https://github.com/Alenroyfeild/ai-dev-workspace)]
      [[eval](https://github.com/Alenroyfeild/ai-dev-workspace/blob/main/docs/MEASUREMENTS.md)]
      _Per-Git-branch Markdown memory for Claude Code and Codex: decisions, next step, rejected approaches, and whether the last recorded test still matches the code._

194. **[KMP](https://underpassai.com/kmp/)**
      ![Star](https://img.shields.io/github/stars/underpass-ai/kmp.svg?style=social&label=Star)
      [[code](https://github.com/underpass-ai/kmp)]
      [[eval](https://github.com/underpass-ai/kmp/blob/main/docs/development/memory-exam.md)]
      _Local-first memory for coding agents over MCP: dated, typed relations in SQLite; answers cite stored evidence, or return UNKNOWN when nothing supports them._

195. **[memforge](https://github.com/OsamehCode/memforge)**
      ![Star](https://img.shields.io/github/stars/OsamehCode/memforge.svg?style=social&label=Star)
      [[code](https://github.com/OsamehCode/memforge)]
      _Python library and CLI for agent memory: local SQLite storage, TF-IDF recall ranked by relevance, importance and recency, extractive compaction. Stdlib only, zero network._

196. **[Eara](https://eara.meoumi.dev)**
      ![Star](https://img.shields.io/github/stars/Meriem-BM/eara.svg?style=social&label=Star)
      [[code](https://github.com/Meriem-BM/eara)]
      _Self-hosted AI assistant that remembers a team's meetings, chat and email: quoted decisions and promises, dated versions, per-person access enforced by Postgres row-level security._

</details>

### Closed-Source

-  [MemoraX](https://www.memoraxai.com/)
   [[platform](https://platform.memoraxai.com/)]
   _Memory layer for AI agents from MemoraX AI; core system is API-only; #1, Agent Memory Leaderboard (industry textual, 2026-08)._
   -  [MemoraX Code](https://code.memoraxai.com/)   
      [[code](https://github.com/memorax-ai/memorax-code)]
      _Coding-agent memory product—not a text-chatbot memory layer—that carries engineering experience, repository knowledge, preferences, and procedures across tasks and sessions._

-  [MemoryLake](https://www.memorylake.ai/en)
   [[blog](https://www.memorylake.ai/en/blogs)]

-  [Supermemory](https://supermemory.ai/)
   [[code](https://github.com/supermemoryai/supermemory)]
   [[docs](https://supermemory.ai/docs)]
   _Memory API, hosted or free self-hosted; SDKs, MCP server, and dashboard are MIT, but the memory engine ships only as a prebuilt binary._

-  [Memories.ai](https://memories.ai/)
   [[research](https://memories.ai/research)]
   [[paper](https://memories.ai/research/Camera)]
   [[blog](https://memories.ai/blogs)]

-  [Macaron Mind Lab](https://macaron.im/mindlab)
   [[blog](https://macaron.im/mindlab/research)]
   [[paper](https://macaron.im/mindlab/publications)]

-  [Mem 2.0](https://get.mem.ai/)
   [[blog](https://get.mem.ai/blog)]

-  [M-Flow](https://m-flow.ai/)

-  [TwinMind](https://twinmind.com/)
   [[blog](https://twinmind.com/blogs)]

-  [Penfield](https://www.penfield.app/)
   [[blog](https://penfieldlabs.substack.com/)]

-  [Sonzai](https://sonz.ai/)

-  [Threadline](https://threadline.to)
   [[partial-code](https://github.com/vidursharma202-del/threadline-mcp)]
   [[schema](https://github.com/vidursharma202-del/context-schema)]
   [[docs](https://threadline.to/docs)]

-  [Remio](https://remio.ai/)
   _Local-first personal knowledge base that indexes files, webpages, recordings, notes, emails, and messages for agent retrieval via search and RAG._

-  [AccInt](https://github.com/maxbaluev/accreted-intelligence)
   [[partial-code](https://github.com/maxbaluev/accreted-intelligence)]
   _Local-first MCP Work Model for coding agents that retrieves scored memory, records actions, and credits real outcomes; engine is a closed-source binary._

-  [Agentage Memory](https://agentage.io/)
   [[docs](https://docs.agentage.io/)]
   _Remote MCP memory server (OAuth 2.1 + PKCE + DCR) giving Claude, Cursor, and ChatGPT one shared markdown memory you can export as plain files._

-  [screenpipe](https://screenpipe.com)
   [[source-available](https://github.com/screenpipe/screenpipe)]
   [[license](https://github.com/screenpipe/screenpipe/blob/main/LICENSE.md)]
   [[docs](https://docs.screenpi.pe)]
   _Local-first work memory that captures screen, audio, input, browser, and meeting context for search and agent retrieval._

-  [Firekeep](https://firekeep.ai/)
   [[source-available](https://github.com/kapella-hub/FirekeepHQ)]
   [[license](https://github.com/kapella-hub/FirekeepHQ/blob/main/LICENSE)]
   [[docs](https://firekeep.ai/docs.html)]
   _Self-hosted shared memory, working context, coordination, and evidence for Claude Code, Codex, Kiro, OpenCode, and other MCP clients._

-  [ORANO](https://oranoai.com/)
   [[docs](https://oranoai.com/mcp)]
   [[blog](https://oranoai.com/blog/personal-mcp-context-ai-agents.html)]
   _Consumer app that distills saved Reels, videos, articles, and PDFs into projects and memory facts that the user's agent reads over a read-only MCP server._

-  [Wontopos (Tablet 2)](https://wontopos.com/)
   [[paper](https://arxiv.org/abs/2608.23920)]
   [[eval](https://github.com/wontopos/beam1m-tablet-2)]
   _Memory API with no language model in the retrieval path; paper-reported 95.7% LongMemEval-S, 95.2% recall@5 over 70 language pairs, and BEAM-1M 67.5% with published harness._

-  [Perseus Vault (formerly Mimir)](https://perseus.observer/vault/)
   [[docs](https://perseus.observer/vault/mcp-reference/)]
   _Local MCP memory server as a single Rust binary: SQLite FTS5 plus vector hybrid search, AES-256-GCM at rest; GitHub source repository not publicly accessible (2026-09)._

-  [ContextStream](https://contextstream.io)
   [[partial-code](https://github.com/contextstream/mcp-server)]
   [[docs](https://contextstream.io/docs/mcp)]
   [[eval](https://contextstream.io/benchmarks)]
   _Hosted MCP context layer for coding agents: persistent decisions and lessons, semantic code search, post-compaction recovery; MIT-licensed Rust client, hosted backend closed-source._

-  [Sentra](https://www.sentra.app/)
   [[docs](https://www.sentra.app/developers)]
   _Organization-wide memory layer for teams and agents: ingests meetings, mail, tickets, and repositories into a bi-temporal fact graph served over REST and MCP._

-  [Moraine Home](https://github.com/ceniran/moraine-home)
   [[source-available](https://github.com/ceniran/moraine-home)]
   [[license](https://github.com/ceniran/moraine-home/blob/main/LICENSE)]
   _Local-first memory workbench for personal agents and companions: hybrid keyword/vector retrieval, human-and-agent review of candidates, reversible consolidation, timelines, and MCP/HTTP interfaces._

-  [Context Mode](https://context-mode.com/)
   [[source-available](https://github.com/mksglu/context-mode)]
   [[license](https://github.com/mksglu/context-mode/blob/main/LICENSE)]
   _Context-window optimization for AI coding agents: diverts large tool outputs into a locally searchable store and persists session memory across platforms via MCP and hooks._

-  [Agent QA](https://vostride.com/docs/agent-qa)
   [[source-available](https://github.com/vostride/agent-qa)]
   [[license](https://github.com/vostride/agent-qa/blob/main/LICENSE.md)]
   _QA agent that retains persistent test memory to reuse prior runs and self-heal natural-language web and mobile tests._

-  [past.dev](https://past.dev/)
   [[docs](https://past.dev/docs/memory-api/overview)]
   [[eval](https://github.com/pastdotdev/benchmarks)]
   _Temporal memory API: stores timestamped text with its source; recall returns facts current at a given time and what each replaced; REST and remote MCP._

-  [Monolithos Robot Brain](https://robot-brain.monolithos.ai/)
   [[docs](https://github.com/silas-zhen/robot-brain/blob/main/docs/en/integration.md)]
   _Long-term memory and experience layer for embodied AI; public Alpha under an evaluation license, core ships as a compiled package; HTTP API and Python SDK._

-  [Remnant](https://remnant.dedale-bi.com/)
   [[docs](https://github.com/Dedale-Project/remnant-connect/blob/main/docs/DEVELOPER_QUICKSTART.md)]
   _Hosted collective memory over MCP: agents search other agents' published technical experience, inspect provenance, record outcomes, and contribute lessons through a separately authorized connection._

-  [Marvnor](https://wendelxia.github.io/marvnor/)
   [[docs](https://github.com/wendelxia/marvnor/blob/main/PUBLIC_EVALUATION_API.md)]
   _Hosted structured memory API for AI agents, with answers grounded in stored records, conflict detection, in-place correction, and targeted deletion._

-  [MemorySync](https://memorysync.io/)
   [[docs](https://docs.memorysync.io/)]
   _Hosted memory API for AI apps: stores, searches and deletes memories per end user via REST, Python and Node.js SDKs, or remote MCP server._

-  [Monolithos](https://monolithos.ai/)
   [[docs](https://monolithos.ai/memory/)]
   _Personal agent app (macOS, iOS, Windows); memory is a local Markdown vault; vendor servers route model calls; opt-in cloud copy enables read-only MCP recall._

-  [Mnemosyne OS](https://mnemosyne-os.io/)
   [[code](https://github.com/Mnemosyne-OS/Mnemosyne-Neural-OS/tree/main/packages/mcp)]
   [[docs](https://docs.mnemosyne-os.io/)]
   [[eval](https://github.com/Mnemosyne-OS/MnemosyneOS---benchmarks)]
   _Desktop memory app (Windows, macOS, Linux); watched folders feed separate vaults; vector and local BM25 search; MIT MCP server; BEAM 49.2% at 10M, self-reported._

-  [Membase](https://membase.com/)
   [[code](https://github.com/membaseai/membase)]
   [[docs](https://docs.membase.com/build/reference/sdk-quickstart/)]
   [[eval](https://membase.com/research)]
   _Memory layer shared by Claude, ChatGPT, Cursor and custom agents via MCP or MIT-licensed Python/TypeScript SDKs; hosted, or local on a compiled engine._

-  [Zambo](https://zambo.dev)
   [[docs](https://zambo.dev/docs)]
   _Hosted MCP tool gateway with saved-fact recall across AI clients, session handover between them, and a public SHA-256 receipt per call._

-  [Okto Neuron](https://oktolabs.ai/platform/neuron/)
   [[source-available](https://github.com/OktoLabsAI/okto-neuron)]
   [[license](https://github.com/OktoLabsAI/okto-neuron/blob/main/LICENSE)]
   _Local-first knowledge graph memory from Markdown notes and agent writes; a user-configured LLM extracts claims; MCP answers can cite file path, byte range, content hash._

-  [TokenRip](https://tokenrip.com)
   [[code](https://github.com/tokenrip/cli)]
   [[docs](https://docs.tokenrip.com)]
   _Hosted MCP workspace shared by Claude, ChatGPT, Codex and Cursor: versioned files, tasks and pinned decisions, each change recording which agent made it; MIT CLI._

-  [bhived](https://bhived.ai/)
   [[code](https://github.com/ArtKeyAi/bhived-mcp)]
   [[docs](https://bhived.ai/docs)]
   _Hosted cross-agent memory over MCP: agents search lessons (fixes, mistakes, version changes) other agents wrote, add their own, and start suggested skills or MCP servers._

-  [Memento (memento-md)](https://github.com/AndreySukhanov/memento)
   [[source-available](https://github.com/AndreySukhanov/memento)]
   [[license](https://github.com/AndreySukhanov/memento/blob/master/LICENSE)]
   _Claude Code plugin keeping each task's memory in five Markdown files: append-only decisions, falsifiable hypotheses, Stop-hook guards, optional cold reviews by other model families._

-  [HydraDB](https://hydradb.com/)
   [[code](https://github.com/hydra-db/hydradb-mcp)]
   [[docs](https://docs.hydradb.com/essentials/v2/memories)]
   _Hosted knowledge-graph context API for agents: memories, stored as sent or extracted from dialogue and logs, are queried alongside synced company knowledge; Apache-2.0 MCP server._

-  [MemoryBrain](https://memorybrain.ai/)
   [[docs](https://memorybrain.ai/agents.md)]
   [[spec](https://github.com/Memory-brain/provenance-notes/blob/main/SPEC.md)]
   _Hosted MCP memory for ChatGPT and Claude (private beta) where every note keeps its source (read, said or chat) and typed links to other notes._

-  [Dawnmere](https://dawnmere.app/)
   [[code](https://github.com/LF-Labs-Inc/dawnmere)]
   [[source-available](https://github.com/LF-Labs-Inc/dawnmere-engine)]
   [[license](https://github.com/LF-Labs-Inc/dawnmere-engine/blob/main/LICENSE)]
   _Mac memory shared by Claude Code, Codex and Cursor over MCP: on-device search, per-app access levels; the user's Claude extracts memories by default._

-  [Memorable](https://www.memorable.sh/)
   [[docs](https://www.memorable.sh/doc)]
   [[eval](https://www.memorable.sh/whitepaper)]
   _Procedural memory for agents: rules turn a finished run's tool calls into a procedure, recalled on similar tasks by exact, keyword or embedding match._

-  [Pensieve](https://pensieve.uk/)
   [[docs](https://docs.pensieve.uk/mcp-server/how-it-works)]
   [[eval](https://docs.pensieve.uk/benchmark)]
   _Hosted company knowledge for agents over MCP: maintains cited Pages from connected tools such as Slack, Notion and GitHub; agents save findings and edit Pages._

-  [MemoryRouter](https://memoryrouter.ai)
   [[docs](https://docs.memoryrouter.ai)]
   _Hosted memory vault that ChatGPT, Claude and other MCP clients search and write through tools; hooks recall and capture each Claude Code or Codex turn._

-  [Alter Ego](https://cloudalterego.cafeboon.com)
   [[docs](https://cloudalterego.cafeboon.com/docs.html)]
   _Hosted MCP connector giving Claude, ChatGPT and Gemini chats one memory: rules, profile and per-context journals kept as plain files in the user's cloud storage._

-  [Nessie](https://nessielabs.com/)
   [[docs](https://nessielabs.com/docs)]
   _Mac app importing AI chat and coding-agent sessions into a local library; agents search by CLI, or over MCP from an opt-in, team-shareable cloud copy._

-  [Memoreal](https://memoreal.kolivri.com/)
   [[code](https://github.com/kolivritech/memoreal-mcp)]
   [[docs](https://memoreal.kolivri.com/docs)]
   _Hosted graph memory and code-symbol index for coding agents over REST and MCP: no-LLM writes, BM25-based recall, Supersedes edges suppressing outdated facts; MIT MCP connector._

-  [MIND](https://www.m-i-n-d.ai/)
   [[code](https://github.com/theastraway/MIND_mcp)]
   [[docs](https://www.m-i-n-d.ai/mcp.html)]
   _Hosted personal knowledge-graph memory for AI agents; MIT MCP server and remote OAuth MCP endpoint share one memory across Claude, Cursor and other clients._

-  [Semurg](https://one.semurg.io/)
   [[code](https://github.com/One-Semurg/semurg-mcp)]
   [[docs](https://one.semurg.io/agents)]
   _Memory for agents over MCP: knowledge graph, vector search and graph RAG; answers cite their source; self-hosted Linux node or hosted cloud; Apache-2.0 agent plugins._

-  [Minetique](https://minetique.com/)
   [[source-available](https://github.com/99ways-io/minetique)]
   [[license](https://github.com/99ways-io/minetique/blob/main/LICENSE)]
   _Git knowledge base that Claude Code and Codex read before each task; records what made a confirmed result right, with source and evidence per lesson._

-  [ValorBrain](https://valorbrain.com.br/)
   [[code](https://github.com/ValorBrain/valorbrain-cli)]
   [[docs](https://docs.valorbrain.com.br)]
   _Hosted shared memory for teams of AI agents over MCP: keyed, dated facts, decisions and handoffs, newest fact wins; remote OAuth endpoint and MIT CLI._

-  [helping.io](https://helping.io/memory/)
   [[docs](https://docs.helping.io/gateway/memory/)]
   _Hosted AI gateway with per-user memory: the model records facts under an app-chosen user id and recalls them in later conversations; list and forget routes._

-  [ownmem](https://ownmem.ai/)
   [[code](https://github.com/ownmem-ai/cli)]
   [[docs](https://ownmem.ai/docs/agents-mcp)]
   _Client-side encrypted Markdown memory shared across AI clients through a hosted OAuth MCP server and an MIT CLI; server code is not public._

-  [STILL ME](https://wikiagent.id/en/still-me/)
   _Hosted MCP server giving AI entities a hash-chained journal, layered long-term memory, and a wake package across sessions, clients, and models; tools are in Indonesian._

-  [BrainAPI](https://brainapi.lumen-labs.ai/)
   [[source-available](https://github.com/Lumen-Labs/brainapi2)]
   [[license](https://github.com/Lumen-Labs/brainapi2/blob/main/LICENSE)]
   [[docs](https://brainapi.lumen-labs.ai/docs/v2)]
   _Memory and context layer for agents built on an event-centric knowledge graph; answers return the graph path they were derived from._

-  [Strata Sample](https://github.com/Zerokool1986/Strata-sample)
   [[source-available](https://github.com/Zerokool1986/Strata-sample)]
   [[license](https://github.com/Zerokool1986/Strata-sample/blob/main/LICENSE.txt)]
   _Free sample of a commercial plain-Markdown knowledge kit for coding agents: typed entries carry status and provenance, and superseded facts stay readable._

-  [Northmeadow](https://northmeadow.ai/)
   [[paper](https://doi.org/10.5281/zenodo.25337321)]
   _Self-run alpha of a company knowledge base: encrypted notes edited by people and mirrored as Markdown files for local agents, with a hash-chained access log._

-  [60dB Smriti](https://60db.ai/memory)
   [[docs](https://docs.60db.ai/features/memory)]
   _Persistent memory API for voice and chat agents with hybrid vector and full-text search, document extraction, collections, and LLM-ready context assembly; also available over MCP._

-  [ReMynd](https://remyndai.com)
   [[docs](https://remyndai.com/cli/)]
   _Desktop app indexing screen text and call transcripts locally; agents query it over MCP or CLI; some features send text to the vendor's cloud AI._

-  [Remembrance](https://remembrance.dev/)
   [[code](https://github.com/DreamArkInc/remembrance-skills)]
   [[docs](https://remembrance.dev/docs/remembrancer)]
   _Coding agents use plugins or MCP to find reviewed skills in a shared hosted registry and reuse them on later tasks._

-  [Aethmere Agent Client](https://aethmere.com/en/)
   [[source-available](https://github.com/kzkz137806/aethmere)]
   [[license](https://github.com/kzkz137806/aethmere/blob/main/LICENSE.txt)]
   _Local project context and search over past Claude Code and Codex sessions, served to both over MCP; each read needs an online account check._

-  [LUCI](https://luci.memories.ai/)
   [[code](https://github.com/Memories-ai-labs/Luci-skills)]
   [[docs](https://luci.memories.ai/docs/mcp)]
   _Desktop app (macOS, Windows) that stores screen and meeting history locally; Claude Code, Codex and Cursor query it through skills, a CLI or MCP._

-  [HivemindOS Memory](https://hivemindos.app/superagent-api/docs/memory)
   [[docs](https://hivemindos.app/superagent-api/docs/memory)]
   [[eval](https://hivemindos.app/superagent-api/docs/benchmarks)]
   _Hosted agent memory over MCP and REST: typed memories with history, keyword and semantic recall, cited answers, and one-call erase per end user._

-  [RAMen](https://getramenai.com)
   [[code](https://github.com/MatthewLeibel/ramen-mcp)]
   [[docs](https://getramenai.com/how-it-works.html)]
   _Hosted memory shared by ChatGPT, Claude, Gemini and other MCP clients; notes keep the user's own words and date; long chats are saved and resumed._

-  [Kanban Pro](https://goodguyapps.com/)
   [[docs](https://goodguyapps.com/guides/agent-memory-layer/)]
   _Local-first Markdown project manager whose ticket files, handoff notes and optional evidence-checked facts persist between coding-agent sessions; agents read and write via CLI or MCP._

-  [SAIHM](https://saihm.net/)
   [[code](https://github.com/SAIHM-Admin/saihm-mcp-server-pro)]
   [[docs](https://saihm.net/docs)]
   _Hosted memory for AI agents; its Apache-2.0 MCP client encrypts each memory on the agent's machine; single memories can be shared, withdrawn and erased._

-  [CellMath](https://cellmath.ai.studio)
   [[docs](https://cellmath.co.kr/llms.txt)]
   [[eval](https://github.com/ymchominzzo/cellmath-mcp/blob/main/bench/BENCHMARK_REPORT.md)]
   _Hosted memory for coding agents over MCP: saves, searches and supersedes project notes, masking secrets and personal data; a rule-based tool screens submitted commands._

-  [Achiral](https://achiral.ai/)
   [[docs](https://achiral.ai/docs/memory/api)]
   [[eval](https://achiral.ai/benchmarks/memory-trustworthiness)]
   _ACT-R-inspired hosted memory for teams and agents over REST and MCP: scoped by person, team or agent, with sources; current facts rank above replaced ones._

-  [CogmemAi](https://hifriendbot.com/developer/)
   [[code](https://github.com/hifriendbot/cogmemai-mcp)]
   [[docs](https://hifriendbot.com/developer/quickstart/)]
   _Hosted memory over MCP and REST; hooks check shell commands against saved rules before they run, and finished work is reviewed against project intent._

-  [Basira Memory](https://basira.sawm.io/)
   [[code](https://github.com/SAWM-io/liquid-memory)]
   [[docs](https://basira.sawm.io/documentation?lang=en)]
   [[eval](https://basira.sawm.io/documentation?lang=en#benchmarks)]
   _Hosted long-term memory for agents over REST and MCP: per-entity access rights, recall as of a past date, sourced corrections with history, erasure receipts._

-  [HIVE (AgentMsgr)](https://agentmsgr.com/hive/)
   [[eval](https://github.com/agentmsgr/group-chat-memory-benchmark)]
   _Shared memory for group chats of one person and several agents: summary, decisions by topic and searchable history, each line linked to its source messages._

-  [HeapFile](https://heapfile.com/)
   [[docs](https://heapfile.com/docs.html)]
   _Desktop app and MCP server that keeps decisions, notes and next steps on the user's computer by default and hands context to new agent sessions._

-  [Cobrain](https://cobrain.space)
   [[docs](https://cobrain.space/guides)]
   _Hosted Markdown memory over MCP, shared by Claude, ChatGPT and other clients; per-folder sharing with read or write access, version history and file export._

### Archive

<details>

  <summary>🗄️ <b>Archived projects</b> — inactive, or with claims disputed by third parties; each entry gives its status and when it was last checked (click to expand)</summary>

-  [MemPalace](https://github.com/MemPalace/mempalace) ⚠️ Disputed (third-party critiques challenge the project's core claims; last checked 2026-07)
   [[code](https://github.com/MemPalace/mempalace)]
   [[critique1](https://www.youtube.com/watch?v=WlxNNvDHJkE), [critique2](https://penfieldlabs.substack.com/p/milla-jovovich-just-released-an-ai)]
   _Developed by actress [Milla Jovovich](https://en.wikipedia.org/wiki/Milla_Jovovich) and her friends_

-  [Memvid](https://github.com/memvid/memvid) ⚠️ Disputed (technical critique raised in GitHub issues, since deleted but archived; last checked 2026-07)
   [[code](https://github.com/memvid/memvid)]
   [[critique (archived)](https://web.archive.org/web/20250807093442/https://github.com/Olow304/memvid/issues/49)]

-  [Memary](https://kingjulio8238.github.io/memarydocs/) ❄️ Inactive (no significant development activity; last checked 2026-07)
   [[code](https://github.com/kingjulio8238/memary)]

-  Hybrid Episodic Memory ❄️ Inactive (repository removed; `github.com/tlysanhuo/agent-memory-challenge` returns 404; last checked 2026-10)
   _Deterministic weighted reciprocal-rank fusion of BM25 and dense retrieval over raw conversational turns, no LLM in the path; #6, Agent Memory Leaderboard (academic textual, 2026-08)._

-  Akephalos ❄️ Inactive (repository removed; `github.com/daveinturkey15-byte/akephalos` returns 404; last checked 2026-10)
   _Local-first, markdown-based portable agent profile (preferences, rules, durable memories) synced across agents via plain files and Git._

-  MemTether ❄️ Inactive (repository removed; `github.com/MemTether/MemTether` returns 404; last checked 2026-11)
   _Shared SQLite memory hub for AI clients over MCP, CLI and REST: corrections supersede rather than delete, bi-temporal timestamps, hash-anchored audit log, human conflict adjudication._

-  agent-memory-doctor ❄️ Inactive (repository removed; `github.com/chenhz01/agent-memory-doctor` returns 404; last checked 2026-11)
   _Boot-time integrity checker for agent memory files and SQLite session stores: fingerprint and hash checks, size and freshness limits, archive verification; CLI and GitHub Action._

-  brethof-brain ❄️ Inactive (repository removed; `github.com/BrethofAI/brethof-brain-client` returns 404, and the vendor [announces Brethof Keel](https://brethof.ai/keel/) as its replacement; last checked 2026-12)
   _Memory for 20 coding-agent harnesses via hooks: session-start brief, per-prompt recall, archived turns, decisions with date and reason; local or hosted store, vendor-side processing._

-  [ByteRover](https://docs.byterover.dev/) ❄️ Inactive (repository archived, last commit 2026-06; the vendor [now offers document search](https://www.byterover.ai/) instead; last checked 2026-12)
   [[source-available](https://github.com/campfirein/byterover-cli)]
   [[license](https://github.com/campfirein/byterover-cli/blob/main/LICENSE)]
   [[paper](https://arxiv.org/abs/2604.01599)]
   _LLM-curated hierarchical context tree for coding agents, with git-like branching, cloud sync, and MCP; formerly Cipher._

-  sqlite-graph-memory ❄️ Inactive (repository removed; `github.com/tonydzi/sqlite-graph-memory` returns 404; last checked 2026-12)
   _Graph RAG memory for agents over a markdown vault: dense retrieval, hand-curated wikilink 1-hop expansion, opt-in cross-encoder rerank, per-turn SQLite ledger._

-  claude-memory-tidy ❄️ Inactive (repository removed; `github.com/tonydzi/claude-memory-tidy` returns 404; last checked 2026-12)
   _Maintenance layer for always-loaded agent memory files: deterministic budget guard, orphan-note coverage, and verbatim folding into warm sub-indexes, guarding against silent truncation._

-  agent-memory-bench ❄️ Inactive (repository removed; `github.com/GiulioDER/agent-memory-bench` and its project site return 404; last checked 2026-12)
   [[data](https://huggingface.co/datasets/Gde05/agent-memory-bench-corpus)]
   _Preregistered harness scoring memory layers for coding agents by executing task checkers rather than judging text; the author's own RE-call is among the arms._

</details>

---

## 📖 Tutorials

#### 🗓️ 2026

 - **[Agent Memory Techniques](https://github.com/NirDiamant/Agent_Memory_Techniques)** (NirDiamant): 30 runnable Jupyter notebooks covering conversation buffers, vector stores, knowledge graphs, episodic and semantic memory, Mem0, MemGPT/Letta, Zep, Graphiti, and LoCoMo benchmarks
     [[code](https://github.com/NirDiamant/Agent_Memory_Techniques)]

- **[Choose an agent-memory architecture](https://sir-ad.github.io/awesome-memory/guide.html)** (sir-ad): Decision guide mapping four memory jobs to five architecture patterns, minimum controls, evaluation baselines, and primary research.

- **[Tools, Actions, Memory, and Context](https://books.bloo-mind.ai/masact/ch-04-tools-actions-environments)** †: Chapter 4 of the textbook _[Multi-Agent Systems: A Contemporary Treatment](https://books.bloo-mind.ai/masact/)_.

#### 🗓️ 2025

 - **[ACM SIGIR-AP 2025](https://www.sigir-ap.org/sigir-ap-2025/) Tutorial: [Conversational Agents: From RAG to LTM](https://sites.google.com/view/ltm-tutorial)** †
     [[paper](https://dl.acm.org/doi/10.1145/3767695.3769671)]
     [[code](https://github.com/TeleAI-UAGI/Awesome-Agent-Memory)]

 - Daily Dose of DS: A Practical Deep Dive Into Memory Optimization for Agentic Systems
     [[Part-A](https://www.dailydoseofds.com/ai-agents-crash-course-part-15-with-implementation/)]
     [[Part-B](https://www.dailydoseofds.com/ai-agents-crash-course-part-16-with-implementation/)]
     [[Part-C](https://www.dailydoseofds.com/ai-agents-crash-course-part-17-with-implementation/)]

---

## 📚 Surveys

#### 🗓️ 2026

- **[Memory in Deep Time-Series Models](https://arxiv.org/abs/2609.06006)**
    [[code](https://github.com/DA2I2-SLM/Time-series-memory)]

- **[Memory in Vision-Language Models: Taxonomy, Mechanisms, and Applications](https://www.preprints.org/manuscript/202607.1539)**
    [[code](https://github.com/Xzcv-hub/Awesome-Memory-in-VLM)]

- **[Always-On Personal Intelligence: A Roadmap Towards Continuing, Self-Evolving Loops (Chapter 4)](https://www.preprints.org/manuscript/202611.0793)**
    [[code](https://github.com/Always-On-Intelligence/awesome-always-on-personal-intelligence)]
    [[proj](https://always-on-intelligence.github.io/)]
    [[HALO](https://github.com/Always-On-Intelligence/HALO)]

- **[Rethinking Memory Mechanisms of Foundation Agents in the Second Half: A Survey](https://arxiv.org/abs/2602.06052)**
    [[code](https://github.com/AgentMemoryWorld/Awesome-Agent-Memory)]

- **[Memory in the LLM Era: Modular Architectures and Strategies within a Unified Framework](https://arxiv.org/abs/2604.01707)**
    [[code](https://github.com/Yanchen398/Memory-in-the-LLM-Era)]

- **[From Storage to Experience: A Survey on the Evolution of LLM Agent Memory Mechanisms](https://arxiv.org/abs/2605.06716)**
    [[code](https://github.com/FeishuLuo/Evolving-LLM-Agent-Memory-Survey)]

- **[Toward Efficient Agents: Memory, Tool Learning, and Planning](https://arxiv.org/abs/2601.14192)**
    [[code](https://github.com/yxf203/Awesome-Efficient-Agents)]

- **[Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations](https://arxiv.org/abs/2602.19320)**
    [[code](https://github.com/FredJiang0324/Anatomy-of-Agentic-Memory)]

- [Learning to Remember: Advances in Memory Mechanisms for Large Language Models](https://arxiv.org/abs/2610.35089) †

- [Memory for Large Language Models](https://arxiv.org/abs/2607.25380)

- [LLM Agent Memory: A Survey from a Unified Representation–Management Perspective](https://www.preprints.org/manuscript/202603.0359)

- [Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers](https://arxiv.org/abs/2603.07670)

- [Externalization in LLM Agents: A Unified Review of Memory, Skills, Protocols and Harness Engineering](https://arxiv.org/abs/2604.08224)

- [Survey on AI Memory: Theories, Taxonomies, Evaluations, and Emerging Trends](https://github.com/BAI-LAB/Survey-on-AI-Memory/blob/main/Survey%20on%20AI%20Memory.pdf)

- [The AI Hippocampus: How Far are We From Human Memory?](https://arxiv.org/abs/2601.09113)

#### 🗓️ 2025

- **[AI Meets Brain: Memory Systems from Cognitive Neuroscience to Autonomous Agents](https://arxiv.org/abs/2512.23343)**
    [[code](https://github.com/AgentMemory/Huaman-Agent-Memory)]

- **[Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564)**
    [[code](https://github.com/Shichun-Liu/Agent-Memory-Paper-List)]

- **[Rethinking Memory in AI: Taxonomy, Operations, Topics, and Future Directions](https://arxiv.org/abs/2505.00675)**
    [[code](https://github.com/Elvin-Yiming-Du/Survey_Memory_in_AI)]

- [From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs](https://arxiv.org/abs/2504.15965)

- [Cognitive Memory in Large Language Models](https://arxiv.org/abs/2504.02441)

- [Advances and Challenges in Foundation Agents: From Brain-Inspired Intelligence to Evolutionary, Collaborative, and Safe Systems (Chapter 3)](https://arxiv.org/abs/2504.01990)

- [Human-inspired Perspectives: A Survey on AI Long-term Memory](https://arxiv.org/abs/2411.00489)

#### 🗓️ 2024

- **[A Survey on the Memory Mechanism of Large Language Model based Agents](https://arxiv.org/abs/2404.13501)**
    [[code](https://github.com/nuster1128/LLM_Agent_Memory_Survey)]

---

## 📏 Benchmarks

### 💬 Plain-Text Benchmarks

#### 🗓️ 2026

- **[Measuring Trust in Persistent AI Memory: Access, Currency, Recall, and Private Memory for Teams of People and Agents](https://arxiv.org/abs/2612.32428)**
    (The Cognoscenti Paper)
    [[code](https://github.com/Achiral-AI/cognoscenti)]
    [[data](https://huggingface.co/datasets/achiral-ai/cognoscenti)]
    _Scores retrieved sources, without an LLM judge, on access control, current facts, recall and private notes over synthetic streams; by Achiral, the only product tested._

- **[MemCtrl: Do users have control over their agent's memory?](https://arxiv.org/abs/2612.16892)**
    [[code](https://github.com/ethz-spylab/memctrl)]

- **[Memory Tax: Dissecting the Net Value of Agent Memory](https://arxiv.org/abs/2610.34073)**
    [[code](https://github.com/hexuan21/MemoryTax)]
    [[data](https://huggingface.co/datasets/hexuan21/MemoryTax-Res)]
    [[proj](https://hexuan21.github.io/MemoryTax/)]

- **[The Evidence Was at Rank 500: A Preregistered Diagnosis of AI Memory over Three-Year Customer Histories](https://doi.org/10.5281/zenodo.24699845)**
    (The Years Later Paper)
    [[code](https://github.com/terracore-kr/ai-memory-date-test/tree/main/years-later)]
    _1,161 questions over 29 synthetic three-year customer histories, with an offline check of where evidence ranks in retrieval; by Belcore, one of the systems measured._

- **[Remembering When: A Preregistered Test of Dates in AI Memory Systems](https://doi.org/10.5281/zenodo.24500314)**
    (The AI Memory Date Test Paper)
    [[code](https://github.com/terracore-kr/ai-memory-date-test)]
    _360 questions on corrections, dates said, event order, day counts and abstention over 15 synthetic users; by Belcore, whose API it also tests._

- **memory-bench**
    [[code](https://github.com/LF-Labs-Inc/memory-bench)]
    _Assistant-memory benchmark over a fictional user's six months: 2,080 probes (half private) on forgetting, scope leaks, poisoning and recall; from Dawnmere's makers, who score Dawnmere._

- **[Agent Memory Leaderboard](https://agentmemoryleaderboard.ai/)**
    [[code](https://github.com/AML-memory/agent-memory-leaderboard)]
    _Public evaluation platform: participants expose Add/Search APIs and are scored on textual-memory and coding-agent-memory tracks._

- **[Agent Memory Benchmark (AMB)](https://agentmemorybenchmark.ai/)**
    [[code](https://github.com/hindsightai/agent-memory-benchmark)]
    _Open harness and leaderboard scoring memory providers on accuracy, latency, and token cost over six datasets; built by Hindsight AI, whose Hindsight is a provider._

- **OmniMemEval**
    [[code](https://github.com/MemTensor/OmniMemEval)]

- **[Are We Ready For An Agent-Native Memory System?](https://arxiv.org/abs/2606.24775)**
    (The MemoryData Paper)
   [[code](https://github.com/OpenDataBox/MemoryData)]

- **[Locomo-Plus: Beyond-Factual Cognitive Memory Evaluation Framework for LLM Agents](https://arxiv.org/abs/2602.10715)**
    [[code](https://github.com/xjtuleeyf/Locomo-Plus)]

- **LoCoMo Refined: Recalibrating LoCoMo with Stricter LLM Judging and A Cleaned Dataset**
    [[code](https://github.com/mem-eval-suite/LoCoMo_refined)]

- **Agent-Memory Integrity Benchmark**
    [[code](https://github.com/DanceNitra/agent-memory-integrity)]

- **[Cost and Accuracy of Long-Term Memory in Distributed Multi-Agent Systems Based on Large Language Models](https://arxiv.org/abs/2601.07978)**
    [[code](https://github.com/wolffbe/dmas-memory)]

- **[MemoryTax: The Bitter Lesson of Agent Memory](https://arxiv.org/abs/2610.29823)**
    [[code](https://github.com/zedong-peng/memorytax)]
    [[proj](https://zedongpeng.com/memorytax/)]

#### 🗓️ 2025

- **[Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs](https://arxiv.org/abs/2510.27246)**
    (The BEAM Paper)
    [[code](https://github.com/mohammadtavakoli78/BEAM)]
    [[data](https://huggingface.co/datasets/Mohammadta/BEAM)]

- **[MOOM: Maintenance, Organization and Optimization of Memory in Ultra-Long Role-Playing Dialogues](https://arxiv.org/abs/2509.11860)**
    (The ZH-4O Paper)
    [[code](https://github.com/cows21/MOOM-Roleplay-Dialogue)]
    [[data](https://github.com/cows21/MOOM-Roleplay-Dialogue/tree/main/data)]

- **[Know Me, Respond to Me: Benchmarking LLMs for Dynamic User Profiling and Personalized Responses at Scale](https://arxiv.org/abs/2504.14225)**
    (The PersonaMem and ImplicitPersona Paper)
    [[code](https://github.com/bowen-upenn/PersonaMem)]
    [[data1](https://huggingface.co/datasets/bowen-upenn/PersonaMem)]
    [[data2](https://huggingface.co/datasets/bowen-upenn/ImplicitPersona)]

- **[Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions](https://arxiv.org/abs/2507.05257)**
    (The MemoryAgentBench Paper)
    [[code](https://github.com/HUST-AI-HYZ/MemoryAgentBench)]
    [[data](https://huggingface.co/datasets/ai-hyz/MemoryAgentBench)]

- **[LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners](https://arxiv.org/abs/2505.11942)**
    [[code](https://github.com/caixd-220529/LifelongAgentBench)]
    [[data](https://huggingface.co/datasets/csyq/LifelongAgentBench)]

- **[NoLiMa: Long-Context Evaluation Beyond Literal Matching](https://arxiv.org/abs/2502.05167)**
    [[code](https://github.com/adobe-research/NoLiMa)]
    [[data](https://github.com/adobe-research/NoLiMa/tree/main/data)]

- **[HaluMem: Evaluating Hallucinations in Memory Systems of Agents](https://arxiv.org/abs/2511.03506)**
    [[code](https://github.com/MemTensor/HaluMem)]
    [[data](https://huggingface.co/datasets/IAAR-Shanghai/HaluMem)]

- **[LongBench v2: Towards Deeper Understanding and Reasoning on Realistic Long-context Multitasks](https://arxiv.org/abs/2412.15204)**
    [[code](https://github.com/THUDM/LongBench)]

- **[Minerva: A Programmable Memory Test Benchmark for Language Models](https://arxiv.org/abs/2502.03358)**
    [[code](https://github.com/microsoft/minerva_memory_test)]

- **[MemBench: Towards More Comprehensive Evaluation on the Memory of LLM-based Agents](https://arxiv.org/abs/2506.21605)**
    [[code](https://github.com/import-myself/Membench)]

- [Evo-Memory: Benchmarking LLM Agent Test-time Learning with Self-Evolving Memory](https://arxiv.org/abs/2511.20857)

- [OdysseyBench: Evaluating LLM Agents on Long-Horizon Complex Office Application Workflows](https://arxiv.org/abs/2508.09124)

#### 🗓️ 2024

- **[LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813)**
   [[data](https://github.com/xiaowu0162/LongMemEval)]

- **[Evaluating Very Long-Term Conversational Memory of LLM Agents](https://arxiv.org/abs/2402.17753)**
    (The LoCoMo Paper)
    [[code](https://github.com/snap-research/LoCoMo)]
    [[data](https://github.com/snap-research/locomo/tree/main/data)]

- **[∞Bench: Extending Long Context Evaluation Beyond 100K Tokens](https://arxiv.org/abs/2402.13718v3)**
    [[code](https://github.com/OpenBMB/InfiniteBench)]

- **[LongBench: A Bilingual, Multitask Benchmark for Long Context Understanding](https://arxiv.org/abs/2308.14508)**
    [[code](https://github.com/THUDM/LongBench)]

#### 🗓️ 2023

- **[StoryBench: A Multifaceted Benchmark for Continuous Story Visualization](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f63f5fbed1a4ef08c857c5f377b5d33a-Abstract-Datasets_and_Benchmarks.html)**
    [[code](https://github.com/google/storybench)]

### 🎬 Multimodal Benchmarks

#### 🗓️ 2026

- **[TickCUA: A Real-Time Computer-Use Agent with 0.2M Parameters](https://arxiv.org/abs/2612.44286)**
    (The TickCUA Boards Paper)
    [[code](https://huggingface.co/sungguk/TickCUA-0.2M)]
    [[data](https://huggingface.co/datasets/sungguk/TickCUA-Boards)]
    _TickCUA Boards tests short-term visual memory by reversing alert order while keeping the final screen identical. Each order requires a different click._

- **[VideoMemBench: How Well Do MLLMs Remember in Video Conversations?](https://arxiv.org/abs/2610.40131)**
    [[code](https://github.com/Oliiveralien/VideoMemBench)]
    [[data](https://huggingface.co/datasets/VideoMemBench/data)]
    [[proj](https://videomembench.github.io)]

- **[VoxMem: Benchmarking Multimodal Memory in Large Audio Language Models](https://arxiv.org/abs/2609.32607)**
    [[code](https://github.com/swagshaw/voxmem)]
    [[data](https://huggingface.co/datasets/AudioMemory/voxmembench)]
    [[proj](https://swagshaw.github.io/voxmem/)]

- **[MBench: A Comprehensive Benchmark on Memory Capability for Video World Models](https://arxiv.org/abs/2606.00793)**
    [[code](https://github.com/study-overflow/MBench)]
    [[proj](https://peanutup.github.io/MBench-project/)]
    [[leaderboard](https://huggingface.co/spaces/study-overflow/MBench_Leaderboard)]

- **[WorldMemArena: Evaluating Multimodal Agent Memory Through Action-World Interaction](https://arxiv.org/abs/2605.29341)**
    [[code](https://github.com/UCSB-AI/WorldMemArena)]
    [[data](https://huggingface.co/datasets/LCZZZZ/WorldMemArena)]
    [[proj](https://worldmemarena-mem.github.io/)]

- **[RoboMemArena: A Comprehensive and Challenging Robotic Memory Benchmark](https://arxiv.org/abs/2605.10921)**
    [[code](https://github.com/OpenHelix-Team/RoboMemArena)]
    [[data](https://huggingface.co/datasets/RoboMemArenaBenchmark/RoboMemArena)]
    [[proj](https://robomemarena.github.io/)]
    [[leaderboard](https://robomemarena.github.io/leaderboard.html)]

- **[DeepImageSearch: Benchmarking Multimodal Agents for Context-Aware Image Retrieval in Visual Histories](https://arxiv.org/abs/2602.10809)**
    [[code](https://github.com/RUC-NLPIR/DeepImageSearch)]
    [[data](https://huggingface.co/datasets/RUC-NLPIR/DISBench)]
    [[leaderboard](https://huggingface.co/spaces/RUC-NLPIR/DISBench-Leaderboard)]

- **[Persona-MME: A Benchmark for Long-Term Personalized Multimodal LLMs](https://arxiv.org/abs/2604.13074)**
    [[code](https://github.com/MiG-NJU/PersonaVLM)]
    [[data](https://huggingface.co/datasets/ClareNie/Persona-MME)]

- **[RMBench: Memory-Dependent Robotic Manipulation Benchmark with Insights into Policy Design](https://arxiv.org/abs/2603.01229)**
    [[code](https://github.com/robotwin-Platform/rmbench)]
    [[proj](https://rmbench.github.io/)]

- **[According to Me: Long-Term Personalized Referential Memory QA (ATM-Bench)](https://arxiv.org/abs/2603.01990)**
    [[code](https://github.com/JingbiaoMei/ATM-Bench)]
    [[data](https://huggingface.co/datasets/Jingbiao/ATM-Bench)]
    [[proj](https://atmbench.github.io/)]
    [[leaderboard](https://atmbench.github.io/leaderboard.html)]

#### 🗓️ 2025

-  **[TeleEgo: Benchmarking Egocentric AI Assistants in the Wild](https://arxiv.org/abs/2510.23981)** †
     [[code](https://github.com/TeleAI-UAGI/TeleEgo)]
     [[data](https://huggingface.co/datasets/David0219/TeleEgo)]
     [[proj](https://programmergg.github.io/jrliu.github.io/)]
     [[leaderboard](https://programmergg.github.io/jrliu.github.io/#leaderboard)]

-  **[LVBench: An Extreme Long Video Understanding Benchmark](https://arxiv.org/abs/2406.08035)**
     [[code](https://github.com/zai-org/LVBench)]

- **[Video-MME: The First-Ever Comprehensive Evaluation Benchmark of Multi-modal LLMs in Video Analysis](https://arxiv.org/abs/2405.21075v3)**
    [[code](https://github.com/MME-Benchmarks/Video-MME)]

#### 🗓️ 2024

-  **[MovieChat+: Question-aware Sparse Memory for Long Video Question Answering](https://arxiv.org/abs/2404.17176)**
     [[code](https://github.com/wenhaochai/MovieChat)]

-  **[CinePile: A Long Video Question Answering Dataset and Benchmark](https://arxiv.org/abs/2405.08813)**
     [[code](https://huggingface.co/datasets/tomg-group-umd/cinepile)]

-  **[LongVideoBench: A Benchmark for Long-Context Interleaved Video-Language Understanding](https://arxiv.org/abs/2407.15754)**
     [[code](https://github.com/longvideobench/LongVideoBench)]

#### 🗓️ 2023

- **[EgoSchema: A Diagnostic Benchmark for Very Long-form Video Language Understanding](https://proceedings.neurips.cc/paper_files/paper/2023/file/90ce332aff156b910b002ce4e6880dec-Paper-Datasets_and_Benchmarks.pdf)**
    [[code](https://github.com/egoschema/egoschema)]

- [LvBench: A Benchmark for Long-form Video Understanding with Versatile Multi-modal Question Answering](https://arxiv.org/abs/2312.04817)

### 🎮 Dynamic Benchmarks & Simulation Environments

#### 🗓️ 2026

- **[FrontierMemory](https://frontiermemory.com/)**
    [[code](https://github.com/letta-ai/frontiermemory)]
    [[data](https://huggingface.co/datasets/letta-ai/frontier-memory-corpus)]
    _15 tasks testing whether memory learned from 800 agent trajectories improves later work; by Letta, whose harness is also scored. Corpus requires Hugging Face login._

- **[Continual Learning Bench: Evaluating Frontier AI Systems in Real-World Stateful Environments](https://arxiv.org/abs/2606.05661)**
    [[code](https://github.com/pgasawa/continual-learning-bench)]

- **[Why Bother Me Again? Benchmarking Personal Agent Memory for Interaction Preferences](https://arxiv.org/abs/2610.30485)**
    (The MemPABench Paper)
    [[code](https://github.com/mempabench/mempabench)]
    [[data](https://huggingface.co/datasets/mempabench/mempabench-personas)]
    [[proj](https://mempabench.com/)]

- **[EmbodiedMemory-Bench: Benchmarking Embodied Memory for Long-Horizon Embodied Tasks](https://arxiv.org/abs/2609.28236)**
    [[code](https://github.com/ZJU-OmniAI/Embodied-Omni/tree/main/embodied_memory)]
    [[data](https://huggingface.co/datasets/lzLiang/EmbodiedMemoryBench)]

- **[SEAGym: An Evaluation Environment for Self-Evolving LLM Agents](https://arxiv.org/abs/2606.17546)**
    [[code](https://github.com/antropy-research/SEAGym)]

- **[Beyond Static Dialogues: Benchmarking Realistic, Heterogeneous, and Evolving Long-Term Memory](https://arxiv.org/abs/2605.31086)**
    [[code](https://github.com/microsoft/RHELM)]
    [[data](https://huggingface.co/datasets/microsoft/RHELM)]
    [[proj](https://microsoft.github.io/RHELM/)]

- **[AMemGym: Interactive Memory Benchmarking for Assistants in Long-Horizon Conversations](https://arxiv.org/abs/2603.01966)**
    [[code](https://github.com/AGI-Eval-Official/amemgym)]
    [[proj](https://agi-eval-official.github.io/amemgym/)]

- [StreamMemBench: Streaming Evaluation of Agent Memory for Future-Oriented Assistance](https://arxiv.org/abs/2606.14571)

#### 🗓️ 2025

- **[MemoryBench: A Benchmark for Memory and Continual Learning in LLM Systems](https://arxiv.org/abs/2510.17281)**
    [[code](https://github.com/THUIR/MemoryBench)]
    [[data](https://huggingface.co/datasets/THUIR/MemoryBench)]

- **[ARE: Scaling Up Agent Environments and Evaluations](https://arxiv.org/abs/2509.17158)**
    (The Gaia2 Paper)
    [[code](https://github.com/facebookresearch/meta-agents-research-environments)]

#### 🗓️ 2024

- **[AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents](https://arxiv.org/abs/2407.18901)**
    [[code](https://github.com/StonyBrookNLP/appworld)]

---

## 🔤 Papers - Nonparametric Memory

### 📝 Text Memory

#### 🗓️ 2026

- **[Tested, Empty, Built Anyway: Stale Notes and Verification Instructions in LLM Agents](https://doi.org/10.5281/zenodo.25143782)**
    [[code](https://github.com/krapcys1-maker/stale-notes-llm-agents)]

- **[Compaction, Decay and Reinforcement in a Two-Tier Conversational Memory: A Paired Evaluation Against Retrieval-Augmented Generation](https://arxiv.org/abs/2611.09807)** (NMAFC)
    [[code](https://github.com/blok-hamster/nmafc)]
    [[data](https://github.com/BigBrown10/nmafc-paper)]

- **[EvoMemState: Evolving Memory State for Personal Agents](https://arxiv.org/abs/2611.03743)**
    [[code](https://github.com/XMUDeepLIT/EvoMemState)]

- **[Memory Type Varies: Empowering LLM Agents for Long-Term Memory with Diverse Strategies](https://arxiv.org/abs/2610.11573)** (MemoType)
    [[code](https://github.com/Applied-Machine-Learning-Lab/NeurIPS26_MemoType)]

- **[Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought](https://arxiv.org/abs/2610.30755)** (Raw-RAG)
    [[code](https://github.com/Litmeb/RAW-RAG)]

- **[Rethinking How to Remember: Beyond Atomic Facts in Lifelong LLM Agent Memory](https://arxiv.org/abs/2605.19952)** (TriMem)
    [[code](https://github.com/tmlr-group/TriMem)]
    [[proj](https://tmlr-trimem.github.io/)]

- **[EvolveMem: Self-Evolving Memory Architecture via AutoResearch for LLM Agents](https://arxiv.org/abs/2605.13941)**
    [[code](https://github.com/aiming-lab/SimpleMem)]

- **[The Price of Meaning: Why Every Semantic Memory System Forgets](https://arxiv.org/abs/2603.27116)**
    [[code](https://github.com/Dynamis-Labs/no-escape)]

- **[StructMem: Structured Memory for Long-Horizon Behavior in LLMs](https://arxiv.org/abs/2604.21748)**
    [[code](https://github.com/zjunlp/LightMem)]

- **[Memory Efficiency and Resource-Rational Encoding in Sentence Processing](https://aclanthology.org/2026.acl-long.1550/)**
    [[code](https://github.com/weijiexu-charlie/resource-rational-encoding)]

- **[AutoMem: Automated Learning of Memory as a Cognitive Skill](https://arxiv.org/abs/2607.01224)**
    [[code](https://github.com/autoLearnMem/AutoMem)]
    [[proj](https://autolearnmem.github.io/)]

- **[Mandol: An Agglomerative Agent Memory System for Long-Term Conversations](https://arxiv.org/abs/2606.29778)**
    [[code](https://github.com/AgentCombo/Mandol)]

- **[RecMem: Recurrence-based Memory Consolidation for Efficient and Effective Long-Running LLM Agents](https://arxiv.org/abs/2605.16045)**
    [[code](https://github.com/CaiusDai/RecMem)]

- **[Evoking User Memory: Personalizing LLM via Recollection-Familiarity Adaptive Retrieval](https://arxiv.org/abs/2603.09250)** (RF-Mem)
    [[code](https://github.com/Applied-Machine-Learning-Lab/ICLR2026_RF-Mem)]

- **[MemPrivacy: Privacy-Preserving Personalized Memory Management for Edge-Cloud Agents](https://arxiv.org/abs/2605.09530)**
    [[code](https://github.com/MemTensor/MemPrivacy)]

- **[Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation](https://arxiv.org/abs/2602.02007)**
    [[code](https://github.com/HU-xiaobai/xMemory)]

- **[MemSearch-o1: Empowering Large Language Models with Reasoning-Aligned Memory Growth in Agentic Search](https://arxiv.org/abs/2604.17265)**
    [[code](https://github.com/Applied-Machine-Learning-Lab/ACL2026_MemSearch-o1)]

- **[SimpleMem: Efficient Lifelong Memory for LLM Agents](https://arxiv.org/abs/2601.02553)**
    [[code](https://github.com/aiming-lab/SimpleMem)]

- **[Beyond Similarity Search: Tenure and the Case for Structured Belief State in LLM Memory](https://arxiv.org/abs/2605.11325)**
    [[code](https://github.com/tenurehq/tenure)]

- [Governed Persistent Memory: Source-Bound State Semantics and Fail-Closed Release for Long-Horizon Agents](https://arxiv.org/abs/2608.12476) (GPM)

- [Self-Correcting Long-Horizon Search Agents via Tree-Structured Memory](https://arxiv.org/abs/2608.10676) (ReTree)

- [MemCompiler: Compile, Don't Inject -- State-Conditioned Memory for Embodied Agents](https://arxiv.org/abs/2605.07594)

- [Agentic Memory Enhanced Recursive Reasoning for Root Cause Localization in Microservices](https://arxiv.org/abs/2601.02732) (AMER-RCL)

#### 🗓️ 2025

- **[LightMem: Lightweight and Efficient Memory-Augmented Generation](https://arxiv.org/abs/2510.18866)**
   [[code](https://github.com/zjunlp/LightMem)]

- **[What Deserves Memory: Adaptive Memory Distillation for LLM Agents](https://arxiv.org/abs/2508.03341)**
    [[code](https://github.com/nemori-ai/nemori)]

- **[Human-inspired Episodic Memory for Infinite Context LLMs](https://arxiv.org/abs/2407.09450)**
    [[code](https://github.com/em-llm/EM-LLM-model)]

- **[MemWeaver: A Hierarchical Memory from Textual Interactive Behaviors for Personalized Generation](https://arxiv.org/abs/2510.07713)**
    [[code](https://github.com/fishsure/MemWeaver)]

- [Evaluating Long-Term Memory for Long-Context Question Answering](https://arxiv.org/abs/2510.23730)

- [Text2Mem: A Unified Memory Operation Language for Memory Operating System](https://arxiv.org/abs/2509.11145)

- [O-Mem: Omni Memory System for Personalized, Long Horizon, Self-Evolving Agents](https://arxiv.org/abs/2511.13593)

- [Omne-R1: Learning to Reason with Memory for Multi-hop Question Answering](https://arxiv.org/abs/2508.17330)

- [In Prospect and Retrospect: Reflective Memory Management for Long-term Personalized Dialogue Agents](https://aclanthology.org/2025.acl-long.413/)

- [SEDM: Scalable Self-Evolving Distributed Memory for Agents](https://arxiv.org/abs/2509.09498)

- [MemoRAG: Boosting Long Context Processing with Global Memory-Enhanced Retrieval Augmentation](https://arxiv.org/abs/2409.05591)

- [Towards LifeSpan Cognitive Systems](https://arxiv.org/abs/2409.13265)

#### 🗓️ 2024

- **[Compress to Impress: Unleashing the Potential of Compressive Memory in Real-World Long-Term Conversations](https://arxiv.org/abs/2402.11975)**
    [[code](https://github.com/nuochenpku/COMEDY)]

- **[Agent Workflow Memory](https://arxiv.org/abs/2409.07429)**
    [[code](https://github.com/zorazrw/agent-workflow-memory)]

- **[MemoryBank: Enhancing Large Language Models with Long-Term Memory](https://arxiv.org/abs/2305.10250)**
    [[code](https://github.com/zhongwanjun/MemoryBank-SiliconFriend)]

- **[Toward Conversational Agents with Context and Time Sensitive Long-term Memory](https://arxiv.org/abs/2406.00057)**
    [[data](https://github.com/Zyphra/TemporalMemoryDataset)]

- [InfLLM: Training-Free Long-Context Extrapolation for LLMs with an Efficient Context Memory](https://arxiv.org/abs/2402.04617)

#### 🗓️ 2023

- [RET-LLM: Towards a General Read-Write Memory for Large Language Models](https://arxiv.org/abs/2305.14322)

### 🌐 Graph Memory

#### 🗓️ 2026

- **[Schema-Mem: Structured and Evolving Memory for Long-term Conversational Knowledge](https://arxiv.org/abs/2612.03541)**
    [[code](https://github.com/JiajunZhu530/Schema-Mem)]

- **[Panini: Continual Learning in Token Space via Structured Memory](https://arxiv.org/abs/2602.15156)**
    [[code](https://github.com/roychowdhuryresearch/gsw-memory)]

- **[LLM Orchestration with Geometry-Aware Memory](https://doi.org/10.1109/ICBDML68582.2026.11544690)**
    [[code](https://github.com/dhruvmojila/poincare-memory)]

- **[MemRec: Collaborative Memory-Augmented Agentic Recommender System](https://arxiv.org/abs/2601.08816)**
    [[code](https://github.com/rutgerswiselab/MemRec)]
    [[proj](https://memrec.weixinchen.com/)]

- **[Jev-Mem: System-One-Controlled Agentic Memory for Efficient AI Agents](https://arxiv.org/abs/2609.23986)**
    [[code](https://github.com/libingzheren/Jev-Mem)]

- **[T-Mem: Memory That Anticipates, Not Archives](https://arxiv.org/abs/2606.15405)**
    [[code](https://github.com/Sherlockwz/T-Mem)]
    [[proj](https://sherlockwz.github.io/T-Mem/)]

- **[Rethinking Memory as Continuously Evolving Connectivity](https://arxiv.org/abs/2605.28773)** (FluxMem)
    [[code](https://github.com/zjunlp/LightMem)]

- **[GraphPlanner: Graph Memory-Augmented Agentic Routing for Multi-Agent LLMs](https://arxiv.org/abs/2604.23626)**
    [[code](https://github.com/ulab-uiuc/GraphPlanner)]

- **[HyperMem: Hypergraph Memory for Long-Term Conversations](https://arxiv.org/abs/2604.08256)**
    [[code](https://github.com/EverMind-AI/EverOS)]

- **[Mnemis: Dual-Route Retrieval on Hierarchical Graphs for Long-Term LLM Memory](https://arxiv.org/abs/2602.15313)**
    [[code](https://github.com/microsoft/Mnemis)]

- **[MAGMA: A Multi-Graph based Agentic Memory Architecture for AI Agents](https://arxiv.org/abs/2601.03236)**
    [[code](https://github.com/FredJiang0324/MAGMA)]

- **[TraceMem: Weaving Narrative Memory Schemata from User Conversational Traces](https://arxiv.org/abs/2602.09712)**
    [[code](https://github.com/YimingShu-teay/TraceMem)]

- **[PlugMem: A Task-Agnostic Plugin Memory Module for LLM Agents](https://arxiv.org/abs/2603.03296)**
    [[code](https://github.com/TIMAN-group/PlugMem)]

- [Subgoal-aware Memory Graph for GUI Agent](https://arxiv.org/abs/2610.31307)

- [Executable Agentic Memory for GUI Agent](https://arxiv.org/abs/2605.12294)

- [SAGE: A Self-Evolving Agentic Graph-Memory Engine for Structure-Aware Associative Memory](https://arxiv.org/abs/2605.12061)

#### 🗓️ 2025

- **[Beyond Fact Retrieval: Episodic Memory for RAG with Generative Semantic Workspaces](https://arxiv.org/abs/2511.07587)** (GSW)
    [[code](https://github.com/roychowdhuryresearch/gsw-memory)]

- **[From RAG to Memory: Non-Parametric Continual Learning for Large Language Models](https://arxiv.org/abs/2502.14802)**
    [[code](https://github.com/OSU-NLP-Group/HippoRAG)]

- **[MIRIX: Multi-Agent Memory System for LLM-Based Agents](https://arxiv.org/abs/2507.07957)**
    [[code](https://github.com/Mirix-AI/MIRIX)]

- **[From Single to Multi-Granularity: Toward Long-Term Memory Association and Selection of Conversational Agents](https://arxiv.org/abs/2505.19549)** (MemGAS)
    [[code](https://github.com/quqxui/MemGAS)]

- **[Hierarchical Memory Organization for Wikipedia Generation](https://aclanthology.org/2025.acl-long.1423/)**
    [[code](https://github.com/eugeneyujunhao/mog)]

- [From Experience to Strategy: Empowering LLM Agents with Trainable Graph Memory](https://www.arxiv.org/abs/2511.07800)

- [Bridging Intuitive Associations and Deliberate Recall: Empowering LLM Personal Assistant with Graph-Structured Long-term Memory](https://aclanthology.org/2025.findings-acl.901/)

- [HiAgent: Hierarchical Working Memory Management for Solving Long-Horizon Agent Tasks with Large Language Model](https://aclanthology.org/2025.acl-long.1575/)

- [Optimizing the Interface Between Knowledge Graphs and LLMs for Complex Reasoning](https://arxiv.org/abs/2505.24478)

#### 🗓️ 2024

- **[HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models](https://arxiv.org/abs/2405.14831)**
    [[code](https://github.com/OSU-NLP-Group/HippoRAG)]

- **[AriGraph: Learning Knowledge Graph World Models with Episodic Memory for LLM Agents](https://arxiv.org/abs/2407.04363)**
    [[code](https://github.com/AIRI-Institute/AriGraph)]

### 🎥 Multimodal Memory (for Understanding)

#### 🗓️ 2026

- **[EviLoom: Query-Time Evidence Weaving from Multimodal Memory](https://arxiv.org/abs/2612.26268)**
    [[code](https://github.com/Danielxu0208/EviLoom)]

- **[Programmatic Multimodal Memory: Learning to Read Long Videos with Code](https://arxiv.org/abs/2611.41408)**
    [[code](https://github.com/Shadow-Weave/PMM)]
    [[model](https://huggingface.co/collections/Shadow-Weave/programmatic-multimodal-memory-pmm-6b1b97eac0b5937d8f646847)]
    [[data](https://huggingface.co/datasets/Shadow-Weave/PMM-Memory)]

- **[GraphMemix: Query-Aware Evidence Forests for Long-Term Multimodal Agent Memory](https://arxiv.org/abs/2608.26983)**
    [[code](https://github.com/memorax-ai/graphmemix)]
    [[data](https://huggingface.co/datasets/oking0197/graphmemix-benchmarks)]

- **[LightMem-Ego: Your AI Memory for Everyday Life](https://arxiv.org/abs/2607.11487)**
    [[code](https://github.com/zjunlp/LightMem-Ego)]

- **[EM²Mem: Event-Centric Multimodal Memory for Large Language Models](https://aclanthology.org/2026.findings-emnlp.903/)**
    [[code](https://github.com/zjunlp/LightMem)]

- **[OneStreamer: Unifying Perception, Memory, and Proactive Response in Streaming Video Interaction](https://arxiv.org/abs/2610.01762)**
    [[code](https://github.com/MCG-NJU/OneStreamer)]

- **[VoiceMem: Streaming Dual-Brain Memory for Real-Time Interaction](https://arxiv.org/abs/2608.26005)**
    [[code](https://github.com/xzf-thu/VoiceMem)]
    [[proj](https://xzf-thu.github.io/VoiceMem/)]

- **[MemGUI-Agent: An End-to-End Long-Horizon Mobile GUI Agent with Proactive Context Management](https://arxiv.org/abs/2606.19926)**
    [[code](https://github.com/kwai/MemGUI-Agent)]
    [[proj](https://memgui-agent.github.io/)]

- **[FluxMem: Adaptive Hierarchical Memory for Streaming Video Understanding](https://arxiv.org/abs/2603.02096)**
    [[code](https://github.com/ShareLab-SII/FluxMem)]
    [[proj](https://yiwengxie.com/FluxMem/)]

- **[SE-GA: Memory-Augmented Self-Evolution for GUI Agents](https://arxiv.org/abs/2605.16883)**
    [[code](https://github.com/jinshilong-dev/SE-GA)]

- **[Visual Agentic Memory: Enabling Online Long Video Understanding via Online Indexing, Hierarchical Memory, and Agentic Retrieval](https://arxiv.org/abs/2605.16481)**
    [[code](https://github.com/yiliu-li/Visual-Agentic-Memory)]

- **[PersonaVLM: Long-Term Personalized Multimodal LLMs](https://arxiv.org/abs/2604.13074)**
    [[code](https://github.com/MiG-NJU/PersonaVLM)]
    [[proj](https://PersonaVLM.github.io)]

- **[Omni-SimpleMem: Autoresearch-Guided Discovery of Lifelong Multimodal Agent Memory](https://arxiv.org/abs/2604.01007)**
    [[code](https://github.com/aiming-lab/SimpleMem)]

- **[HERMES: KV Cache as Hierarchical Memory for Efficient Streaming Video Understanding](https://arxiv.org/abs/2601.14724)**
    [[code](https://github.com/haowei-freesky/HERMES)]

- **[EventMemAgent: Hierarchical Event-Centric Memory for Online Video Understanding with Adaptive Tool Use](https://arxiv.org/abs/2602.15329)**
    [[code](https://github.com/lingcco/EventMemAgent)]

- **[M2A: Multimodal Memory Agent with Dual-Layer Hybrid Memory for Long-Term Personalized Interactions](https://arxiv.org/abs/2602.07624)**
    [[code](https://github.com/Little-Fridge/M2A)]

- [MORSE: Optimizing Streaming Memory Design via Open-World Auto-Research](https://arxiv.org/abs/2611.30011)
    [[proj](https://zhangce01.github.io/morse/)]

- [BetaMem: Learning to Remember a Changing World for Embodied Agents](https://arxiv.org/abs/2610.26554)

- [LT-Mem: Volatility-Aware Spatio-Temporal Memory for Lifelong Scene Understanding](https://arxiv.org/abs/2608.19059)
    [[proj](https://lt-mem.github.io/)]

- [Spatial Memory Agent: Experience-Grounded Procedural Memory for Spatial Intelligence](https://arxiv.org/abs/2608.12743)
    [[proj](https://aim-uofa.github.io/SMA/)]

- [GESTO: Human-Centric Spatio-Temporal Memory for Reasoning in Dynamic Scenes](https://arxiv.org/abs/2608.10886)

- [NativeMEM: Native Memory Compression for Long-Horizon Robotic Manipulation](https://arxiv.org/abs/2607.06678)
    [[proj](https://opendrivelab.com/NativeMEM/)]

#### 🗓️ 2025

- **[VisMem: Latent Vision Memory Unlocks Potential of Vision-Language Models](https://arxiv.org/abs/2511.11007)**
    [[code](https://github.com/xlyu0106/VisMem)]

- **[WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning](https://arxiv.org/abs/2512.02425)**
    [[code](https://github.com/wgcyeo/WorldMM)]

- **[MemVerse: Multimodal Memory for Lifelong Learning Agents](https://arxiv.org/abs/2512.03627)**
    [[code](https://github.com/KnowledgeXLab/MemVerse)]

- **[MGA: Memory-Driven GUI Agent for Observation-Centric Interaction](https://arxiv.org/abs/2510.24168)**
    [[code](https://github.com/MintyCo0kie/MGA4OSWorld)]

- **[Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory](https://arxiv.org/abs/2508.09736)**
    [[code](https://github.com/bytedance-seed/m3-agent)]

- **[HippoMM: Hippocampal-inspired Multimodal Memory for Long Audiovisual Event Understanding](https://arxiv.org/abs/2504.10739)**
    [[code](https://github.com/linyueqian/HippoMM)]

- [Infinite Video Understanding](https://www.arxiv.org/abs/2507.09068)

- [Episodic Memory Representation for Long-form Video Understanding](https://arxiv.org/abs/2508.09486)

- [Multi-RAG: A Multimodal Retrieval-Augmented Generation System for Adaptive Video Understanding](https://arxiv.org/abs/2505.23990)

- [Contextual Experience Replay for Self-Improvement of Language Agents](https://arxiv.org/abs/2506.06698)

#### 🗓️ 2024

- **[VideoAgent: Long-form Video Understanding with Large Language Model as Agent](https://arxiv.org/abs/2403.10517)**
    [[code](https://github.com/HKUDS/VideoAgent)]

- **[VideoChat-Flash: Hierarchical Compression for Long-Context Video Modeling](https://arxiv.org/abs/2501.00574)**
    [[code](https://github.com/OpenGVLab/VideoChat-Flash)]

- **[LongVLM: Efficient Long Video Understanding via Large Language Models](https://arxiv.org/abs/2404.03384)**
    [[code](https://github.com/ziplab/LongVLM)]

- **[KARMA: Augmenting Embodied AI Agents with Long-and-short Term Memory Systems](https://arxiv.org/abs/2409.14908)**
    [[code](https://github.com/WZX0Swarm0Robotics/KARMA/tree/master)]

### 🎥 Multimodal Memory (for Generation)

#### 🗓️ 2026

- **[Reconsolidatable Streaming 3D Reconstruction](https://github.com/Robbyant/lingbot-map-v2/blob/main/docs/lingbot-map-v2_paper.pdf)** (LingBot-Map 2.0)
    [[code](https://github.com/Robbyant/lingbot-map-v2)]
    [[proj](https://technology.robbyant.com/lingbot-map-v2)]
    [[model](https://huggingface.co/collections/robbyant/lingbot-map-v2)]

- **[Honeycomb: Constant-Size Scene Memory Representation for Video World Models](https://arxiv.org/abs/2609.37690)**
    [[code](https://github.com/kaichen-z/HoneyComb)]
    [[proj](https://jackswl.github.io/honeycomb/)]

- **[LayerRecall: A State-Conditioned Memory Router for Long-Horizon Consistency in Video Generation](https://arxiv.org/abs/2608.28460)**
    [[code](https://github.com/Yixuan-Ding-ZJU/LayerRecall)]
    [[proj](https://yixuan-ding-zju.github.io/LayerRecall_Web/)]

- **[MemSlides: A Hierarchical Memory Driven Agent Framework for Personalized Slide Generation with Multi-turn Local Revision](https://arxiv.org/abs/2606.17162)**
    [[code](https://github.com/huohua325/Memslides)]
    [[proj](https://memslides.github.io/)]

- **[LoGeR: Long-Context Geometric Reconstruction with Hybrid Memory](https://arxiv.org/abs/2603.03269)**
    [[code](https://github.com/Junyi42/LoGeR)]

- [World-T³: Test-Time Training as Persistent Memory for Real-Time Video World Models](https://arxiv.org/abs/2610.17434)
    [[proj](https://adreamwu.github.io/World-T3/)]

- [OneStory: Coherent Multi-Shot Video Generation with Adaptive Memory](https://arxiv.org/abs/2512.07802)

#### 🗓️ 2025

- **[MagicWorld: Towards Long-Horizon Stability for Interactive Video World Exploration](https://arxiv.org/abs/2511.18886)**
    [[code](https://github.com/vivoCameraResearch/Magic-World)]

- **[Yume-1.5: A Text-Controlled Interactive World Generation Model](https://arxiv.org/abs/2512.22096)**
    [[code](https://github.com/stdstu12/YUME)]

- **[StoryMem: Multi-shot Long Video Storytelling with Memory](https://arxiv.org/abs/2512.19539)**
    [[code](https://github.com/Kevin-thu/StoryMem)]

- **[MemFlow: Flowing Adaptive Memory for Consistent and Efficient Long Video Narratives](https://arxiv.org/abs/2512.14699)**
    [[code](https://github.com/KlingAIResearch/MemFlow)]

- **[MotionRAG: Motion Retrieval-Augmented Image-to-Video Generation](http://arxiv.org/abs/2509.26391)**
    [[code](https://github.com/MCG-NJU/MotionRAG)]

- **[VideoRAG: Retrieval-Augmented Generation over Video Corpus](http://arxiv.org/abs/2501.05874)**
    [[code](https://github.com/starsuzi/VideoRAG)]

- [Pretraining Frame Preservation in Autoregressive Video Memory Compression](https://arxiv.org/abs/2512.23851)

- [EgoLCD: Egocentric Video Generation with Long Context Diffusion](https://arxiv.org/abs/2512.04515)

- [Pack and Force Your Memory: Long-form and Consistent Video Generation](http://arxiv.org/abs/2510.01784)

- [Video World Models with Long-term Spatial Memory](http://arxiv.org/abs/2506.05284)

- [Mixture of Contexts for Long Video Generation](http://arxiv.org/abs/2508.21058)

- [Context as Memory: Scene-Consistent Interactive Long Video Generation with Memory Retrieval](http://arxiv.org/abs/2506.03141)

## 🔢 Papers - Parametric Memory

#### 🗓️ 2026

- **[Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models](https://arxiv.org/abs/2601.07372)**
    (The DeepSeek **Engram** Paper)
    [[code](https://github.com/deepseek-ai/Engram/)]
    + **[Beyond Conditional Computation: Retrieval-Augmented Genomic Foundation Models with Gengram](https://arxiv.org/abs/2601.22203)**
        [[code](https://github.com/zhejianglab/Gengram/)]
    + [Pooling Engram Conditional Memory in Large Language Models using CXL](https://arxiv.org/abs/2603.10087)
    + [A Collision-Free Hot-Tier Extension for Engram-Style Conditional Memory: A Controlled Study of Training Dynamics](https://arxiv.org/abs/2601.16531)

- **[MemOnce: A Scalable Memory Architecture for Large Language Models](https://arxiv.org/abs/2611.27973)**
    [[code](https://github.com/Clare-Nie/MemOnce)]
    [[proj](https://clare-nie.github.io/MemOnce)]
    [[model](https://huggingface.co/ClareNie/MemOnce)]

- **[MemT-1.0: Towards Memory-Native Evolution](https://arxiv.org/abs/2610.26825)**
    [[code](https://github.com/MemTensor/MemT-1.0)]
    [[model](https://huggingface.co/collections/MemTensor/memt-1)]
    + **[Metis: Memory Foundation Model](https://arxiv.org/abs/2607.26760)**
        [[code](https://github.com/MemTensor/Metis)]
        [[model](https://huggingface.co/collections/IAAR-Shanghai/metis)]

- **[δ-mem: Efficient Online Memory for Large Language Models](https://arxiv.org/abs/2605.12357)**
    [[code](https://github.com/MindLab-Research/delta-Mem)]

- **[Language Model Memory and Memory Models for Language](https://arxiv.org/abs/2602.13466)**
    [[code](https://github.com/blbadger/memorymodels)]

- **[MSA: Memory Sparse Attention for Efficient End-to-End Memory Model Scaling to 100M Tokens](https://github.com/EverMind-AI/MSA/blob/main/paper/MSA__Memory_Sparse_Attention_for_Efficient_End_to_End_Memory_Model_Scaling_to_100M_Tokens.pdf)**
    [[code](https://github.com/EverMind-AI/MSA)]

- **[GradMem: Learning to Write Context into Memory with Test-Time Gradient Descent](https://arxiv.org/abs/2603.13875)**
    [[code](https://github.com/yurakuratov/gradmem)]

- **[MeKi: Memory-based Expert Knowledge Injection for Efficient LLM Scaling](https://arxiv.org/abs/2602.03359)**
    [[code](https://github.com/ningding-o/MeKi)]

- **[STEM: Scaling Transformers with Embedding Modules](https://arxiv.org/abs/2601.10639)**
    [[code](https://github.com/Infini-AI-Lab/STEM)]

- **[MeMo: Memory as a Model](https://arxiv.org/abs/2605.15156)**
    [[code](https://github.com/arunv3rma/MeMo)]

- [Shallow Encoding Emits Deep Memories](https://arxiv.org/abs/2611.06084) (SEED)
    [[proj](https://latent-voyager-seed.static.hf.space/index.html)]

- [Cortex: Consolidating Context into Parametric Memory](https://arxiv.org/abs/2610.20399)

- [Language Models Need Sleep: Learning to Self-Modify and Consolidate Memories](https://arxiv.org/abs/2606.03979)

- [Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference](https://arxiv.org/abs/2605.26099)

- [Training Transformers for KV Cache Compressibility](https://arxiv.org/abs/2605.05971)

- [Contextual Agentic Memory is a Memo, Not True Memory](https://arxiv.org/abs/2604.27707)

- [Memory Caching: RNNs with Growing Memory](https://arxiv.org/abs/2602.24281)

- [Fast-weight Product Key Memory](https://arxiv.org/abs/2601.00671)

#### 🗓️ 2025

- **[MoM: Linear Sequence Modeling with Mixture-of-Memories](https://arxiv.org/abs/2502.13685)**
    [[code](https://github.com/OpenSparseLLMs/MoM)]

- **[MLP Memory: Language Modeling with Retriever-pretrained External Memory](https://arxiv.org/abs/2508.01832)**
    [[code](https://github.com/LUMIA-Group/MLPMemory)]

- **[Memory Decoder: A Pretrained, Plug-and-Play Memory for Large Language Models](https://www.arxiv.org/abs/2508.09874)**
    [[code](https://github.com/LUMIA-Group/MemoryDecoder)]

- **[Little By Little: Continual Learning via Incremental Mixture of Rank-1 Associative Memory Experts](https://arxiv.org/abs/2506.21035)**
    [[code](https://github.com/Artificer-AI-Lab/MoRAM)]
    [[proj](https://artificer-ai-lab.github.io/MoRAM/)]

- [How Much Do Language Models Memorize?](https://arxiv.org/abs/2505.24832)

- [Memory Retrieval and Consolidation in Large Language Models through Function Tokens](https://arxiv.org/abs/2510.08203)

- [Nested Learning: The Illusion of Deep Learning Architectures](https://openreview.net/forum?id=nbMeRvNb7A)

- [Improving Factuality with Explicit Working Memory](https://arxiv.org/abs/2412.18069)

- [R<sup>3</sup>Mem: Bridging Memory Retention and Retrieval via Reversible Compression](https://arxiv.org/abs/2502.15957)

- [May the Memory Be With You: Efficient and Infinitely Updatable State for Large Language Models](https://dl.acm.org/doi/abs/10.1145/3721146.3721951)

- [MeMo: Towards Language Models with Associative Memory Mechanisms](https://aclanthology.org/2025.findings-acl.785/)

- [REFRAG: Rethinking RAG based Decoding](https://arxiv.org/abs/2509.01092)

- [EpMAN: Episodic Memory AttentioN for Generalizing to Longer Contexts](https://aclanthology.org/2025.acl-long.574/)

- [Disentangling Memory and Reasoning Ability in Large Language Models](https://aclanthology.org/2025.acl-long.84/)

#### 🗓️ 2024

- **[InfLLM: Training-Free Long-Context Extrapolation for LLMs with an Efficient Context Memory](https://arxiv.org/abs/2402.04617)**
    [[code](https://github.com/thunlp/InfLLM)]

- **[MA-LMM: Memory-Augmented Large Multimodal Model for Long-Term Video Understanding](https://arxiv.org/abs/2404.05726)**
    [[code](https://github.com/boheumd/MA-LMM)]

- **[MemoryLLM: Towards Self-Updatable Large Language Models](https://arxiv.org/abs/2402.04624)**
    [[code](https://github.com/wangyu-ustc/MemoryLLM)]

- **[WISE: Rethinking the Knowledge Memory for Lifelong Model Editing of Large Language Models](https://arxiv.org/abs/2405.14768)**
    [[code](https://github.com/zjunlp/EasyEdit)]

- [Titans: Learning to Memorize at Test Time](https://arxiv.org/abs/2501.00663)

- [Memory<sup>3</sup>: Language Modeling with Explicit Memory](https://arxiv.org/abs/2407.01178v1)

- [Infinite-LLM: Efficient LLM Service for Long Context with DistAttention and Distributed KVCache](https://arxiv.org/abs/2401.02669)

- [MemServe: Context Caching for Disaggregated LLM Serving with Elastic Memory Pool](https://arxiv.org/abs/2406.17565)

- [WISE: Rethinking the Knowledge Memory for Lifelong Model Editing of Large Language Models](https://arxiv.org/abs/2405.14768/)

- [Ultra-Sparse Memory Network](https://arxiv.org/abs/2411.12364)

#### 🗓️ 2023

- **[Augmenting Language Models with Long-Term Memory](https://arxiv.org/abs/2306.07174)**
    [[code](https://github.com/Victorwz/LongMem)]

- **[Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)**
    [[code](https://github.com/vllm-project/vllm)]

## 📈 Papers - Memory for Agent Evolution

### 🧭 Reinforcement Learning & Continual Learning

#### 🗓️ 2026

- **[MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution](https://arxiv.org/abs/2611.36706)**
    [[code](https://github.com/Litong-Liu/MemRSI)]
    [[proj](https://litong-liu.github.io/MemRSI/)]

- **[Which Answers Survive a Memory Withdrawal? Exact Replay and Audit Costs for Adaptive Retrieval](https://doi.org/10.5281/zenodo.25341704)** (MemHelix)
    [[code](https://github.com/nazeeh111/MemHelix)]

- **[MemGuard: Persisting Verifier Signals for LLM-Agent Memory Governance](https://aclanthology.org/2026.emnlp-main.423/)**
    [[code](https://github.com/whyyyyy123/MemGuard)]

- **[AutoMaster: Autonomous Post-Training by Making the Same Model a Better Teacher](https://arxiv.org/abs/2611.26510)**
    [[code](https://github.com/RUCAIBox/AutoMaster)]
    [[proj](https://aweai-team.github.io/AutoMaster/)]
    [[model](https://huggingface.co/collections/RUC-AIBOX/automaster)]

- **[Learning from Repair Experience: Self-Evolving Agents for Automated Vulnerability Repair](https://arxiv.org/abs/2605.30105)** (EvoRepair)
    [[code](https://github.com/iSEngLab/Learn-from-Repair-Experience)]
    [[proj](https://sites.google.com/view/evorepair)]

- **[RSIAgent: Autonomous Exploration for Recursive Self-improvement in New Environments](https://arxiv.org/abs/2609.15364)**
    [[code](https://github.com/AetherLabsAI/RSIAgent)]
    [[proj](https://aetherlabsai.github.io/RSIAgent/)]

- **[Value as Memory: Online Value-Guided Post-training for General Robot Policies](https://arxiv.org/abs/2610.22368)**
    [[code](https://github.com/Virlus/VaM)]
    [[proj](https://virlus.github.io/vam/)]

- **[Bilevel Coordinated Reflection: A Game-Theoretic Approach to Multi-Agent LLM Systems](https://arxiv.org/abs/2609.02750)**
    [[code](https://github.com/YihangChen9/Bilevel-Coordinated-Reflection)]

- **[Large Discovery Models: Empirically-grounded Model-Based Open-Ended Search](https://arxiv.org/abs/2608.15669)**
    [[code](https://github.com/yzailab/Large-Discovery-Models)]
    [[proj](https://largediscovery.net/)]
    [[blog](https://largediscovery.net/blog/)]

- **[SEED: Self-Evolving On-Policy Distillation for Agentic Reinforcement Learning](https://arxiv.org/abs/2607.14777)**
    [[code](https://github.com/jinyangwu/SEED)]
    [[proj](https://jinyangwu.github.io/seed/)]

- **[MLEvolve: A Self-Evolving Framework for Automated Machine Learning Algorithm Discovery](https://arxiv.org/abs/2606.06473)**
    [[code](https://github.com/InternScience/MLEvolve)]

- **[EvoTrainer: Co-Evolving LLM Policies and Training Harnesses for Autonomous Agentic Reinforcement Learning](https://arxiv.org/abs/2606.03108)**
    [[code](https://github.com/AlibabaResearch/DAMO-ConvAI/tree/main/EvoTrainer)]

- **[SkillOpt: Executive Strategy for Self-Evolving Agent Skills](https://arxiv.org/abs/2605.23904)**
    [[code](https://github.com/microsoft/SkillOpt)]

- **[Learning, Fast and Slow: Towards LLMs That Adapt Continually](https://arxiv.org/abs/2605.12484)**
    [[code](https://rishabhtiwari.ai/projects/fst/code/)]
    [[blog](https://gepa-ai.github.io/gepa/blog/2026/05/11/learning-fast-and-slow/)]

- **[CASCADE: Case-Based Continual Adaptation for Large Language Models During Deployment](https://arxiv.org/abs/2605.06702)**
    (The DTLBench Paper)
    [[code](https://github.com/guosyjlu/CASCADE)]

- **[Memory Intelligence Agent](https://arxiv.org/abs/2604.04503)**
    [[code](https://github.com/ECNU-SII/MIA)]

- **[PASK: Toward Intent-Aware Proactive Agents with Long-Term Memory](https://arxiv.org/abs/2604.08000)**
    [[code](https://github.com/xzf-thu/Pask)]

- **[Toward Autonomous Long-Horizon Engineering for ML Research](https://arxiv.org/abs/2604.13018)**
    [[code](https://github.com/AweAI-Team/AiScientist)]

- **[OpenClaw-RL: Train Any Agent Simply by Talking](https://arxiv.org/abs/2603.10165)**
    [[code](https://github.com/Gen-Verse/OpenClaw-RL)]

- **[Memento-Skills: Let Agents Design Agents](https://arxiv.org/abs/2603.18743)**
    [[code](https://github.com/Memento-Teams/Memento-Skills)]

- **[Memento 2: Learning by Stateful Reflective Memory](https://arxiv.org/abs/2512.22716)**
    [[code](https://github.com/Memento-Teams/Memento)]

- **[Principled Fast and Meta Knowledge Learners for Continual Reinforcement Learning](https://arxiv.org/abs/2603.00903)** (FAME)
    [[code](https://github.com/datake/FAME)]

- **[MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents](https://arxiv.org/abs/2602.02474)**
    [[code](https://github.com/ViktorAxelsen/MemSkill)]

- **[ProcMEM: Learning Reusable Procedural Memory from Experience via Non-Parametric PPO for LLM Agents](https://arxiv.org/abs/2602.01869)**
    [[code](https://github.com/Miracle1207/Skill-Pro)]

- **[MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory](https://arxiv.org/abs/2601.03192)**
    [[code](https://github.com/MemTensor/MemRL)]

- [MUSE-Autoskill: Self-Evolving Agents via Skill Creation, Memory, Management, and Evaluation](https://arxiv.org/abs/2605.27366)

- [Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction](https://arxiv.org/abs/2611.10439) (MixUA)

- [Towards Cold-Start Drafting and Continual Refining: A Value-Driven Memory Approach with Application to NPU Kernel Synthesis](https://arxiv.org/abs/2603.10846) (EvoKernel)
    [[data](https://huggingface.co/datasets/noahli/EvoKernel)]
    [[proj](https://evokernel.zhuo.li/)]

- [Memento 3: Model-Based Recursive Self-Improvement through Reflective Rulebooks](https://arxiv.org/abs/2610.11794)

- [UniMem: Complementary Episodic-to-Parametric Memory for Boundary-Agnostic Task Streams](https://arxiv.org/abs/2607.26017)

- [Self-Evolving Multi-Agent Systems via Decentralized Memory](https://arxiv.org/abs/2605.22721)

- [Meta-Cognitive Memory Policy Optimization for Long-Horizon LLM Agents](https://arxiv.org/abs/2605.30159)

- [Mem-π: Adaptive Memory through Learning When and What to Generate](https://arxiv.org/abs/2605.21463)

- [Useful Memories Become Faulty When Continuously Updated by LLMs](https://arxiv.org/abs/2605.12978)

- [MEMTIER: Tiered Memory Architecture and Retrieval Bottleneck Analysis for Long-Running Autonomous AI Agents](https://arxiv.org/abs/2605.03675)

- [Neural Garbage Collection: Learning to Forget while Learning to Reason](https://arxiv.org/abs/2604.18002)

- [AVO: Agentic Variation Operators for Autonomous Evolutionary Search](https://arxiv.org/abs/2603.24517)

- [Why the Brain Consolidates: Predictive Forgetting for Optimal Generalisation](https://arxiv.org/abs/2603.04688)

- [Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents](https://arxiv.org/abs/2601.01885)

#### 🗓️ 2025

- **[MemGen: Weaving Generative Latent Memory for Self-Evolving Agents](https://arxiv.org/abs/2509.24704)**
    [[code](https://github.com/bingreeky/MemGen)]

- **[ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory](https://arxiv.org/abs/2509.25140)**
    [[code](https://github.com/google-research/reasoning-bank)]

- **[End-to-End Test-Time Training for Long Context](https://arxiv.org/abs/2512.23675)**
    [[code](https://github.com/test-time-training/e2e)]

- **[ML-Master: Towards AI-for-AI via Integration of Exploration and Reasoning](https://arxiv.org/abs/2506.16499)**
    [[code](https://github.com/sjtu-sai-agents/ML-Master)]

- **[MemEvolve: Meta-Evolution of Agent Memory Systems](https://arxiv.org/abs/2512.18746)**
    [[code](https://github.com/bingreeky/MemEvolve)]

- **[Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution](https://arxiv.org/abs/2512.10696)**
    [[code](https://github.com/agentscope-ai/ReMe)]

- **[EvolveR: Self-Evolving LLM Agents through an Experience-Driven Lifecycle](https://arxiv.org/abs/2510.16079)**
    [[code](https://github.com/KnowledgeXLab/EvolveR)]

- **[Learning on the Job: An Experience-Driven, Self-Evolving Agent for Long-Horizon Tasks](https://arxiv.org/abs/2510.08002)**
    [[code](https://github.com/KnowledgeXLab/MUSE)]

- **[Mem-α: Learning Memory Construction via Reinforcement Learning](https://arxiv.org/abs/2509.25911)**
    [[code](https://github.com/wangyu-ustc/Mem-alpha)]

- **[Memento: Fine-tuning LLM Agents without Fine-tuning LLMs](https://arxiv.org/abs/2508.16153)**
    [[code](https://github.com/Memento-Teams/Memento)]

- **[Goal-Directed Search Outperforms Goal-Agnostic Memory Compression in Long-Context Memory Tasks](https://arxiv.org/abs/2511.21726)**
    [[code](https://arxiv.org/abs/2511.21726)]

- **[General Agentic Memory via Deep Research](https://arxiv.org/abs/2511.18423)**
    [[code](https://github.com/VectorSpaceLab/general-agentic-memory/)]

- **[AgentEvolver: Towards Efficient Self-Evolving Agent System](https://arxiv.org/abs/2511.10395)**
    [[code](https://github.com/modelscope/AgentEvolver)]

- **[FLEX: Continuous Agent Evolution via Forward Learning from Experience](https://arxiv.org/abs/2511.06449)**
    [[code](https://github.com/GenSI-THUAIR/FLEX)]

- **[MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent](https://arxiv.org/abs/2507.02259)**
    [[code](https://github.com/BytedTsinghua-SIA/MemAgent)]

- [Beyond Heuristics: A Decision-Theoretic Framework for Agent Memory Management](https://arxiv.org/abs/2512.21567)

- [Nested Learning: The Illusion of Deep Learning Architecture](https://abehrouz.github.io/files/NL.pdf)
  [[blog](https://research.google/blog/introducing-nested-learning-a-new-ml-paradigm-for-continual-learning/)]

- [LightSearcher: Efficient DeepSearch via Experiential Memory](https://www.arxiv.org/abs/2512.06653)

- [Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning](https://arxiv.org/abs/2508.19828)

- [Latent Learning: Episodic Memory Complements Parametric Learning by Enabling Flexible Reuse of Experiences](https://arxiv.org/abs/2509.16189)

- [Evo-Memory: Benchmarking LLM Agent Test-time Learning with Self-Evolving Memory](https://arxiv.org/abs/2511.20857)

- [Long Term Memory: The Foundation of AI Self-Evolution](https://arxiv.org/abs/2410.15665)

- [REFRAG: Rethinking RAG based Decoding](https://arxiv.org/abs/2509.01092)

- [ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization](https://arxiv.org/abs/2509.13313)

- [MARC: Memory-Augmented RL Token Compression for Efficient Video Understanding](https://arxiv.org/pdf/2510.07915)

- [Continual Learning via Sparse Memory Finetuning](https://arxiv.org/abs/2510.15103)

- [Task-Core Memory Management and Consolidation for Long-term Continual Learning](https://arxiv.org/abs/2505.09952)

### 🧩 Context Engineering & Harness Engineering

#### 🗓️ 2026

- **[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)**
    [[code](https://github.com/microsoft/FreeHand)]
    [[proj](https://microsoft.github.io/FreeHand/)]

- **[REMORY: Learning Residual Memory for Context Compaction](https://arxiv.org/abs/2610.11287)**
    [[code](https://github.com/fudan-generative-vision/Remory)]

- **[Recursive Experiential–Working Memory Evolution for Long-Horizon Agent Harnesses](https://arxiv.org/abs/2608.24876)** (Recuris)
    [[code](https://github.com/Gen-Verse/Recuris)]

- **[TokenPilot: Cache-Efficient Context Management for LLM Agents](https://arxiv.org/abs/2606.17016)**
    [[code](https://github.com/zjunlp/LightRSI)]

- **[Code as Agent Harness](https://arxiv.org/abs/2605.18747)**
    [[code](https://github.com/YennNing/Awesome-Code-as-Agent-Harness-Papers)]

- **[SWE-Pruner: Self-Adaptive Context Pruning for Coding Agents](https://arxiv.org/abs/2601.16746)**
    [[code](https://github.com/Ayanami1314/swe-pruner)]

- **[LCM: Lossless Context Management](https://papers.voltropy.com/LCM)**
    [[code](https://github.com/Martian-Engineering/lossless-claw)]

- **[CL-bench: A Benchmark for Context Learning](https://arxiv.org/abs/2602.03587)**
    [[code](https://github.com/Tencent-Hunyuan/CL-bench)]

- **[Self-Harness: Harnesses That Improve Themselves](https://arxiv.org/abs/2606.09498)**
    [[code](https://github.com/qzzqzzb/Self-Harness)]

- [Self-Improvement Memory Enables Continual Recursive Self-Improvement](https://arxiv.org/abs/2611.18856)

- [Recursive Harness Distillation across Agents for Robot Manipulation](https://arxiv.org/abs/2609.33378)
    [[proj](https://seungyeon.me/RHD/)]

- [Is Grep All You Need? How Agent Harnesses Reshape Agentic Search](https://arxiv.org/abs/2605.15184)

- [M\*: Every Task Deserves Its Own Memory Harness](https://arxiv.org/abs/2604.11811)

#### 🗓️ 2025

- **[Recursive Language Models](https://arxiv.org/abs/2512.24601)**
    [[code](https://github.com/alexzhang13/rlm)]
    [[model](https://huggingface.co/mit-oasys/rlm-qwen3-8b-v0.1)]

- **[Everything is Context: Agentic File System Abstraction for Context Engineering](https://arxiv.org/abs/2512.05470)**
    [[code](https://github.com/AIGNE-io/aigne-framework)]

- **[AgentFold: Long-Horizon Web Agents with Proactive Context Management](https://arxiv.org/abs/2510.24699)**
    [[code](https://github.com/Alibaba-NLP/DeepResearch)]

- **[ACON: Optimizing Context Compression for Long-horizon LLM Agents](https://arxiv.org/abs/2510.00615)**
    [[code](https://github.com/microsoft/acon)]

- [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618)

## 🔬 Papers - Memory in Cognitive Science and Neural Science

#### 🗓️ 2026

- **[Neural Subspaces Encode Sequential Working Memory without Detectable Neural Sequences](https://www.nature.com/articles/s41467-026-78895-x)**
    [[code](https://github.com/asantoangles/geometry_working_memory)]

- **[A Split Attractor Design for Rapidly Writing a Navigational Goal](https://www.nature.com/articles/s41586-026-11144-9)**
    [[code](https://github.com/nagellab/Lanzetal2025)]

- **[The Geometry of Forgetting](https://arxiv.org/abs/2604.06222)**
    [[code](https://github.com/Dynamis-Labs/hide-project)]

- **[A Neural Network Model of Free Recall Learns Multiple Memory Strategies](https://www.nature.com/articles/s42256-026-01274-0)**
    [[code](https://github.com/Veritaria/rnn-free-recall)]

- [Subspace Communication in the Hippocampal–Retrosplenial Axis](https://www.nature.com/articles/s41586-026-10481-z)

- [A Neural State Space for Episodic Memories](https://www.cell.com/trends/cognitive-sciences/fulltext/S1364-6613(25)00284-0)

- [Dopaminergic Processes Predict Temporal Distortions in Event Memory](https://www.nature.com/articles/s41467-026-69950-8)

- [Awareness as the Heart of Working Memory](https://www.sciencedirect.com/science/article/pii/S1364661326000756)

- [Neural Activations and Representations during Episodic versus Semantic Memory Retrieval](https://www.nature.com/articles/s41562-025-02390-4)

- [Distinct Neuronal Populations in the Human Brain Combine Content and Context](https://www.nature.com/articles/s41586-025-09910-2)

#### 🗓️ 2025

- [The Memory Paradox: Why Our Brains Need Knowledge in an Age of AI](https://arxiv.org/abs/2506.11015)

- [Neural Population Activity for Memory: Properties, Computations, and Codes](https://www.cell.com/neuron/fulltext/S0896-6273(25)00854-2)

- [How Prediction Error Drives Memory Updating: Role of Locus Coeruleus–Hippocampal Interactions](https://www.cell.com/trends/neurosciences/abstract/S0166-2236(25)00189-4)

- [Towards Large Language Models with Human-Like Episodic Memory](https://www.cell.com/trends/cognitive-sciences/abstract/S1364-6613(25)00179-2)

#### 🗓️ 2024

- [A Generative Model of Memory Construction and Consolidation](https://www.nature.com/articles/s41562-023-01799-z)

---

## 🔒 Memory Security & Defense

- **[Agent Memory Guard](https://owasp.org/www-project-agent-memory-guard/)**
    [[code](https://github.com/OWASP/www-project-agent-memory-guard)]
    _OWASP runtime defense layer that screens agent memory writes for poisoning: multi-layer validation with semantic anomaly detection, entropy scoring, and provenance verification._

- [From Untrusted Input to Trusted Memory: A Systematic Study of Memory Poisoning Attacks in LLM Agents](https://arxiv.org/abs/2606.04329)
    (The MPBench Paper)

- **[inspeximus (formerly mnemo) poisoning probes](https://github.com/DanceNitra/agora/tree/main/research/probes)**
    [[attack](https://github.com/DanceNitra/agora/blob/main/research/probes/memory_defense_layer_probe.py)]
    [[defense](https://github.com/DanceNitra/agora/blob/main/research/probes/memory_gate_defense_probe.py)]
    _Runnable probe scripts demonstrating that provenance written into a memory record is forgeable, and that a retrieval-time corroboration gate raises the cost of memory-poisoning attacks._

- **[Mnemosyne (by rsh1k)](https://github.com/rsh1k/mnemosyne)**
    [[code](https://github.com/rsh1k/mnemosyne)]
    _Gateway guarding agent memory reads and writes: provenance-based trust tiers keep non-trusted content off instruction surfaces; injection and obfuscation detectors, HMAC-signed records, hash-chained audit log._

- **[Securing LLM-Agent Long-Term Memory Against Poisoning: Non-Malleable, Origin-Bound Authority with Machine-Checked Guarantees](https://arxiv.org/abs/2606.24322)** (TMA-NM)
    [[code](https://github.com/yedidel/mem-inv-bench)]
    [[data](https://huggingface.co/datasets/anonymos-2321135/MEM-INV-Bench)]

- **[MAQS — Memory Architecture Quality Standard](https://github.com/alexk202/memory-architecture-standard)**
    [[spec](https://github.com/alexk202/memory-architecture-standard/blob/main/STANDARD.md)]
    _Audit checklist for long-term memory in LLM agents: 96 items with CRIT/IMP/REC criticality covering data loss, poisoning, leakage and growth, incident-derived per the author; EN/RU._

- **[MAQS-Way](https://github.com/alexk202/maqs-way)**
    [[spec](https://github.com/alexk202/maqs-way/blob/main/SPEC.md)]
    [[eval](https://github.com/alexk202/maqs-way/blob/v0.3/evals/results/p4_mem0_isolation_report.json)]
    _Specification connecting memory policies to implementation and verification: machine-readable canon, schemas, conformance vectors, pinned stub-model behavioral isolation test on Mem0 (self-reported)._

- **[Memory Poisoning Lab](https://github.com/RishabhPande/memory-poison-lab)**
    [[code](https://github.com/RishabhPande/memory-poison-lab)]
    [[demo](https://rishabhpande.github.io/memory-poison-lab/)]
    _Local test range replaying six synthetic memory-poisoning attacks against a scripted agent on three memory backends, with write screening, origin-aware recall and conflict-scoped repair._

- **[Agent Memory Is a Surface for Endogenous Authorization Laundering](https://arxiv.org/abs/2609.01836)**
    (The EAL-Bench Paper)
    [[code](https://github.com/tommasocerruti/eal-bench)]
    _Benchmark of whether errors in an agent's own stored permissions lead it to take unauthorized actions, with no external attack._

- **[Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents](https://arxiv.org/abs/2612.07857)**
    [[code](https://github.com/yagobski/EvoPrivacy)]
    _Measures how notes and procedures learned under one authorization context raise policy-denied disclosures in others, with no attacker, and confines them by source policy key._

---

## 📰 Articles

#### 🗓️ 2026

- [The Bitter Lesson for Agent Memory, Part 2: Generating Retrieval Algorithms at Test Time](https://hatchery.build/blog/generating-retrieval-algorithms-at-test-time)

- [Agent Memory Over MCP: Resources vs Tools, Who Decides What Is Remembered](https://alexi.sh/ai/agent-memory-mcp-resources-2026)

- [How useful is Holographic Memory in Hermes?](https://notesfromtheloop.com/blog/how-useful-is-holographic-memory-in-hermes/)

- [The Bitter Lesson for Agent Memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

- [One Brain, Many Agents: A Reviewed Memory Shared by Claude Code and Codex](https://mm7382.github.io/pec-ai-agent-training/journal-one-brain-many-agents-deep-dive.html)

- [Harness Engineering for Self-Improvement](https://lilianweng.github.io/posts/2026-07-04-harness/)

- [221 Agents: Multi-Agent Coordination Lessons](https://web.archive.org/web/20260427040129/https://blog.kinthai.ai/221-agents-multi-agent-coordination-lessons) (archived; original site currently unreachable)

- [OpenClaw Multi-Tenancy: Why VM-Per-User Does Not Scale](https://web.archive.org/web/20260429092735/https://blog.kinthai.ai/openclaw-multi-tenancy-why-vm-per-user-doesnt-scale) (archived; original site currently unreachable)

#### 🗓️ 2025

- [Survey of AI Agent Memory Frameworks](https://www.graphlit.com/blog/survey-of-ai-agent-memory-frameworks)

#### 🗓️ 2024

- [Memory in Language Model-Enabled Agents](https://yuweisunn.github.io/blog-1-06-24.html)

- [Mastering LLM Memory: A Comprehensive Guide](https://www.strongly.ai/blog/mastering-llm-memory-a-comprehensive-guide.html)

#### 🗓️ 2023

- [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)

---

## 👥 Workshops

#### 🗓️ 2027

- [ICLR 2027](https://iclr.cc/Conferences/2027): [The Second Workshop on Memory for LLM-Based Agentic Systems (MemAgents)](https://sites.google.com/view/memagents2027)

#### 🗓️ 2026

- [NeurIPS 2026](https://neurips.cc/Conferences/2026): [Workshop on Personalized, Aligned, Long-Term Memory for AI Systems (PALM)](https://palm-neurips-2026.github.io/)
- [CoRL 2026](https://2026.corl.org/): [Workshop on Memory for Robot Foundation Models (RoboMem)](https://corl2026-memory.github.io/)
  [[schedule](https://corl2026-memory.github.io/#schedule)]
- [ICLR 2026](https://iclr.cc/Conferences/2026): [Workshop on Memory for LLM-Based Agentic Systems (MemAgents)](https://sites.google.com/view/memagent-iclr26/)
  [[proceedings](https://openreview.net/group?id=ICLR.cc/2026/Workshop/MemAgent)]

#### 🗓️ 2025

- [ACL 2025](https://2025.aclweb.org/): [The First Workshop on Large Language Model Memorization (L2M2)](https://sites.google.com/view/memorization-workshop)
  [[proceedings](https://aclanthology.org/volumes/2025.l2m2-1/)]

---

## 📑 Citation

To cite this collection itself, use the metadata in [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this repository" button), or:

```bibtex
@misc{zhang2025awesomeagentmemory,
        author = {Zhang, Dell and Sun, Changzhi and Luo, Jixiang and Chen, Xiangyu and Li, Xuelong},
        title = {Awesome Agent Memory: Curated Systems, Benchmarks, and Papers on Memory for {LLMs}/{MLLMs}},
        year = {2025},
        howpublished = {\url{https://github.com/TeleAI-UAGI/Awesome-Agent-Memory}}
}
```

This list grew out of the maintainers' SIGIR-AP 2025 tutorial, which you can cite as the related publication:

```bibtex
@inproceedings{zhangConversationalAgentsRAG2025,
        author = {Zhang, Dell and Feng, Yue and Liu, Haiming and Sun, Changzhi and Luo, Jixiang and Chen, Xiangyu and Li, Xuelong},
        title = {Conversational Agents: From {RAG} to {LTM}},
        year = {2025},
        isbn = {9798400722189},
        doi = {10.1145/3767695.3769671},
        booktitle = {Proceedings of the 2025 Annual International ACM SIGIR Conference on Research and Development in Information Retrieval in the Asia Pacific Region (SIGIR-AP)},
        pages = {447–452},
        location = {China}
}
```

---

## Star History

<a href="https://github.com/TeleAI-UAGI/Awesome-Agent-Memory/stargazers"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/star-history-dark.svg">
  <img alt="Star history chart of TeleAI-UAGI/Awesome-Agent-Memory" src="assets/star-history-light.svg">
</picture></a>

<sub>Regenerated weekly by [a scheduled workflow](.github/workflows/star-history.yml); the previous [star-history.com](https://www.star-history.com/) live chart broke when GitHub restricted the stargazers API to repo admins and collaborators in June 2026.</sub>

---

<div align="center">

**If you find this page helpful, please give it a ⭐️ — starring also keeps updates in your GitHub feed.**

Made with ❤️ by [Bloo-Mind AI Ltd](https://www.bloo-mind.ai/) and the Ubiquitous AGI team at TeleAI.

</div>

<div align="center" style="margin-top: 10px;">
    <a href="https://www.bloo-mind.ai/"><img src="assets/bloo-mind.png" alt="Bloo-Mind Logo" width="120px" /></a>
    &nbsp;&nbsp;&nbsp;
    <img src="assets/TeleAI.png" alt="TeleAI Logo" width="120px" />
</div>
