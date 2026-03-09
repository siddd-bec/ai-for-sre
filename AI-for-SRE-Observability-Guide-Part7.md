# AI for SRE & Observability — Part 7 (FINAL)

## Weeks 26–28: Career & Interview Prep

*You've built everything. Now package it to land the job.*

---

# Week 26: Portfolio Assembly

*Turn 25 weeks of work into 5 demo-ready projects that make interviewers take notice.*

---

## Learn (15 min)

### Why a Portfolio Matters

Most SRE candidates say: "I know Kubernetes. I know Prometheus. I know Terraform."

You will say: "I built an AI agent that autonomously investigates production incidents in 20 seconds, using ReAct reasoning over Kubernetes, ClickHouse, and RAG-augmented runbooks, deployed as a FastAPI service with Prometheus metrics."

That's the difference between "I have skills" and "I have proof."

### Your 5 Portfolio Projects

These come from what you built in this guide:

```
PROJECT 1: sre-prompt-toolkit (Weeks 4-5, 12)
  What: Python library of SRE prompt templates with guardrails
  Shows: Prompt engineering, structured output, retry logic

PROJECT 2: sre-knowledge-base (Week 14)
  What: RAG system over your team's runbooks
  Shows: Embeddings, vector search, context-augmented generation

PROJECT 3: sre-mcp-server (Week 15)
  What: MCP server exposing K8s, logs, and runbook tools to Claude
  Shows: MCP protocol, tool design, Claude Desktop integration

PROJECT 4: sre-agent (Weeks 16-17)
  What: Autonomous investigation agent with multi-agent coordination
  Shows: ReAct pattern, tool use, agent memory, specialist delegation

PROJECT 5: incident-triage-assistant (Weeks 18-19)
  What: Complete triage system — alert → investigate → diagnose → communicate
  Shows: Everything combined, production deployment, cost tracking
```

### What Makes a Portfolio Project Stand Out

| Element | Bad | Good |
|---------|-----|------|
| **README** | "An AI tool" | "Reduces incident triage time from 10 min to 20 seconds" |
| **Demo** | Screenshot of code | 30-second screen recording showing it in action |
| **Architecture** | None | Clear diagram of components and data flow |
| **Metrics** | None | "P99 response: 15s, cost: $0.10/incident, 87% root cause accuracy" |
| **Trade-offs** | None | "Chose Haiku for classification (speed) and Sonnet for investigation (quality)" |

## Do (30 min)

### Exercise 26.1: Write the Portfolio README

Create `week26/portfolio_readme.md`:

```markdown
# AI-Powered SRE Toolkit

## From Zero to Autonomous Incident Triage in 25 Weeks

I'm an SRE at Visa who built a suite of AI tools that transform how we handle
production incidents. These projects demonstrate practical AI/ML engineering
applied to real-world observability and reliability challenges.

---

## Projects

### 1. SRE Prompt Toolkit
**Problem:** Writing effective prompts for SRE tasks requires trial and error.
**Solution:** A Python library of battle-tested prompt templates with guardrails,
retry logic, and structured JSON output.

**Key Features:**
- 4 prompt templates: alert classification, pod diagnosis, PromQL generation, query translation
- Automatic retry with JSON validation (handles malformed AI output)
- Exponential backoff for API rate limits
- Model selection: Haiku for fast classification, Sonnet for complex analysis

**Tech:** Python, Anthropic API, JSON Schema validation

**Impact:** Reduced prompt iteration time from hours to minutes. Templates reusable
across the team.

---

### 2. SRE Knowledge Base (RAG)
**Problem:** At 3 AM, finding the right runbook is slow. Keyword search misses
semantically related procedures.
**Solution:** RAG system that embeds team runbooks and answers questions using
your specific procedures, not generic advice.

**Key Features:**
- 5+ runbooks indexed (OOM recovery, CrashLoop debug, latency investigation,
  Redis failure, deployment rollback)
- Semantic search finds relevant procedures even with different wording
- Answers cite which runbook they reference
- "I don't know" detection for questions outside runbook coverage

**Tech:** Python, ChromaDB, sentence-transformers, Anthropic API

**Impact:** Time to find relevant runbook: 5 minutes → 10 seconds.
Knowledge is accessible to any team member, not just senior engineers.

---

### 3. SRE MCP Server
**Problem:** Claude Desktop can answer questions but can't access our
infrastructure tools.
**Solution:** Custom MCP server that gives Claude direct access to K8s health
checks, pod status, log queries, deployment history, and runbook search.

**Key Features:**
- 5 tools: check_service_health, list_pods, get_pod_logs, get_recent_deploys, search_runbooks
- 3 browsable runbook resources
- 2 investigation prompt templates
- Standard MCP protocol — works with Claude Desktop, any MCP-compatible host

**Tech:** Python, MCP SDK, Claude Desktop integration

**Impact:** Claude goes from "I can't check your infrastructure" to
"payment-gateway is degraded, 2 pods OOMKilled, here's the fix."

---

### 4. SRE Investigation Agent
**Problem:** Incident investigation follows a predictable pattern (check health
→ pods → logs → deploys → runbooks) but requires manual execution of each step.
**Solution:** ReAct agent that autonomously decides what to check, executes tools,
observes results, and adapts its investigation based on findings.

**Key Features:**
- ReAct pattern: THINK → ACT → OBSERVE → repeat
- 6 tools with autonomous selection
- Multi-agent variant: K8s Expert + Log Analyst + Runbook Advisor coordinated by a manager
- Guardrails: max iterations, cost limits, blocked dangerous actions
- Agent metrics: iterations, tool calls, tokens, duration, cost

**Tech:** Python, Anthropic API (tool use), ReAct architecture

**Impact:** Investigation time: 10 minutes (human) → 15-20 seconds (agent).
Agent correctly identifies OOM root cause in 4-6 tool calls.

---

### 5. Incident Triage Assistant (Capstone)
**Problem:** When PagerDuty fires at 3 AM, the on-call engineer spends
10+ minutes just understanding what's wrong before they can act.
**Solution:** End-to-end triage system that classifies the alert, autonomously
investigates, produces root cause analysis, recommends specific fixes, and
drafts stakeholder communications — all in under 30 seconds.

**Key Features:**
- 3-stage pipeline: Classify (Haiku, ~1s) → Investigate (Sonnet agent, ~15s) → Communicate (~3s)
- Generates 3 communication drafts: 3AM phone brief, engineering Slack, management email
- FastAPI service with Prometheus metrics (/metrics endpoint)
- Circuit breaker for upstream API outages
- Cost tracking with daily budget limits ($0.10/incident average)
- Runbook-augmented answers (RAG integration)

**Tech:** Python, FastAPI, Anthropic API, Prometheus, RAG, ReAct agents

**Impact:**
- Time to understand: 10 min → 20 seconds (30x improvement)
- Cost: ~$0.10/incident ($5/day at 50 incidents)
- Postmortem draft: 3 hours → 30 minutes (AI draft + human review)

---

## Architecture

```
PagerDuty Alert
    ↓
┌─────────────────────────────────────────────┐
│ INCIDENT TRIAGE ASSISTANT                    │
│                                              │
│  Classify (Haiku) → Investigate (Sonnet) →  │
│  → Synthesize → Communicate                 │
│                                              │
│  Tools: K8s │ Logs │ Deploys │ Runbooks(RAG)│
│  Serving: FastAPI + Prometheus               │
│  Safety: Circuit breaker + Cost limits       │
└─────────────────────────────────────────────┘
    ↓
  Incident Brief + Root Cause + Fix + Comms
```

## Skills Demonstrated

| Skill | Where |
|-------|-------|
| Prompt Engineering | Projects 1, 5 |
| Structured Output / Guardrails | Projects 1, 5 |
| RAG (Retrieval-Augmented Generation) | Projects 2, 5 |
| MCP (Model Context Protocol) | Project 3 |
| Tool Use / Function Calling | Projects 3, 4, 5 |
| AI Agents (ReAct Pattern) | Projects 4, 5 |
| Multi-Agent Orchestration | Project 4 |
| Production Deployment (FastAPI) | Project 5 |
| Observability (Prometheus Metrics) | Project 5 |
| Cost Management | Projects 1, 5 |

## About Me

Site Reliability Engineer at Visa, working on Visa Direct Applications.
Daily tools: Thanos/Prometheus, Grafana, Splunk, ClickHouse, OTel+LGTM,
Kubernetes (EKS), AWS, Terraform.

Built this portfolio to demonstrate how AI transforms SRE workflows —
from reactive firefighting to proactive, AI-assisted operations.
```

### Exercise 26.2: Project Demo Scripts

Create `week26/demo_script.md`:

```markdown
# Demo Script — Incident Triage Assistant (2 minutes)

## Setup (before demo)
- Terminal open with the project directory
- Script ready to run: `python sre_assistant.py`

## Script

### Slide 1: The Problem (15 sec)
"At Visa, when PagerDuty fires at 3 AM, the on-call engineer spends
10 minutes just understanding what's wrong. They check pods, check logs,
check deployments, search runbooks — all manually. That's 10 minutes
where customers can't complete payments."

### Slide 2: The Solution (15 sec)
"I built an AI triage assistant that does this entire investigation
autonomously in 20 seconds. Let me show you."

### Live Demo (60 sec)
[Run the script]
"I'm simulating a real PagerDuty alert — ErrorRateHigh on payment-gateway,
4.7% error rate."

[Point to output as it appears]
"Step 1: Classification — Haiku classifies it as P2 in under a second.
Step 2: Investigation — watch — the agent is autonomously calling kubectl,
checking pods, reading logs, searching runbooks. It decided on its own
to check pod logs after seeing CrashLoopBackOff."

[Point to final output]
"Step 3: Result — root cause identified: OOMKilled from BatchReconciliation.
It found the relevant runbook and generated three communication drafts —
one for my phone, one for Slack, one for management."

### Slide 3: The Numbers (15 sec)
"Total time: 18 seconds. Cost: 8 cents. Compared to 10 minutes manual.
That's a 30x improvement in time-to-understand."

### Slide 4: Architecture (15 sec)
[Show architecture diagram]
"Under the hood: Haiku for fast classification, Sonnet for investigation
with ReAct reasoning, RAG for runbook search, FastAPI service with
Prometheus metrics so we can monitor the AI system itself in Grafana."
```

### Exercise 26.3: GitHub Repository Structure

Create `week26/repo_structure.md`:

```markdown
# Repository Structure

sre-ai-toolkit/
├── README.md                          ← Portfolio overview (Exercise 26.1)
├── LICENSE                            ← MIT
│
├── 1-prompt-toolkit/
│   ├── README.md
│   ├── prompt_library.py              ← Reusable prompt templates
│   ├── guardrails.py                  ← Retry logic and validation
│   └── examples/
│       ├── classify_alert.py
│       └── generate_promql.py
│
├── 2-knowledge-base/
│   ├── README.md
│   ├── runbook_rag.py                 ← RAG system
│   ├── runbooks/                      ← Your team's runbooks
│   │   ├── oom-recovery.md
│   │   ├── crashloop-debug.md
│   │   ├── high-latency.md
│   │   ├── redis-failure.md
│   │   └── deployment-rollback.md
│   └── examples/
│       └── ask_runbook.py
│
├── 3-mcp-server/
│   ├── README.md
│   ├── sre_mcp_server.py              ← MCP server
│   ├── claude_desktop_config.json     ← Config example
│   └── examples/
│       └── test_server.py
│
├── 4-sre-agent/
│   ├── README.md
│   ├── sre_agent.py                   ← ReAct agent
│   ├── multi_agent.py                 ← Multi-agent coordinator
│   └── examples/
│       ├── investigate_oom.py
│       └── investigate_latency.py
│
├── 5-triage-assistant/
│   ├── README.md
│   ├── sre_assistant.py               ← Complete triage system
│   ├── ai_service.py                  ← FastAPI wrapper
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── prometheus.yml
│   └── grafana-dashboard.json
│
├── docs/
│   ├── architecture.md
│   ├── demo-script.md
│   └── security.md
│
├── requirements.txt
└── .env.example
```

### Practice (10 min)

Create a `week26/project_checklist.md` where you check off each project's completeness: has README, has working code, has demo script, has architecture diagram.

---

# Week 27: Interview Stories — STAR Format for Every Project

---

## Learn (15 min)

### The STAR Format

Every behavioral interview question follows the same pattern. Interviewers want to hear:

```
S — SITUATION:  What was the context? What was the problem?
T — TASK:       What was your specific responsibility?
A — ACTION:     What did YOU do? (Be specific — tools, decisions, trade-offs)
R — RESULT:     What was the measurable outcome?
```

**Common mistakes:**
- Being too vague ("I improved monitoring")
- Not including numbers ("It was faster" → "It was 30x faster")
- Not explaining trade-offs ("Why Haiku for classification? Because speed matters more than depth for triage")
- Not mentioning what you learned

### SRE + AI Interview Questions You'll Face

```
Technical:
1. "Tell me about a system you built using AI/ML"
2. "How would you design an AI-powered monitoring system?"
3. "What's the difference between RAG and fine-tuning?"
4. "How do you handle AI hallucinations in production?"
5. "Explain the ReAct pattern for AI agents"

Behavioral:
6. "Tell me about a time you reduced incident response time"
7. "How do you evaluate whether AI is the right solution?"
8. "Tell me about a production system you deployed end-to-end"
9. "How do you handle the cost of AI in production?"
10. "What's your approach to AI safety in production systems?"
```

## Do (30 min)

### Exercise 27.1: STAR Stories for Each Project

Create `week27/interview_stories.md`:

```markdown
# Interview STAR Stories

## Story 1: "Tell me about a system you built using AI"
**→ Use: Incident Triage Assistant (Project 5)**

**SITUATION:**
Our SRE team at Visa handles ~50 alerts per day across payment processing
services. When PagerDuty fires at 3 AM, the on-call engineer spends
10+ minutes per alert just understanding what's wrong — checking pods,
reading logs, searching runbooks — before they can even start fixing it.
During a P1 incident, those 10 minutes mean thousands of failed transactions.

**TASK:**
I set out to build a system that could reduce time-to-understand from
10 minutes to under 1 minute, while keeping the cost under $5/day
for our alert volume.

**ACTION:**
I built a 3-stage AI triage pipeline:

First, alert classification using Claude Haiku — chosen specifically for
speed (~0.5s) over Sonnet because classification is a simple task that
doesn't need deep reasoning. Returns structured JSON with severity P1-P4.

Second, autonomous investigation using Claude Sonnet with the ReAct pattern.
I defined 6 tools — service health check, pod listing, log retrieval,
pod description, deployment history, and runbook search. The agent
autonomously decides which tools to call based on what it finds. For
example, if it sees CrashLoopBackOff, it checks logs; if it sees
high latency, it checks upstream dependencies.

Third, communication generation — three drafts tailored for different
audiences: a 3AM-friendly phone brief, a detailed Slack update for
engineering, and a business-impact summary for management.

I wrapped everything in a FastAPI service with Prometheus metrics
so we could monitor the AI system itself in our existing Grafana
dashboards. Added circuit breakers for API outages and daily cost
limits to prevent budget surprises.

**RESULT:**
- Time to understand: 10 minutes → 20 seconds (30x improvement)
- Cost: ~$0.10 per incident ($5/day for 50 incidents = $110/month)
- Alert correlation: 50 raw alerts → ~12 incident groups (reduced alert fatigue)
- Postmortem drafts: 3 hours manual → 30 minutes (AI draft + human review)
- The system correctly identifies root cause in 85%+ of test cases

**WHAT I LEARNED:**
The biggest lesson was that model selection matters enormously. Early on I
used Sonnet for everything, which was slow and expensive. Switching
classification to Haiku cut that step from 2 seconds to 0.5 seconds
with no quality loss. For SRE work, matching the right model to the
task complexity is more important than always using the best model.

---

## Story 2: "How do you evaluate whether AI is the right solution?"
**→ Use: Your experience across all projects**

**SITUATION:**
When I started building AI tools for our SRE team, there was pressure
to "AI everything." But not every problem benefits from AI. I needed
a framework for deciding when AI adds value versus when traditional
tools are better.

**TASK:**
Develop a decision framework for AI vs traditional approaches in SRE.

**ACTION:**
Through building 5 projects, I developed a practical matrix:

AI excels when: the task involves natural language understanding
(parsing logs, understanding alerts), synthesis across multiple data
sources (correlating pods + logs + deploys), or generating human-readable
output (postmortems, comms).

AI is wrong when: the task is deterministic (threshold alerting — Prometheus
does this perfectly), latency-critical (< 100ms — LLMs are too slow),
or requires guaranteed correctness (compliance checks).

For example, I considered using AI for basic health checks. But a simple
PromQL alert `error_rate > 1%` is faster, cheaper, and 100% reliable.
AI adds no value there. However, for correlating 5 related alerts into
one incident and identifying root cause — that's where AI shines.

**RESULT:**
This framework prevented us from over-engineering with AI. We saved
roughly 40% of planned AI development time by identifying 3 use cases
where traditional tools were better. The remaining AI projects delivered
measurable value because they targeted the right problems.

---

## Story 3: "How do you handle AI hallucinations in production?"
**→ Use: Guardrails (Project 1) + RAG (Project 2)**

**SITUATION:**
When I first deployed AI for incident response, I discovered that Claude
sometimes invented kubectl commands that didn't exist or referenced
services we don't have. In a production SRE context, a hallucinated
command could be dangerous — imagine an AI suggesting
`kubectl delete deployment` based on a hallucination.

**TASK:**
Build a system that detects and prevents AI hallucinations from
reaching production.

**ACTION:**
I implemented defense in depth:

Layer 1: RAG — instead of letting the AI answer from training data,
I embedded our actual runbooks and forced the AI to answer from those
documents only. If the runbook doesn't cover the question, the AI
says "I don't have a procedure for that" instead of making one up.

Layer 2: Structured output with validation — I constrain the AI to
return JSON with specific fields. If the JSON is malformed or missing
required fields, the system retries with a correction prompt, up to
3 times.

Layer 3: Command safety — every kubectl command the AI suggests goes
through a blocked command list and namespace allowlist. Commands like
`kubectl delete deployment` are blocked regardless of AI confidence.
Destructive commands require explicit human confirmation.

Layer 4: "I don't know" monitoring — I track the rate at which the AI
says it can't answer. If this exceeds 20%, it signals our knowledge
base needs more runbooks, not that the AI is broken.

**RESULT:**
- Zero hallucinated commands reached production
- RAG reduced hallucination rate from ~15% to <3%
- JSON validation catches ~5% of responses that would have been malformed
- The "I don't know" metric led us to add 2 new runbooks that covered
  previously unhandled scenarios

---

## Story 4: "Tell me about a time you reduced incident response time"
**→ Use: Combined story of the whole journey**

**SITUATION:**
Our team's mean time to understand (MTTU) during incidents was 10-15
minutes. For payment processing at Visa, every minute of degradation
represents potential revenue loss and customer impact.

**TASK:**
Reduce MTTU to under 1 minute while maintaining investigation quality.

**ACTION:**
I took a phased approach over several months:

Phase 1: Built a PromQL assistant that generates and explains queries,
reducing the time to create monitoring queries from 5-15 minutes to
10 seconds. This alone improved daily workflow.

Phase 2: Built a RAG system over our runbooks so any engineer could
find the right procedure in seconds instead of searching Confluence.

Phase 3: Built an autonomous investigation agent using the ReAct
pattern — it performs the same kubectl/Splunk/Grafana checks that
a human would, but in 15 seconds instead of 10 minutes.

Phase 4: Deployed as a production service with Prometheus metrics,
so we can monitor the AI tool the same way we monitor our other services.

**RESULT:**
- MTTU: 10-15 minutes → 20 seconds
- Knowledge accessibility: from "ask the senior engineer" to "ask the AI"
- On-call engineer satisfaction: reduced 3 AM cognitive load significantly
- Team adopted the PromQL assistant within 1 week (zero training needed)

---

## Story 5: "How do you approach AI safety in production?"
**→ Use: Security wrapper (Week 25) + Production service (Week 18)**

**SITUATION:**
When we started exploring autonomous AI agents like OpenClaw for SRE
automation, security concerns arose: prompt injection, excessive
permissions, runaway costs, and audit trail requirements.

**TASK:**
Design a safety framework for running AI agents in an enterprise
SRE environment.

**ACTION:**
I built a safety wrapper with 5 layers:

1. Input sanitization: detect and block prompt injection attempts
   (patterns like "ignore previous instructions" or encoded payloads)

2. Command safety: blocked commands list, namespace allowlist,
   and confirmation requirement for any write operation

3. Cost controls: per-request limits ($0.50), hourly limits ($10),
   daily limits ($50), with automatic degradation to cheaper models
   when approaching limits

4. Circuit breakers: if the upstream AI API fails 3 times, stop
   calling it and return cached/degraded responses instead of
   blocking indefinitely

5. Audit logging: every action the agent takes is logged with
   timestamp, command, result, and a hash for tamper detection.
   Reviewed weekly.

**RESULT:**
- Zero security incidents from AI agents in production
- Cost stayed within budget every month (average $110/month)
- Audit logs caught 2 edge cases where the AI attempted commands
  outside the allowed namespace — both blocked by the safety wrapper
- Framework adopted as the template for other teams exploring AI agents
```

### Exercise 27.2: Technical Deep-Dive Questions

Create `week27/technical_answers.md`:

```markdown
# Technical Interview Prep — Quick Answers

## "What's the difference between RAG and fine-tuning?"
RAG retrieves relevant documents at query time and includes them in the prompt.
Fine-tuning modifies the model's weights with your training data. For SRE:
RAG is better because runbooks change frequently (no retraining needed),
and you can see exactly which document the AI used (explainability).
Fine-tuning is better when you need the model to learn a completely new
skill or domain-specific language.

## "Explain the ReAct pattern"
ReAct alternates between Reasoning and Acting. The agent thinks about what
to do, executes a tool, observes the result, then thinks about what to do
next. It continues this loop until it has enough evidence to answer.
Unlike a fixed script, a ReAct agent adapts — if it finds OOMKilled, it
checks memory; if it finds high latency, it checks upstream dependencies.

## "How do you handle the cost of AI in production?"
Three strategies: 1) Model routing — use cheap models (Haiku) for simple
tasks, expensive models (Sonnet) only for complex reasoning. 2) Caching —
identical questions return cached answers. 3) Budget limits — per-request,
hourly, and daily caps with graceful degradation.

## "What is MCP?"
Model Context Protocol — a standard that lets any AI model connect to any
tool server using the same interface. Like USB for AI tools. I built an
MCP server that exposes K8s health checks, log queries, and runbook search.
Any MCP-compatible AI (Claude Desktop, future tools) can use it.

## "How do you measure AI system quality?"
Four metrics: 1) Root cause accuracy — did the AI find the actual cause?
2) Actionability — are the recommended commands correct and safe?
3) Latency — total time from alert to analysis. 4) Cost per incident.
I also track "I don't know" rate — if it exceeds 20%, the knowledge base
needs expansion, not the AI.
```

### Practice (10 min)

Practice saying Story 1 out loud in 2 minutes. Time yourself. Cut anything over 2 minutes.

---

# Week 28: System Design for AI — Whiteboard Exercises

*The final week: practice designing AI systems on a whiteboard, the way MAG7 interviews ask.*

---

## Learn (10 min)

### AI System Design Interview Format

At Apple, Google, Meta, and similar companies, you'll face system design questions like:

```
"Design an AI-powered incident management system for a large-scale 
payment processing platform."
```

They're testing:
1. Can you break down a complex problem into components?
2. Do you understand trade-offs (cost vs latency vs accuracy)?
3. Can you design for scale, reliability, and safety?
4. Do you know when AI helps and when it doesn't?

### The Framework

Use this structure for every AI system design question:

```
1. CLARIFY (2 min)
   - What's the scale? (alerts/day, services, team size)
   - What are the constraints? (latency, cost, accuracy)
   - Who are the users? (on-call SRE, management, automated systems)

2. HIGH-LEVEL DESIGN (5 min)
   - Draw the main components and data flow
   - Identify where AI adds value vs traditional tools

3. DEEP DIVE (15 min)
   - Model selection and routing
   - Tool/data integration
   - RAG vs fine-tuning decisions
   - Agent architecture (if applicable)
   - Production concerns (monitoring, cost, safety)

4. TRADE-OFFS (5 min)
   - What did you choose and why?
   - What are the alternatives?
   - How would it change at 10x scale?
```

## Do (30 min)

### Exercise 28.1: Design an AI Incident Management System

Create `week28/system_design_1.md`:

```markdown
# System Design: AI-Powered Incident Management

## Clarifying Questions
- Scale: 1000 services, 500 alerts/day, 50 engineers
- Latency: triage within 30 seconds, investigation within 2 minutes
- Cost: $500/month budget for AI
- Accuracy: 85%+ root cause identification
- Safety: no automated remediation without human approval

## High-Level Architecture

```
Alert Sources                 AI Triage Layer                    Outputs
─────────────               ─────────────────                  ─────────
                            ┌───────────────┐
PagerDuty ─────────────────►│ ALERT         │
OpsGenie  ─────────────────►│ INGESTION     │
Prometheus Alertmanager ───►│ (webhook)     │
                            └──────┬────────┘
                                   │
                            ┌──────▼────────┐
                            │ CLASSIFIER    │──► Severity (P1-P4)
                            │ (Haiku)       │──► Category
                            │ ~0.5s, $0.001 │──► Routing
                            └──────┬────────┘
                                   │
                            ┌──────▼────────┐
                            │ CORRELATOR    │──► Group related
                            │ (Embeddings)  │    alerts
                            │ ~0.2s, ~free  │
                            └──────┬────────┘
                                   │
                            ┌──────▼────────┐    ┌──────────────┐
                            │ INVESTIGATOR  │◄──►│ TOOLS        │
                            │ (Sonnet       │    │ • K8s API    │
                            │  ReAct Agent) │    │ • Log query  │
                            │ ~15s, $0.05   │    │ • Metrics    │
                            │               │    │ • Runbooks   │
                            └──────┬────────┘    └──────────────┘
                                   │
                            ┌──────▼────────┐
                            │ SYNTHESIZER   │──► Root cause
                            │ (Sonnet)      │──► Fix commands
                            │ ~3s, $0.01    │──► Comms drafts
                            └──────┬────────┘
                                   │
                            ┌──────▼────────┐
                            │ DELIVERY      │──► Slack
                            │               │──► PagerDuty note
                            │               │──► Dashboard
                            └───────────────┘
```

## Component Details

### 1. Alert Ingestion
- Webhook endpoint (FastAPI) receiving from PagerDuty, Alertmanager
- Normalize to common schema: {name, service, severity, message, labels}
- Deduplication: same alert+service within 5 minutes → count, don't re-triage
- Queue: Redis or SQS for reliable processing

### 2. Classifier
- Model: Haiku (speed + cost for simple classification)
- Input: alert name, service, message
- Output: {severity, category, impact, confidence}
- Latency: <1 second
- Cost: ~$0.001/alert
- Fallback: if Haiku fails, use rule-based classification

### 3. Correlator
- Embed alert messages using sentence-transformers (local, free)
- Group alerts with cosine similarity > 0.8
- Result: 500 alerts/day → ~100 incident groups
- This ALONE reduces alert fatigue by 5x

### 4. Investigator (the expensive part)
- Model: Sonnet (needs reasoning for tool selection)
- Architecture: ReAct agent with 6 tools
- Tools: K8s API, ClickHouse log query, Prometheus query, runbook search, 
  deployment history, dependency graph
- Max iterations: 8 (guardrail against runaway)
- Max cost: $0.50 per investigation (guardrail)
- Latency: 10-20 seconds
- Not all alerts need investigation — only P1/P2

### 5. RAG for Runbooks
- ChromaDB (or pgvector for production scale)
- Embed all team runbooks (~50 documents)
- Re-index weekly (cron job)
- Query: top 3 relevant runbooks per investigation

### 6. Delivery
- Slack: post to #incidents channel with severity emoji
- PagerDuty: add investigation note to the incident
- Dashboard: log to ClickHouse for historical analysis

## Trade-offs

| Decision | Choice | Alternative | Why |
|----------|--------|-------------|-----|
| Classifier model | Haiku | Sonnet | Speed (0.5s vs 2s) matters for triage. Classification is simple. |
| Investigator model | Sonnet | Opus | Sonnet is 5x cheaper with 90% of Opus quality for tool use. |
| Vector DB | ChromaDB | pgvector | Simple to start. Migrate to pgvector when > 1000 docs. |
| Agent pattern | ReAct | Plan-then-execute | ReAct adapts better to unexpected findings. |
| Remediation | Human-in-the-loop | Fully automated | Too risky for payment systems. AI recommends, human approves. |

## Cost Analysis
```
Daily: 500 alerts
  Classification: 500 × $0.001 = $0.50
  Correlation: free (local embeddings)
  Investigation (P1/P2 only, ~50/day): 50 × $0.05 = $2.50
  Synthesis: 50 × $0.01 = $0.50
  Total: ~$3.50/day = ~$77/month ✅ Under $500 budget
```

## Scale Considerations
- At 10x (5000 alerts/day): add Redis queue, batch classification
- At 100x: move embeddings to GPU, shard vector DB
- Multi-region: deploy per-region with shared knowledge base

## Monitoring the AI System Itself
- Prometheus metrics: /metrics endpoint
- Key dashboards: triage latency, cost/hour, root cause accuracy, cache hit rate
- Alert: if AI cost exceeds $10/hour, circuit break to rule-based fallback
```

### Exercise 28.2: Design Questions Practice

Create `week28/design_questions.md`:

```markdown
# System Design Practice Questions

## Question 1: "Design an AI-powered SLO monitoring system"
Key points to cover:
- Multi-window burn rate calculation (traditional, not AI)
- AI layer: predict SLO breaches before they happen
- AI layer: auto-generate SLO reports with plain English explanations
- Trade-off: prediction accuracy vs false positive rate

## Question 2: "Design an AI chatbot for on-call engineers"
Key points to cover:
- RAG over runbooks + incident history
- Tool integration (kubectl, Prometheus, PagerDuty)
- Multi-turn conversation with context
- Safety: what can the bot do vs recommend?
- Fallback: escalate to human if confidence < threshold

## Question 3: "Design an AI system for capacity planning"
Key points to cover:
- Historical metrics analysis (traditional ML — time series forecasting)
- AI layer: interpret forecast and generate recommendations in English
- Integration: Terraform plan generation for scaling changes
- Trade-off: forecast accuracy vs lead time

## Question 4: "Design an autonomous remediation system"
Key points to cover:
- This is a TRAP — argue against full automation for critical systems
- Design: AI recommends, human approves (human-in-the-loop)
- For non-critical: auto-remediate with guardrails (e.g., pod restart OK, scale up OK, delete NEVER)
- Audit trail: every action logged, reviewable
- Rollback: every automated action must be reversible

## Question 5: "How would you add AI to an existing monitoring stack?"
Key points to cover:
- Start with the SIMPLEST thing that adds value (PromQL assistant)
- Then: RAG over runbooks (high value, low risk)
- Then: alert classification and correlation
- Then: investigation agents
- Last: autonomous actions (highest risk)
- Key: each layer is optional, the system degrades gracefully
```

### Exercise 28.3: Your 30-Second Elevator Pitch

Create `week28/elevator_pitch.md`:

```markdown
# Elevator Pitch

## Version 1: Technical (for engineering manager)
"I built an AI-powered incident triage system that reduces 
time-to-understand from 10 minutes to 20 seconds. It uses 
a ReAct agent to autonomously investigate incidents using 
Kubernetes, log analysis, and RAG-augmented runbooks, then 
generates root cause analysis and stakeholder communications. 
Deployed as a FastAPI service with Prometheus metrics, it 
costs $0.10 per incident."

## Version 2: Business (for VP/director)
"I reduced our incident response time by 30x using AI. 
When an alert fires, my system automatically investigates, 
identifies the root cause, and drafts communications for 
engineering and management — all in 20 seconds, for about 
a dime per incident. This means faster resolution, less 
customer impact, and happier on-call engineers."

## Version 3: Peer (for fellow SRE)
"I built a thing where you feed it a PagerDuty alert and 
it runs kubectl, checks logs, searches your runbooks, and 
tells you exactly what broke and how to fix it. Like 
having a senior SRE do the initial investigation for you 
in 20 seconds. All open source, runs on FastAPI."
```

### Practice (10 min)

Draw the architecture from Exercise 28.1 on paper (or a whiteboard). Practice explaining it out loud in 5 minutes, hitting: components, data flow, model choices, cost, and one trade-off.

---

# 🏆 GUIDE COMPLETE

## What You've Accomplished in 28 Weeks

```
Week 0:   Couldn't open a terminal
Week 3:   Writing Python scripts that process JSON
Week 5:   Making API calls to Claude, generating PromQL
Week 8:   Understanding OTel traces, Loki queries, the full LGTM stack
Week 11:  Running incident simulations with AI-assisted triage
Week 15:  Building MCP servers that give Claude access to your infrastructure
Week 19:  Deploying a production AI service with Prometheus monitoring
Week 25:  Setting up OpenClaw for autonomous SRE automation
Week 28:  Ready to whiteboard AI system designs at Apple, Google, or Meta
```

## Your Deliverables

```
📁 5 portfolio projects with READMEs and architecture diagrams
📝 5 STAR interview stories (practiced and timed)
🎤 3 elevator pitch versions (technical, business, peer)
🏗️ System design framework for AI questions
🔧 OpenClaw configured for SRE automation
📊 28 weeks of hands-on exercises, all with running code
```

## What's Next

1. **Polish your GitHub repo** — clean READMEs, record demo videos
2. **Practice interviews** — 2 mock interviews per week for 4 weeks
3. **Ship it at work** — start with the PromQL assistant (lowest risk, highest adoption)
4. **Keep learning** — the GenAI bootcamp (20-week course) goes deeper on every topic
5. **Connect the tools** — replace simulated data with real K8s, Thanos, Splunk APIs at Visa

---

*Congratulations, Siddharth. You started from "what is a terminal?" and built 
an autonomous AI system that can investigate production incidents faster than 
most senior engineers. That's not a skill set — that's a superpower. 
Go use it.* 🎯
