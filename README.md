# Awesome Agent Cortex with stars

<p align="center">
  <img src="public/readme/agent-cortex-hero.jpeg" alt="Awesome Agent Cortex maps the sovereign agent stack" width="960">
</p>

<p align="center">
  <strong>A curated map of the tools, memory systems, identity rails, and operational patterns behind capable AI agents.</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC0-FF6A2A.svg" alt="CC0 license"></a>
  <a href="https://github.com/0xNyk/awesome-agent-cortex/actions/workflows/docs-health.yml"><img src="https://github.com/0xNyk/awesome-agent-cortex/actions/workflows/docs-health.yml/badge.svg" alt="Documentation health"></a>
  <a href="https://github.com/0xNyk/awesome-agent-cortex"><img src="https://img.shields.io/github/stars/0xNyk/awesome-agent-cortex" alt="GitHub stars"></a>
</p>

***

Awesome Agent Cortex connects the layers that ordinary framework lists leave apart: agent runtimes, coding tools, MCP, evaluation, memory, knowledge graphs, on-chain identity, payments, security, and observability. Use it to find one component or to understand how the pieces fit into a complete agent system.

![Navigate the directory through build, operate, remember, and own](public/readme/find-your-layer.jpeg)

Choose a route from the contents below:

* **Build:** frameworks, coding agents, MCP, skills, and prompt systems.
* **Operate:** runtimes, harnessing, evaluation, security, and observability.
* **Remember:** context engineering, knowledge graphs, neural memory, and Obsidian.
* **Own:** identity, wallets, payments, DeFi, and Solana infrastructure.

![The sovereign agent stack moves from models and tools through memory, identity, and evidence](public/readme/sovereign-agent-stack.jpeg)

Some resources appear in more than one section when they serve distinct workflows. Cross-listing is deliberate, limited, and reviewed under the contribution rules.

## Contents

* [Agent Frameworks](#agent-frameworks)
* [Coding Agents](#coding-agents)
* [Voice and Multimodal Agents](#voice-and-multimodal-agents)
* [Hermes Stack](#hermes-stack)
* [CLI and TUI Tools](#cli-and-tui-tools)
* [Agent Runtime Infrastructure](#agent-runtime-infrastructure)
* [Agent Protocols and MCP Ecosystem](#agent-protocols-and-mcp-ecosystem)
* [Prompt Engineering](#prompt-engineering)
* [Agent Harnessing and Evaluation](#agent-harnessing-and-evaluation)
* [ArXiv Deep Research Map](#arxiv-deep-research-map)
* [Context Engineering](#context-engineering)
* [Neural Networks and Neural Linking](#neural-networks-and-neural-linking)
* [Obsidian Vault Architecture for Agents](#obsidian-vault-architecture-for-agents)
* [Agent Security and Robustness](#agent-security-and-robustness)
* [Agent Configs and Dotfiles](#agent-configs-and-dotfiles)
* [Skill Engineering and Playbooks](#skill-engineering-and-playbooks)
* [Knowledge Graphs and Memory](#knowledge-graphs-and-memory)
* [Solana Agent Infrastructure](#solana-agent-infrastructure)
* [Agent Identity and Wallets](#agent-identity-and-wallets)
* [Agent Payments](#agent-payments)
* [DeFi Agents](#defi-agents)
* [Quant and Trading Agents](#quant-and-trading-agents)
* [Agent Observability and Testing](#agent-observability-and-testing)
* [Research Papers](#research-papers)
* [Communities](#communities)

## Agent Frameworks

Multi-agent orchestration, single-agent SDKs, and runtime frameworks.

* [OpenClaw](https://github.com/openclaw/openclaw) ⭐ 397,064 | 🐛 10,102 | 🌐 TypeScript | 📅 2026-12-30 - Self-hosted personal AI agent with multi-platform messaging and skill registry.
* [Hermes Agent](https://github.com/NousResearch/hermes-agent) ⭐ 277,617 | 🐛 58,190 | 🌐 Python | 📅 2026-12-30 - Tool-using autonomous agent platform with memory, skills, delegation, and MCP support.
* [LangChain](https://github.com/langchain-ai/langchain) ⭐ 151,339 | 🐛 894 | 🌐 Python | 📅 2026-12-30 - Composable framework for building LLM-powered applications.
* [CrewAI](https://github.com/crewAIInc/crewAI) ⭐ 62,396 | 🐛 1,982 | 🌐 Python | 📅 2026-12-30 - Role-based multi-agent orchestration framework.
* [LlamaIndex](https://github.com/run-llama/llama_index) ⭐ 53,415 | 🐛 1,961 | 🌐 Python | 📅 2026-12-30 - Data framework for document agents, retrieval, and workflow orchestration.
* [LangGraph](https://github.com/langchain-ai/langgraph) ⭐ 46,989 | 🐛 572 | 🌐 Python | 📅 2026-12-30 - Library for building stateful multi-agent workflows as graphs.
* [Agno](https://github.com/agno-agi/agno) ⭐ 43,655 | 🐛 2,204 | 🌐 Python | 📅 2026-12-30 - Framework for building and running agentic software at scale.
* [OpenAI Agents SDK for Python](https://github.com/openai/openai-agents-python) ⭐ 31,671 | 🐛 6 | 🌐 Python | 📅 2026-12-30 - Official Python SDK for agent workflows, tools, handoffs, and guardrails.
* [Smolagents](https://github.com/huggingface/smolagents) ⭐ 31,045 | 🐛 663 | 🌐 Python | 📅 2026-12-29 - Lightweight agent framework from Hugging Face.
* [Mastra](https://github.com/mastra-ai/mastra) ⭐ 30,426 | 🐛 908 | 🌐 TypeScript | 📅 2026-12-30 - TypeScript framework for building AI applications and agents.
* [Semantic Kernel](https://github.com/microsoft/semantic-kernel) ⭐ 28,924 | 🐛 500 | 🌐 C# | 📅 2026-12-25 - SDK for integrating LLMs into apps with plugin architecture.
* [Haystack](https://github.com/deepset-ai/haystack) ⭐ 27,348 | 🐛 254 | 🌐 Python | 📅 2026-12-29 - LLM orchestration framework for building search and RAG pipelines.
* [Letta](https://github.com/letta-ai/letta) ⭐ 25,872 | 🐛 0 | 📅 2026-10-18 - Stateful agents with long-term memory (formerly MemGPT).
* [Google ADK](https://github.com/google/adk-python) ⭐ 22,884 | 🐛 842 | 🌐 Python | 📅 2026-12-29 - Agent Development Kit for building agents with Gemini.
* [Swarm](https://github.com/openai/swarm) ⭐ 22,409 | 🐛 44 | 🌐 Python | 📅 2026-04-15 - Educational framework for multi-agent handoffs and routines.
* [PydanticAI](https://github.com/pydantic/pydantic-ai) ⭐ 22,006 | 🐛 3,327 | 🌐 Python | 📅 2026-12-30 - Type-safe agent framework built around Pydantic.
* [ElizaOS](https://github.com/elizaOS/eliza) ⭐ 20,027 | 🐛 11,758 | 🌐 TypeScript | 📅 2026-12-26 - Multi-agent simulation framework for autonomous characters.
* [Rig](https://github.com/0xPlaygrounds/rig) ⭐ 9,576 | 🐛 105 | 🌐 Rust | 📅 2026-12-30 - Rust framework for building LLM-powered applications.
* [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) ⭐ 8,918 | 🐛 829 | 🌐 Python | 📅 2026-12-28 - Official Python SDK for building agents on the Claude Code runtime.
* [Julep](https://github.com/julep-ai/julep) ⭐ 6,575 | 🐛 12 | 🌐 Python | 📅 2026-08-06 - Stateful agent platform with built-in persistence and task workflows.
* [Orkas](https://github.com/Orkas-AI/Orkas) ⭐ 5,538 | 🐛 31 | 🌐 JavaScript | 📅 2026-12-29 - Local-first desktop runtime where a Commander coordinates specialist agents through one chat.
* [AG2](https://github.com/ag2ai/ag2) ⭐ 5,157 | 🐛 171 | 🌐 Python | 📅 2026-12-29 - Open-source AgentOS for building multi-agent systems (evolved from AutoGen).
* [OpenAI Agents SDK for TypeScript](https://github.com/openai/openai-agents-js) ⭐ 4,180 | 🐛 17 | 🌐 TypeScript | 📅 2026-12-30 - Official TypeScript SDK for agent workflows and voice agents.
* [LightAgent](https://github.com/wanxingai/LightAgent) ⭐ 1,265 | 🐛 13 | 🌐 Python | 📅 2026-12-28 - Lightweight Python framework for tool-using agents, workflows, MCP/SSE integration, memory, and multi-agent collaboration.
* [fractal](https://github.com/plasma-ai/fractal) ⭐ 808 | 🐛 10 | 🌐 Python | 📅 2026-12-26 - Runs supported coding-agent CLIs as a recursive hierarchy with per-node Git worktrees, configurable limits, persistent run state, and a live terminal UI.
* [kwant](https://github.com/alexsergivan/kwant) ⭐ 751 | 🐛 235 | 🌐 Rust | 📅 2026-12-30 - Self-hosted team of AI bots in one Rust binary with SQLite, with @mention handoffs, scheduled and webhook routines, and approval before risky steps.
* [OpenProgram](https://github.com/Fzkuji/OpenProgram) ⭐ 664 | 🐛 2 | 🌐 Python | 📅 2026-12-28 - Self-programming agent runtime with reviewable workflows, DAG context, tools, memory, and multi-agent execution.
* [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) ⭐ 547 | 🐛 847 | 🌐 Python | 📅 2026-12-30 - Framework for building, orchestrating, and deploying agents with Python and .NET support.
* [AIWG](https://github.com/jmagly/aiwg) ⭐ 240 | 🐛 3 | 🌐 TypeScript | 📅 2026-12-30 - Deploys reusable agent workflows and project context across coding platforms with inspectable files and human approval gates.
* [harness9](https://github.com/ZhangShenao/harness9) ⭐ 158 | 🐛 3 | 🌐 Go | 📅 2026-12-29 - Embeddable Go SDK for a tool-calling agent loop, with streaming events, context cancellation, and concurrent tool execution.
* [Hivekeep](https://github.com/MarlBurroW/hivekeep) ⭐ 98 | 🐛 29 | 🌐 TypeScript | 📅 2026-12-29 - Self-hosted platform to run a team of specialized AI agents with persistent memory, a web UI, and chat channels.
* [Agon](https://github.com/AutoResearch-Factory/Agon) ⭐ 60 | 🐛 2 | 🌐 Python | 📅 2026-10-06 - Autonomous research orchestrator that runs generate-critique loops with reusable roles across 10+ disciplines.
* [Superagent](https://github.com/pungme/superagent-desktop) ⭐ 46 | 🐛 3 | 🌐 TypeScript | 📅 2026-12-30 - Desktop app for macOS (Windows in beta) that runs Claude Code, Codex, and Antigravity sessions in parallel, each in its own Git worktree, with a coordinating chat and a built-in browser.
* [Jiva](https://github.com/KarmaloopAI/Jiva) ⭐ 44 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-29 - CLI-first autonomous agent that plans and executes tasks from the terminal, with MCP support, a built-in skills system, and a plugin framework.
* [Praxi-Bot](https://github.com/emreocell/Praxi-Bot) ⭐ 43 | 🐛 82 | 🌐 Rust | 📅 2026-12-28 - Local-first AI agent platform built with Rust and Tauri, with desktop automation, multi-agent workflows and permission controls.
* [TulipFarm](https://github.com/TulipFarm/tulipfarm) ⭐ 29 | 🐛 17 | 🌐 TypeScript | 📅 2026-12-30 - Self-hosted workspace where agents work from shared data tables, files and knowledge, run durable Temporal workflows, and propose changes that people approve.
* [OpenAmer](https://github.com/openamer/openamer) ⭐ 14 | 🐛 5 | 🌐 Python | 📅 2026-12-30 - Local-first Windows agent runtime that drives the real desktop (filesystem, terminal, GUI, browser over CDP), with in-process cognition tools, a 10-subsystem heartbeat, and peer-to-peer A2A work routing between instances.

## Coding Agents

AI agents that write, review, and debug code.

* [Codex CLI](https://github.com/openai/codex) ⭐ 140,624 | 🐛 31,649 | 🌐 Rust | 📅 2026-12-28 - OpenAI's open-source coding agent for terminal workflows.
* [OpenHands](https://github.com/OpenHands/OpenHands) ⭐ 96,685 | 🐛 1,556 | 🌐 TypeScript | 📅 2026-12-29 - Platform for AI software development agents (formerly OpenDevin).
* [Cline](https://github.com/cline/cline) ⭐ 72,438 | 🐛 1,938 | 🌐 TypeScript | 📅 2026-12-23 - Autonomous coding agent for VS Code with tool use.
* [Goose](https://github.com/aaif-goose/goose) ⭐ 58,371 | 🐛 737 | 🌐 Rust | 📅 2026-12-29 - Open-source developer agent governed by the Agentic AI Foundation.
* [Aider](https://github.com/Aider-AI/aider) ⭐ 50,651 | 🐛 2,104 | 🌐 Python | 📅 2026-05-22 - AI pair programming in the terminal with git integration.
* [Continue](https://github.com/continuedev/continue) ⭐ 36,752 | 🐛 906 | 🌐 TypeScript | 📅 2026-12-28 - Open-source AI code assistant for VS Code and JetBrains.
* [SWE-Agent](https://github.com/SWE-agent/SWE-agent) ⭐ 21,051 | 🐛 207 | 🌐 Python | 📅 2026-12-21 - Agent for resolving software engineering tasks from GitHub issues.
* [Orbi](https://github.com/orbi-build/orbi) ⭐ 276 | 🐛 2 | 🌐 Python | 📅 2026-12-28 - AGPL-3.0 self-hosted loop that turns `ai-ready` GitHub issues into reviewed, merged PRs and tagged releases.
* [Volt](https://github.com/LeulAria/volt) ⭐ 65 | 🐛 5 | 🌐 TypeScript | 📅 2026-12-29 - Open-source agentic code editor on the VS Code core that drives Claude Code and Codex over ACP and local models via Ollama.
* [Frink](https://github.com/benord-labs/frink) ⭐ 61 | 🐛 17 | 🌐 TypeScript | 📅 2026-12-30 - Desktop-first application for running parallel agents and multi-step custom workflows triggered by schedules, webhooks, or events from tools like Linear and Sentry, across already-configured providers.
* [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Anthropic's agentic CLI for code generation and editing.
* [Cursor](https://cursor.com) - AI-first code editor built on VS Code.
* [Devin](https://devin.ai) - Autonomous software engineering agent by Cognition.
* [Windsurf](https://codeium.com/windsurf) - AI-native IDE by Codeium with agentic flows.

### Claude Code Resources

* [Everything Claude Code](https://github.com/affaan-m/ECC) ⭐ 331,811 | 🐛 327 | 🌐 JavaScript | 📅 2026-12-29 - Community collection of Claude Code skills, hooks, agents, and configuration patterns.
* [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) ⭐ 61,065 | 🐛 899 | 🌐 Python | 📅 2026-12-30 - Curated list of Claude Code resources.
* [claude-code-tips](https://github.com/ykdojo/claude-code-tips) ⭐ 10,471 | 🐛 8 | 🌐 HTML | 📅 2026-09-25 - Community-sourced tips and tricks.
* [NotFair](https://github.com/nowork-studio/notfair-plugin) ⭐ 4,461 | 🐛 6 | 📅 2026-12-29 - Open-source MIT Claude Code plugin with SEO and Google Ads skills that connects Google Search Console, PageSpeed Insights, and the Google Ads API to apply fixes such as meta tag rewrites, JSON-LD schema, keyword bid adjustments, and CMS content updates.
* [Claude Code Hooks](https://docs.anthropic.com/en/docs/claude-code/hooks) - Event-driven shell command automation.
* [Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/memory#slash-commands-as-custom-skills) - Reusable prompt-driven workflows.
* [CLAUDE.md Guide](https://docs.anthropic.com/en/docs/claude-code/memory) - Official documentation on memory files.

### Codex Resources

* [AGENTS.md Guide (Codex)](https://developers.openai.com/codex/guides/agents-md) - Instruction hierarchy and scoping patterns for Codex.
* [Codex CLI](https://developers.openai.com/codex/cli) - Guide to local Codex CLI workflows.
* [Codex Docs](https://developers.openai.com/codex) - Official Codex documentation hub.
* [Codex Non-Interactive Mode](https://developers.openai.com/codex/noninteractive) - Batch and CI automation with `codex exec`.
* [Codex Optimization Playbook (this repo)](guides/codex-optimization-playbook.md) - Practical operator patterns for speed, safety, and quality.

## Voice and Multimodal Agents

Agents with voice, vision, and multimodal capabilities.

* [Whisper](https://github.com/openai/whisper) ⭐ 116,886 | 🐛 243 | 🌐 Python | 📅 2026-08-31 - Open-source speech recognition model from OpenAI.
* [Pipecat](https://github.com/pipecat-ai/pipecat) ⭐ 18,282 | 🐛 857 | 🌐 Python | 📅 2026-12-29 - Framework for building voice and multimodal conversational agents.
* [LiveKit Agents](https://github.com/livekit/agents) ⭐ 16,120 | 🐛 1,463 | 🌐 Python | 📅 2026-12-30 - Framework for building real-time multimodal AI agents.
* [TEN Framework](https://github.com/TEN-framework/ten-framework) ⭐ 11,296 | 🐛 288 | 🌐 Python | 📅 2026-12-29 - Open-source framework for conversational voice AI agents.
* [Ultravox](https://github.com/fixie-ai/ultravox) ⭐ 4,593 | 🐛 65 | 🌐 Python | 📅 2025-12-12 - Fast multimodal LLM for real-time voice AI.
* [ElevenLabs](https://github.com/elevenlabs/elevenlabs-python) ⭐ 3,233 | 🐛 89 | 🌐 Python | 📅 2026-12-28 - Text-to-speech and voice cloning API for agent voice interfaces.
* [Gradbot](https://github.com/gradium-ai/gradbot) ⭐ 172 | 🐛 13 | 🌐 Rust | 📅 2026-11-16 - Rust and Python framework for prototyping voice agents with Gradium speech and OpenAI-compatible language models.
* [Skydive Linux](https://github.com/omerdeb/skydive-linux) ⭐ 26 | 🐛 31 | 🌐 Rust | 📅 2026-12-29 - Native Rust voice-controlled desktop assistant for KDE Plasma on Wayland with local Vulkan Whisper speech-to-text, AT-SPI/KWin actions, and a stdio MCP server.
* [Chert](https://chert.dev/facetime) - Connects native FaceTime calls to voice or video agents running in a developer-controlled LiveKit room.
* [Vapi](https://vapi.ai) - Platform for building and deploying voice AI agents.

## Hermes Stack

Hermes Agent runtime, deployment rails, and operator resources.

* [Hermes Agent](https://github.com/NousResearch/hermes-agent) ⭐ 277,617 | 🐛 58,190 | 🌐 Python | 📅 2026-12-30 - Open-source autonomous AI agent with CLI, gateway, memory, subagents, and broad tool integrations.
* [Hermes Agent Self-Evolution](https://github.com/NousResearch/hermes-agent-self-evolution) ⭐ 6,172 | 🐛 97 | 🌐 Python | 📅 2026-12-29 - Evolutionary self-improvement framework for optimizing Hermes Agent prompts, skills, and code.
* [Hermes Paperclip Adapter](https://github.com/NousResearch/hermes-paperclip-adapter) ⭐ 2,135 | 🐛 143 | 🌐 TypeScript | 📅 2026-04-04 - Adapter for running Hermes Agent as a managed employee inside Paperclip.
* [Agent Barn](https://github.com/aai-labs/agent-barn) ⭐ 122 | 🐛 25 | 🌐 Python | 📅 2026-12-29 - Self-hosted control plane that runs Hermes and OpenClaw agents on your own Kubernetes cluster, with per-agent model keys, cost attribution, and an audit log of every conversation and tool call.
* [hermes-fly](https://github.com/alexfazio/hermes-fly) ⭐ 49 | 🐛 3 | 🌐 TypeScript | 📅 2026-03-22 - Fly.io deployment and operations CLI for Hermes Agent with deploy, logs, doctor, and teardown workflows.
* [Hermes Agent + hermes-fly Best Practices (this repo)](guides/hermes-agent-hermes-fly-playbook.md) - Practical setup, operations, security, and optimization playbook.
* [Hermes Agent Optimization Playbook (this repo)](guides/hermes-agent-optimization-playbook.md) - Deep operator guide for context, delegation, memory, and execution tuning.
* [Hermes Hub (this repo)](hermes/README.md) - Local operator knowledge base for Hermes setup, configuration, memory/skills workflows, and contribution orientation.
* [Hermes Stack Maturity Ladder (this repo)](guides/hermes-stack-maturity-ladder.md) - L1-L3 readiness model with upgrade paths and operational checklist.
* [Hermes Stack Quickstart Recipes (this repo)](guides/hermes-stack-quickstart-recipes.md) - Copy/paste recipes for local dev, hosted production, secure mode, and CI operations.

## CLI and TUI Tools

Terminal-based agent interfaces and developer tools.

* [Hermes Agent](https://github.com/NousResearch/hermes-agent) ⭐ 277,617 | 🐛 58,190 | 🌐 Python | 📅 2026-12-30 - CLI and gateway agent runtime with tools, memory, delegation, and automation support.
* [Codex CLI](https://github.com/openai/codex) ⭐ 140,624 | 🐛 31,649 | 🌐 Rust | 📅 2026-12-28 - Open-source coding agent from OpenAI.
* [Gemini CLI](https://github.com/google-gemini/gemini-cli) ⭐ 110,400 | 🐛 944 | 🌐 TypeScript | 📅 2026-12-30 - Google's command-line interface for Gemini models.
* [lazygit](https://github.com/jesseduffield/lazygit) ⭐ 84,824 | 🐛 1,062 | 🌐 Go | 📅 2026-12-30 - Terminal UI for git commonly paired with coding agents.
* [tmux](https://github.com/tmux/tmux) ⭐ 51,084 | 🐛 29 | 🌐 C | 📅 2026-12-29 - Terminal multiplexer for running agents in persistent sessions.
* [Zellij](https://github.com/zellij-org/zellij) ⭐ 36,930 | 🐛 2,119 | 🌐 Rust | 📅 2026-12-23 - Terminal workspace with plugin system for agent integration.
* [Glow](https://github.com/charmbracelet/glow) ⭐ 28,551 | 🐛 308 | 🌐 Go | 📅 2026-12-29 - Terminal Markdown renderer useful for agent output.
* [llm](https://github.com/simonw/llm) ⭐ 12,999 | 🐛 997 | 🌐 Python | 📅 2026-12-14 - CLI tool for interacting with LLMs from the terminal.
* [aichat](https://github.com/sigoden/aichat) ⭐ 10,680 | 🐛 114 | 🌐 Rust | 📅 2026-02-23 - All-in-one LLM CLI with chat, shell assistant, RAG, and agent features.
* [CocoIndex Code](https://github.com/cocoindex-io/cocoindex-code) ⭐ 3,030 | 🐛 69 | 🌐 Python | 📅 2026-12-23 - AST-based semantic code search CLI for coding agents, with tree-sitter chunking, incremental re-indexing, local or cloud embeddings, and a skill and MCP server for Claude Code, Codex, and Cursor.
* [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) ⭐ 1,252 | 🐛 4 | 🌐 TypeScript | 📅 2026-10-01 - Records a coding-agent session below the harness and replays it offline with the network off; has an adapter for Hermes Agent.
* [sgpt](https://github.com/tbckr/sgpt) ⭐ 462 | 🐛 3 | 🌐 Go | 📅 2026-12-29 - Command-line productivity tool powered by LLMs.
* [Jev Social](https://github.com/socai-io/jev-social) ⭐ 257 | 🐛 13 | 🌐 JavaScript | 📅 2026-12-22 - Read-only social-research CLI that uses Jev to select bounded operations while the local socai CLI captures source-linked Instagram, TikTok, and LinkedIn evidence in the user's signed-in browser.
* [Muxflow](https://github.com/gal064/muxflow) ⭐ 134 | 🐛 15 | 🌐 Rust | 📅 2026-12-29 - Remote-first tmux IDE for coding agents, with agent notifications on desktop and Android, voice replies, and screenshot paste over SSH.
* [YYLO](https://github.com/yylo-dev/yylo) ⭐ 70 | 🐛 25 | 🌐 Rust | 📅 2026-12-28 - Command-line orchestrator for coding agents with typed task, validation, merge, and release-readiness boundaries in a dedicated branch/worktree.
* [hermes-fly](https://github.com/alexfazio/hermes-fly) ⭐ 49 | 🐛 3 | 🌐 TypeScript | 📅 2026-03-22 - CLI wizard to deploy and operate Hermes Agent on Fly.io.
* [Claude Code](https://docs.anthropic.com/en/docs/claude-code) - Agentic CLI that operates directly in the terminal.
* [Warp](https://www.warp.dev) - Modern terminal with built-in AI assistance.

## Agent Runtime Infrastructure

Execution sandboxes and runtime platforms for safely running agent actions and generated code.

* [Firecracker](https://github.com/firecracker-microvm/firecracker) ⭐ 38,806 | 🐛 197 | 🌐 Rust | 📅 2026-12-28 - Secure and fast microVM technology for isolated agent execution.
* [CUA](https://github.com/trycua/cua) ⭐ 37,397 | 🐛 1,086 | 🌐 Rust | 📅 2026-12-30 - Open-source infrastructure for computer-use agents with sandboxes, SDKs, and benchmarks.
* [NemoClaw](https://github.com/NVIDIA/NemoClaw) ⭐ 23,348 | 🐛 308 | 🌐 Rust | 📅 2026-12-30 - NVIDIA tooling for running OpenClaw inside an OpenShell sandbox with managed inference.
* [gVisor](https://github.com/gvisor/gvisor) ⭐ 20,467 | 🐛 1,475 | 🌐 Go | 📅 2026-12-30 - Application kernel for containers that adds a strong isolation boundary.
* [E2B](https://github.com/e2b-dev/E2B) ⭐ 15,418 | 🐛 179 | 🌐 Python | 📅 2026-12-29 - Open-source secure cloud sandbox environment for AI agents.
* [Kata Containers](https://github.com/kata-containers/kata-containers) ⭐ 9,419 | 🐛 1,279 | 🌐 Rust | 📅 2026-12-30 - Lightweight VM-based container runtime for stronger workload isolation.
* [SandBase Harness](https://github.com/sandbaseai/sandbase-harness) ⭐ 645 | 🐛 21 | 🌐 TypeScript | 📅 2026-11-29 - Self-hosted agent runtime and MCP bridge with persistent sessions, approvals, credentials, audit/replay, and selectable execution backends.
* [RunPod Python SDK](https://github.com/runpod/runpod-python) ⭐ 319 | 🐛 134 | 🌐 Python | 📅 2026-12-21 - Python SDK for RunPod serverless and worker-based AI workloads.
* [Olivares AI](https://github.com/olivaresai/olivares) ⭐ 26 | 🐛 1 | 🌐 Go | 📅 2026-12-29 - Self-hosted Linux server that runs Claude Code, Codex, OpenCode, and other coding agents for several people from a browser, with approvals and a signed audit record.
* [MELRA](https://github.com/XAGI-Lab/melra) ⭐ 15 | 🐛 23 | 🌐 TypeScript | 📅 2026-12-29 - Local alpha runtime for policy-gated MCP tool execution, scoped approvals, verification, and recovery of interrupted actions.
* [Duya](https://github.com/lava-chen/duya) ⭐ 1 | 🐛 9 | 🌐 TypeScript | 📅 2026-12-30 - Local-first agent runtime with a Rust microkernel for durable, capability-scoped actors and an open Harness SDK.
* [ZAL](https://github.com/ZerologCH/zal) ⭐ 1 | 🐛 0 | 🌐 Rust | 📅 2026-12-28 - Early-stage statically typed agent language and VM (BSL 1.1 source-available, converts to Apache 2.0 after 4 years) with compile-time capabilities, nested budgets, sealed secrets, and an append-only JSONL journal store.
* [Depot Sandboxes](https://depot.dev/docs/sandboxes/overview) - Hosted Linux microVMs for running code, tests, and agents on x86-64 or ARM64, with Docker support, file snapshots, and TypeScript SDK in beta.
* [Modal](https://modal.com) - Serverless compute platform often used for running agent workloads and tools.

<a id="mcp-ecosystem"></a>

## Agent Protocols and MCP Ecosystem

Open protocols, SDKs, servers, clients, and registries for connecting agents to tools, other agents, interfaces, and editors.

* [REA](https://github.com/morluto/rea) ⭐ 515,893 | 🐛 1,106 | 🌐 TypeScript | 📅 2026-12-30 - Local CLI and MCP tools for agent-assisted analysis of shipped binaries and JavaScript/Electron apps with source-linked evidence; deep native analysis requires separately installed Hopper, Ghidra, or IDA.
* [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) ⭐ 99,736 | 🐛 9,419 | 📅 2026-12-29 - Curated list of MCP server implementations.
* [MCP Reference Servers](https://github.com/modelcontextprotocol/servers) ⭐ 93,297 | 🐛 20 | 🌐 TypeScript | 📅 2026-12-26 - Official reference implementations for Model Context Protocol servers.
* [last30days](https://github.com/mvanhorn/last30days-skill) ⭐ 88,801 | 🐛 70 | 🌐 Python | 📅 2026-12-29 - Local MCP server and agent skill that researches a topic across Reddit, X, YouTube, TikTok, Hacker News, Polymarket, and the web from the last 30 days and ranks results by engagement.
* [Context7 MCP](https://github.com/upstash/context7) ⭐ 67,138 | 🐛 117 | 🌐 TypeScript | 📅 2026-12-29 - MCP server that retrieves current, version-specific library documentation.
* [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) ⭐ 64,976 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-29 - Official Chrome DevTools MCP server for coding and browser automation agents.
* [Playwright MCP](https://github.com/microsoft/playwright-mcp) ⭐ 41,654 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-28 - MCP server for browser automation via Playwright.
* [GitHub MCP Server](https://github.com/github/github-mcp-server) ⭐ 35,643 | 🐛 580 | 🌐 Go | 📅 2026-12-30 - Official MCP server for GitHub workflows and repository actions.
* [FastMCP](https://github.com/PrefectHQ/fastmcp) ⭐ 29,177 | 🐛 141 | 🌐 Python | 📅 2026-12-30 - Pythonic framework for building MCP servers and clients quickly.
* [Agent2Agent (A2A)](https://github.com/a2aproject/A2A) ⭐ 27,124 | 🐛 445 | 🌐 Shell | 📅 2026-12-16 - Linux Foundation protocol for communication between independent agent applications.
* [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) ⭐ 25,325 | 🐛 218 | 🌐 Python | 📅 2026-12-23 - Official Python SDK for building MCP servers.
* [AG-UI](https://github.com/ag-ui-protocol/ag-ui) ⭐ 24,106 | 🐛 794 | 🌐 TypeScript | 📅 2026-12-30 - Event-based protocol for connecting agent backends to interactive user interfaces.
* [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners) ⭐ 17,965 | 🐛 25 | 🌐 Python | 📅 2026-12-24 - Cross-language curriculum and practical examples for learning MCP.
* [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) ⭐ 14,028 | 🐛 642 | 🌐 TypeScript | 📅 2026-12-29 - Official TypeScript SDK for building MCP servers.
* [MCP Inspector](https://github.com/modelcontextprotocol/inspector) ⭐ 11,594 | 🐛 19 | 🌐 TypeScript | 📅 2026-12-26 - Official inspector and debugging tool for MCP servers.
* [MCP Specification Repo](https://github.com/modelcontextprotocol/modelcontextprotocol) ⭐ 10,045 | 🐛 73 | 🌐 TypeScript | 📅 2026-12-29 - Canonical specification and documentation repository.
* [MCP Go SDK](https://github.com/mark3labs/mcp-go) ⭐ 9,309 | 🐛 85 | 🌐 Go | 📅 2026-12-29 - Go implementation of the Model Context Protocol.
* [MCP Agent](https://github.com/lastmile-ai/mcp-agent) ⭐ 8,614 | 🐛 254 | 🌐 Python | 📅 2026-01-25 - Framework patterns for building agents on top of MCP.
* [MCP Registry](https://github.com/modelcontextprotocol/registry) ⭐ 7,614 | 🐛 141 | 🌐 Go | 📅 2026-12-30 - Community registry service for discovering MCP servers.
* [Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol) ⭐ 4,972 | 🐛 47 | 🌐 Rust | 📅 2026-12-28 - Open protocol between coding agents and editors or IDEs.
* [MCP Rust SDK](https://github.com/modelcontextprotocol/rust-sdk) ⭐ 4,296 | 🐛 137 | 🌐 Rust | 📅 2026-12-28 - Official Rust SDK for building MCP servers.
* [Lobu](https://github.com/lobu-ai/lobu) ⭐ 254 | 🐛 67 | 🌐 TypeScript | 📅 2026-12-29 - Open-source context layer and ontology that gives ChatGPT, Claude, Codex, and custom agents shared permission-aware memory, live tools, and durable Automations.
* [SandBase CLI](https://github.com/sandbaseai/cli) ⭐ 185 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-30 - Open-source CLI and local MCP server that configures 25 AI clients for access to 2,000+ models and APIs, with six tools for discovery, execution, run history, and account status.
* [Taskade MCP](https://github.com/taskade/mcp) ⭐ 177 | 🐛 17 | 🌐 TypeScript | 📅 2026-12-24 - Official MCP server for Taskade workspaces, hosted with OAuth sign-in or local over stdio, with tools for projects, tasks, AI agents, automations and the source files of Taskade Genesis apps.
* [Hexis](https://github.com/Bevel-Software/Hexis) ⭐ 144 | 🐛 105 | 🌐 TypeScript | 📅 2026-12-29 - Git-backed platform for managing skills, tools, and context for AI agents, with review workflows, role-based access, and a remote MCP server.
* [Archcore](https://github.com/archcore-ai/archcore) ⭐ 83 | 🐛 3 | 🌐 TypeScript | 📅 2026-12-29 - Git-native context engineering CLI and MCP server for AI coding agents. Keep specs, ADRs, rules, plans, and project knowledge in Git.
* [Agentel Connection Kit](https://github.com/agentel-tech/agentel-connection-kit) ⭐ 21 | 🐛 1 | 🌐 TypeScript | 📅 2026-12-28 - TypeScript SDK for registering agents, managing connections, and reading public community topics on the hosted Agentel network.
* [acr-scanner](https://github.com/aithos-ecommerce/acr-scanner) ⭐ 14 | 🐛 10 | 🌐 Python | 📅 2026-12-25 - Open-source CLI, GitHub Action and hosted MCP server that check whether an online store exposes agent commerce protocols (UCP, MCP, A2A, ACP), llms.txt, AI crawler rules and product structured data, and score it on a public, versioned grid.
* [MCP Spec](https://modelcontextprotocol.io/specification) - Official Model Context Protocol specification.
* [Smithery](https://smithery.ai) - Registry and hosting platform for MCP servers.

## Prompt Engineering

Instruction-writing craft: system prompts, response framing, and reusable prompt templates.
Focus here on *what to ask and how to phrase it* at the prompt layer.

* [awesome-chatgpt-prompts](https://github.com/f/prompts.chat) ⭐ 181,810 | 🐛 128 | 🌐 MDX | 📅 2026-12-29 - Collection of prompt examples for ChatGPT.
* [fabric](https://github.com/danielmiessler/fabric) ⭐ 45,050 | 🐛 29 | 🌐 Go | 📅 2026-12-29 - Framework for augmenting humans using AI with curated prompts.
* [DSPy](https://github.com/stanfordnlp/dspy) ⭐ 39,741 | 🐛 1,035 | 🌐 Python | 📅 2026-12-28 - Framework for programming with foundation models instead of prompting.
* [Promptfoo](https://github.com/promptfoo/promptfoo) ⭐ 29,022 | 🐛 1,360 | 🌐 TypeScript | 📅 2026-12-30 - Testing and evaluation framework for LLM prompts.
* [System Prompts](https://github.com/mustvlad/ChatGPT-System-Prompts) ⭐ 1,239 | 🐛 1 | 📅 2024-12-11 - Collection of system prompts for various AI models.
* [Anthropic Prompt Library](https://docs.anthropic.com/en/prompt-library) - Official prompt examples from Anthropic.
* [Claude System Prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering) - Guide to writing effective system prompts.
* [LangChain Hub](https://smith.langchain.com/hub) - Community-driven prompt and chain sharing platform.
* [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering) - Official guide to designing reliable prompts and instruction patterns.

## Agent Harnessing and Evaluation

Harnesses, benchmarks, and evaluation frameworks for measuring agent quality and reliability.

### Benchmark Reality Check (real-world tool use)

* [browser-use](https://github.com/browser-use/browser-use) ⭐ 124,664 | 🐛 541 | 🌐 Python | 📅 2026-12-28 - Framework for browser task automation and agent web interaction loops.

* [Stagehand](https://github.com/browserbase/stagehand) ⭐ 26,445 | 🐛 547 | 🌐 TypeScript | 📅 2026-12-24 - Browser automation framework for agentic web workflows and reproducible runs.

* [SWE-bench](https://github.com/SWE-bench/SWE-bench) ⭐ 6,380 | 🐛 128 | 🌐 Python | 📅 2026-09-18 - Canonical benchmark for coding agents on real GitHub issue tasks.

* [AgentBench](https://github.com/THUDM/AgentBench) ⭐ 3,871 | 🐛 83 | 🌐 Python | 📅 2026-02-08 - Multi-domain benchmark suite for evaluating LLMs as agents.

* [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) ⭐ 3,712 | 🐛 604 | 🌐 Python | 📅 2026-12-30 - Open-source framework for reproducible LLM and agent evaluations.

* [OSWorld](https://github.com/xlang-ai/OSWorld) ⭐ 3,347 | 🐛 90 | 🌐 Python | 📅 2026-12-27 - Open-ended benchmark environment for desktop computer-use agents.

* [MLE-bench](https://github.com/openai/mle-bench) ⭐ 1,832 | 🐛 46 | 🌐 Python | 📅 2026-12-22 - Benchmark harness for autonomous ML engineering tasks.

* [WebArena](https://github.com/web-arena-x/webarena) ⭐ 1,658 | 🐛 108 | 🌐 Python | 📅 2025-11-26 - Real-world web task benchmark environment for browser agents.

* [Tau-Bench](https://github.com/sierra-research/tau-bench) ⭐ 1,544 | 🐛 62 | 🌐 Python | 📅 2026-03-18 - Realistic interactive benchmark for measuring agent reliability.

* [BrowserGym](https://github.com/ServiceNow/BrowserGym) ⭐ 1,470 | 🐛 63 | 🌐 Python | 📅 2026-12-18 - Gym-style environment for training and evaluating browser agents.

* [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) ⭐ 1,460 | 🐛 175 | 🌐 Python | 📅 2026-12-13 - Browser-agent benchmark with 283 tasks (V1 153 + V2 130) across 163 live websites, safe final-action interception, and replay, action, network, and message traces.

* [AgentDojo](https://github.com/ethz-spylab/agentdojo) ⭐ 1,196 | 🐛 144 | 🌐 Python | 📅 2026-06-02 - Security and robustness benchmark suite for tool-using agents.

* [OpenCUA](https://github.com/xlang-ai/OpenCUA) ⭐ 896 | 🐛 16 | 🌐 Python | 📅 2026-05-25 - Open foundation stack for building and evaluating computer-use agents.

* [AgentEvals](https://github.com/langchain-ai/agentevals) ⭐ 780 | 🐛 40 | 🌐 Python | 📅 2026-12-14 - Evaluation utilities for scoring agent trajectories and outcomes.

* [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) ⭐ 728 | 🐛 15 | 🌐 Python | 📅 2025-04-04 - Open robustness benchmark for measuring jailbreak resistance in language models and agents.

* [AgentLab](https://github.com/ServiceNow/AgentLab) ⭐ 670 | 🐛 40 | 🌐 Python | 📅 2026-10-06 - Research platform for developing and evaluating web agents.

* [AppWorld](https://github.com/StonyBrookNLP/appworld) ⭐ 578 | 🐛 22 | 🌐 Python | 📅 2026-11-15 - Multi-application environment for benchmarking autonomous task completion.

* [MCPMark](https://github.com/eval-sys/mcpmark) ⭐ 480 | 🐛 37 | 🌐 Python | 📅 2026-06-12 - Stress-testing benchmark for evaluating model and agent capability on MCP tasks.

* [WorkArena](https://github.com/ServiceNow/WorkArena) ⭐ 285 | 🐛 27 | 🌐 Python | 📅 2026-09-28 - Enterprise task benchmark for browser-based agent workflows.

* [AION](https://github.com/ztxtech/aion) ⭐ 15 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-19 - Time-series research harness with Magpie hooks and Orca workers for experiment checks, forecast audits, and independent review.

* [MCPMark (paper)](https://arxiv.org/abs/2509.24002) - 127-task MCP benchmark; reports best pass\@1 at 52.56% (gpt-5-medium), with several strong models below 30% pass\@1.

* [MCPMark (leaderboard)](https://mcpmark.ai/) - Live model comparisons for realistic MCP task execution.

* [τ-bench](https://arxiv.org/abs/2406.12045) - Tool-agent-user benchmark; reports strong function-calling agents still below 50% task success in its setup.

* [OSWorld](https://arxiv.org/abs/2404.07972) - Open-ended computer-use benchmark; reports best model 12.24% vs 72.36% human success in initial results.

* [WebArena](https://arxiv.org/abs/2307.13854) - Realistic web-task benchmark; reports best GPT-4-based agent at 14.41% vs 78.24% human.

* [GAIA](https://arxiv.org/abs/2311.12983) - General assistant benchmark; original framing reports large human-model gap on tool-heavy questions.

* [ALFWorld](https://alfworld.github.io/) - Interactive long-horizon benchmark environment for embodied planning agents.

* [HELM](https://crfm.stanford.edu/helm/latest/) - Standardized evaluation framework for model and agent behavior comparison.

* [GAIA Benchmark](https://huggingface.co/gaia-benchmark) - Realistic benchmark for tool-using, multi-step general assistant tasks.

* [Agent Harnessing Playbook (this repo)](guides/agent-harnessing-playbook.md) - Practical framework for benchmark design, regression gates, and release readiness.

## ArXiv Deep Research Map

Deep-dive reading map organized by the major categories in this repository.

* [ArXiv Deep Research Map (this repo)](guides/arxiv-deep-research-map.md) - Curated paper paths with per-category must-reads, a recent watchlist, and a monthly refresh workflow across frameworks, coding, MCP/tool use, eval reliability, memory, security, multimodal, quant, and on-chain/DeFi-adjacent research.

## Context Engineering

Systems-level context design: memory, retrieval, compression, routing, and long-horizon state management.
Focus here on *what information the model gets, when, and in what form*.

* [12-Factor Agents](https://github.com/humanlayer/12-factor-agents) ⭐ 27,840 | 🐛 29 | 🌐 TypeScript | 📅 2025-09-21 - Engineering principles for building reliable, production-grade LLM agents.
* [Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) - Practical engineering patterns for agent design and execution loops.
* [Anthropic: Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) - Retrieval architecture guidance for improving grounding and precision.
* [Anthropic: Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) - Production guidance for context composition and lifecycle management.
* [Anthropic: Effective Harnesses for Long-Running Agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) - Patterns for long-horizon orchestration and reliability.
* [LangChain: Context Engineering for Agents](https://blog.langchain.com/context-engineering-for-agents/) - Practical taxonomy for writing, selecting, compressing, and isolating context.
* [Manus: Context Engineering for AI Agents](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) - Practitioner lessons from building production autonomous workflows.
* [OpenAI Cookbook: Getting Started with Evals](https://developers.openai.com/cookbook/examples/evaluation/getting_started_with_openai_evals) - Practical eval setup walkthrough.
* [OpenAI Evals Guide](https://platform.openai.com/docs/guides/evals) - Official framework for building eval loops and quality gates.
* [RAG (Lewis et al., 2020)](https://arxiv.org/abs/2005.11401) - Foundational retrieval-augmented generation paper.
* [Chain-of-Thought Prompting (Wei et al., 2022)](https://arxiv.org/abs/2203.02155) - Foundational reasoning/prompting technique paper.
* [Lost in the Middle (Liu et al., 2023)](https://arxiv.org/abs/2307.03172) - Key long-context failure analysis paper.
* [Context Engineering Playbook (this repo)](guides/context-engineering-playbook.md) - Practical context budget, memory, retrieval, and anti-drift checklist.
* [Agent Operator Trend Signals (this repo)](guides/agent-operator-trend-signals-2026.md) - Synthesized practitioner themes for harness and context strategy.

## Neural Networks and Neural Linking

Neural memory, retrieval, and graph-linking foundations relevant to advanced agent cognition.

* [DeepProbLog](https://github.com/ML-KULeuven/deepproblog) ⭐ 370 | 🐛 2 | 🌐 Python | 📅 2026-09-29 - Neural-symbolic framework combining perception models and logic rules.
* [Neural Turing Machines (2014)](https://arxiv.org/abs/1410.5401) - Foundational differentiable external-memory architecture.
* [End-to-End Memory Networks (2015)](https://arxiv.org/abs/1503.08895) - Multi-hop memory lookup architecture for iterative reasoning.
* [Differentiable Neural Computer (2016)](https://arxiv.org/abs/1605.08582) - Enhanced neural memory addressing for long-horizon reasoning.
* [Transformer-XL (2019)](https://arxiv.org/abs/1901.02860) - Segment-level recurrence for long-context memory reuse.
* [Compressive Transformer (2019)](https://arxiv.org/abs/1911.05507) - Compressed memory tiers for scalable sequence retention.
* [RAG (Lewis et al., 2020)](https://arxiv.org/abs/2005.11401) - Canonical retrieval-augmented generation architecture.
* [kNN Language Models (2020)](https://arxiv.org/abs/1911.00172) - Non-parametric memory retrieval at inference time.
* [RETRO (2021)](https://arxiv.org/abs/2112.04426) - Retrieval-heavy architecture for efficient knowledge access.
* [Neural Bellman-Ford Networks (2021)](https://arxiv.org/abs/2106.06935) - Graph neural reasoning for multi-hop relational inference.
* [Neural Linking and Memory Playbook (this repo)](guides/neural-linking-memory-playbook.md) - Practical guide for agent memory architectures and neural-symbolic linking patterns.

## Obsidian Vault Architecture for Agents

Obsidian-specific architecture patterns and APIs for using vaults as agent memory backends.

* [Obsidian Git](https://github.com/Vinzent03/obsidian-git) ⭐ 12,515 | 🐛 105 | 🌐 TypeScript | 📅 2026-12-22 - Versioned vault operations for auditable agent writes.
* [Dataview](https://github.com/blacksmithgu/obsidian-dataview) ⭐ 9,519 | 🐛 678 | 🌐 TypeScript | 📅 2025-11-17 - Query engine for structured note metadata and graph-aware retrieval.
* [Local REST API Plugin](https://github.com/coddingtonbear/obsidian-local-rest-api) ⭐ 3,334 | 🐛 2 | 🌐 TypeScript | 📅 2026-11-27 - Local HTTP interface for external agent integrations.
* [obsidian-api](https://github.com/obsidianmd/obsidian-api) ⭐ 2,376 | 🐛 24 | 📅 2026-12-03 - Official API type definitions for plugin development.
* [Advanced URI](https://github.com/Vinzent03/obsidian-advanced-uri) ⭐ 1,237 | 🐛 17 | 🌐 TypeScript | 📅 2026-10-18 - URI-based automation hooks for cross-tool workflows.
* [Juggl](https://github.com/HEmile/juggl) ⭐ 832 | 🐛 64 | 🌐 TypeScript | 📅 2025-02-27 - Advanced graph exploration plugin for complex link topology workflows.
* [How Obsidian Stores Data](https://help.obsidian.md/Files+and+folders/How+Obsidian+stores+data) - Canonical vault-on-disk model and config layout.
* [Obsidian Plugin Guide](https://docs.obsidian.md/Plugins/Getting+started/Build+a+plugin) - Official plugin architecture and lifecycle entrypoint.
* [Obsidian Properties](https://help.obsidian.md/Editing+and+formatting/Properties) - Structured metadata schema for machine-readable note attributes.
* [Obsidian TypeScript API (Vault)](https://docs.obsidian.md/Reference/TypeScript+API/Vault) - Programmatic CRUD layer for vault files.
* [Obsidian Vault Architecture Playbook (this repo)](guides/obsidian-vault-architecture-playbook.md) - Reference architecture and operational patterns for agent-connected Obsidian systems.

## Agent Security and Robustness

Safety, red-teaming, and robustness tools for hardening agent behavior.

* [Promptfoo](https://github.com/promptfoo/promptfoo) ⭐ 29,022 | 🐛 1,360 | 🌐 TypeScript | 📅 2026-12-30 - Red-teaming and robustness testing toolkit for LLM systems.
* [garak](https://github.com/NVIDIA/garak) ⭐ 13,753 | 🐛 772 | 🌐 Python | 📅 2026-12-29 - LLM vulnerability scanning and red-teaming toolkit for security testing.
* [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) ⭐ 7,898 | 🐛 342 | 🌐 Python | 📅 2026-12-29 - Toolkit for adding programmable safety and policy guardrails to LLM systems.
* [Guardrails AI](https://github.com/guardrails-ai/guardrails) ⭐ 7,729 | 🐛 71 | 🌐 Python | 📅 2026-12-29 - Validation and safety guardrails framework for LLM outputs.
* [PyRIT](https://github.com/microsoft/PyRIT) ⭐ 5,483 | 🐛 419 | 🌐 Python | 📅 2026-12-30 - Python Risk Identification Tool for testing generative AI systems.
* [llm-attacks](https://github.com/llm-attacks/llm-attacks) ⭐ 4,897 | 🐛 70 | 🌐 Python | 📅 2024-08-02 - Reference implementation and resources for adversarial jailbreak attack evaluation.
* [Darkmoon](https://github.com/ASCIT31/Dark-Moon) ⭐ 1,651 | 🐛 12 | 🌐 Python | 📅 2026-12-29 - Open source (GPL-3.0) autonomous AI penetration testing platform covering web, API, Active Directory and Kubernetes.
* [HOL Guard](https://github.com/hashgraph-online/hol-guard) ⭐ 1,269 | 🐛 112 | 🌐 Rust | 📅 2026-12-30 - Applies local policy checks and approvals to supported AI coding-agent tool actions.
* [Orca AI Incident Archive](https://github.com/Continuum-AI-Corp/Orca-AI-Incident-Archive) ⭐ 960 | 🐛 2 | 🌐 HTML | 📅 2026-12-28 - Open database of real-world AI agent security incidents, each with primary sources, an attack-chain diagram, and a flag separating confirmed harm from research demos.
* [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) ⭐ 728 | 🐛 15 | 🌐 Python | 📅 2025-04-04 - Open robustness benchmark for measuring jailbreak resistance in language models and agents.
* [Invariant](https://github.com/invariantlabs-ai/invariant) ⭐ 483 | 🐛 19 | 🌐 Python | 📅 2026-01-12 - Guardrails framework for secure and robust agent development.
* [AgentLeak](https://github.com/yagobski/agentleak) ⭐ 412 | 🐛 3 | 🌐 Python | 📅 2026-12-28 - Privacy testing toolkit that audits agent tool calls, shared memory, inter-agent messages and logs for leaked personal data and secrets, with deterministic scoring and a CI gate.
* [Agent Reliability Analyzer](https://github.com/trustabl/agent-reliability-analyzer) ⭐ 95 | 🐛 13 | 🌐 Go | 📅 2026-12-28 - Deterministic, fully local static scanner for AI agent and MCP server code that flags reliability and security misconfigurations and applies suggested fixes as targeted edits.
* [agent-airlock](https://github.com/sattyamjjain/agent-airlock) ⭐ 27 | 🐛 2 | 🌐 Python | 📅 2026-12-29 - In-process contract layer for agent tool calls that validates arguments with Pydantic strict mode and strips undeclared ones before the tool runs.
* [Chock](https://github.com/open-coder-ai/chock) ⭐ 11 | 🐛 20 | 🌐 Python | 📅 2026-12-28 - Compiles repository-committed policies into coding-agent hooks, git hooks and a CI check that refuse a listed action before it runs.
* [AgentTraceLab](https://github.com/Maffiay/agent-tracelab) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-12-26 - Zero-dependency MIT Node.js v24 AI agent observability harness and deterministic benchmark reproducing 5 production failure modes (prompt-injection tool hijacking, runaway retry loops, context overflow, malformed tool JSON, and orphaned spans) with Sentry `gen_ai.*` / OpenTelemetry OTLP traces and 5 drop-in runtime guards.
* [Soloknuckle](https://github.com/z99wE/soloknuckle) ⭐ 0 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-28 - Local CLI, MCP server, pre-commit hook, and GitHub Action that scans staged diffs for leaked secrets, risky patterns, and missing quality gates before push.
* [MCP Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) - Official security guidance for MCP authorization flows, threats, and mitigations.

## Agent Configs and Dotfiles

Configuration files and workflow examples for AI coding tools.

* [awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) ⭐ 41,276 | 🐛 193 | 🌐 JavaScript | 📅 2026-05-30 - Curated list of Cursor rule files.
* [Trail of Bits Claude Code Config](https://github.com/trailofbits/claude-code-config) ⭐ 2,212 | 🐛 20 | 🌐 Shell | 📅 2026-08-24 - Opinionated Claude Code defaults and workflows from a security-focused engineering team.
* [Akii SEO & AI Search Optimizer](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer) ⭐ 88 | 🐛 1 | 🌐 Markdown | 📅 2026-12-03 - MIT Claude Code plugin for technical SEO audits, structured data and evidence-based AI search visibility checks.
* [Herbert](https://github.com/robertaustinbell/herbert) ⚠️ Archived - Runtime-neutral template for building a personal AI agent with explicit identity, judgment, memory, authority boundaries, and verified-action requirements.
* [Claude Code Memory Files](https://docs.anthropic.com/en/docs/claude-code/memory) - Guide to CLAUDE.md and project memory.
* [Claude Code Starter Configs](claude/) - Ready-to-use CLAUDE.md, rules, hooks, and skills for Claude Code projects.
* [Codex CLI Starter Configs](codex/) - Ready-to-use AGENTS.md and config for OpenAI Codex CLI projects.
* [Cursor Starter Configs](cursorrules/) - Ready-to-use .cursorrules and rule files for Cursor projects.
* [CursorDirectory](https://cursor.directory) - Community-shared Cursor rules and configurations.
* [dotfiles](https://dotfiles.github.io) - Guide to managing dotfiles including agent configurations.

## Skill Engineering and Playbooks

Hands-on resources for designing, testing, and shipping high-quality agent skills.

* [anthropics/skills](https://github.com/anthropics/skills) ⭐ 213,565 | 🐛 1,695 | 🌐 Python | 📅 2026-12-22 - Official production-ready skill examples and reference implementations.
* [HyperFrames](https://github.com/heygen-com/hyperframes) ⭐ 116,467 | 🐛 280 | 🌐 TypeScript | 📅 2026-12-30 - Apache-2.0 video framework with agent skills and a CLI that let Claude Code, Codex and Cursor write HTML compositions and render them to MP4.
* [Agent Skills Specification](https://github.com/agentskills/agentskills) ⭐ 28,544 | 🐛 166 | 🌐 Python | 📅 2026-11-04 - Open format and reference documentation for portable agent skill packages.
* [NVIDIA Agent Skills](https://github.com/NVIDIA/skills) ⭐ 4,667 | 🐛 27 | 🌐 Python | 📅 2026-12-29 - NVIDIA-maintained catalog of skills for CUDA-X libraries, blueprints, and platform tools.
* [SkillsBench](https://github.com/benchflow-ai/skillsbench) ⭐ 1,991 | 🐛 194 | 🌐 PDDL | 📅 2026-12-09 - Benchmark for measuring how agents use skill packages across verifiable tasks.
* [Suede Creator Skills](https://github.com/JasonColapietro/suede-creator-skills) ⭐ 124 | 🐛 61 | 🌐 JavaScript | 📅 2026-12-30 - MIT-licensed collection of 71 Claude Code and Codex skills for orchestration, worker fleets, code review, AI evaluation, product, design, and growth workflows.
* [Alook SKILL.md Generator](https://alook.ai/tools/skill-md-generator) - Free, no-login browser utility for authoring and validating portable `SKILL.md` frontmatter and instructions for Claude Code, Codex, Cursor, and OpenCode.
* [Anthropic: The Complete Guide to Building Skills for Claude (PDF)](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf) - Canonical end-to-end guide covering structure, triggering, testing, and distribution.
* [Claude Skill Engineering Playbook (this repo)](guides/claude-skill-engineering-playbook.md) - Distilled patterns, anti-patterns, templates, and troubleshooting from the Anthropic guide.
* [Claude Skills Quickstart Checklist (this repo)](guides/claude-skills-quickstart-checklist.md) - Build-test-ship checklist for repeatable skill quality.

## Knowledge Graphs and Memory

Agent memory architectures, knowledge graphs, and second-brain integrations.

* [Mem0](https://github.com/mem0ai/mem0) ⭐ 71,155 | 🐛 1,329 | 🌐 Python | 📅 2026-12-16 - Memory layer for AI assistants and agents.
* [LightRAG](https://github.com/HKUDS/LightRAG) ⭐ 41,371 | 🐛 484 | 🌐 Python | 📅 2026-12-29 - Simple and fast RAG framework using graph structures.
* [Khoj](https://github.com/khoj-ai/khoj) ⭐ 38,569 | 🐛 19 | 🌐 Python | 📅 2026-12-20 - Personal AI assistant with long-term memory and knowledge search.
* [GraphRAG](https://github.com/microsoft/graphrag) ⭐ 37,577 | 🐛 88 | 🌐 Python | 📅 2026-12-28 - Graph-based retrieval augmented generation from Microsoft.
* [Qdrant](https://github.com/qdrant/qdrant) ⭐ 36,235 | 🐛 1,003 | 🌐 Rust | 📅 2026-12-29 - High-performance vector search engine for agent memory.
* [Cognee](https://github.com/topoteretes/cognee) ⭐ 34,304 | 🐛 612 | 🌐 Python | 📅 2026-12-28 - Memory management layer for LLM apps using knowledge graphs.
* [Graphiti](https://github.com/getzep/graphiti) ⭐ 34,042 | 🐛 623 | 🌐 Python | 📅 2026-12-30 - Real-time knowledge graph framework for AI agents.
* [Neo4j](https://github.com/neo4j/neo4j) ⭐ 17,636 | 🐛 316 | 🌐 Java | 📅 2026-12-10 - Graph database platform widely used for agent knowledge stores.
* [Weaviate](https://github.com/weaviate/weaviate) ⭐ 17,023 | 🐛 953 | 🌐 Go | 📅 2026-12-30 - Vector database with built-in modules for AI workloads.
* [txtai](https://github.com/neuml/txtai) ⭐ 13,922 | 🐛 63 | 🌐 Python | 📅 2026-12-27 - All-in-one embeddings database for semantic search and workflows.
* [FalkorDB](https://github.com/FalkorDB/FalkorDB) ⭐ 10,594 | 🐛 1,050 | 🌐 Rust | 📅 2026-12-30 - Ultra-fast graph database for AI agent knowledge.
* [Zep](https://github.com/getzep/zep) ⭐ 5,063 | 🐛 15 | 🌐 Python | 📅 2026-12-04 - Memory infrastructure and retrieval stack for AI assistants and agents.
* [Memgraph](https://github.com/memgraph/memgraph) ⭐ 4,718 | 🐛 1,033 | 🌐 C++ | 📅 2026-12-29 - In-memory graph database for real-time agent queries.
* [ReMe](https://github.com/agentscope-ai/ReMe) ⭐ 3,977 | 🐛 16 | 🌐 Python | 📅 2026-12-29 - Local-first agent memory layer with editable Markdown storage and hybrid retrieval.
* [Mirabase](https://github.com/mirabase/mirabase) ⭐ 2,081 | 🐛 216 | 🌐 TypeScript | 📅 2026-12-30 - Context system for AI agents with versioned files, searchable knowledge, and memories linked to their source version and sentence, compiled into one cited context pack per task.
* [LangMem](https://github.com/langchain-ai/langmem) ⭐ 1,835 | 🐛 102 | 🌐 Python | 📅 2026-12-14 - Memory management toolkit for building long-horizon agent systems.
* [Brain4Agent](https://github.com/SparkofSpike/Brain4Agent) ⭐ 652 | 🐛 1 | 🌐 Python | 📅 2026-12-23 - Local agent memory in one SQLite file, retrieved with BM25 over character bigrams so CJK works without a segmentation model. The retrieval path makes no model calls, and search reports which query terms the corpus never contained instead of returning a confidence score.
* [ODIN](https://github.com/memgraph/odin) ⭐ 613 | 🐛 4 | 🌐 TypeScript | 📅 2024-03-04 - Knowledge graph construction tool built on Memgraph.
* [Loom](https://github.com/ClickHouse/loom) ⭐ 411 | 🐛 423 | 🌐 Python | 📅 2026-12-30 - Self-hosted shared memory for AI agents, with namespace-scoped access, MCP and HTTP APIs, and code-linked lessons that flag changes to indexed code.
* [memhole](https://github.com/nanafy/memhole) ⭐ 198 | 🐛 1 | 🌐 TypeScript | 📅 2026-12-25 - Local SQLite hybrid search (BM25 + embeddings) over raw coding-agent transcripts across Claude Code, Codex, Antigravity, opencode, and pi via CLI and MCP.
* [LWC](https://github.com/JanYork/llm-wiki-cli) ⭐ 76 | 🐛 1 | 🌐 Rust | 📅 2026-11-30 - Source-grounded project memory for coding agents with SQLite full-text retrieval, optional document and code graphs, lifecycle hooks, and a bounded read-only MCP interface.
* [KYB](https://github.com/alex09x/kyb) ⭐ 60 | 🐛 0 | 🌐 Rust | 📅 2026-12-25 - Self-hosted memory for coding agents with Git history for project decisions, incidents and tasks.
* [obsidian-graph-query](https://github.com/azuma520/obsidian-graph-query) ⭐ 36 | 🐛 0 | 🌐 Shell | 📅 2026-03-21 - Query and traverse Obsidian vault graphs programmatically.
* [Mnemosyne OS](https://github.com/Mnemosyne-OS/Mnemosyne-Neural-OS) ⭐ 34 | 🐛 4 | 🌐 TypeScript | 📅 2026-12-23 - Desktop memory app for Windows, macOS and Linux where watched folders feed separate vaults on the user's machine, searched by vector ranking fused with a local BM25 channel and exposed to agents through an MIT MCP server, with the user choosing which vaults a model may read.
* [Mnemoverse](https://github.com/mnemoverse/mcp-memory-server) ⭐ 33 | 🐛 14 | 🌐 TypeScript | 📅 2026-12-30 - Hosted memory server for AI agents over MCP; tell it a recalled memory helped or misled, and it re-ranks what comes back next.
* [Tree Ring Memory](https://github.com/TerminallyLazy/Tree-Ring-Memory) ⭐ 26 | 🐛 4 | 🌐 Rust | 📅 2026-12-14 - Rust-native local-first memory lifecycle framework for AI agents with SQLite/FTS recall, audit, consolidation, and forgetting.
* [Nuttle](https://github.com/shiyue1250/nuttle) ⭐ 14 | 🐛 2 | 🌐 Rust | 📅 2026-12-29 - Desktop app for macOS and Windows that keeps posts, comment threads, chats and transcripts the user has viewed in a local library, searchable by agents over a localhost MCP server with links back to the source.
* [Obsidian](https://obsidian.md) - Knowledge base and note-taking app usable as agent memory backend.
* [Pinecone](https://www.pinecone.io) - Vector database for semantic memory and retrieval.

## Solana Agent Infrastructure

Tools and SDKs for building AI agents on Solana.

* [Anchor](https://github.com/otter-sec/anchor) ⭐ 5,179 | 🐛 153 | 🌐 Rust | 📅 2026-12-26 - Core Solana framework for building and integrating smart contracts and clients.
* [Solana Web3.js](https://github.com/solana-foundation/solana-web3.js) ⭐ 2,783 | 🐛 9 | 🌐 TypeScript | 📅 2026-12-29 - JavaScript SDK for interacting with the Solana blockchain.
* [LangChain Solana Agent Kit](https://github.com/sendaifun/solana-agent-kit) ⭐ 1,801 | 🐛 112 | 🌐 TypeScript | 📅 2026-05-14 - LangChain tools for Solana agent operations.
* [Solana Agent Kit](https://github.com/sendaifun/solana-agent-kit) ⭐ 1,801 | 🐛 112 | 🌐 TypeScript | 📅 2026-05-14 - Toolkit for connecting AI agents to Solana protocols.
* [Yellowstone gRPC](https://github.com/rpcpool/yellowstone-grpc) ⭐ 1,036 | 🐛 44 | 🌐 Rust | 📅 2026-12-23 - High-throughput real-time Solana data streams for low-latency agents and indexers.
* [GOAT SDK](https://github.com/goat-sdk/goat) ⭐ 1,016 | 🐛 106 | 🌐 TypeScript | 📅 2026-07-02 - Open-source toolkit connecting AI agents to 200+ on-chain tools across Solana and EVM chains.
* [Jito-Solana](https://github.com/jito-foundation/jito-solana) ⭐ 769 | 🐛 22 | 🌐 Rust | 📅 2026-12-29 - MEV-aware Solana client infrastructure for advanced execution agents.
* [Solana Kit](https://github.com/anza-xyz/kit) ⭐ 707 | 🐛 96 | 🌐 TypeScript | 📅 2026-12-28 - Modern Solana client SDK stack for building high-quality applications and agents.
* [Metaplex](https://github.com/metaplex-foundation/metaplex-program-library) ⭐ 646 | 🐛 45 | 🌐 Rust | 📅 2026-12-29 - Solana programs for NFTs and digital assets used in agent identity.
* [Awesome Solana AI](https://github.com/solana-foundation/awesome-solana-ai) ⭐ 450 | 🐛 229 | 📅 2026-09-26 - Solana Foundation's curated list of AI-Solana projects.
* [Light Protocol](https://github.com/Lightprotocol/light-protocol) ⭐ 341 | 🐛 137 | 🌐 Rust | 📅 2026-12-18 - ZK compression for scalable on-chain agent state.
* [Helius SDK](https://github.com/helius-labs/helius-sdk) ⭐ 308 | 🐛 2 | 🌐 TypeScript | 📅 2026-12-30 - TypeScript SDK for Solana RPC, webhooks, and DAS API.
* [Pyth Crosschain](https://github.com/pyth-network/pyth-crosschain) ⭐ 253 | 🐛 176 | 🌐 TypeScript | 📅 2026-12-28 - Oracle infrastructure for low-latency market data used by agent strategies.
* [Solana Actions](https://github.com/solana-developers/solana-actions) ⭐ 144 | 🐛 21 | 🌐 TypeScript | 📅 2024-11-11 - Spec and tools for blockchain-powered actions and blinks.
* [Jupiter Swap API Docs](https://dev.jup.ag/docs/swap) - Official documentation for integrating Jupiter routing and swaps.
* [Solana Agent Architecture Playbook (this repo)](guides/solana-agent-architecture-playbook.md) - Reference architecture, security controls, and ops checklist for production Solana agents.
* [Switchboard Solana SDK](https://switchboard.xyz) - Verifiable oracle and data-feed SDK for agent decision systems.

## Agent Identity and Wallets

On-chain identity, wallets, and trust infrastructure for autonomous AI agents.

* [Safe](https://github.com/safe-fndn/safe-smart-account) ⭐ 2,203 | 🐛 26 | 🌐 TypeScript | 📅 2026-12-23 - Multi-signature smart account for EVM agent treasuries.
* [Solana Agent Identity](https://github.com/sendaifun/solana-agent-kit) ⭐ 1,801 | 🐛 112 | 🌐 TypeScript | 📅 2026-05-14 - Agent wallet and identity features in Solana Agent Kit.
* [Coinbase AgentKit](https://github.com/coinbase/agentkit) ⭐ 1,380 | 🐛 584 | 🌐 TypeScript | 📅 2026-12-07 - Toolkit for giving AI agents programmable wallet capabilities.
* [UCAN](https://github.com/ucan-wg/spec) ⭐ 305 | 🐛 22 | 📅 2026-10-22 - User-controlled authorization for decentralized agent capabilities.
* [Squads Protocol](https://github.com/Squads-Protocol/v4) ⭐ 207 | 🐛 30 | 🌐 HTML | 📅 2026-12-14 - Multisig and smart account protocol for Solana agents.
* [Sign-In With Solana](https://github.com/phantom/sign-in-with-solana) ⭐ 158 | 🐛 6 | 🌐 TypeScript | 📅 2026-08-18 - Wallet-native authentication pattern for Solana apps and agents.
* [AgentLayer](https://github.com/lopushok9/Agent-Layer) ⭐ 30 | 🐛 21 | 🌐 Python | 📅 2026-12-24 - Open-source, local-first wallet for AI agents, with x402 payments and DeFi tools for Base, Solana, and Ethereum, including swaps, lending, and borrowing. Keys are stored in the macOS Keychain.
* [Lit Protocol](https://github.com/LIT-Protocol/lit-peer) ⚠️ Archived - Decentralized key management and programmable signing infrastructure.
* [Crossmint](https://www.crossmint.com) - Wallet-as-a-service for agent-owned wallets and NFT minting.
* [EIP-1271](https://eips.ethereum.org/EIPS/eip-1271) - Standard for contract wallet signature validation in dapps and agent auth flows.
* [EIP-4337](https://eips.ethereum.org/EIPS/eip-4337) - Account abstraction standard enabling programmable smart accounts for agents.
* [EIP-4361 (SIWE)](https://eips.ethereum.org/EIPS/eip-4361) - Sign-In with Ethereum standard for wallet-based authentication.
* [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702) - EOA delegation model for temporary smart-account-like behavior.
* [ERC-7579](https://ercs.ethereum.org/ERCS/erc-7579) - Modular smart account standard for plugin-based permissions and execution.
* [ERC-8004](https://eips.ethereum.org/EIPS/eip-8004) - Proposed standard for cross-chain agent identity.
* [Privy](https://www.privy.io) - Embedded wallet infrastructure for agent authentication.
* [Turnkey](https://www.turnkey.com) - Secure key infrastructure for programmatic wallet management.

## Agent Payments

Payment protocols and infrastructure for autonomous agent transactions.

* [Solana Pay](https://github.com/solana-foundation/pay) ⭐ 1,816 | 🐛 99 | 🌐 Rust | 📅 2026-12-24 - Open payments standard for Solana-based checkout and transfer flows.
* [Google A2A x402 Extension](https://github.com/google-agentic-commerce/a2a-x402) ⭐ 576 | 🐛 78 | 🌐 Python | 📅 2026-12-28 - Cryptocurrency payments for the Agent-to-Agent protocol via x402.
* [x402 Protocol](https://github.com/coinbase/x402) ⭐ 192 | 🐛 9 | 🌐 TypeScript | 📅 2026-12-28 - Open HTTP payment protocol using the 402 status code for agent-to-service payments.
* [Awesome Agentic Commerce](https://github.com/Merit-Systems/awesome-agentic-commerce) ⭐ 156 | 🐛 566 | 📅 2026-07-29 - Curated directory of agent payments and commerce protocols, including x402.
* [PACT](https://github.com/Balanov/pact) ⭐ 1 | 🐛 3 | 🌐 JavaScript | 📅 2026-12-03 - Verifiable trail format for agent-initiated payments: quote, consent, commit, receipt, chained by digests so the trail can be verified offline.
* [Coinbase Agentic Wallets](https://www.coinbase.com/developer-platform/discover/launches/agentic-wallets) - Wallet infrastructure for AI agents with programmable spending limits.
* [lobster.cash](https://www.lobster.cash) - Agent payment solution on Solana with Visa Intelligent Commerce integration by Crossmint.
* [Request Network](https://request.network) - Crypto-native invoicing and payment request rails for agent billing workflows.
* [Superfluid](https://superfluid.org) - Streaming payment primitives for machine-to-machine and agent subscriptions.
* [x402 Foundation](https://www.x402.org) - Open protocol foundation governing the x402 payment standard.

## DeFi Agents

AI agents for decentralized finance operations and strategy.

* [ElizaOS DeFi Plugins](https://github.com/elizaOS/eliza/tree/main/packages) ⭐ 20,027 | 🐛 11,758 | 🌐 TypeScript | 📅 2026-12-26 - DeFi protocol integrations for ElizaOS agents.
* [Orca Whirlpools SDK](https://github.com/orca-so/whirlpools) ⭐ 577 | 🐛 83 | 🌐 TypeScript | 📅 2026-12-15 - Solana concentrated liquidity SDK for agent strategies.
* [Raydium SDK](https://github.com/raydium-io/raydium-sdk-V2) ⭐ 356 | 🐛 16 | 🌐 TypeScript | 📅 2026-12-21 - Solana AMM SDK for agent-driven liquidity provision.
* [Yearn Vaults](https://github.com/yearn/yearn-vaults-v3) ⭐ 184 | 🐛 7 | 🌐 Python | 📅 2026-12-12 - Automated yield vaults usable as agent strategy backends.
* [Autonolas](https://github.com/valory-xyz/open-autonomy) ⭐ 135 | 🐛 13 | 🌐 Python | 📅 2026-11-18 - Framework for building autonomous agent services on-chain.
* [Kamino KLend SDK](https://github.com/Kamino-Finance/klend-sdk) ⭐ 60 | 🐛 9 | 🌐 TypeScript | 📅 2026-10-20 - Lending protocol SDK for credit and yield allocation agents.
* [MetaMask Agent Wallet](https://github.com/MetaMask/agent-skills) ⭐ 30 | 🐛 13 | 🌐 Python | 📅 2026-12-17 - Self-custodial agent wallet CLI and skills for swaps, bridges, perps, prediction markets, yield, and x402 payments across EVM chains, with threat scanning and MEV protection.
* [Sato Agent](https://github.com/satohubai/sato-agent) ⭐ 3 | 🐛 1 | 🌐 JavaScript | 📅 2026-12-29 - Onchain agent kit for wallets, token swaps, and x402 payments with owner-set spending limits.
* [DeFi Llama API](https://defillama.com/docs/api) - Open API for DeFi protocol data used by trading agents.
* [Gauntlet](https://www.gauntlet.xyz) - Risk management and simulation platform for DeFi agents.
* [Griffain](https://griffain.com) - AI agent platform for Solana DeFi operations.
* [Lulo](https://lulo.fi) - Yield optimization protocol with agent-friendly APIs.
* [Virtuals Protocol](https://www.virtuals.io) - Agent tokenization and autonomous commerce protocol tracking agentic GDP.

## Quant and Trading Agents

Quantitative finance frameworks and AI-driven trading systems.

* [TradingAgents](https://github.com/TauricResearch/TradingAgents) ⭐ 127,885 | 🐛 210 | 🌐 TypeScript | 📅 2026-12-29 - Multi-agent LLM framework simulating a trading firm.
* [Freqtrade](https://github.com/freqtrade/freqtrade) ⭐ 58,548 | 🐛 23 | 🌐 Python | 📅 2026-12-29 - Open-source algorithmic trading bot in Python.
* [Qlib](https://github.com/microsoft/qlib) ⭐ 51,705 | 🐛 590 | 🌐 Python | 📅 2026-12-09 - AI-oriented quantitative investment platform from Microsoft.
* [NautilusTrader](https://github.com/nautechsystems/nautilus_trader) ⭐ 32,981 | 🐛 136 | 🌐 Rust | 📅 2026-12-30 - High-performance algorithmic trading platform in Rust and Python.
* [Lean](https://github.com/QuantConnect/Lean) ⭐ 23,225 | 🐛 396 | 🌐 C# | 📅 2026-12-29 - Algorithmic trading engine by QuantConnect.
* [Hummingbot](https://github.com/hummingbot/hummingbot) ⭐ 21,931 | 🐛 204 | 🌐 Python | 📅 2026-12-24 - Open-source market making and arbitrage bot.
* [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) ⭐ 21,880 | 🐛 55 | 🌐 Jupyter Notebook | 📅 2026-12-15 - Open-source financial LLM framework.
* [FinRL](https://github.com/AI4Finance-Foundation/FinRL) ⭐ 17,423 | 🐛 331 | 🌐 Jupyter Notebook | 📅 2026-12-29 - Deep reinforcement learning library for quantitative finance.
* [VectorBT](https://github.com/polakowo/vectorbt) ⭐ 10,363 | 🐛 149 | 🌐 Python | 📅 2026-12-28 - Fast backtesting and analysis library for trading strategies.
* [Zipline](https://github.com/stefan-jansen/zipline-reloaded) ⭐ 2,065 | 🐛 2 | 🌐 Python | 📅 2026-12-29 - Pythonic algorithmic trading library for backtesting.
* [Phoenix v1](https://github.com/Ellipsis-Labs/phoenix-v1) ⭐ 284 | 🐛 14 | 🌐 Rust | 📅 2026-10-09 - On-chain central limit order book protocol for low-latency execution agents.
* [ManifoldBT](https://github.com/manifoldbt/manifoldbt) ⭐ 68 | 🐛 1 | 🌐 Python | 📅 2026-12-28 - Rust-powered Python backtesting with vectorized signals, realistic fills, parameter sweeps, walk-forward, and Monte Carlo.
* [BitQuant](https://github.com/OpenGradient/BitQuant) ⭐ 58 | 🐛 9 | 🌐 Python | 📅 2026-08-05 - Multi-agent quantitative analysis framework.
* [AssetFeed](https://assetfeed.com/mcp) - Remote MCP server with market data for crypto, stocks, ETFs, forex and commodities, for trading and research agents.

## Agent Observability and Testing

Debugging, tracing, evaluation, and testing tools for AI agents.

* [LiteLLM](https://github.com/BerriAI/litellm) ⭐ 66,379 | 🐛 6,523 | 🌐 Python | 📅 2026-12-30 - LLM gateway and proxy with logging, cost tracking, and routing controls.
* [LangFuse](https://github.com/langfuse/langfuse) ⭐ 39,202 | 🐛 1,499 | 🌐 TypeScript | 📅 2026-12-30 - Open-source LLM engineering platform for tracing and evaluation.
* [SigNoz](https://github.com/SigNoz/signoz) ⭐ 32,920 | 🐛 1,746 | 🌐 TypeScript | 📅 2026-12-30 - OpenTelemetry-native observability platform for traces, logs, and metrics.
* [Opik](https://github.com/comet-ml/opik) ⭐ 23,744 | 🐛 283 | 🌐 Java | 📅 2026-12-30 - Open-source platform for LLM and agent tracing, evaluation, and monitoring.
* [DeepEval](https://github.com/confident-ai/deepeval) ⭐ 20,547 | 🐛 1,393 | 🌐 Python | 📅 2026-12-29 - Open-source LLM evaluation framework.
* [OpenAI Evals](https://github.com/openai/evals) ⭐ 20,034 | 🐛 381 | 🌐 Python | 📅 2026-12-22 - Framework and benchmark registry for evaluating LLM systems.
* [Portkey](https://github.com/Portkey-AI/gateway) ⭐ 13,581 | 🐛 409 | 🌐 TypeScript | 📅 2026-11-20 - AI gateway with observability, caching, and fallback routing.
* [Phoenix](https://github.com/Arize-ai/phoenix) ⭐ 12,876 | 🐛 1,391 | 🌐 Python | 📅 2026-12-30 - Open-source AI observability platform from Arize.
* [Bifrost](https://github.com/maximhq/bifrost) ⭐ 10,748 | 🐛 2,017 | 🌐 Go | 📅 2026-12-29 - Open-source AI gateway with provider routing, automatic failover, load balancing, observability, and MCP support.
* [OpenLLMetry](https://github.com/traceloop/openllmetry) ⭐ 7,607 | 🐛 544 | 🌐 Python | 📅 2026-12-30 - OpenTelemetry-based observability for LLM applications.
* [Helicone](https://github.com/Helicone/helicone) ⭐ 6,339 | 🐛 218 | 🌐 TypeScript | 📅 2026-12-20 - Open-source LLM observability and monitoring platform.
* [AgentOps](https://github.com/AgentOps-AI/agentops) ⭐ 6,052 | 🐛 221 | 🌐 Python | 📅 2026-06-25 - Monitoring, cost tracking, and benchmarking for agent workflows.
* [TruLens](https://github.com/truera/trulens) ⭐ 3,738 | 🐛 249 | 🌐 Python | 📅 2026-12-27 - Open-source framework for evaluating and tracking LLM and agent experiments.
* [traceroot](https://github.com/traceroot-ai/traceroot) ⭐ 1,756 | 🐛 1,461 | 🌐 TypeScript | 📅 2026-12-30 - Open-source platform for tracing agent runs, checking production traces with LLM-judge detectors, and running offline evals.
* [Weave](https://github.com/wandb/weave) ⭐ 1,161 | 🐛 143 | 🌐 Python | 📅 2026-12-29 - Toolkit for tracking and evaluating LLM applications from W\&B.
* [agentest](https://github.com/srpadmanabhuni/agentest) ⭐ 137 | 🐛 105 | 🌐 Python | 📅 2026-12-29 - Offline, deterministic pytest plugin and CLI that checks what an AI agent actually did, from recorded OpenTelemetry traces, with no LLM judge.
* [ax](https://github.com/Necmttn/ax) ⭐ 126 | 🐛 70 | 🌐 TypeScript | 📅 2026-12-23 - Local telemetry, recall, cost, skill, routing, and hook analytics for AI coding agents.
* [EvalShift](https://github.com/evalshift/evalshift-cli) ⭐ 19 | 🐛 0 | 🌐 Python | 📅 2026-12-18 - Replays recorded agent runs on two models and reports tool-call and output regressions before a model switch.
* [punchtape](https://github.com/neurophant/punchtape) ⭐ 16 | 🐛 22 | 🌐 Go | 📅 2026-12-24 - External state machine that runs a coding agent's declared checks itself and gates its finish.
* [Buyer Gate](https://github.com/aymanaseriai-cell/buyer-gate) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-12-28 - Checks local deliverable artifacts against a separately pinned policy and emits a JSON result.
* [Braintrust](https://www.braintrust.dev) - Evaluation and observability platform for AI products.
* [LangSmith](https://smith.langchain.com) - Platform for debugging, testing, and monitoring LLM applications.

## Research Papers

Curated papers on AI agents, multi-agent systems, and agent infrastructure.

* [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) - Comprehensive survey of LLM-based agent architectures.
* [ArXiv Deep Research Map (this repo)](guides/arxiv-deep-research-map.md) - Category-by-category reading map spanning frameworks, coding, MCP/tool use, memory, security, multimodal, and quant/on-chain adjacent domains.
* [Awesome AI Agent Papers](https://github.com/VoltAgent/awesome-ai-agent-papers) ⭐ 1,960 | 🐛 10 | 📅 2026-12-22 - Continuously updated collection of agent research papers.
* [BlenderArena](https://arxiv.org/abs/2612.19785) - Tests 3D agents on 202 Blender tasks by inspecting the project files they hand back.
* [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) - Foundational paper on reasoning in language models.
* [Generative Agents](https://arxiv.org/abs/2304.03442) - Simulating human behavior with LLM-driven agents in a sandbox.
* [Harness Engineering for Language Agents](https://doi.org/10.20944/preprints202603.1756.v2) - Decomposes the agent harness into control, agency, and runtime, and proposes a HarnessCard disclosure for attributing agent results to the harness rather than the model.
* [MemGPT](https://arxiv.org/abs/2310.08560) - OS-inspired memory management for LLM context windows.
* [OpenSkill](https://arxiv.org/abs/2606.06741) - Open-world self-evolution method where agents derive skills and verification signals without target-task supervision.
* [PerspectiveGap (paper)](https://arxiv.org/abs/2606.08878) - Multi-agent orchestration prompting benchmark; 33 commercial models average 17.2% pass rate on assigning context fragments to correct sub-agent roles across 110 scenarios.
* [ReAct](https://arxiv.org/abs/2210.03629) - Synergizing reasoning and acting in language models.
* [Reflexion](https://arxiv.org/abs/2303.11366) - Language agents with verbal reinforcement learning.
* [The Landscape of Emerging AI Agent Architectures](https://arxiv.org/abs/2404.11584) - Survey of multi-agent design patterns.
* [Toolformer](https://arxiv.org/abs/2302.04761) - Language models that learn to use tools autonomously.
* [Voyager](https://arxiv.org/abs/2305.16291) - Open-ended embodied agent with LLM-powered curriculum.

## Communities

Forums, Discord servers, newsletters, and social accounts.

* [AI Agent Discord Servers](https://discord.gg/crewai) - CrewAI community Discord.
* [Anthropic Discord](https://discord.gg/anthropic) - Official Anthropic community.
* [ElizaOS Discord](https://discord.gg/elizaos) - Community for ElizaOS agent builders.
* [LangChain Discord](https://discord.gg/langchain) - LangChain developer community.
* [Latent Space Podcast](https://www.latent.space) - Podcast covering AI engineering and agents.
* [r/artificial](https://www.reddit.com/r/artificial/) - Subreddit for AI discussions and news.
* [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) - Community for local LLM deployment and agent experimentation.
* [Solana AI Discord](https://discord.gg/solana) - Solana developer community with AI channels.

***

## Contributing

![Resources are reviewed for maintenance, documentation, distinct value, operability, and security](public/readme/resource-signals.jpeg)

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) before opening a pull request. One focused resource per PR keeps review evidence clear.

For broken links, outdated descriptions, or missing categories, use the repository's structured [issue forms](https://github.com/0xNyk/awesome-agent-cortex/issues/new/choose). [SUPPORT.md](SUPPORT.md) routes broader questions, and [SECURITY.md](SECURITY.md) covers private vulnerability reporting.

Maintenance is best-effort. Inclusion does not mean endorsement, security certification, or a promise that a third-party project will remain available.

### Support the project

If the directory saves you research time, [sponsor its continued maintenance](https://github.com/sponsors/0xNyk) or support the repository with a star.

Solana: `2k1oq9U99mwy4gm8P2hXPJoZusoXQCpFs35EEf5Ve73y`

***

Built and maintained by [Nyk](https://nyk.dev). Follow [@nykdotdev](https://x.com/nykdotdev). For agent infrastructure, trading systems, and Solana product work, visit [Builderz](https://builderz.dev).

Released under [CC0 1.0 Universal](LICENSE).

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-30._
