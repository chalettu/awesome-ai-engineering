# awesome-ai-engineering

This is a repo that shares a lot of the great links I have collected on how to approach engineering software using AI tools.

## Coding Agent Runtimes & Orchestration

- **[abide](https://github.com/coldteadotai/abide)** — *Compiles AGENTS.md/CLAUDE.md rules into a rubric and hooks into Claude Code, Codex, and OpenCode to score every edit/turn against them — violations trigger same-turn repairs.* ⭐ 244 [TypeScript]
- **[abtop](https://github.com/graykode/abtop)** — *Real-time TUI for monitoring AI coding agent sessions — token usage, context window %, rate limits, orphan ports, and child processes for Claude Code, Codex CLI, and OpenCode.* ⭐ 3.4k [Rust]
- **[Agent Flow](https://github.com/patoles/agent-flow)** — *Real-time visualization and debugging for Claude Code and Codex agent orchestration, including tool calls, branching, timelines, and session replay.*
- **[AI-DLC Command Center](https://github.com/aws-samples/sample-aidlc-command-center)** — *Local read-only web dashboard from AWS for browsing AI development lifecycle state, audit logs, memory, and knowledge in Git workspaces — engineering view shows current stage, decisions, and open questions per workspace; portfolio view tracks committed delivery and learnings across repos. Does not call AI models; all data comes from workflow records in your repo.* ⭐ 23 [TypeScript]
- **[brl-subagent](https://github.com/azmeenafandi/brl-subagent)** — *Multi-agent orchestration extension for Pi — chain, parallel, and dependency-graph delegation to isolated subagents with per-step model routing, preset-driven tool scoping, thinking-level control, background execution with live monitoring, real abort, per-agent timeouts, and task templates with slots.* ⭐ 3 [TypeScript]
- **[Clara](https://github.com/sherwinvishesh/clara)** — *Project management for teams working with AI coding agents — a Markdown kanban board that lives in your repo (no server, no database, no account). People use CLI or web board; agents use 19 MCP tools to claim tickets, work in isolated git worktrees, and hand in for review. Includes a linked-graph "second brain" wiki that agents maintain, guardrails enforcing human approval, and 7 importers from Jira, Linear, GitHub Issues, and more.* ⭐ 831 [TypeScript]
- **[fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** — *Claude Code plugin that replaces the compaction summary with Jev decisions — every tool call and result is scored in one fast request, stale ones are dropped or truncated, everything kept stays verbatim.* ⭐ 6.7k [TypeScript]
- **[Cmd+Ctrl](https://cmd-ctrl.ai/)** — *Centralized control dashboard for monitoring, managing, and switching between multiple coding-agent sessions.*
- **[Conductor](https://www.conductor.build/)** — *Run parallel Claude Code, Codex, and Cursor agents on your Mac in isolated workspaces — see what each is working on at a glance, then review and merge changes.*
- **[ECC](https://github.com/affaan-m/ecc)** — *Agent harness performance optimization system — installs 71 agents, 311 skills, hooks, memory, continuous learning, and AgentShield security scanning into Claude Code, Codex, OpenCode, Cursor, and more. Enforces a plan→test→implement→review→verify→remember→improve workflow.* ⭐ 287k+ [JavaScript]
- **[FreeHand](https://github.com/microsoft/FreeHand)** — *Microsoft's minimalist agent harness — a ~200-word prompt, one bash tool, a context the model edits itself, and a meter for context, cost, and time. Beats Codex, Claude Code, Gemini CLI, OpenCode, Pi, and DeepSeek Harness at the lowest cost in every benchmark setting.* ⭐ 966 [Python]
- **[Harness²](https://github.com/google-research/harness2)** — *Google Research's plug-and-play framework for recursive agent harness optimization — proposes, probes, and composes harness refinements through contrastive execution without ground-truth feedback, with gains up to 11.5 points across professional benchmarks.* ⭐ 293 [Python]
- **[HarnessRouter](https://github.com/HarnessRouter/harnessrouter)** — *Self-hosted unified interface for agent harnesses — run Codex, Claude Code, Hermes, Pi, DSH, and more through one OpenAI Responses-compatible API with persistent sessions, streaming, files, cancellation, and pluggable harness selection per task. Implements the Unified Harness Protocol (UHP), an open standard. Apache-2.0.* ⭐ 3.1k [Python]
- **[HERDr](https://herdr.dev/)** — *Cross-platform runtime that gives Claude Code, Codex, Cursor, and other agent CLIs persistent terminals.*
- **[Hermes Control Deck](https://github.com/filipj9/Hermes-Control-Deck)** — *Mobile-first control deck for Hermes WebUI and Codex CLI with monitoring, prompts, approvals, and session management.*
- **[Infinitary](https://github.com/infinitary-labs/infinitary-apps)** — *Free open-source desktop AI studio — one first mate plans your work and hands each task to crewmate agents that work in parallel isolated copies, with decisions returning as a deck of cards. Intelligent model routing, System One (Jev) decision primitives, voice input, custom widgets, and multi-computer sync over your private network. macOS, Linux, Windows, and iPhone.* ⭐ 494 [TypeScript]
- **[Munder Difflin](https://munderdiffl.in/)** — *Free desktop multi-agent harness that orchestrates 12 terminal coding agents (Claude Code, Codex, Grok, Gemini CLI, Cursor, etc.) as one "office" — orchestrator breaks work into tasks, agents hand off to each other, shared task board + memory, circuit breaker for spend, end-to-end-sealed clone-to-clone messaging, and a local dictation/meeting-transcription Stapler. macOS/Windows/Linux.*
- **[Nimbalyst](https://github.com/nimbalyst/nimbalyst)** — *Open-source visual workspace for Claude Code, Codex, and OpenCode — run multiple coding agents in parallel isolated git worktrees, review changes as red/green diffs in WYSIWYG editors (markdown, mockups, Mermaid, Excalidraw), track tasks on a kanban board, and manage it all from desktop or iOS companion. MIT.* ⭐ 2.0k [TypeScript]
- **[Open Factory Spec](https://github.com/warpdotdev/open-factory-spec)** — *Open, declarative specification from Warp for defining software factories as code — a coordinated system of agents, workflows, triggers, execution environments, governance controls, and evaluation loops as structured Markdown and YAML. Defines blueprints, workers, skills, automations, runners, scorers, and benchmarks. Infrastructure-agnostic — teams and tool authors build compatible runtimes without lock-in.* ⭐ 604
- **[Orca](https://www.onorca.dev/)** — *Agent development environment for running multiple coding agents side by side in isolated worktrees.*
- **[Orchestrator.inc](https://github.com/OrchestratorInc/agent-orchestrator)** — *Open-source orchestrator for Claude Code, Codex, and 30+ coding agents — a main agent plans work, spawns workers in isolated worktrees, routes CI failures and review comments back to the owning agent, and a reviewer agent pre-screens PRs before humans see them. Desktop (macOS/Windows/Linux) + iPhone/Android. Apache-2.0.* ⭐ 13.4k [TypeScript]
- **[Paseo](https://github.com/getpaseo/paseo)** — *Open-source agentic dev environment for desktop, mobile, web, and CLI — run parallel agents in isolated worktrees, orchestrate across providers (Claude Code, Codex, Copilot, OpenCode, Pi, Antigravity, Muse Code), with voice control, E2E-encrypted remote relay, plugin system, and MCP/CLI/SDK automation. Apache-2.0.* ⭐ 21.8k [TypeScript]
- **[Plannotator](https://github.com/backnotprop/plannotator)** — *Local browser-based review surface for AI coding agents — annotate plans, specs, and HTML artifacts, review diffs and PRs, and send feedback straight back to the agent. Includes Plannotator Inbox for async multi-agent message review and Herdr Annotate for terminal-based review.* ⭐ 11.1k [TypeScript]
- **[Open Code Review](https://github.com/alibaba/open-code-review)** — *AI-powered code review CLI from Alibaba — hybrid deterministic pipeline + LLM agent with line-level precision, built-in ruleset for NPE/thread-safety/XSS/SQL injection, and delegation mode for coding agents.* ⭐ 21.1k [Go]
- **[OpenHuman](https://github.com/tinyhumansai/openhuman)** — *Open-source agent harness in Rust — runs 500+ agents on a $10 VPS with 68 MB peak memory per task, 2.6x fewer tokens than competitors, and ~20s median task time. Desktop app, terminal, or embeddable Rust library with built-in memory, MCP, 14 messaging channels, and browser/desktop control.* ⭐ 42.1k [Rust]
- **[OpenQodex](https://github.com/openqodex/openqodex)** — *Open source pre-push code review that runs 22 deterministic scanners (gitleaks, semgrep, etc.) then spins up a separate Claude Code or Codex process as AI reviewer on your own login — no API key required.* ⭐ 645 [TypeScript]
- **[OpenRig](https://github.com/mvschwarz/openrig)** — *Multi-agent harness that runs Claude Code, Codex, and Pi as a persistent team with roles, shared context, and owned work — define topologies in YAML, boot with one command, and coordinate projects that take weeks.* ⭐ 5.7k [TypeScript]
- **[OpenHands](https://github.com/OpenHands/openhands)** — *Self-hosted developer control center ("Agent Canvas") that runs the OpenHands agent plus Claude Code, Codex, Gemini CLI, Pi, OpenCode, or any ACP-compatible agent across local/Docker/VM/cloud backends — with automations that integrate Slack, GitHub, Linear, and Notion on schedule or webhook triggers.* ⭐ 91.2k [Python]
- **[Pi Interactive Subagents](https://github.com/jordyvanvorselen/pi-interactive-subagents)** — *Async subagent orchestration for Pi in Herdr panes — spawn non-blocking sub-agents in dedicated tabs, steer results back when they finish, message running or finished agents by name, and let sub-agents ask questions upstream. Whitelist-only tool access, loadout snapshots for sandbox-safe resume, and bundled scout/researcher/worker agents.* ⭐ 4 [TypeScript]
- **[PR Agent](https://github.com/The-PR-Agent/pr-agent)** — *The original open-source AI-powered PR review agent — automates code review, description generation, and inline feedback across GitHub, GitLab, Bitbucket, and Azure DevOps. Community-maintained legacy project from Qodo.* ⭐ 13.8k [Python]
- **[Pullboard](https://github.com/pullboard-dev/pullboard)** — *Coordination queue for governed autonomous development — agents build from specs you approve in isolated lanes, and nothing merges until a second agent verifies it against your requirements. Spec-driven, local-first, no dependencies.* ⭐ 620 [JavaScript]
- **[Sandcastle](https://github.com/mattpocock/sandcastle)** — *TypeScript library for orchestrating AI coding agents in isolated sandboxes — one `sandcastle.run()` handles sandboxing, branch strategy, and merging commits back. Provider-agnostic with native OS sandboxes (Bubblewrap, Seatbelt), Docker/Podman images, and cloud providers (Daytona, E2B, Fly.io, Modal, Vercel). Great for parallelizing AFK agents, review pipelines, and custom orchestration.* ⭐ 9.4k [TypeScript]
- **[sleepytoken](https://github.com/erkamyaman/sleepytoken)** — *Spends your leftover AI tokens while you sleep — reads your notes, agent sessions, TODO comments, and GitHub issues, ranks ideas you keep coming back to, grills each one into a SPEC.md, and your coding agents build them overnight. When one agent hits its limit, the next takes over from NOTES.md; when a window resets, that agent comes back. Works with Claude Code, Codex, Gemini, Grok, Cursor, and Copilot using your existing subscriptions.* ⭐ 1.2k [Rust]
- **[Sphinx](https://github.com/parthh01/sphinx)** — *Pre-push Git hook for agent-assisted development that quizzes you on what your change will do before allowing a push to a protected branch — a separate reviewer model reads the diff and asks open-book questions about behavior, failure modes, and invariants. Works with Claude Code, Codex, Cursor, OpenCode, Pi, or plain git push.* ⭐ 287 [JavaScript]
- **[T3 Code](https://github.com/pingdotgg/t3code)** — *Open-source agent harness control surface by Theo — orchestrate Claude Code, Codex, Cursor, Grok Build, OpenCode, and Google Antigravity from a desktop, web, or mobile app. BYO subscriptions, one-button PR creation, per-thread branches, fully forkable. MIT.* ⭐ 29.7k [TypeScript]
- **[Treehouse](https://github.com/kunchenguid/treehouse)** — *Manages a pool of reusable, isolated git worktrees so each agent session gets its own environment instantly — no cloning, no conflicts, dependencies and build cache preserved between uses.* ⭐ 1.6k [Go]

## Agent Skills

### Skill Collections

- **[Academic Research Skills](https://github.com/Imbad0202/academic-research-skills)** — *Claude Code research skills spanning research, writing, review, revision, and finalization.*
- **[Agent Skills by Addy Osmani](https://github.com/addyosmani/agent-skills)** — *Curated production-grade engineering skills for AI coding agents.*
- **[Cuttlefish.MD](https://github.com/hackernoon/cuttlefish-agent-skills)** — *HackerNoon's library of 2,806 license-verified SKILL.md agent skills packaged as installable plugins across 9 categories — works with Claude Code, Codex, Cursor, and Gemini CLI.* ⭐ 3 [MIT]
- **[Elephant-Goldfish Model (EGM)](https://github.com/google/elephant-goldfish-model)** — *Google's open-source spec-driven development plugin — a deep-context "elephant" agent drafts designs while fresh zero-context "goldfish" subagents stress-test them for blind spots before implementation. Works with Claude Code, Codex, and Antigravity.* ⭐ 7.3k [Python]
- **[gstack](https://github.com/garrytan/gstack)** — *Garry Tan's opinionated collection of Claude Code and Codex skills for product, design, engineering, release management, documentation, and QA.*
- **[Google Skills](https://github.com/google/skills)** — *Google's official Agent Skills repo — 100+ skills for Google Cloud (GKE, BigQuery, Gemini API, Agent Platform) plus plugin bundles for Claude Code, Codex, and Antigravity.* ⭐ 19.1k
- **[headcount](https://github.com/cbrock84/headcount)** — *Agent organization structured as a company — 16 departments, 172 skills, each independently installable as a Claude Code or ChatGPT plugin. Skills auto-load by domain and are addressed as department:skill to avoid collisions.* ⭐ 2.1k [Markdown]
- **[HashiCorp Agent Skills](https://github.com/hashicorp/agent-skills)** — *Official agent skills and Claude Code plugins for Terraform and Packer — 20 skills across 16 Terraform and 4 Packer capabilities.* ⭐ 832
- **[k8s-skills](https://github.com/k8s-servant/k8s-skills)** — *26 read-only Kubernetes troubleshooting skills for Claude Code, Codex, Gemini CLI, and Copilot — each tested by a fresh agent on a real kind cluster with a three-tier command safety model (run freely / ask first / never run) and an Undo line for every change.* ⭐ 23 [Shell]
- **[last30days](https://github.com/mvanhorn/last30days-skill)** — *AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web, then synthesizes a grounded summary of what actually matters.* ⭐ 58.9k
- **[Pentest AI Agents](https://github.com/0xSteph/pentest-ai-agents)** — *Specialized subagents for authorized penetration testing, recon, exploit research, detection building, auditing, and reporting.*
- **[PM Skills](https://github.com/phuryn/pm-skills)** — *More than 100 product-management skills, commands, and plugins for planning, backlog management, and stakeholder communications.*
- **[Skills for Real Engineers](https://github.com/mattpocock/skills)** — *Practical engineering skills from Matt Pocock's `.agents` directory.*

### Specialized Skills

- **[blurt](https://github.com/AGIHunt/blurt)** — *Record your screen and talk — your coding agent turns the walkthrough into separate bug tickets, ideas, and todos with the exact frames marked. Agent skill + macOS menu-bar app for Claude Code and Codex.* ⭐ 107 [TypeScript]
- **[Archify](https://github.com/tt-a1i/archify)** — *Agent skill for beautiful, verifiable architecture, workflow, sequence, data-flow, and lifecycle diagrams — self-contained HTML with motion, dark/light themes, Before/Delta/After comparison, and PNG/SVG/WebM export. Supports Cursor, Claude Code, Codex, and OpenCode.* ⭐ 7.5k [HTML]
- **[adhd](https://github.com/UditAkhourii/adhd)** — *Tree-of-thought skill that explores divergent approaches, scores them, prunes weak paths, and deepens strong candidates.*
- **[Cookiy User Research Skill](https://github.com/cookiy-ai/user-research-skill)** — *End-to-end user-research skill covering AI interviews, synthetic users, quantitative surveys, and participant recruitment.*
- **[Diagram Design](https://github.com/cathrynlavery/diagram-design)** — *Editorial-quality diagram skill for Claude Code using self-contained HTML and SVG.*
- **[Hallmark](https://www.usehallmark.com/)** — *Design skill with themes and quality checks intended to prevent generic AI-generated output.*
- **[i-have-adhd](https://github.com/ayghri/i-have-adhd)** — *ADHD-friendly skill that keeps agent output direct and scannable.*
- **[Impeccable](https://github.com/pbakaus/impeccable)** — *Design guidance skill for AI coding agents — 24 commands, 60 deterministic detector rules, and live browser iteration to prevent generic AI-generated frontend design. Supports Cursor, Claude Code, Codex, Hermes, and more.* ⭐ 78.5k [JavaScript]
- **[Improve](https://github.com/shadcn/improve)** — *Agent skill that audits any codebase and writes self-contained implementation plans for cheaper models to execute — fans out parallel subagents across 9 categories (security, perf, tests, tech debt, etc.), vets every finding, then produces plans with verification gates and STOP conditions.* ⭐ 11.5k [TypeScript]
- **[Obsidian Skills](https://github.com/kepano/obsidian-skills)** — *Skills for creating and editing Markdown, Bases, JSON Canvas, and using the Obsidian CLI.*
- **[Ponytail](https://github.com/dietrichgebert/ponytail)** — *Cross-agent ruleset that encourages minimal, reuse-first implementations.*
- **[scroll-craft](https://github.com/nateherkai/scroll-craft)** — *Agent skill for building premium, immersive scroll-driven websites with a real design standard — treats interaction and craft as one job, refuses generic AI layouts, and includes an approved ten-site reference collection, depth-plane planning, and verification tools. Works with Codex, Claude Code, and other coding agents; also ships as a Claude Code plugin.* ⭐ 5.8k [JavaScript]
- **[Stop Slop](https://github.com/hardikpandya/stop-slop)** — *Skill file for removing common AI tells from prose.*
- **[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — *AI skill providing design intelligence for professional UI/UX across multiple platforms — design system generator, pattern recommendations, and multi-framework support (React, Tailwind, HTML5). Works with Claude Code, Cursor, Codex, Copilot, Windsurf, and more.* ⭐ 89.3k [Python]

## Skill Development & Management

### Creation & Optimization

- **[book-to-skill](https://github.com/virgiliojr94/book-to-skill)** — *Turn technical book PDFs into structured agent skills.*
- **[Ratchet](https://github.com/itsthecsguy/ratchet)** — *Typecheck and enforce AI agent skills deterministically — turns CLAUDE.md, AGENTS.md, and SKILL.md guardrails into rules that lint in ~36ms and block violations at tool-call time in ~1.8ms. Single 5MB Rust binary, offline, zero API keys, works with 9 coding-agent harnesses + Git pre-commit + CI.* ⭐ 380 [Rust]
- **[Skill Recorder](https://github.com/microsoft/skill-recorder)** — *Microsoft desktop app that records on-screen work sessions and uses the GitHub Copilot SDK to reconstruct them as an intent + ordered steps, then generates reusable Skills or Automations for Microsoft Autopilots.* ⭐ 4.4k [TypeScript]
- **[skill-distill](https://github.com/sybil-solutions/skill-distill)** — *Distill a good Claude Code or Codex session into a skill an open-weight model can follow — the teacher (frontier model) writes a skill, spins up the student (e.g. DeepSeek on omp) in tmux on a fresh copy, compares output to the reference, finds the first divergence, fixes the skill, and re-runs three trials per version until the student matches. You make the final call.* ⭐ 1.3k [Python]
- **[SkillClaw](https://github.com/AMAP-ML/SkillClaw)** — *Agentic evolver for improving skills collectively through automated iteration.*
- **[SkillOpt](https://microsoft.github.io/SkillOpt/)** — *Microsoft Research project for optimizing natural-language skill documents through rollouts, reflection, bounded edits, and validation.*

### Packaging, Discovery & Installation

- **[Agent Package Manager](https://github.com/microsoft/apm)** — *Microsoft's package manager for discovering, installing, and versioning agent packages.*
- **[Agent Plugins](https://agent-plugins.org)** — *Open standard for packaging skills, MCP servers, and other reusable components into portable plugins.*
- **[asm](https://github.com/luongnv89/asm)** — *Universal skill manager spanning multiple AI agent platforms.*
- **[jevgrep](https://github.com/dzhng/jevgrep)** — *CLI for coding agents that finds relevant files and source excerpts by describing code behavior — uses Jev for semantic ranking with MCP server and agent skill support.* ⭐ 2.2k [TypeScript]
- **[OpenSpace](https://github.com/HKUDS/OpenSpace)** — *Marketplace-based discovery, installation, and management layer for agent skills.*
- **[SkillsGate](https://github.com/skillsgate/skillsgate)** — *Visual desktop and TUI skill manager supporting many AI agents.*

## Agent Frameworks & SDKs

- **[aichat](https://github.com/sigoden/aichat)** — *All-in-one LLM CLI in Rust with shell assistant, chat REPL, RAG, and AI tools/agents — one binary that works with OpenAI, Claude, Gemini, Ollama, Groq, and more.* ⭐ 10.4k [Rust]
- **[Agent Gateway](https://agentgateway.dev/)** — *Gateway for routing, securing, observing, and governing LLM, MCP, and agent-to-agent traffic.*
- **[Agent-Native](https://www.agent-native.com/)** — *Open source framework for building apps where AI agents and UI share the same database, actions, and application state — agents and interfaces operate on the same primitives for unified state management.* ⭐ ?
- **[Keystone](https://github.com/tacoda/keystone)** — *Agent charter framework that projects one versioned set of repository standards to multiple coding-agent harnesses.*
- **[LifeOS](https://github.com/danielmiessler/LifeOS)** — *General-purpose AI harness for life and work that captures goals, context, and preferences.*
- **[Cua](https://github.com/trycua/cua)** — *Open-source computer-use infrastructure — cross-OS drivers, agent-ready sandboxes, and benchmarks for training and evaluating AI agents that control full desktops.* ⭐ 26.8k
- **[Hatchet](https://github.com/hatchet-dev/hatchet)** — *Orchestration engine for background tasks, AI agents, and durable workflows — DAG-based execution, automatic retries, queuing, real-time monitoring, and alerting. Supports Python, TypeScript, Go, and Ruby. Self-host or use Hatchet Cloud.* ⭐ 8.1k [Go]
- **[Hybro](https://github.com/hybroai/hybro)** — *Open-source agent interoperability platform — connect local and remote agents (Claude Code, Codex, CrewAI, LangChain, Hermes, Pi, n8n, and more) over the Agent2Agent (A2A) protocol, with multi-agent execution rooms, real-time SSE streaming, an interactive A2A Agent Inspector, and MCP gateway. One container runs everything.* ⭐ 24 [Python]
- **[Mika](https://github.com/wangzan101/Mika)** — *On-device AI agent for Android — operates apps and the web on a hidden background screen while you keep using your phone. Reads the screen and finds buttons like a person (no per-app integration), runs code, makes images/videos, places calls, and turns finished tasks into reusable skills. One APK, no root, no server, your data stays on your phone.* ⭐ 10.8k [Kotlin]
- **[Mobilerun](https://github.com/droidrun/mobilerun)** — *Framework for controlling Android and iOS devices with LLM agents.*
- **[Phone Harness](https://github.com/ShawnPana/phone-harness)** — *Thin harness that connects an LLM agent directly to a real iPhone via macOS iPhone Mirroring — screencapture + Vision OCR for perception, CGEvents for taps, no jailbreak or WebDriverAgent.* ⭐ 2.6k [Python]
- **[Omnigent](https://github.com/omnigent-ai/omnigent)** — *Meta-harness for orchestrating Claude Code, Codex, Cursor, Pi, and custom agents.*
- **[Shepherd](https://github.com/shepherd-agents/shepherd)** — *Runtime substrate that turns agent execution into a reversible, Git-like trace — meta-agents can observe, fork, replay, and revert any run with copy-on-write forking ~5x faster than docker commit and ~95% KV-cache reuse on replay.* ⭐ 2.3k [Python]
- **[OpenSRE](https://github.com/Tracer-Cloud/opensre)** — *Open-source framework for building your own AI SRE agents — connect 60+ monitoring/incident tools (Datadog, Grafana, Slack), define workflows, and get root-cause analysis and remediation on your own infrastructure.* ⭐ 11.4k [Python]
- **[OpenBot](https://github.com/CopilotKit/openbot)** — *Self-hosted agent governance platform with isolated browsers, files, policies, audit trails, and human takeover.*
- **[Plano](https://github.com/katanemo/plano)** — *AI-native proxy and data plane with LLM routing, observability, and cost optimization.*
- **[Strands Agents](https://strandsagents.com/)** — *Amazon's Python and TypeScript SDK for agents with tool use, memory, and multi-agent orchestration.*
- **[system-one](https://iamaamir.github.io/system-one/pi/)** — *Provider-neutral System One SDK for TypeScript — typed decisions (choice, score, noul) that run against Jev, Reflex, or any /v1/systemone endpoint, with a Pi agent integration.* ⭐ 47 [TypeScript]

## Agent Workflows & Applications

- **[AI Job Search](https://github.com/MadsLorentzen/ai-job-search)** — *Claude Code workflow for evaluating job postings, tailoring CVs, writing cover letters, and preparing for interviews.*
- **[Dossier](https://github.com/AienTech/dossier)** — *Self-hosted job search app that uses local or hosted LLMs to write tailored resumes and cover letters from your profile — tracks applications from draft to offer, with optional AI job agent, Claude connector, and Gmail integration.* ⭐ 2.4k [TypeScript]
- **[OpenMuse](https://github.com/CopilotKit/openmuse)** — *Open-source personal agent app with a persistent browser, terminal, files, and durable task plans — built with CopilotKit React Native for iOS/Android/web, with Gmail/Calendar integration, approvals, goals tracking, and document form-filling.* ⭐ 5.2k [TypeScript]

## Agent Tools & Integrations

- **[ACI](https://github.com/aipotheosis-labs/aci)** — *Tool-calling platform connecting hundreds of tools to agentic IDEs and custom agents through function calling or MCP.*
- **[DevOps & Security Agent Skills](https://github.com/BagelHole/DevOps-Security-Agent-Skills)** — *160+ production-ready agent skills for DevOps, security, infrastructure, and compliance — Kubernetes, Terraform, AWS/Azure/GCP, SOC2/ISO27001, and incident response.* ⭐ 41
- **[CLI-Anything](https://github.com/HKUDS/CLI-Anything)** — *Make applications agent-native by exposing them through standardized command-line interfaces.*
- **[Dead Simple Email](https://deadsimple.email/)** — *API-created email inboxes for agents with sending and structured reply webhooks.*
- **[AgentMail](https://www.agentmail.to/)** — *Email inbox API for AI agents — programmatic inbox creation, send/receive with threading, webhooks, custom domains, and MCP server integration.*
- **[AIO Sandbox](https://github.com/agent-infra/sandbox)** — *All-in-one Docker sandbox combining browser, shell, filesystem, VSCode, Jupyter, and MCP server for AI agent execution — run agents safely with API key auth and reproducible pinned deployments.* ⭐ 6.2k [Python]
- **[Fabric](https://github.com/danielmiessler/Fabric)** — *Open-source framework for augmenting humans with AI via a crowdsourced library of modular prompts (patterns) usable anywhere — CLI, REST API, and custom stitches for chaining patterns across local and cloud models.* ⭐ 44.5k [Go]
- **[Headroom](https://github.com/chopratejas/headroom)** — *Compress tool output, logs, files, and RAG chunks before they reach an LLM.*
- **[Kanzo](https://github.com/emanuele-em/kanzo)** — *Self-hosted kanban board and MCP server in a 4.5 MB binary — humans and coding agents share the same task board, agents pick up tasks via MCP, and it runs with zero setup.* ⭐ 1.0k [Rust]
- **[Persona](https://github.com/runtypelabs/persona)** — *Drop-in AI chat widget for websites with streaming, WebMCP page tools, voice I/O, multi-modal content, approval gates, and a plugin system — framework-agnostic TypeScript that works alongside React, Vue, or any FE stack.* ⭐ 264 [TypeScript]

## MCP Servers & Tools

- **[Blitz](https://github.com/h3ma209/blitz)** — *Lightweight Rust API client with a built-in 42-tool MCP server — lets Cursor, Claude, and other agents call your APIs from a local workbench with macOS Keychain secrets, Git-native sync, and zero cloud accounts. Postman alternative at ~10MB CLI / ~200MB GUI.* ⭐ 56 [Rust]
- **[Context Forge](https://github.com/IBM/mcp-context-forge)** — *Gateway, registry, and proxy for MCP, A2A, REST, and gRPC APIs.*
- **[Context Mode](https://github.com/mksglu/context-mode)** — *MCP server that sandboxes tool output to cut context window usage by 98%, persists session memory across compaction, enforces routing, and reduces output-token filler — supports 17 platforms including Claude Code, Codex, Cursor, Copilot, and more.* ⭐ 20.3k [TypeScript]
- **[GraphJin](https://github.com/dosco/graphjin)** — *Compiler and runtime that gives AI agents one governed graph over databases, files, APIs, and code via GraphQL + MCP — agents discover before acting, validate queries, and every answer is checked against an execution ledger.* ⭐ 3.2k [Go]
- **[REA](https://github.com/morluto/rea)** — *One MCP for reverse engineering — lets AI agents inspect native binaries, Electron/JS apps, .NET assemblies, and websites without source code, explain how features work with evidence, and reconstruct them locally.* ⭐ 16.8k [Python]
- **[ripwire](https://github.com/redhat-et/ripwire)** — *The "ripgrep of AI context" — zero-dependency C++23 CLI + MCP server for coding agents that finds what you want without reading the repo, with blast-radius, tests-to-run, and quality-delta analysis.* ⭐ 1.9k [C++]
- **[Snyk MCP Cheat Sheet](https://snyk.io/articles/snyk-mcp-cheat-sheet/)** — *Practical guide to the Snyk MCP Server — install, configure (stdio/SSE), and run security scans (Code, SCA, IaC) autonomously from AI coding assistants like Claude Code, Cursor, Copilot, and Windsurf.*
- **[Webclaw](https://webclaw.io/)** — *API, MCP server, and CLI that converts URLs into LLM-ready Markdown or JSON.*

## Browser Automation & Web Access

- **[BrowserOS](https://github.com/browseros-ai/BrowserOS)** — *Open-source agentic browser combining search, browsing, and agent capabilities.*
- **[CloakBrowser](https://github.com/CloakHQ/CloakBrowser)** — *Stealth Chromium and drop-in Playwright replacement with fingerprint patches.*
- **[FSB (Full Self Browsing)](https://github.com/lakshmanturlapati/FSB)** — *DOM-first browser automation for Chrome and MCP clients.*
- **[Kitesurf](https://blog.cloudflare.com/kitesurf/)** — *Cloudflare's agent-first browser built on Workers and V8 isolates.*
- **[Lightpanda](https://lightpanda.io/)** — *Headless browser written in Zig for AI agents, scraping, and automation.*
- **[Obscura](https://github.com/h4ckf0r0day/obscura)** — *Open-source headless browser purpose-built for AI agents and web scraping.*
- **[OpenTabs](https://github.com/opentabs-dev/opentabs)** — *Browser automation that calls APIs rather than manipulating the DOM.*
- **[Vessel](https://quantaintellect.com/)** — *Browser for AI assistants with supervised navigation, persistent sessions, and MCP-native tools.*
- **[zvec-grep](https://github.com/zvec-ai/zvec-grep)** — *Local-first search layer unifying ripgrep, BM25, and vector search behind one CLI/MCP interface for humans and AI agents — reduces tool calls and context tokens for code and document retrieval.* ⭐ 1.3k [TypeScript]

## Knowledge, Memory & Retrieval

- **[Chunkr](https://github.com/lumina-ai-inc/chunkr)** — *Vision infrastructure for converting complex documents, PDFs, images, and scans into structured LLM-ready data.*
- **[claude-mem](https://github.com/thedotmack/claude-mem)** — *Persistent context across sessions for every AI agent — captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode, and more.* ⭐ 121.9k [TypeScript]
- **[Engraphis](https://engraphis.com/)** — *Local-first memory engine with durable scoped memory and hybrid vector, keyword, and graph recall.*
- **[Hippo Memory](https://github.com/kitfunso/hippo-memory)** — *Biologically-inspired agent memory layer — hippocampal decay, retrieval strengthening, and consolidation in a zero-dependency SQLite store shared across Claude Code, Codex, Cursor, and any MCP client.* ⭐ 728 [TypeScript]
- **[mnem](https://github.com/uranid/mnem)** — *Git for AI agent knowledge — a persistent, versioned memory layer with hybrid GraphRAG retrieval that runs entirely offline. Commit, branch, and diff knowledge the way you do code, with a CLI, HTTP API, and Python SDK.* ⭐ 207 [Rust]
- **[Mnemosyne](https://mnemosyne.site/)** — *SQLite-backed memory engine for Hermes Agent with tiered memory and hybrid search.*
- **[MemOS](https://github.com/MemTensor/MemOS)** — *Memory OS for LLMs and AI agents — unified store/retrieve/manage API with hybrid retrieval, multi-modal memory, cross-task skill reuse, and 35% token savings.* ⭐ 11.1k [Python]
- **[OKF Agent Memory](https://github.com/okf-memory/okf-agent-memory)** — *Git-native persistent memory for AI coding agents implementing Google OKF v0.2 with sub-300µs BM25 search, embedded MCP server, and progressive disclosure — cuts token bloat 80% with zero external dependencies.* ⭐ 374 [Go]
- **[OpenWiki](https://github.com/langchain-ai/openwiki)** — *CLI that generates and self-maintains a linked Markdown wiki for your codebase or personal knowledge, built for agents to read as memory — with grounded claims, CI auto-updates, and integrations for Codex, Claude Code, OpenCode, and Cursor.* ⭐ 15.8k [TypeScript]
- **[OpenViking](https://github.com/volcengine/OpenViking)** — *Context database unifying agent memory, knowledge, and skills in a virtual filesystem.*
- **[Operator Memory](https://github.com/aerovato/operator-memory)** — *Self-improving context engine for coding agents — stores specs, decisions, standards, research, and lessons as Markdown across project and user partitions, so every new session starts knowing what the last one learned. Supports Claude Code, Codex, OpenCode, Pi, and DeepSeek.* ⭐ 406 [TypeScript]
- **[Stash](https://www.joinstash.ai/)** — *Knowledge bases that give agents structured access to personal and team knowledge.*
- **[Trail-Code](https://github.com/trailhq/Trail-Code)** — *One shared memory for every coding agent on your team — gives Claude Code, Cursor, and Codex a map of your code and your team's past decisions so they pick up where you left off. Commits shared learnings to the repo so teammates start from accumulated context.* ⭐ 11.7k [TypeScript]
- **[TrustGraph](https://github.com/trustgraph-ai/trustgraph)** — *Deterministic context engineering platform that connects open models with ontologies and context graph harnesses to build explainable, reliable agents.* ⭐ 2.5k [Python]
- **[Understand-Anything](https://github.com/Egonex-AI/Understand-Anything)** — *Turn codebases into interactive knowledge graphs for exploration, search, and questions.*

## Evaluation & Testing

- **[Agent Beacon](https://github.com/Asymptote-Labs/agent-beacon)** — *Open-source telemetry layer for AI agents — captures activity across local, CI, and cloud runtimes, normalizes into a unified event model with local-first JSONL storage, dashboard, and SIEM forwarding.* ⭐ 312 [Go]
- **[Agent Behavior](https://github.com/braintrustdata/agentbehavior)** — *Open format for documenting durable behavioral commitments and defining good agent behavior.*
- **[Agent QA](https://github.com/vostride/agent-qa)** — *QA harness for natural-language web and mobile regression tests with persistent memory and self-healing execution.*
- **[AgentSight](https://github.com/eunomia-bpf/agentsight)** — *eBPF-based system-level observability for AI agents — connects prompts, model calls, and tool decisions to real system effects (processes, files, network) for debugging and failure analysis.* ⭐ 613 [Rust]
- **[AI Decision System](https://github.com/BichengWang/ai-decision-system)** — *Replayable, offline-verifiable decision records for AI-assisted go/no-go decisions — typed model answers, policy-gated approvals, A/B ship gates, and release gates that third parties can re-check against frozen inputs and rules.* ⭐ 135 [Jupyter Notebook]
- **[Atelier](https://github.com/yannickYamo/atelier)** — *Flags what your agent made up — a check any coding agent can call for invented facts, copied passages, and broken rules. Learns your standard from finished work you'd sign (blog posts, newsletters, essays), writes new pieces to that standard, and lists any figure or name not in the material you provided. MCP-compatible, works with Claude Code.* ⭐ 0 [TypeScript]
- **[Blazo](https://github.com/agentblazo/blazo)** — *Open-source observability for AI agents — OpenTelemetry-based SDK, local collector, and live Next.js dashboard with deterministic detection of stuck runs, repeated tool calls, and loops.* ⭐ 13 [TypeScript]
- **[DeepEval](https://deepeval.com/)** — *Open-source LLM evaluation framework with pytest-style metrics for RAG, AI agents, chatbots, and multi-turn conversations — includes prompt optimization, synthetic data generation, and CI/CD integration.* ⭐ 19.0k [Python]
- **[e2e](https://github.com/tester-army/e2e)** — *TypeScript end-to-end test runner by TesterArmy — mix deterministic locators and assertions with agent steps (`agent.act`, `agent.assert`, `agent.extract`) that drive a real browser, iOS simulator, or Android emulator, with replay caching so passing agent steps skip the model call.* ⭐ 1.8k [TypeScript]
- **[Harness Score](https://paladini.io/harness-score/)** — *Deterministic scoring system for measuring how well a codebase supports AI coding agents.*
- **[iFixAi](https://github.com/ifixai-ai/iFixAi)** — *Independent auditing CLI for AI agents — runs 32 inspections across five pillars (adversarial depth + operational assurance) to grade whether an agent does its intended job, producing an A–F scorecard in under 120 seconds. Integrates with Claude Code, Codex, Cursor, and more.* ⭐ 11.2k [Python]
- **[Promptfoo](https://github.com/promptfoo/promptfoo)** — *CLI and library for evaluating and red-teaming LLM apps — test prompts, agents, and RAG with declarative configs, compare models (GPT, Claude, Gemini, DeepSeek), and integrate into CI/CD. Used by OpenAI and Anthropic.* ⭐ 25.9k [TypeScript]
- **[Waza](https://github.com/microsoft/waza)** — *Microsoft's Go CLI and framework for evaluating agent skills — scaffold eval suites, run benchmarks, and compare results across models to measure and improve skill quality.* ⭐ 1.3k [Go]

## Security & Red Teaming

- **[Agent Approve](https://www.agentapprove.com/)** — *Approval gates for destructive commands issued by AI coding agents.*
- **[Agentic Bug Hunter](https://github.com/Awarexone/Agentic-Bug-Hunter)** — *AI-powered bug bounty toolkit that runs recon, vulnerability testing, and validation gates in your terminal, then writes submission-ready reports for HackerOne, Bugcrowd, and Immunefi.* ⭐ 4.4k [Python]
- **[FailproofAI](https://github.com/FailproofAI/failproofai)** — *Observability and policy enforcement for AI agent harnesses — captures every run, enforces 40 built-in reliability policies, and provides a local dashboard with no account required.* ⭐ 1.2k [TypeScript]
- **[Iron Proxy](https://github.com/paradigmxyz/iron-proxy)** — *Default-deny egress firewall with secret injection, audit trails, and SSRF protection.*
- **[Pi Guardrails](https://github.com/aliou/pi-guardrails)** — *Security hooks for Pi — prevents agents from reading secrets, writing protected files, accessing paths outside the workspace, or running dangerous shell commands. Four extensions for file protection, path access control, permission gating, and Herdr integration.* ⭐ 294 [TypeScript]
- **[Prismor](https://github.com/PrismorSec/prismor)** — *Self-hosted runtime control plane for AI agents — observes, HITL-approves, or blocks rogue tool calls before execution. Catches prompt injection, secret exfiltration, memory poisoning (CLAUDE.md/AGENTS.md changes), privilege escalation, and supply-chain risks. Agent-agnostic (Claude Code, Codex, LangChain, MCP), policy engine with observe/enforce modes, local dashboard, secrets cloaking.* ⭐ 1.2k [Python]
- **[prodsec-skills](https://github.com/RedHatProductSecurity/prodsec-skills)** — *Red Hat's collection of security skills for AI coding assistants — encodes input/output sanitization, fuzzing, differential review, and other best practices as SKILL.md files that Claude Code, Cursor, Copilot, and other assistants consume directly while writing and auditing code.* ⭐ 198 [Python]
- **[safe-anything](https://github.com/erkamyaman/safe-anything)** — *Fast 100% Rust vulnerability scanner — detects XSS, SQL injection, leaked secrets, dependency CVEs, and misconfigured AI agent setups. Ships as a CLI, Claude plugin, and MCP server.* ⭐ 409 [Rust]
- **[Security Audit Skill](https://github.com/cloudflare/security-audit-skill)** — *Cloudflare's coding-agent skill for multi-phase security audits with independently verified, machine-readable findings.* ⭐ 3.6k [JavaScript]
- **[SkillSpector](https://github.com/NVIDIA/SkillSpector)** — *NVIDIA's security scanner for AI agent skills — detects vulnerabilities, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before install.* ⭐ 15.9k [Python]
- **[Snyk MCP Cheat Sheet](https://snyk.io/articles/snyk-mcp-cheat-sheet/)** — *Practical guide to the Snyk MCP Server — install, configure (stdio/SSE), and run security scans (Code, SCA, IaC) autonomously from AI coding assistants like Claude Code, Cursor, Copilot, and Windsurf.*
- **[Tracekit](https://github.com/Cygnux-Labs/Tracekit)** — *Tamper-evident tracing, policy gates, and cross-checks for AI agents — signs every tool call and decision into a hash chain, produces one offline-verifiable `.tkb` file per run. Integrates with Claude Code, OpenAI Agents SDK, LangChain/LangGraph, MCP, and more.* ⭐ 602 [Python]
- **[varlock](https://github.com/dmno-dev/varlock)** — *AI-safe .env management — gives coding agents the schema and context they need from your environment variables while keeping actual secret values locked away from the model. Works across 9+ coding-agent harnesses with native hooks, Git pre-commit, and CI.* ⭐ 5.2k [TypeScript]

## Model Serving & Inference

- **[LlamaStash](https://llamastash.dev/)** — *Terminal-native local-LLM launcher with a llama.cpp backend and OpenAI and Anthropic proxies.*
- **[llmfit](https://github.com/AlexsJones/llmfit)** — *Terminal tool that right-sizes LLM models to your RAM, CPU, and GPU — detects hardware, scores quality/speed/fit/context, and tells you which models will actually run well, with an interactive TUI and local benchmarking.* ⭐ 33.9k [Rust]
- **[Magnitude](https://github.com/magnitudedev/magnitude)** — *Open source inference engine that profiles your hardware, recommends the best local models, and compiles tuned kernels for up to 2x faster inference than llama.cpp — plugs into Hermes, Claude Code, Codex, and other agents out of the box.* ⭐ 6.1k [Rust]
- **[Mesh LLM](https://meshllm.cloud/)** — *Distributed LLM inference across multiple machines.*
- **[ODS](https://github.com/Osmantic/ODS)** — *All-in-one local server setup for LLM inference, chat, voice, agents, workflows, RAG, and image generation.*
- **[OmniRoute](https://github.com/diegosouzapw/OmniRoute)** — *AI gateway with quota-aware fallback, token compression, and MCP/A2A support.*
- **[Otari](https://github.com/mozilla-ai/otari)** — *Open-source, self-hosted OpenAI-compatible LLM gateway from Mozilla AI — one endpoint for 40+ providers, virtual API keys with user/workspace/model scope, budget enforcement before dispatch, usage tracking after settlement, local routing policies for failover and weighting, and optional code execution, web search, MCP, and inference guardrails.* ⭐ 519 [Python]
- **[OCP (Open Claude Proxy)](https://github.com/dtzp555-max/ocp)** — *Turns a Claude Pro/Max subscription into an OpenAI-compatible API on localhost — LAN multi-user keys with per-key quotas, response cache, and one-shot client setup for Cline, Aider, Cursor, Continue.dev, and OpenClaw. $0 extra API cost.* ⭐ 128 [JavaScript]
- **[Splash](https://github.com/incoai/splash)** — *Local inference engine for Apple silicon built around the model — DFlash 2 speculative decoding (2.7–4.6× vs MTP), specialized Metal kernels, OpenAI/Anthropic-compatible API, and one-command coding-agent launchers (Claude, Codex, OpenCode, Hermes).* ⭐ 1.2k [Metal]
- **[WorkWeave Router](https://github.com/workweave/router)** — *Drop-in model router for Anthropic, OpenAI, and Gemini that picks the best model per request using an on-box embedder — cuts costs 40-70% with just an endpoint change.* ⭐ 2.7k [Go]
- **[TurboFieldfare](https://github.com/drumih/turbo-fieldfare)** — *Swift and Metal runtime for running Gemma models on Apple Silicon with SSD-backed expert streaming.*

## Infrastructure & MLOps

- **[AIO Sandbox](https://github.com/agent-infra/sandbox)** — *All-in-one Docker sandbox for AI agents combining browser, shell, filesystem, VSCode Server, Jupyter, and MCP in a single container — spin up isolated agent environments with API key auth in 30 seconds.* ⭐ 6.1k [TypeScript]
- **[Agent Lightning](https://github.com/microsoft/agent-lightning)** — *Microsoft's ~3,500-line agentic RL framework for training AI agents with real harnesses — agents run with zero code changes through a proxy gateway while verl + vLLM handle policy updates, with native Kubernetes rollout support.* ⭐ 18.6k [Python]
- **[CubeSandbox](https://github.com/TencentCloud/CubeSandbox)** — *Lightweight sandbox for safely running untrusted agent code at scale.*
- **[Dagger](https://github.com/dagger/dagger)** — *Programmable CI/CD automation engine that runs locally, in CI, or in the cloud — SDKs for 8 languages, containerized and cached execution, OpenTelemetry tracing, and agent-friendly module ecosystem for building, testing, and shipping any codebase.* ⭐ 16.3k [Go]
- **[Entire](https://entire.io/)** — *Store agent sessions with Git commits so intent and context can be searched and resumed.*
- **[forkd](https://github.com/deeplethe/forkd)** — *MicroVM sandbox runtime for AI agent fan-out — fork 100 KVM-isolated children from a warm parent snapshot in ~100 ms with copy-on-write memory, and BRANCH live VMs in ~56 ms.* ⭐ 2.9k [Rust]
- **[iii](https://github.com/iii-hq/iii)** — *Backend platform combining queues, cron, HTTP, agents, sandboxes, and observability around three primitives.*
- **[InsForge](https://github.com/InsForge/InsForge)** — *Backend platform providing coding agents with database, auth, storage, compute, hosting, and an AI gateway.*
- **[OpenLIT](https://github.com/openlit/openlit)** — *Open-source agent harness engineering platform built on OpenTelemetry — trace, evaluate, guard, and improve AI agents with LLM-as-a-judge evals, guardrails, prompt management, cost tracking, GPU monitoring, and coding-agent observability for Claude Code, Cursor, and Codex. Apache 2.0, self-hosted.* ⭐ 2.9k [TypeScript]
- **[Nightona](https://github.com/nightona-co/nightona)** — *Open-source community fork of Daytona (v0.190.0, AGPL-3.0) — secure, elastic sandbox infrastructure for running AI-generated code and agent workflows. Self-hostable alternative after Daytona went private.* ⭐ 9 [Go]
- **[Overmind](https://github.com/overmind-core/overmind)** — *Training platform for specialized agents — turns production OpenTelemetry traces into versioned eval and training datasets, runs prompt/tool/control-flow optimiser experiments (winner is a git diff), fine-tunes models you own against your eval metrics, and serves them via one OpenAI-compatible API. SDK/CLI are MIT; platform is AGPL-3.0 and self-hostable. MCP server for Cursor, Claude Code, OpenCode, and Codex.* ⭐ 26 [Python]
- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** — *Data-context and business-semantics platform with MCP support for agent discovery.*
- **[OpenShip](https://github.com/oblien/openship)** — *Self-hosted deployment platform for AI applications.*
- **[Preloop](https://preloop.dev/)** — *Agent-native CI engine with GitHub Actions compatibility, isolated microVMs, live debugging, and local workflows.*
- **[Reef](https://github.com/Human-Agent-Society/reef)** — *First open-source infrastructure for continually self-improving agents — connects inference, feedback, learning, and versioned delivery to train model weights (via Slime/SGLang) or evolve an agent's harness (prompts, rules, skills) without local GPUs.* ⭐ 7.6k [Python]

## AI Desktop & Apps

- **[Buzz](https://github.com/block/buzz)** — *Self-hosted workspace where humans and agents share channels, Git events, workflows, and an audit trail.*
- **[Call.md](https://github.com/video-db/call.md)** — *Turn meetings into live agent loops — records, transcribes, and analyzes calls in real-time with AI intelligence and action items.* ⭐ 1.1k [TypeScript]
- **[CodexBar](https://codexbar.app/)** — *macOS menu bar app for tracking AI coding-tool limits, quotas, and spending.*
- **[Cotabby](https://cotabby.app/)** — *Local AI autocomplete for code, text, and commands in any macOS application.*
- **[Herdr HUD](https://github.com/finna/herdr-hud)** — *Floating desktop HUD for macOS and Windows that lets you monitor coding agents, read output, and send prompts while gaming — works with Herdr persistent terminal sessions across computers.* ⭐ 72 [C#]
- **[Open Pencil](https://github.com/open-pencil/open-pencil)** — *AI-native design editor and open-source Figma alternative — build and iterate on designs with AI assistance in a familiar canvas workflow.* ⭐ 8.1k [TypeScript]
- **[Screenshot to Code](https://github.com/abi/screenshot-to-code)** — *Drop in a design screenshot and get clean HTML/Tailwind/React/Vue code back — fast prototyping from mockups without manual transcription.* ⭐ 79.3k [Python]
- **[OpenWhispr](https://github.com/OpenWhispr/openwhispr)** — *Privacy-first, cross-platform voice-to-text dictation running local Nvidia Parakeet/Whisper or cloud models (BYOK) — on-device transcription without sending audio to the cloud.* ⭐ 6.1k [JavaScript]
- **[VoiceStudio](https://github.com/debpalash/VoiceStudio)** — *Fully local, open-source ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription, and audiobook creation in 646 languages.* ⭐ 28.6k [Python]
- **[Voicebox](https://github.com/jamiepine/voicebox)** — *Local-first AI voice studio combining voice cloning (8 TTS engines, 23 languages), global dictation, and MCP server for giving agents voice output — open-source ElevenLabs + WisprFlow alternative running on your machine.* ⭐ 57.3k [Python]
- **[ExGhostty](https://github.com/rarnu/ExGhostty)** — *SSH client with connection management, SFTP, port forwarding, and a terminal-aware AI assistant.*
- **[FigCraft](https://github.com/storytold/figcraft)** — *Open-source Figma alternative in pure Rust — interface design, prototyping, and vector editing with an MCP server exposing 400+ commands so AI agents can drive the full tool headlessly.* ⭐ 3.5k [Rust]
- **[Hermes WebUI](https://github.com/nesquena/hermes-webui)** — *Web and mobile interface for Hermes Agent.*
- **[OpenWorker](https://github.com/andrewyng/openworker)** — *Desktop AI coworker for documents, Slack replies, calendar updates, and inbox triage.*
- **[PI-Desktop](https://pi-docs.aiuo.net/)** — *Modular desktop workspace for AI agents — projects, sessions, models, plugins, and workflows in one persistent local environment with no mandatory account or relay.* ⭐ ?
- **[Simple Markdown Editor](https://simplemarkdowneditor.com/)** — *Distraction-free Markdown editor for documentation and notes.*
- **[Walle](https://github.com/sidharthrajaram/walle)** — *macOS menu bar utility that cleans up after your coding agents — tracks what Claude Code and Codex changed, counts bytes actually written vs file size, and reverts or prunes agent edits. Entirely local, also works as a Claude Code plugin.* ⭐ 484 [Swift]

## Guides, Research & Reference

- **[12-Factor Agents](https://github.com/humanlayer/12-factor-agents)** — *Principles for building reliable, production-ready LLM-powered software.*
- **[AI Agents Are Becoming Employees](https://hackernoon.com/ai-agents-are-becoming-employees-the-architecture-of-work-has-to-change)** — *Article on enterprise AI agent architecture — why agents need organizational identity, least-privilege permissions, runtime policy enforcement (not prompt-as-security-boundary), observability, and lifecycle management, with examples from Microsoft Agent 365 and Google Cloud's agent platform.*
- **[AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners)** — *Microsoft's 18-lesson course covering AI agent fundamentals, frameworks, RAG, and production deployment — the standard starting point for building agents.* ⭐ 73.8k [Python]
- **[AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** — *Interactive guide to building AI systems from data pipelines through deployment.*
- **[Agentic Engineering Handbook](https://github.com/keyuchen21/agentic-engineering-handbook)** — *Structured learning roadmap consolidating 175+ official resources on OpenAI, Anthropic, MCP, harnesses, evals, and production agent systems — phased from fundamentals through long-running agents and safety.* ⭐ 398 [Python]
- **[Prompt Audit](https://github.com/anthropics/skills/blob/main/skills%2Fclaude-api%2Fshared%2Fprompt-audit.md)** — *Anthropic's non-interactive audit playbook for finding and removing dated prompting patterns ("cruft") from system prompts, tool definitions, and skill files — inventories the prompt surface, dates each instruction, scans against pattern tables, and produces a findings report plus proposed diff.*
- **[AI SRE Agent Diagnoses Incidents](https://hackernoon.com/i-built-an-ai-sre-agent-that-diagnoses-incidents-before-i-open-my-laptop)** — *Guide to building an SRE agent that correlates metrics, logs, and deployment history.*
- **[Awesome Design MD](https://github.com/VoltAgent/awesome-design-md)** — *Collection of `DESIGN.md` files for giving coding agents brand and design-system context.*
- **[Claude Code Prompt Library](https://code.claude.com/docs/en/prompt-library)** — *Official prompts for common Claude Code tasks, patterns, and workflows.*
- **[Learn Harness Engineering](https://walkinglabs.github.io/learn-harness-engineering)** — *Project-based course on harness engineering for AI coding agents — 13 lectures, 7 hands-on projects, and copy-ready templates (AGENTS.md, feature_list.json, init.sh) for making Codex, Claude Code, and other agents reliable through environment design, state management, verification, and control systems.* ⭐ 23.5k [TypeScript]
- **[Loop Engineering](https://github.com/cobusgreyling/loop-engineering)** — *Patterns, starters, and CLI tools for effective agent iteration with human feedback.*
- **[LLM Engineer Toolkit](https://github.com/KalyanKS-NLP/llm-engineer-toolkit)** — *Curated list of 120+ LLM libraries organized by category — a practical reference for finding the right tool for each stage of an LLM engineering stack.* ⭐ 10.7k
- **[Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide)** — *Guide to prompt engineering, context engineering, RAG, and AI agents.*

## AI Tools & CLI

- **[Bend](https://github.com/bendlang/bend)** — *Massively parallel language with dependent types and proof checking — `LAWS.bend` is AGENTS.md backed by mathematical proof, blocking AI coding mistakes at compile time. C speed on CPU, CUDA speed on GPU.* ⭐ 22.8k [Rust]
- **[career-ops](https://github.com/career-ops-hq/career-ops)** — *Open-source AI job search agent — scans job boards, scores each listing 1–5 against your CV, tailors an ATS-friendly resume and cover letter, generates interview prep, and tracks applications. Runs locally in Codex, OpenCode, Claude Code, and other AI CLIs.* ⭐ 85.1k [JavaScript]
- **[OpenEnv](https://github.com/huggingface/OpenEnv)** — *E2e framework for creating, deploying, and using isolated execution environments for agentic RL training — Gymnasium-style APIs (`step()`, `reset()`, `state()`), Docker packaging, one-command Hugging Face Spaces deployment, MCP-native environments, and LLM-as-a-judge eval support.* ⭐ 2.5k [Python]
- **[pg-jev](https://github.com/realZachi/pg-jev)** — *PostgreSQL extension that filters, ranks, and classifies rows with plain-language conditions using TypeSafe's Jev — no embeddings, no vector column, just `WHERE jev(people, 'the name is European')` composes with normal SQL.* ⭐ 1.2k [Python]
- **[Pi-Bolt](https://pi-bolt.opensec.in/)** — *Pi coding agent compiled to native machine code — 2-3x faster launch (45ms vs 128ms), ~1/3 CPU usage, no Node.js or Bun required. Drop-in replacement that carries over your existing Pi config and extensions.*
- **[Pi Context Window](https://github.com/utpalsinghdev/pi-extensions/tree/main/packages/pi-context-window)** — *Pi extension that exposes a `context_window` tool showing the agent its context size, usage, and a user-set planning threshold — the agent monitors its own usage and writes a handoff for a new session before hitting the "dumb zone" (~65-70% full), without changing Pi's auto-compaction.* ⭐ 5 [TypeScript]
- **[Pi Skill Orchestrator](https://github.com/badgids/pi-skill-orchestrator)** — *Pi extension that replaces eager skill catalog loading with lazy search, on-demand loading, skill groups, and profiles — keeps large agent skill libraries installed without bloating the LLM system prompt every turn.* ⭐ 16 [TypeScript]
- **[this-that-model](https://huggingface.co/flock-io/this-that-model-1.0)** — *Typed decision model that returns one of n declared options with a calibrated probability in a single forward pass — no decoding loop, no output tokens, ~31 ms on a consumer GPU. 1.88B params, 94.1% accuracy vs Jev's 76.5% on 68-question benchmark at ~1/3000th the cost.* ⭐ 40 [Python]

## News & Aggregators

- **[Horizon](https://www.horizon1123.top/)** — *Automated AI news aggregator and summarizer built around curated sources.*
- **[Awesome Jev](https://github.com/wh000wh000/awesome-jev-live)** — *Evidence-graded index of TypeSafe System One (Jev) projects — SDKs, MCP tools, agents, apps, and open models across 20 languages, rebuilt every 2 hours with official/observed/inferred/unverified confidence grading.* ⭐ 135 [Python]
- **[RepoDir](https://repodir.com/)** — *Directory of curated GitHub repositories with topic browsing, star counts, and an AI-tools section — useful for discovering repos in the AI engineering space.* ⭐ ?

## DevTools & Infrastructure

- **[ConvertX](https://github.com/C4illin/ConvertX)** — *Self-hosted file converter supporting more than 1,000 formats.*
- **[Devbox](https://github.com/jetify-com/devbox)** — *CLI that creates isolated, reproducible dev environments from a JSON package list using Nix — spin up consistent sandboxes for agent dev instances with `devbox shell` or `devbox run`.* ⭐ 12.4k [Go]
- **[git-to.dev](https://git-to.dev/)** — *Short, fuzzy, path-based links to GitHub repositories.*
- **[gitai](https://github.com/feder-cr/git-ai)** — *Open-source implementation of Anthropic's Scion design — a server-centric version control system built for hundreds of concurrent AI coding agents, with server-side history, compare-and-swap landing, changeset log, and pluggable LLM conflict resolution.* ⭐ 2.4k [Go]
- **[NetBird](https://netbird.io/)** — *Open-source, self-hosted zero-trust mesh networking platform.*
- **[NPort](https://nport.link/)** — *Account-free HTTP and HTTPS tunnels from localhost using Cloudflare's edge.*
- **[public-apis](https://github.com/public-apis/public-apis)** — *Community-curated collection of free public APIs.*
- **[sish](https://github.com/antoniomika/sish)** — *Self-hosted HTTP, WebSocket, and TCP tunnels over SSH.*
