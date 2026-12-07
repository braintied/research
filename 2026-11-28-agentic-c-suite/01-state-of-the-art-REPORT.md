# Evidence-Bound Research Report

## Executive Summary

This report contains source-validated findings across 30 sections. The statements below are reproduced from the accepted evidence set.

In practice, the most effective architecture increasingly distributes AI workloads across device, edge and cloud based on the needs of the application [^1].

LangGraph controls flow as a graph, CrewAI pairs role-based Crews with Flows, and AutoGen is archived in favor of Microsoft Agent Framework [^2].

This repository contains multiple demonstrations of the Claude Agent SDK , showcasing different ways to build AI-powered applications with Claude [^3].

Upsonic is a Python framework for building autonomous agents like OpenClaw and Claude Cowork, as well as more traditional agent systems [^4].

ZeroClaw is an agent runtime — a single Rust binary you configure and run [^5].

One terminal app. One executive orchestrator. Subagents from Claude, Codex, Antigravity, Pi or any API model — working inside it, with layered memory [^6].

Codex CLI is a coding agent from OpenAI that runs locally on your computer [^7].

Codex pokračuje v práci, i když zavřete notebook, díky znovu použitelným cloudovým prostředím pro každé úložiště [^8].

That said, if your team is already paying for ChatGPT Plus subscriptions at $20/month each, the Codex CLI comes bundled — making the effective marginal cost zero for terminal-agent usage [^9].

The AI application fetches available tools from all connected MCP servers and combines them into a unified tool registry that the language model can access [^10].

Centralized authorization gives administrators one place to approve servers, restrict specific tools and revoke access across multiple clients [^11].

Most of the mess early on came from two agents touching the same file [^12].

Knowledge-Drop provides one centralized, secure portal: [^13].

To demonstrate the project with a concrete example, we built Lenny’s Memory , a demo app that loads 300+ podcast episodes from the popular Lenny’s Podcast and lets you explore them through an AI agent with complete memory [^14].

Today we’re releasing neo4j-agent-memory , a Neo4j Labs project that provides all three memory types [^14].

In one direction, everything lands in one noisy pool and recall gets messy. In the other, each agent has its own silo and nothing compounds [^15].

An AI agent framework is a structured software environment for designing, deploying, managing, and scaling autonomous AI agents [^16].

A rigorous, sandboxed CLI and OS benchmark harness for evaluating autonomous coding and sysadmin agents [^17].

The bot kept forgetting our conversations [^38].

---

## Research Findings 1

> **Editorial synthesis — inference, not source-validated:**
>
> The supplied evidence does not document agent-executive architectures, shared versus federated control planes in holding-company or startup-studio contexts, or multi-tenant orchestration with tenant isolation. The closest architectural signal is workload placement rather than tenancy design.

In practice, the most effective architecture increasingly distributes AI workloads across device, edge and cloud based on the needs of the application [^1].

> **Editorial synthesis — inference, not source-validated:**
>
> Outcome evidence stresses workflow integration and measurable deployment results, not studio-level agent teams.

Lessons from 400+ Qualcomm supported startups show that domain expertise, proprietary data, workflow integration and measurable outcomes are recurring ingredients for successful AI deployment [^1].

> **Editorial synthesis — inference, not source-validated:**
>
> Thus the requested control-plane comparison and named venture-studio outcomes are not supportable from this set.

## Research Findings 2

> **Editorial synthesis — inference, not source-validated:**
>
> The comparative material available here still frames multi-agent orchestration around LangGraph, CrewAI and AutoGen rather than newer CLI/SDK harnesses, so the usable comparison is one of naming and project status rather than head-to-head capability.

LangGraph controls flow as a graph, CrewAI pairs role-based Crews with Flows, and AutoGen is archived in favor of Microsoft Agent Framework [^2].

> **Editorial synthesis — inference, not source-validated:**
>
> Older write-ups that present AutoGen as a live choice are therefore describing a superseded project rather than a current option.

Many older comparisons still treat AutoGen as a live choice [^2].

AutoGen gave you conversational teams of agents, but its README now says the project is archived and no longer maintained , and Microsoft points new work to Microsoft Agent Framework [^2].

> **Editorial synthesis — inference, not source-validated:**
>
> The successor line is what current recommendations point to, including its first stable release and orchestration patterns.

Agent Framework reached 1.0 for .NET and Python in April 2026 , with sequential, concurrent, handoff, group chat and Magentic-One orchestration patterns [^2].

CrewAI is MIT licensed and its repository is current ( GitHub ); AutoGen is archived by Microsoft ( README ) [^2].

## Research Findings 3

> **Editorial synthesis — inference, not source-validated:**
>
> The official demo repository offers the most direct published illustration of agent-team topologies built on the SDK, including a multi-agent system that coordinates specialized subagents.

This repository contains multiple demonstrations of the Claude Agent SDK , showcasing different ways to build AI-powered applications with Claude [^3].

A multi-agent research system that coordinates specialized subagents to research topics and generate comprehensive reports: [^3].

> **Editorial synthesis — inference, not source-validated:**
>
> Supporting examples include a getting-started walkthrough and a React + Express chat interface that shows a full conversation loop with streaming responses, with each demo kept in its own directory and setup instructions.

A simple getting-started example to help you understand the basics of the Claude Agent SDK [^3].

A React + Express chat UI backed by the SDK, showing a full conversation loop over WebSocket with streaming responses [^3].

Each demo has its own directory with dedicated setup instructions [^3].

> **Editorial synthesis — inference, not source-validated:**
>
> However, none of these sources supply production architecture or enterprise deployment evidence; the demos are scoped to local use and are not intended for production or scale.

They are intended for local development only and should NOT be deployed to production or used at scale [^3].

## Research Findings 4

> **Editorial synthesis — inference, not source-validated:**
>
> No supplied unit provides a first-party OpenClaw repository, documentation, deployment inventory, autonomy settings, per-agent cost data, or measurable business case. OpenClaw appears only as a comparison point for an autonomous-agent framework.

Upsonic is a Python framework for building autonomous agents like OpenClaw and Claude Cowork, as well as more traditional agent systems [^4].

> **Editorial synthesis — inference, not source-validated:**
>
> That reference treats OpenClaw as an autonomous-agent example; it does not characterize its architecture or operational outcomes. The architecture evidence instead describes ZeroClaw, a separately named runtime, so it cannot be attributed to OpenClaw.

ZeroClaw is an agent runtime — a single Rust binary you configure and run [^5].

> **Editorial synthesis — inference, not source-validated:**
>
> No OpenClaw-specific results, case studies, or cost anecdotes are available here.

## Research Findings 5

> **Editorial synthesis — inference, not source-validated:**
>
> None of the supplied units reports a Reddit thread, video walkthrough, or measured holding-company outcome comparing shared and per-company executive-agent teams, so those specific questions are not answerable from this evidence set. The closest practitioner-facing write-up describes an executive orchestrator with subagents drawn from multiple model providers and layered memory.

One terminal app. One executive orchestrator. Subagents from Claude, Codex, Antigravity, Pi or any API model — working inside it, with layered memory [^6].

> **Editorial synthesis — inference, not source-validated:**
>
> It documents a single-engine option as well, relevant to whether a team is dedicated to one runtime or composed across engines.

You can run both the orchestrator and all subagents using a single engine (e.g. Claude Code only, Codex only, or 100% locally with Ollama) [^6].

> **Editorial synthesis — inference, not source-validated:**
>
> The system is a standalone terminal app, and its phases are deterministically derived from files on disk rather than model narration.

MORAGENT v5 is a standalone, full-screen terminal app that runs inside any terminal (Terminal.app, iTerm2, Alacritty, Ghostty, Windows Terminal, etc.) [^6].

Phases are deterministically derived from files on disk (EARS requirements in spec.md , - [ ] task items in tasks.md ), so the software — not LLM hallucination — guarantees workflow progression [^6].

> **Editorial synthesis — inference, not source-validated:**
>
> Connections go directly from the user’s machine without a proxy, and the project is free and open source.

It never acts as a proxy: every engine connects directly from your machine using your own vendor subscription or API key [^6].

MORAGENT is 100% free and open source (MIT) [^6].

## Research Findings 6

> **Editorial synthesis — inference, not source-validated:**
>
> Official documentation identifies Codex CLI as a local coding agent and cloud Codex as continuing work in reusable per-repository environments after the laptop closes.

Codex CLI is a coding agent from OpenAI that runs locally on your computer [^7].

Codex pokračuje v práci, i když zavřete notebook, díky znovu použitelným cloudovým prostředím pro každé úložiště [^8].

> **Editorial synthesis — inference, not source-validated:**
>
> An outcome statement accompanies the documented PR-review delegation workflow.

Codex automaticky kontroluje pull requesty, upozorňuje na zjištění a odpovídá na otázky, abys se mohl soustředit na věci, kde je váš úsudek nejvíce potřeba [^8].

Kontroly PR v Codexu odhalí chyby, které by náš tým přehlédl, a díky tomu dodáváme s větší jistotou [^8].

> **Editorial synthesis — inference, not source-validated:**
>
> Cost discussion notes bundling with ChatGPT Plus and a $1,320 annual difference for a 10-person team.

That said, if your team is already paying for ChatGPT Plus subscriptions at $20/month each, the Codex CLI comes bundled — making the effective marginal cost zero for terminal-agent usage [^9].

For a 10-person engineering team, the annual cost difference is $1,320 per year ($39 × 10 × 12 vs $50 × 10 × 12) [^9].

> **Editorial synthesis — inference, not source-validated:**
>
> One comparison discussion recommends Codex for autonomous task delegation, paired with inline assistance where appropriate.

For most developers, the honest answer is “both” — use Copilot for real-time inline assistance and Codex for autonomous task delegation, switching modes based on whether you’re in flow state or delegation mode [^9].

> **Editorial synthesis — inference, not source-validated:**
>
> Official setup guidance covers Plus, Pro, Business, Edu, and Enterprise plans; no supplied unit documents an SDK or cross-tenant delegation specifically.

We recommend signing into your ChatGPT account to use Codex as part of your Plus, Pro, Business, Edu, or Enterprise plan [^7].

## Research Findings 7

> **Editorial synthesis — inference, not source-validated:**
>
> MCP’s sharing role is registry-based: an AI application collects tools from every connected server and exposes them to the model through one unified registry.

The AI application fetches available tools from all connected MCP servers and combines them into a unified tool registry that the language model can access [^10].

> **Editorial synthesis — inference, not source-validated:**
>
> For shared servers, governance sits at a central authorization layer.

Centralized authorization gives administrators one place to approve servers, restrict specific tools and revoke access across multiple clients [^11].

> **Editorial synthesis — inference, not source-validated:**
>
> Production adoption then requires identity-aware authorization, scoped access, server governance, approval controls and end-to-end visibility.

Production adoption requires identity-aware authorization, scoped access, server governance, approval controls and end-to-end visibility [^11].

> **Editorial synthesis — inference, not source-validated:**
>
> High-impact actions should be gated immediately before the tool call.

The task can branch as the agent receives new information, so high-impact actions should require approval immediately before the tool call [^11].

> **Editorial synthesis — inference, not source-validated:**
>
> Audit design must not stop at the downstream API request.

A common mistake is logging only the downstream API request [^11].

## Research Findings 8

> **Editorial synthesis — inference, not source-validated:**
>
> Practitioners describing multi-agent build setups report that collision, not capability, drove the earliest trouble.

Most of the mess early on came from two agents touching the same file [^12].

> **Editorial synthesis — inference, not source-validated:**
>
> Their shared-vs-per-agent comparison centers on ownership boundaries: giving each agent its own folder plus a handover file it updates as it works.

Each has its own folder and a handover file it updates as it works [^12].

> **Editorial synthesis — inference, not source-validated:**
>
> That handoff pattern contrasts with deeper isolation, where a git worktree per agent and a draft pull request per task reportedly stop concurrent overwrites even on shared config files.

Giving each agent its own git worktree (`git worktree add`) and requiring a draft pr per task completely stops concurrent file overwrites even when two tasks touch shared config files [^12].

> **Editorial synthesis — inference, not source-validated:**
>
> The same accounts describe enforcement at the tool-call layer, fencing writes that fall outside an agent's mapped folder.

A PreToolUse hook on `Edit|Write` that maps `agent_type` to its folder and exits 2 on any other `file_path` blocks the write, we fence ours at the tool call too [^12].

## Research Findings 9

> **Editorial synthesis — inference, not source-validated:**
>
> The located role-scoped knowledge-base example is an access-controlled portal: Knowledge-Drop centralizes upload, management, and access for college admins, teachers, and students, with role-controlled access and one test account per role.

Knowledge-Drop provides one centralized, secure portal: [^13].

Knowledge-Drop is a web platform where college admins, teachers, and students can securely upload, manage, and access study materials [^13].

Access is controlled by role and verified through OTP-based login [^13].

Tested with 3 accounts, one per role [^13].

> **Editorial synthesis — inference, not source-validated:**
>
> The located memory-graph demo is Lenny’s Memory, which loads 300+ podcast episodes into an AI agent with complete memory; neo4j-agent-memory provides all three memory types, including reasoning memory for decision traces and provenance.

To demonstrate the project with a concrete example, we built Lenny’s Memory , a demo app that loads 300+ podcast episodes from the popular Lenny’s Podcast and lets you explore them through an AI agent with complete memory [^14].

Today we’re releasing neo4j-agent-memory , a Neo4j Labs project that provides all three memory types [^14].

Reasoning memory for decision traces, tool usage audits, and provenance [^14].

> **Editorial synthesis — inference, not source-validated:**
>
> A stated organizational gap is that deployed agents cannot share what they have learned.

Deploy multiple agents across your organization and they can’t share what they’ve learned [^14].

> **Editorial synthesis — inference, not source-validated:**
>
> Across these sources, role scoping and memory-graph design appear separately rather than combined in an executive-role portfolio demo.

## Research Findings 10

> **Editorial synthesis — inference, not source-validated:**
>
> Concrete memory-graph technologies are available as reusable libraries and graph-backed memory services.

Today we’re releasing neo4j-agent-memory , a Neo4j Labs project that provides all three memory types [^14].

> **Editorial synthesis — inference, not source-validated:**
>
> The first-party implementation guide describes an open-source Python library that integrates with modern agent frameworks and stores the entire context graph in Neo4j.

Drawing from best practices we’ve developed working directly with customers building AI agents in production, it’s an open-source Python library that integrates with modern agent frameworks — LangChain, Pydantic AI, LlamaIndex, OpenAI Agents, CrewAI, etc — and stores your entire context graph in Neo4j [^14].

> **Editorial synthesis — inference, not source-validated:**
>
> It supplies graph modeling, vector indexing, and query optimization across all three memory types.

Neo4j-agent-memory provides all three memory types with the graph modeling, vector indexing, and query optimization handled for you [^14].

> **Editorial synthesis — inference, not source-validated:**
>
> Named technologies include Zep, Cognee, Mem0, and LangMem.

Companies like Zep, Cognee, Mem0, and others have built impressive systems using Neo4j to store conversations and entity knowledge [^14].

> **Editorial synthesis — inference, not source-validated:**
>
> Zep builds long-term assistant memory with knowledge graphs, Cognee builds structured memory layers, Mem0 provides graph-based entity relationships, and Graphiti from Zep creates temporal knowledge graphs.

Zep builds long-term memory for AI assistants using knowledge graphs to connect users, sessions, and facts [^14].

Cognee uses graphs to build structured memory layers that agents can reason over [^14].

Mem0 provides personalized AI memory with graph-based entity relationships [^14].

Graphiti from Zep creates temporal knowledge graphs that track how information evolves over time [^14].

> **Editorial synthesis — inference, not source-validated:**
>
> A worked demo loads podcast episodes into the library and exposes them through an AI agent, with a Pydantic AI chat agent using specialized tools across the memory types.

To demonstrate the project with a concrete example, we built Lenny’s Memory , a demo app that loads 300+ podcast episodes from the popular Lenny’s Podcast and lets you explore them through an AI agent with complete memory [^14].

Then we built a chat agent with Pydantic AI, with 19 specialized tools that uses all three memory types [^14].

## Research Findings 11

> **Editorial synthesis — inference, not source-validated:**
>
> The core tradeoff is between a single noisy pool and isolated silos where nothing compounds.

In one direction, everything lands in one noisy pool and recall gets messy. In the other, each agent has its own silo and nothing compounds [^15].

> **Editorial synthesis — inference, not source-validated:**
>
> Shared memory does not mean one giant memory; boundaries should match the real collaboration boundary.

Shared memory does not mean one giant memory [^15].

A multi-agent system needs memory boundaries that match the real collaboration boundary [^15].

> **Editorial synthesis — inference, not source-validated:**
>
> A practical default is to share only across actors that should genuinely learn from one another.

A useful mental model is simple: share by default only across actors that should genuinely learn from one another [^15].

> **Editorial synthesis — inference, not source-validated:**
>
> That can mean a per-user bank for assistants serving the same user, or a per-project bank for one engineering effort.

If a Hermes assistant and another agent surface are both working for the same user, a per-user shared bank can make sense. If they are collaborating on one engineering effort, a per-project bank is often cleaner [^15].

> **Editorial synthesis — inference, not source-validated:**
>
> Selective retention keeps shared graphs useful rather than cluttered.

Shared memory gets stronger when retention is selective, not maximal [^15].

> **Editorial synthesis — inference, not source-validated:**
>
> Before implementing, teams should be able to explain who should see what.

If you cannot explain who should see what, the bank design is not ready [^15].

## Research Findings 12

> **Editorial synthesis — inference, not source-validated:**
>
> The material reviewed discusses agent autonomy in qualitative terms; it does not supply a numbered, level-by-level autonomy scale specific to executive agents. Autonomy is instead framed through definitions of what an agent framework is and what it enables.

An AI agent framework is a structured software environment for designing, deploying, managing, and scaling autonomous AI agents [^16].

Rather than executing isolated prompts, these frameworks allow AI agents to perceive their environment, reason about objectives, take action, learn from outcomes, and adapt over time—all with minimal human intervention [^16].

> **Editorial synthesis — inference, not source-validated:**
>
> Where autonomy is bounded, the boundary is drawn through controls rather than through a ladder of authority levels — the sources emphasise governance and access restrictions as the mechanism that constrains what agents may do.

Enterprise platforms extend agentic capabilities with governance, security, observability, compliance controls, identity management, and scalability [^16].

Strong controls are essential: role-based access, authentication, audit logging, data protection, and compliance enforcement [^16].

> **Editorial synthesis — inference, not source-validated:**
>
> Practitioners seeking an explicit executive-agent grading scale would need sources beyond these.

## Research Findings 13

> **Editorial synthesis — inference, not source-validated:**
>
> The evaluation frameworks in this evidence set target software and systems work rather than executive-level or portfolio-wide outcomes; no supplied unit reports measured portfolio results for an agent in an executive role.

A rigorous, sandboxed CLI and OS benchmark harness for evaluating autonomous coding and sysadmin agents [^17].

TerminalBench-Eval measures how well frontier language models can solve complex, multi-step Linux engineering problems—spanning corrupted Git states, network proxy deadlocks, ABI header conflicts, and database lockouts—with deterministic, reproducible verification [^17].

> **Editorial synthesis — inference, not source-validated:**
>
> The closest analogue to longitudinal, outcome-oriented measurement is a continual-learning benchmark that tracks learning and retention across a sequence of repositories.

We developed SWE-Bench-CL , a continual learning adaptation of the SWE-Bench-Verified dataset, a human-verified refinement of the original SWE-Bench dataset, designed to evaluate how effectively AI agents can learn and retain programming knowledge over time [^18].

Transforming the original SWE-Bench-Verified dataset, we created 8 learning sequences, each associated with a different repository from the original dataset [^18].

> **Editorial synthesis — inference, not source-validated:**
>
> It also defines a combined metric spanning success, forgetting, transfer, and tool use.

CL-Score: Combined metric incorporating success, forgetting, transfer, and tool use [^18].

> **Editorial synthesis — inference, not source-validated:**
>
> For single-issue resolution, one harness reports resolve rate, iterations, and failure-mode analysis.

Evaluated with resolve rate, iterations, and failure-mode analysis on a curated SWE-bench-style benchmark [^19].

> **Editorial synthesis — inference, not source-validated:**
>
> Read together, these units describe capability measurement for coding and systems agents, leaving executive outcomes unaddressed.

## Research Findings 14

> **Editorial synthesis — inference, not source-validated:**
>
> Approval design should not treat every step alike. The key distinction is timing: one pattern blocks execution for approval, while the other permits supervised execution with a stop control.

The difference is timing. Human in the loop (HITL) holds an action until a person approves it. Human on the loop (HOTL) lets the action run while a person supervises and can stop it [^20].

> **Editorial synthesis — inference, not source-validated:**
>
> Risk should set the choice: irreversible or costly actions need the stronger gate, while frequent, bounded, reversible actions can run under supervision.

Irreversible, costly, or sensitive actions such as refunds and data deletion fit HITL. Frequent, bounded, reversible actions such as ticket routing fit HOTL [^20].

> **Editorial synthesis — inference, not source-validated:**
>
> For high-stakes actions such as large refunds or contractual changes, the workflow should pause before execution, give the reviewer context, and resume only after a recorded decision.

The same workflow can pause before a large refund or contractual change [^20].

The reviewer receives context to approve, reject, or modify the request. Execution resumes only after the required human review records a decision [^20].

> **Editorial synthesis — inference, not source-validated:**
>
> Implementation should centralize policy and controls, and supervision needs visibility, limits, stop controls, and audit trails.

For HOTL, the AI Gateway centralizes identity, guardrails, budgets, rate limits, observability, and policies [^20].

Safe HOTL needs step-level visibility, alerts, limits, stop controls, and audit trails [^20].

## Research Findings 15

> **Editorial synthesis — inference, not source-validated:**
>
> Security controls for autonomous agents should not rely on the model policing itself. Enforcement must remain outside the model, where the agent cannot bypass or tamper with it.

The controls that determine what it can access, what actions it can take, and whether it should continue operating must sit outside the model, where the model cannot bypass or tamper with them [^21].

> **Editorial synthesis — inference, not source-validated:**
>
> Containment provides a complementary boundary, limiting resource access according to policy rather than agent discretion.

Sandboxes such as Microsoft Execution Container (MXC) provide policy-controlled access to resources the agent needs to complete its task [^21].

> **Editorial synthesis — inference, not source-validated:**
>
> Authority should be scoped to the task instead of inherited from the sponsoring user.

It should begin with no authority and receive only what it needs for the approved task, for only as long as the task requires [^21].

An agent should not automatically inherit all the standing access of its user [^21].

> **Editorial synthesis — inference, not source-validated:**
>
> Identity and tool access are additional enforcement points: agents need distinct identities and bounded permissions.

Every agent should have a first-class identity distinct from the person using or sponsoring it [^21].

An agent should not be free to call any tool, API, Model Context Protocol (MCP) server, resource, or other agent it can find [^21].

## Research Findings 16

> **Editorial synthesis — inference, not source-validated:**
>
> Practitioner reports treat autonomy as review-bounded rather than fully delegated.

The agents can work autonomously, but I still approve anything that gets sent to someone [^22].

> **Editorial synthesis — inference, not source-validated:**
>
> Another report describes a different failure mode.

agents are weirdly bad at saying "I couldn't do the thing", they just fill the gap [^23].

> **Editorial synthesis — inference, not source-validated:**
>
> Across both, the control problem is knowing when not to act and setting hard boundaries.

I think the biggest challenge isn't getting Claude to do things, it's making sure it knows when NOT to do something [^22].

what i'd never hand off is anything a customer reads or money touches, it sounds just as sure when it's wrong [^22].

## Research Findings 17

> **Editorial synthesis — inference, not source-validated:**
>
> Monthly operating-cost estimates vary by usage and architecture.

After the initial development, AI agent operating costs can range from a few hundred to several thousand dollars per month, depending on usage, architecture, and enterprise requirements [^24].

> **Editorial synthesis — inference, not source-validated:**
>
> Portfolio-level measurement adds a separate reference point for actual spend.

According to Ramp’s AI Index , which tracks real vendor payments across more than 70,000 businesses, the top 1% of AI-adopting companies are now spending roughly $7,500 per employee, per month, on AI, and that spend is growing 14.1% month over month [^25].

> **Editorial synthesis — inference, not source-validated:**
>
> Token-metered coding agents show how quickly monthly projections can escalate.

GitHub Copilot moved to token-based billing in June 2026, and developers have projected bills jumping from $29 to $750 a month, and from $50 to $3,000 a month in heavy agentic sessions [^25].

> **Editorial synthesis — inference, not source-validated:**
>
> Pricing analyses also emphasize that agent billing does not map to conventional seats.

There’s no concept of a “seat” for an agent [^25].

## Research Findings 18

> **Editorial synthesis — inference, not source-validated:**
>
> Cost-reduction techniques for agent fleets are most useful as a combined stack.

Production teams report 60-80% bill reduction when caching, batching, and routing all apply to the workload [^26].

> **Editorial synthesis — inference, not source-validated:**
>
> Caching is one layer.

Caching reduces prefill cost on repeated context [^26].

> **Editorial synthesis — inference, not source-validated:**
>
> Prompt caching is a more specific caching option.

Prompt caching is an optional feature that you can use with supported models on Amazon Bedrock to reduce inference response latency by upto 85% and input token costs by up to 90% [^27].

> **Editorial synthesis — inference, not source-validated:**
>
> Batching introduces its own trade-off.

Batching trades latency for throughput [^26].

> **Editorial synthesis — inference, not source-validated:**
>
> Routing adds model-selection logic.

Smart routing sends each request to the cheapest model that still passes quality requirements [^26].

## Research Findings 19

> **Editorial synthesis — inference, not source-validated:**
>
> A commonly reported anecdote is that the visible spend comes from agents looping rather than from individual requests.

Checked my OpenAI dashboard this morning and burned through $40 in a few hours because two agents kept fact checking each other endlessly [^28].

> **Editorial synthesis — inference, not source-validated:**
>
> Small, bounded experiments show the same pattern.

Ran a small test project last night where 3 agents were supposed to research competitors and draft a report [^28].

> **Editorial synthesis — inference, not source-validated:**
>
> The proposed remedy is to stop once confidence is sufficient rather than to shrink the budget.

You need to have some sort of trust scoring [^28].

Once trust hits a certain threshold, stop [^28].

## Research Findings 20

> **Editorial synthesis — inference, not source-validated:**
>
> No published case study in the supplied evidence describes an executive agent running a startup portfolio, so portfolio-level before/after metrics cannot be reported from these sources; the closest quantified material covers task-level outcomes inside frontier developers' own engineering work.

Now, many METR engineers often let AI agents work autonomously on tasks that would have taken them hours to do on their own, like optimizing a data analysis pipeline to run 10x faster, building agent orchestration infrastructure, and investigating anomalies in evaluation results; researchers often don’t check in until agents have worked continuously for tens of minutes, and occasionally hours [^29].

> **Editorial synthesis — inference, not source-validated:**
>
> First-party reporting from one participating organization describes AI assistance applied to training-data production, evaluation frameworks, algorithm implementation, and core infrastructure code.

Google reported : “[W]e use AI assistance for producing training data, building eval frameworks, implementing algorithms, writing core infra code [^29].

> **Editorial synthesis — inference, not source-validated:**
>
> That internal-deployment material comes from a structured assessment exercise with named participants rather than from startup portfolios, which bounds how far it can be generalized.

Starting in February 2026, METR conducted a pilot exercise to assess misalignment risks from AI agents used inside frontier AI developers, with participation from Anthropic, Google, Meta, and OpenAI [^29].

> **Editorial synthesis — inference, not source-validated:**
>
> The adoption trend behind those accounts is recent and still accelerating, which is why the evidence skews toward engineering tasks instead of portfolio operations.

Given strong and rapidly improving agentic capabilities, programmers and ML researchers have started to use AI agents much more autonomously in the last six months [^29].

## Research Findings 21

> **Editorial synthesis — inference, not source-validated:**
>
> The closest analogues to venture-studio and holding-company vehicles in this space sit at the model-lab and services-firm layer, where capital is committed to deployment capacity rather than only to model development.

In May, OpenAI launched a deployment company with $4 billion behind it, and Anthropic co-founded a services firm with Blackstone, Hellman & Friedman and Goldman Sachs [^30].

The most direct route to a production agent now comes locked to one model family, since OpenAI and Anthropic both launched services companies in May 2026 [^30].

> **Editorial synthesis — inference, not source-validated:**
>
> Similar deployment arms appear inside large services organizations, which back agent delivery capabilities alongside their existing consulting businesses.

In August 2026 it became the first global systems integrator to deliver a Salesforce forward deployed engineering engagement for Agentforce, and it reports upskilling more than 300,000 people through its AI Academy [^30].

IBM's consulting arm, which launched Enterprise Advantage in January 2026 to help companies build and scale agentic AI across AWS, Google Cloud, Azure and watsonx, with open or closed models [^30].

> **Editorial synthesis — inference, not source-validated:**
>
> The people-heavy nature of that model is the main caveat for buyers evaluating such an arm.

Forward deployed engineering is people-heavy, and the engineers who win the deal aren't always the ones who stay [^30].

## Research Findings 22

> **Editorial synthesis — inference, not source-validated:**
>
> The demo footage shows agents working during recording and performing concrete tasks such as lead generation and first-email drafting.

Right now, while I film this, 30 of them are working [^31].

It found 20 new leads this morning and wrote every first email [^31].

> **Editorial synthesis — inference, not source-validated:**
>
> Comment-thread reactions question the deployment economics, including the stated monthly cost and the token burn required for continuous operation.

They forgot to say it cost 5000 a month [^32].

This is useless when you&#39;re burning through tokens in order to get agents to run like that 24/7 or even the designated hours of operation [^33].

## Research Findings 23

> **Editorial synthesis — inference, not source-validated:**
>
> One first-hand 60-day experiment gave an agent running on OpenClaw/Claude a small budget to build a profitable online business from scratch.

On January 27th, I started an experiment: give an AI agent (running on OpenClaw/Claude) a small budget and 60 days to build a profitable online business from scratch [^34].

> **Editorial synthesis — inference, not source-validated:**
>
> The practitioner’s own summary reports 15 books built, 6 live, and 0 sales so far, with finishing becoming the bottleneck once making things was cheap.

Three lessons: narrow agents beat one giant chat, asking agents to "mark anything you couldn't verify" changed how much I trust them, and once making things is cheap, finishing becomes the bottleneck (15 books built, 6 live, 0 sales so far) [^35].

> **Editorial synthesis — inference, not source-validated:**
>
> A commenter called the 0 sales part brutal.

the 0 sales part is brutal, been there [^35].

> **Editorial synthesis — inference, not source-validated:**
>
> The deployment also hit a silent failure: a CORS bug meant every email signup form was failing in the browser.

A CORS bug meant that every email signup form on the site was failing silently in the browser [^34].

> **Editorial synthesis — inference, not source-validated:**
>
> Distribution was not yet underway; the practitioner said no advertising had been done, so it was probably just waiting for someone to search for it.

No advertising has been done, so it's probably just waiting for someone to search for it [^35].

## Research Findings 24

> **Editorial synthesis — inference, not source-validated:**
>
> The evidence assembled here contains no podcast or newsletter accounts, no named startup studios or holding companies, and no video or forum capture of studio-level agent rollouts. What it does document are named organizations running agents inside their own operations.

McKinsey has deployed 12,000+ AI agents internally, enabling leaner project teams [^36].

At Unilever, seen early success deploying learning agents to optimize ad delivery across markets [^36].

According to Gartner , 33% of enterprise apps will be agentic by 2028, up from <1% today [^36].

> **Editorial synthesis — inference, not source-validated:**
>
> Both named examples describe internal enterprise deployment rather than an operator distributing agents across a portfolio of companies, so they establish that large organizations are running agents at scale without identifying a studio or holding company model. Readers seeking podcast, newsletter, video, or forum corroboration of portfolio-level deployment will not find it in these sources.

## Research Findings 25

> **Editorial synthesis — inference, not source-validated:**
>
> The most directly relevant first-party reference set is the Claude Agent SDK demonstrations repository, which collects multiple demonstrations of the SDK showcasing different ways to build AI-powered applications with Claude.

This repository contains multiple demonstrations of the Claude Agent SDK, showcasing different ways to build AI-powered applications with Claude [^3].

> **Editorial synthesis — inference, not source-validated:**
>
> Its sample code is MIT-licensed, supporting reuse as a reference.

MIT - This is sample code for demonstration purposes [^3].

> **Editorial synthesis — inference, not source-validated:**
>
> The demos are organized for practical setup rather than as a single monolithic application.

Each demo has its own directory with dedicated setup instructions [^3].

> **Editorial synthesis — inference, not source-validated:**
>
> Among the examples, a multi-agent research system coordinates specialized subagents to research topics and generate comprehensive reports, making it the closest supplied analogue to an executive agent harness.

A multi-agent research system that coordinates specialized subagents to research topics and generate comprehensive reports: [^3].

> **Editorial synthesis — inference, not source-validated:**
>
> A separate example generates a one-page .docx resume by web-searching a person’s name and assembling the findings.

Generates a one-page .docx resume by web-searching a person's name (LinkedIn, GitHub, news) and assembling the findings [^3].

## Research Findings 26

> **Editorial synthesis — inference, not source-validated:**
>
> Reported limitations are dominated by execution reliability. Cron jobs can return as enqueued while producing no session start, LLM call, or tool activity, and the issue reports a total failure rate across agents.

Cron jobs return enqueued: true from both scheduled triggers and openclaw cron run but never actually execute — no session start, no LLM call, no tool activity appears in logs [^37].

Affected: All cron jobs across all agents — 100% failure rate [^37].

> **Editorial synthesis — inference, not source-validated:**
>
> The same model works in interactive chat, narrowing the failure to cron execution; the issue also records a deadlock path for isolated cron runs.

The same model works correctly for interactive chat sessions — only cron execution is broken [^37].

Isolated cron runs were able to reuse the cron command lane for the nested embedded-agent call, which can deadlock: [^37].

> **Editorial synthesis — inference, not source-validated:**
>
> Deployment anecdotes describe conversation memory loss and abrupt breakage.

The bot kept forgetting our conversations [^38].

The breaking point was this weekend when the bot just... broke [^38].

> **Editorial synthesis — inference, not source-validated:**
>
> The issue text notes preflight clearing of stale running markers, while release notes list access roles, prompt-cache compaction, and updates that prepare without stopping the serving Gateway. No cost figures or default autonomy settings appear in the supplied evidence.

Manual run preflight clears stale running markers first: inspectManualRunPreflight() recomputes maintenance state before checking runningAtMs , with an inline note that this clears stale markers so crashed phase-1 persists do not block manual triggers [^37].

Access management: administrators can share specific projects with restricted roles and assign profile roles from chat [^39].

Prompt caching: compaction reuses the warm prompt cache across routes, read-only prewarms keep idle caches warm, and automatic compaction starts at 85% of the context window [^39].

Updates: Git installations use prepared releases and a resident launcher, while package updates prepare without stopping the serving Gateway [^39].

## Research Findings 27

> **Editorial synthesis — inference, not source-validated:**
>
> No supplied unit explicitly labels a template as a role-scoped knowledge service. The closest MCP-specific signal is a toolkit whose `template_*` tools sit alongside `git_*`, `gh_*`, `dotnet_*`, `cargo_*`, and `ollama_*` tools in one Claude Code session.

Open Brain's MCP server runs alongside the servers here in the same Claude Code session -- its thoughts_* , wiki_* , and contradictions_* tools surface decisions, insights, and topic summaries that complement the git_* , gh_* , dotnet_* , cargo_* , ollama_* , and template_* tools above [^40].

> **Editorial synthesis — inference, not source-validated:**
>
> Reuse is scoped at the project boundary: six MCP servers install together and are opted into per project.

Six MCP servers, one pip install , opt in per project — so "what changed since main?" becomes a structured diff and "are any NuGet packages vulnerable?" becomes a real audit [^40].

> **Editorial synthesis — inference, not source-validated:**
>
> Broader template material is framed as production-ready templates for project setup.

Production-ready templates for project setup: [^41].

> **Editorial synthesis — inference, not source-validated:**
>
> For task-scoped discovery, the directory approach is to browse by task or publisher, then open the linked repository and SKILL.md.

Browse this directory by task or publisher, then open the linked repository and SKILL.md [^42].

> **Editorial synthesis — inference, not source-validated:**
>
> The agent loads a skill’s instructions when it is invoked or matches the task, the nearest supplied basis for scope-by-task behavior rather than role-scoped knowledge services.

The agent loads a skill’s instructions when it is invoked or matches the task [^42].

## Research Findings 28

> **Editorial synthesis — inference, not source-validated:**
>
> Least privilege is the clearest role-scoping pattern in the supplied material.

We also design agents with the principle of least privilege, ensuring each agent only has access to the tools and data it needs for its specific task [^43].

> **Editorial synthesis — inference, not source-validated:**
>
> Federated architecture is linked to separation of concerns.

This hierarchical or federated architecture enables scalability, modularity, and clear separation of concerns [^43].

> **Editorial synthesis — inference, not source-validated:**
>
> Sealed team spaces address multi-entity isolation.

Each team gets its own space, sealed off [^44].

> **Editorial synthesis — inference, not source-validated:**
>
> Production lessons emphasize gating sensitive steps.

Gate the steps that touch money, customers, or production, and let the rest run [^44].

> **Editorial synthesis — inference, not source-validated:**
>
> These units are operational notes rather than essays or code-level design discussions.

## Research Findings 29

> **Editorial synthesis — inference, not source-validated:**
>
> Reactions in these threads split sharply between curiosity about the format and suspicion about the framing of the posts themselves.

interesting experiment [^45].

This is an ad [^46].

> **Editorial synthesis — inference, not source-validated:**
>
> Commenters also press on verification, asking what evidence would independently confirm the reported outcomes.

the no-shadowban claim is the part i'd want a third-party tool to verify, since shadowbanning is invisible to the account holder by design [^46].

> **Editorial synthesis — inference, not source-validated:**
>
> Others read the experiments as likely to disappoint, and say so plainly.

I get the experiment but it is clearly failing [^47].

every one of these things ends the same way, the agent builds a stripe checkout and a product nobody asked for, then spends the other 29 days waiting for traffic that never comes [^47].

> **Editorial synthesis — inference, not source-validated:**
>
> Read together, the discussion is less about whether agents can be given an executive remit than about how such claims are framed, checked, and judged after the fact.

## Research Findings 30

> **Editorial synthesis — inference, not source-validated:**
>
> Academic work offers both benchmarks and long-horizon simulations that bear directly on how executive agents might be evaluated. Foundational multi-agent reinforcement learning literature frames the problem of multiple decision-making agents learning to interact in a shared environment.

The first comprehensive introduction to multi-agent reinforcement learning, an area of machine learning in which multiple decision-making agents learn to optimally interact in a shared environment [^48].

> **Editorial synthesis — inference, not source-validated:**
>
> On the evaluation side, benchmark work targets the specific condition that matters for executive agents: unequal access to information across collaborating agents.

Additionally, we introduce InformativeBench, the first benchmark tailored for evaluating LLM agents' task-solving ability under information asymmetry [^49].

However, when agents' collaborations are leveraged to perform multi-person tasks, a new challenge arises due to information asymmetry, since each agent can only access the information of its human user [^49].

> **Editorial synthesis — inference, not source-validated:**
>
> Longer-running simulation platforms extend evaluation to timescales where governance dynamics, behavioral drift, and cross-model influence become observable rather than assumed away.

We introduce Emergence World, a continuously running multi-agent simulation platform designed to make those dynamics measurable [^50].

We argue that this approach is mismatched with the deployment conditions of autonomous systems, where the relevant timescale can be weeks to months, and where the dynamics that matter most, such as behavioral drift, governance in diverse environmental contexts, and cross-influence between agents from different model families, only emerge over time [^50].

> **Editorial synthesis — inference, not source-validated:**
>
> Two findings are transferable to portfolio-management settings: cross-vendor comparison within a shared world, and wide outcome divergence from identical starting conditions.

To illustrate the kinds of questions the platform makes tractable, we present a 15-day cross-vendor study with five parallel worlds powered by Claude Sonnet 4.6, Grok 4.1 Fast, Gemini 3 Flash, GPT-5-mini, and a mixed population [^50].

Identical roles and starting conditions produced radically different outcomes, ranging from stable deliberative governance to total population collapse [^50].

## Bibliography

[^1]: https://www.qualcomm.com/news/onq/2026/11/beyond-the-model--how-startups-are-turning-ai-into-real-world-ou
[^2]: https://www.honeyhive.ai/learn/langgraph-vs-crewai-vs-autogen
[^3]: https://github.com/anthropics/claude-agent-sdk-demos — anthropics, 2026-08-27
[^4]: https://github.com/Upsonic/Upsonic — Upsonic, 2026-06-18
[^5]: https://github.com/zeroclaw-labs/zeroclaw — zeroclaw-labs, 2026-11-28
[^6]: https://github.com/EduardoMoraga/moragent — EduardoMoraga, 2026-10-05
[^7]: https://github.com/openai/codex
[^8]: https://openai.com/cs-CZ/codex/
[^9]: https://baeseokjae.github.io/posts/openai-codex-vs-github-copilot-2026/
[^10]: https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture
[^11]: https://www.snowflake.com/en/artificial-intelligence/infrastructure/mcp/
[^12]: https://www.reddit.com/r/ClaudeAI/comments/1xqbnap/i_rebuilt_my_portfolio_with_a_small_team_of/ — u/WillowFar6967, 2026-11-07
[^13]: https://github.com/ShakaByte/Knowledge-Drop — ShakaByte, 2026-10-13
[^14]: https://neo4j.com/blog/developer/meet-lennys-memory-building-context-graphs-for-ai-agents/
[^15]: https://hindsight.vectorize.io/guides/2026/04/21/guide-building-multi-agent-systems-with-shared-memory
[^16]: https://www.domo.com/learn/article/ai-agent-frameworks
[^17]: https://github.com/jatinsihag2345/terminal-bench-eval — jatinsihag2345, 2026-10-04
[^18]: https://github.com/dscherm/agents-never-forget — dscherm, 2026-04-07
[^19]: https://github.com/AhmedAliaaliM/autonomous-code-fix-agent — AhmedAliaaliM, 2026-08-24
[^20]: https://www.truefoundry.com/blog/human-in-the-loop-vs-human-on-the-loop
[^21]: https://www.microsoft.com/en-us/security/blog/2026/10/19/agents-are-your-newest-insiders-security-must-move-at-their-speed/
[^22]: https://www.reddit.com/r/ClaudeAI/comments/1y1t2k4/has_anyone_actually_given_claude_autonomy_to_run/ — u/orbiresearch, 2026-11-21
[^23]: https://www.reddit.com/r/AI_Agents/comments/1wxvw3e/i_let_a_claude_code_agent_run_growth_for_my_side/ — u/intensityflow, 2026-10-05
[^24]: https://www.instinctools.com/blog/ai-agent-development-cost/
[^25]: https://www.unite.ai/ai-token-costs-enterprise-budgeting-agentic-spending/
[^26]: https://www.gmicloud.ai/en/blog/llm-inference-cost-optimization-caching-batching-routing
[^27]: https://aws.amazon.com/blogs/database/optimize-llm-response-costs-and-latency-with-effective-caching/
[^28]: https://www.reddit.com/r/AIDiscussion/comments/1vuasjq/how_do_you_handle_insane_token_costs_when_letting/ — u/Thinking-master, 2026-08-21
[^29]: https://metr.org/blog/2026-05-19-frontier-risk-report/
[^30]: https://www.pixelmatters.com/insights/top-ai-agent-development-companies
[^31]: https://www.youtube.com/watch?v=3nUEPG2bOJU — Jayson Burgess, 2026-11-20
[^32]: https://www.youtube.com/watch?v=72BdaZlB1R0 — Steven Shoaf, 2026-02-03
[^33]: https://www.youtube.com/watch?v=z0BHjqFYwWg — ReStructure AI, 2026-11-14
[^34]: https://www.reddit.com/r/SideProject/comments/1r1z42o/i_gave_an_ai_agent_60_days_and_50_bucks_to_build/ — u/jdrolls, 2026-02-11
[^35]: https://www.reddit.com/r/SideProject/comments/1x8oogb/i_split_my_oneperson_business_across_17_ai_agents/ — u/jsprogrammer, 2026-10-17
[^36]: https://www.linkedin.com/top-content/artificial-intelligence/autonomous-ai-agents-guide/how-to-use-ai-agents-to-reshape-your-industry/
[^37]: https://github.com/openclaw/openclaw/issues/42960
[^38]: https://www.linkedin.com/posts/toread_i-thought-my-next-week-with-openclaw-would-activity-7429124676192239616-bmi9
[^39]: https://github.com/openclaw/openclaw/releases
[^40]: https://github.com/dagonet/mcp-dev-servers — dagonet, 2026-11-11
[^41]: https://github.com/ai-curriculum-project/ai-agent-guidebook — ai-curriculum-project, 2026-11-03
[^42]: https://claudeskills.info/
[^43]: https://winder.ai/services/ai-agent-development/
[^44]: https://www.activepieces.com/
[^45]: https://www.reddit.com/r/ArtificialInteligence/comments/1y4arzy/i_spent_four_days_building_an_autonomous_ai/ — u/OGMYT, 2026-11-24
[^46]: https://www.reddit.com/r/StartupSoloFounder/comments/1s8yw0a/i_let_an_autonomous_ai_agent_run_a_dead_x_twitter/ — u/Signal-Gur6795, 2026-03-31
[^47]: https://www.reddit.com/r/buildinpublic/comments/1y3yzmb/day_1_building_an_autonomous_moneymaking_ai_agent/ — u/eterito, 2026-11-24
[^48]: https://agents-lab.org/pub/
[^49]: https://arxiv.org/abs/2406.14928
[^50]: https://arxiv.org/abs/2606.08367
