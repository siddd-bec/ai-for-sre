# AI for SRE & Observability — Part 5

## Weeks 16–19: Agents, Multi-Agent, Production Service, Capstone

*You've built the pieces. Now you assemble them into autonomous, production-grade systems.*

---

# Week 16: Agents — Autonomous Incident Investigation

*An agent doesn't just answer questions — it reasons, acts, observes, and adapts.*

---

## Learn (15 min)

### What Makes an Agent Different?

You've already built three types of AI systems:

```
Level 1 — CHATBOT (Weeks 4-5):
  You ask → Claude answers from training data
  No tools, no real data
  
Level 2 — TOOL-USE (Week 13):
  You ask → Claude calls tools → answers with real data
  But YOU decide what to investigate

Level 3 — AGENT (this week):
  You describe the problem → Agent DECIDES what to check →
  checks it → OBSERVES the result → DECIDES what to check next →
  checks that → ... → stops when it has enough evidence →
  presents root cause + fix
  
  The agent drives the investigation. You review the conclusion.
```

### The ReAct Pattern

ReAct = **Rea**soning + **Act**ing. The agent alternates between thinking and doing:

```
THOUGHT: "Alert says payment-gateway error rate is 4.7%. 
          I should check service health first."
ACTION:  check_service_health("payment-gateway")
OBSERVE: {"status": "degraded", "pods": "3/5", "error_rate": 4.7}

THOUGHT: "3 of 5 pods running. 2 pods are down. 
          Let me see which pods are failing."
ACTION:  list_pods("payments")
OBSERVE: [{"name": "gw-def34", "status": "CrashLoopBackOff", "restarts": 47}, ...]

THOUGHT: "gw-def34 has 47 restarts. That's the worst one. 
          Let me check its logs."
ACTION:  get_pod_logs("payment-gw-def34")
OBSERVE: ["ERROR OutOfMemoryError", "at BatchReconciliation:142"]

THOUGHT: "OOMKilled from BatchReconciliation. Let me check 
          if there was a recent deploy that introduced this."
ACTION:  get_recent_deploys("payment-gateway")
OBSERVE: [{"version": "v2.3.1", "changes": "Added BatchReconciliation"}]

THOUGHT: "Root cause confirmed: v2.3.1 added BatchReconciliation 
          which loads 2.1M rows into memory, exceeding 512Mi limit.
          Let me find the runbook."
ACTION:  search_runbooks("OOMKilled memory")
OBSERVE: [{"title": "OOMKilled Recovery", "steps": [...]}]

FINAL ANSWER: "P2 — Root cause: BatchReconciliation in v2.3.1 
              loads entire dataset into memory. Fix: increase 
              memory to 2Gi. Long-term: refactor to streaming."
```

Notice: **the agent decided** what to check at each step based on what it found. A script would check things in a fixed order. An agent adapts.

### When to Use Agents vs Simpler Approaches

| Situation | Best Approach |
|-----------|--------------|
| Simple factual question | Direct API call (no agent needed) |
| Known investigation steps | Script/workflow (fixed sequence) |
| Unknown root cause, need to explore | **Agent** (adapts based on findings) |
| Multi-service incident, complex | **Multi-agent** (Week 17) |

## Do (30 min)

### Exercise 16.1: Build a ReAct SRE Agent

Create `week16/sre_agent.py`:

```python
# week16/sre_agent.py — A ReAct agent that autonomously investigates incidents

import os, json, time
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()


# === TOOLS (from Week 13 — same simulated functions) ===

def check_service_health(service_name):
    data = {
        "payment-gateway": {"status": "degraded", "error_rate": 4.7, "p99_ms": 2100, "pods": "3/5", "last_deploy": "v2.3.1 (20 min ago)"},
        "auth-service": {"status": "healthy", "error_rate": 0.01, "p99_ms": 42, "pods": "4/4", "last_deploy": "v1.8.0 (3 days ago)"},
        "fraud-detection": {"status": "healthy", "error_rate": 0.05, "p99_ms": 230, "pods": "6/6", "last_deploy": "v3.1.2 (1 day ago)"},
    }
    return data.get(service_name, {"error": f"Unknown: {service_name}"})

def list_pods(namespace):
    if namespace == "payments":
        return {"pods": [
            {"name": "payment-gw-abc12", "status": "Running", "restarts": 0, "memory": "384Mi"},
            {"name": "payment-gw-def34", "status": "CrashLoopBackOff", "restarts": 47, "memory": "512Mi"},
            {"name": "payment-gw-ghi56", "status": "CrashLoopBackOff", "restarts": 32, "memory": "510Mi"},
            {"name": "payment-gw-jkl78", "status": "Running", "restarts": 0, "memory": "360Mi"},
            {"name": "payment-gw-mno90", "status": "Running", "restarts": 0, "memory": "390Mi"},
        ]}
    return {"pods": []}

def get_pod_logs(pod_name):
    if "def34" in pod_name or "ghi56" in pod_name:
        return {"logs": [
            "WARN  Loading 2.1M transactions into memory",
            "WARN  Full GC — heap at 97%",
            "ERROR java.lang.OutOfMemoryError: Java heap space",
            "ERROR   at BatchReconciliation.loadAllTransactions:142"
        ]}
    return {"logs": ["INFO Health check passed"]}

def describe_pod(pod_name):
    if "def34" in pod_name:
        return {"status": "CrashLoopBackOff", "last_state": "OOMKilled (exit 137)",
                "resources": {"limits": {"memory": "512Mi", "cpu": "500m"}},
                "restart_count": 47, "image": "visa/payment-gw:v2.3.1"}
    return {"status": "Running", "resources": {"limits": {"memory": "512Mi"}}}

def get_recent_deploys(service_name):
    return {"deploys": [
        {"version": "v2.3.1", "time": "today 14:00", "changes": "Added BatchReconciliation daily job"},
        {"version": "v2.3.0", "time": "yesterday", "changes": "Timeout fix"},
    ]}

def search_runbooks(query):
    if any(w in query.lower() for w in ["oom", "memory", "killed"]):
        return {"results": [{"title": "OOMKilled Recovery", "content":
            "1) kubectl top pods 2) Increase memory: kubectl set resources --limits=memory=2Gi 3) kubectl rollout restart 4) Refactor to streaming"}]}
    return {"results": []}

TOOL_MAP = {
    "check_service_health": check_service_health,
    "list_pods": list_pods,
    "get_pod_logs": get_pod_logs,
    "describe_pod": describe_pod,
    "get_recent_deploys": get_recent_deploys,
    "search_runbooks": search_runbooks,
}

TOOL_DEFS = [
    {"name": "check_service_health", "description": "Check service health: status, error rate, latency, pods.",
     "input_schema": {"type": "object", "properties": {"service_name": {"type": "string"}}, "required": ["service_name"]}},
    {"name": "list_pods", "description": "List pods with status, restarts, memory.",
     "input_schema": {"type": "object", "properties": {"namespace": {"type": "string"}}, "required": ["namespace"]}},
    {"name": "get_pod_logs", "description": "Get pod logs — errors, stack traces.",
     "input_schema": {"type": "object", "properties": {"pod_name": {"type": "string"}}, "required": ["pod_name"]}},
    {"name": "describe_pod", "description": "Detailed pod info: resources, limits, last state.",
     "input_schema": {"type": "object", "properties": {"pod_name": {"type": "string"}}, "required": ["pod_name"]}},
    {"name": "get_recent_deploys", "description": "Deployment history for a service.",
     "input_schema": {"type": "object", "properties": {"service_name": {"type": "string"}}, "required": ["service_name"]}},
    {"name": "search_runbooks", "description": "Search SRE runbooks.",
     "input_schema": {"type": "object", "properties": {"query": {"type": "string"}}, "required": ["query"]}},
]


# === THE AGENT ===

class SREAgent:
    """
    ReAct agent for SRE incident investigation.
    
    Loop: THINK → ACT → OBSERVE → THINK → ACT → OBSERVE → ... → FINAL ANSWER
    """
    
    def __init__(self, max_iterations=10, max_cost_usd=0.50):
        self.max_iterations = max_iterations
        self.max_cost_usd = max_cost_usd
    
    def investigate(self, alert_description):
        """Autonomously investigate an incident."""
        
        start_time = time.time()
        tool_calls_log = []
        total_tokens = 0
        
        system = """You are an autonomous SRE agent investigating a production incident at Visa.

INVESTIGATION PROTOCOL:
1. check_service_health FIRST (get the overview)
2. list_pods if pods are unhealthy
3. get_pod_logs on the worst pod (highest restarts)
4. describe_pod for resource limits and termination reason
5. get_recent_deploys to correlate with changes
6. search_runbooks for the specific issue found

STOP EARLY if you have clear evidence. Don't over-investigate.
Never call the same tool with the same arguments twice.

When you have enough evidence, provide your FINAL ANALYSIS:
SEVERITY: P1/P2/P3/P4
ROOT CAUSE: [specific cause backed by evidence from tool calls]
EVIDENCE: [bullet points of key data found]
IMMEDIATE FIX: [exact kubectl commands]
LONG-TERM FIX: [code/config changes to prevent recurrence]
RUNBOOK: [relevant runbook reference]"""
        
        messages = [{"role": "user", "content": f"Investigate this incident:\n\n{alert_description}"}]
        
        print(f"\n{'🔍' * 30}")
        print(f"SRE AGENT — AUTONOMOUS INVESTIGATION")
        print(f"{'🔍' * 30}")
        print(f"\n📋 Alert: {alert_description[:100]}...\n")
        
        for iteration in range(self.max_iterations):
            response = client.messages.create(
                model="claude-sonnet-4-5-20250514",
                max_tokens=1500,
                temperature=0,
                system=system,
                tools=TOOL_DEFS,
                messages=messages
            )
            
            iter_tokens = response.usage.input_tokens + response.usage.output_tokens
            total_tokens += iter_tokens
            
            # Agent is done — has final answer
            if response.stop_reason == "end_turn":
                final_text = "".join(b.text for b in response.content if b.type == "text")
                duration = time.time() - start_time
                
                print(f"\n{'═' * 60}")
                print(f"📋 AGENT CONCLUSION (after {iteration+1} iterations)")
                print(f"{'═' * 60}\n")
                print(final_text)
                
                print(f"\n{'─' * 60}")
                print(f"📊 AGENT METRICS")
                print(f"{'─' * 60}")
                print(f"  Iterations:  {iteration+1}")
                print(f"  Tool calls:  {len(tool_calls_log)}")
                print(f"  Tools used:  {list(set(t['tool'] for t in tool_calls_log))}")
                print(f"  Tokens:      {total_tokens:,}")
                print(f"  Duration:    {duration:.1f}s")
                print(f"  Est. cost:   ${total_tokens * 9 / 1_000_000:.4f}")
                
                return {
                    "analysis": final_text,
                    "tool_calls": tool_calls_log,
                    "iterations": iteration + 1,
                    "tokens": total_tokens,
                    "duration_s": round(duration, 1)
                }
            
            # Agent wants to call tools
            if response.stop_reason == "tool_use":
                tool_results = []
                
                for block in response.content:
                    if block.type == "tool_use":
                        tool_name = block.name
                        tool_args = block.input
                        
                        print(f"  🔧 [{iteration+1}] {tool_name}({json.dumps(tool_args)[:60]})")
                        
                        func = TOOL_MAP.get(tool_name)
                        result = func(**tool_args) if func else {"error": f"Unknown: {tool_name}"}
                        
                        tool_calls_log.append({"tool": tool_name, "args": tool_args, "iteration": iteration+1})
                        
                        # Show abbreviated result
                        result_str = json.dumps(result)
                        print(f"       → {result_str[:80]}{'...' if len(result_str) > 80 else ''}")
                        
                        tool_results.append({
                            "type": "tool_result",
                            "tool_use_id": block.id,
                            "content": json.dumps(result)
                        })
                
                messages.append({"role": "assistant", "content": response.content})
                messages.append({"role": "user", "content": tool_results})
        
        return {"analysis": "Max iterations reached", "tool_calls": tool_calls_log}


# === TEST ===
if __name__ == "__main__":
    agent = SREAgent()
    
    result = agent.investigate(
        "PagerDuty Alert: ErrorRateHigh on payment-gateway. "
        "Error rate 4.7% (threshold 1%). "
        "Started approximately 20 minutes ago. "
        "Multiple pods may be crashing. "
        "Investigate and provide root cause analysis with fix."
    )
```

### Practice (10 min)

Run the agent with a different scenario: "Auth service latency P99 is 800ms (normal is 42ms). Started 5 minutes ago." See how the agent adapts its investigation path.

---

# Week 17: Multi-Agent SRE Systems

*Specialist agents that each handle one domain, coordinated by a manager.*

---

## Learn (10 min)

### Why Multiple Agents?

Your Week 16 agent works well for straightforward investigations. But for complex P1 incidents touching multiple services, a single agent:
- Gets overwhelmed by too much data
- Can't investigate multiple areas in parallel
- Tries to be expert in everything (shallow analysis)

Solution: **specialist agents** coordinated by a **manager**:

```
                    ┌──────────────┐
                    │  COORDINATOR  │
                    │  (manager)    │
                    └──────┬───────┘
              ┌────────────┼────────────┐
              ↓            ↓            ↓
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │ K8s      │ │ Log      │ │ Runbook  │
        │ Expert   │ │ Analyst  │ │ Advisor  │
        │          │ │          │ │          │
        │ Pods,    │ │ Errors,  │ │ Procedures│
        │ deploys, │ │ patterns,│ │ fixes,   │
        │ resources│ │ traces   │ │ escalation│
        └──────────┘ └──────────┘ └──────────┘
```

## Do (30 min)

### Exercise 17.1: Specialist Agents + Coordinator

Create `week17/multi_agent.py`:

```python
# week17/multi_agent.py — Coordinator + specialist agents for incident investigation

import os, json, time
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

# Reuse tools from Week 16
from week16.sre_agent import TOOL_MAP, TOOL_DEFS


class SpecialistAgent:
    """A specialist agent focused on one domain."""
    
    def __init__(self, name, system_prompt, tool_names):
        self.name = name
        self.system_prompt = system_prompt
        # Only give this agent the tools it needs
        self.tools = [t for t in TOOL_DEFS if t["name"] in tool_names]
    
    def investigate(self, task, max_iterations=5):
        messages = [{"role": "user", "content": task}]
        tool_calls = []
        
        for iteration in range(max_iterations):
            response = client.messages.create(
                model="claude-sonnet-4-5-20250514",
                max_tokens=1000,
                temperature=0,
                system=self.system_prompt,
                tools=self.tools,
                messages=messages
            )
            
            if response.stop_reason == "end_turn":
                return {"agent": self.name, "report": response.content[0].text,
                        "tool_calls": tool_calls, "iterations": iteration + 1}
            
            if response.stop_reason == "tool_use":
                tool_results = []
                for block in response.content:
                    if block.type == "tool_use":
                        func = TOOL_MAP.get(block.name)
                        result = func(**block.input) if func else {"error": "unknown"}
                        tool_calls.append(block.name)
                        tool_results.append({"type": "tool_result", "tool_use_id": block.id,
                                           "content": json.dumps(result)})
                messages.append({"role": "assistant", "content": response.content})
                messages.append({"role": "user", "content": tool_results})
        
        return {"agent": self.name, "report": "Max iterations", "tool_calls": tool_calls}


# === DEFINE SPECIALISTS ===

k8s_expert = SpecialistAgent(
    name="K8s Expert",
    system_prompt="""You are a Kubernetes expert. Investigate pod and deployment health ONLY.
Focus on: pod status, restarts, resources, events, deployments.
Produce a structured report with: unhealthy pods, resource issues, deployment changes, severity.""",
    tool_names=["check_service_health", "list_pods", "describe_pod", "get_recent_deploys"]
)

log_analyst = SpecialistAgent(
    name="Log Analyst",
    system_prompt="""You are a log analysis expert. Investigate application errors ONLY.
Focus on: error patterns, stack traces, error frequency, warning signals.
Produce a structured report with: top errors, root error, timeline, affected pods.""",
    tool_names=["get_pod_logs", "check_service_health"]
)

runbook_advisor = SpecialistAgent(
    name="Runbook Advisor",
    system_prompt="""You are an SRE knowledge base advisor. Find relevant runbooks ONLY.
Given a problem description, search for procedures and provide specific steps.
Produce a structured report with: relevant runbook, key steps, commands to run.""",
    tool_names=["search_runbooks"]
)


def coordinate_investigation(alert):
    """Coordinator: dispatch specialists, collect reports, synthesize."""
    
    start = time.time()
    
    print(f"\n{'🎯' * 30}")
    print("MULTI-AGENT COORDINATED INVESTIGATION")
    print(f"{'🎯' * 30}\n")
    print(f"📋 Alert: {alert}\n")
    
    # Dispatch all specialists
    reports = {}
    for agent in [k8s_expert, log_analyst, runbook_advisor]:
        print(f"  🚀 Dispatching {agent.name}...")
        result = agent.investigate(alert)
        reports[agent.name] = result
        print(f"  ✅ {agent.name} done ({result['iterations']} iterations, {len(result['tool_calls'])} tool calls)")
    
    # Synthesize
    print(f"\n  🧠 Coordinator synthesizing reports...\n")
    
    reports_text = "\n\n".join(
        f"--- {name} ---\n{r['report']}" for name, r in reports.items()
    )
    
    synthesis = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=1500,
        temperature=0,
        system="""You are a senior SRE synthesizing reports from specialist agents.
Cross-reference findings. Resolve contradictions. Provide:
SEVERITY: P1-P4
ROOT CAUSE: [with cross-referenced evidence from multiple agents]
EVIDENCE: [from K8s Expert + Log Analyst]
IMMEDIATE FIX: [from Runbook Advisor + your judgment]
LONG-TERM FIX: [prevention]
STAKEHOLDER UPDATE: [2-sentence summary for management]""",
        messages=[{"role": "user", "content": f"Alert: {alert}\n\nSpecialist reports:\n{reports_text}"}]
    )
    
    duration = time.time() - start
    total_tools = sum(len(r["tool_calls"]) for r in reports.values())
    
    print(f"{'═' * 60}")
    print("📋 UNIFIED INCIDENT ANALYSIS")
    print(f"{'═' * 60}\n")
    print(synthesis.content[0].text)
    
    print(f"\n{'─' * 60}")
    print(f"  Agents used:    {list(reports.keys())}")
    print(f"  Total tools:    {total_tools}")
    print(f"  Duration:       {duration:.1f}s")


# === TEST ===
if __name__ == "__main__":
    coordinate_investigation(
        "Payment gateway severely degraded. Error rate 4.7%. "
        "Multiple pods crashing. Started 20 minutes ago after a deployment."
    )
```

### Practice (10 min)

Add a 4th specialist: `DeploymentExpert` that focuses only on deployment history and rollback analysis. Integrate it into the coordinator.

---

# Week 18: Production AI Service

*Wrap your AI tools in a real service with monitoring, cost tracking, and reliability.*

---

## Learn (10 min)

### Why a Service?

Right now your AI tools are Python scripts you run manually. A production service:
- Runs 24/7 and accepts requests via HTTP
- Has monitoring (you'll see it in Grafana!)
- Tracks costs (prevents budget surprises)
- Has circuit breakers (handles AI API outages)
- Has health checks (K8s can manage it)

### FastAPI in 60 Seconds

FastAPI is a Python web framework — it lets you create HTTP endpoints:

```python
from fastapi import FastAPI
app = FastAPI()

@app.get("/health")
def health():
    return {"status": "healthy"}

@app.post("/ask")
def ask(question: str):
    # Call Claude, return answer
    return {"answer": "..."}

# Run: uvicorn app:app --port 8000
# Test: curl http://localhost:8000/health
```

## Do (30 min)

### Exercise 18.1: Production SRE AI Service

Create `week18/ai_service.py`:

```python
# week18/ai_service.py — Production AI service with monitoring

import os, json, time, uuid
from dotenv import load_dotenv
import anthropic
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from prometheus_client import Counter, Histogram, Gauge, generate_latest
from starlette.responses import Response

load_dotenv()
client = anthropic.Anthropic()

# === PROMETHEUS METRICS (visible in Grafana!) ===
REQUESTS = Counter('sre_ai_requests_total', 'Total requests', ['endpoint', 'status'])
LATENCY = Histogram('sre_ai_latency_seconds', 'Request latency', ['endpoint'],
    buckets=[0.1, 0.5, 1, 2, 5, 10, 30])
TOKENS = Counter('sre_ai_tokens_total', 'Tokens used', ['model', 'direction'])
COST = Counter('sre_ai_cost_usd_total', 'Cost in USD', ['model'])
ACTIVE = Gauge('sre_ai_active_requests', 'Active requests')

# === COST TRACKER ===
class CostTracker:
    PRICING = {
        "claude-sonnet-4-5-20250514": {"input": 3.0, "output": 15.0},
        "claude-haiku-4-5-20241022": {"input": 0.25, "output": 1.25},
    }
    
    def __init__(self, daily_limit=50.0):
        self.daily_spend = 0.0
        self.daily_limit = daily_limit
    
    def record(self, model, input_t, output_t):
        p = self.PRICING.get(model, {"input": 3.0, "output": 15.0})
        cost = (input_t * p["input"] + output_t * p["output"]) / 1_000_000
        self.daily_spend += cost
        TOKENS.labels(model=model, direction="input").inc(input_t)
        TOKENS.labels(model=model, direction="output").inc(output_t)
        COST.labels(model=model).inc(cost)
        return cost
    
    def check(self):
        return self.daily_spend < self.daily_limit

# === CIRCUIT BREAKER ===
class CircuitBreaker:
    def __init__(self, threshold=3, timeout=30):
        self.state = "CLOSED"
        self.failures = 0
        self.threshold = threshold
        self.timeout = timeout
        self.last_fail = 0
    
    def can_proceed(self):
        if self.state == "CLOSED": return True
        if self.state == "OPEN" and time.time() - self.last_fail > self.timeout:
            self.state = "HALF_OPEN"
            return True
        return self.state == "HALF_OPEN"
    
    def success(self):
        if self.state == "HALF_OPEN": self.state = "CLOSED"
        self.failures = 0
    
    def failure(self):
        self.failures += 1
        self.last_fail = time.time()
        if self.failures >= self.threshold: self.state = "OPEN"

costs = CostTracker()
breaker = CircuitBreaker()

# === FASTAPI APP ===
app = FastAPI(title="SRE AI Service", version="1.0.0")

class AskRequest(BaseModel):
    question: str
    model: str = "claude-sonnet-4-5-20250514"

@app.post("/ask")
async def ask(req: AskRequest):
    if not costs.check():
        REQUESTS.labels(endpoint="/ask", status="budget_exceeded").inc()
        raise HTTPException(429, "Daily budget exceeded")
    if not breaker.can_proceed():
        REQUESTS.labels(endpoint="/ask", status="circuit_open").inc()
        raise HTTPException(503, "AI service unavailable")
    
    ACTIVE.inc()
    start = time.time()
    rid = str(uuid.uuid4())[:8]
    
    try:
        response = client.messages.create(
            model=req.model, max_tokens=1000, temperature=0,
            system="You are an SRE assistant at Visa. Be specific and actionable.",
            messages=[{"role": "user", "content": req.question}]
        )
        breaker.success()
        cost = costs.record(req.model, response.usage.input_tokens, response.usage.output_tokens)
        REQUESTS.labels(endpoint="/ask", status="success").inc()
        LATENCY.labels(endpoint="/ask").observe(time.time() - start)
        
        return {"answer": response.content[0].text, "cost_usd": round(cost, 6),
                "tokens": response.usage.input_tokens + response.usage.output_tokens,
                "request_id": rid}
    except anthropic.APIError as e:
        breaker.failure()
        REQUESTS.labels(endpoint="/ask", status="error").inc()
        raise HTTPException(502, f"AI provider error: {e}")
    finally:
        ACTIVE.dec()

@app.get("/health/live")
async def liveness():
    return {"status": "alive"}

@app.get("/health/ready")
async def readiness():
    return {"ready": breaker.state != "OPEN" and costs.check(),
            "circuit_breaker": breaker.state,
            "daily_spend": round(costs.daily_spend, 4)}

@app.get("/metrics")
async def metrics():
    return Response(content=generate_latest(), media_type="text/plain")

@app.get("/cost")
async def cost_status():
    return {"daily_spend": round(costs.daily_spend, 4),
            "daily_limit": costs.daily_limit,
            "remaining": round(costs.daily_limit - costs.daily_spend, 4)}
```

**To run:**
```bash
pip install fastapi uvicorn prometheus-client
uvicorn week18.ai_service:app --port 8000

# Test:
curl http://localhost:8000/health/live
curl -X POST http://localhost:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "How do I fix OOMKilled pods?"}'
curl http://localhost:8000/metrics    # Prometheus scrapes this!
curl http://localhost:8000/cost       # Budget tracking
```

**Add to your Prometheus scrape config:**
```yaml
- job_name: 'sre-ai-service'
  static_configs:
    - targets: ['localhost:8000']
  metrics_path: '/metrics'
```

Now you can see your AI service metrics in **your own Grafana dashboards** alongside your other SRE metrics!

### Practice (10 min)

Add a `/triage` endpoint that accepts alert JSON and returns a classified severity + recommended action. Use Haiku for speed.

---

# Week 19: Capstone — Your Personal SRE AI Assistant

*Everything combined into one system: alert → investigate → diagnose → fix → communicate.*

---

## Learn (5 min)

This is the project you demo in interviews. It combines:
- **Prompt engineering** (Week 12) — structured output, system prompts
- **Tool use** (Week 13) — Claude calls your infrastructure functions
- **RAG** (Week 14) — searches your runbooks for relevant procedures
- **MCP** (Week 15) — standardized tool interface
- **Agents** (Week 16) — autonomous investigation
- **Multi-agent** (Week 17) — specialist coordination
- **Production service** (Week 18) — monitoring, cost tracking, reliability

## Do (45 min)

### Exercise 19.1: The Complete SRE AI Assistant

Create `week19/sre_assistant.py`:

```python
# week19/sre_assistant.py — CAPSTONE: Your Personal SRE AI Assistant
#
# Takes an alert → classifies → investigates → diagnoses → recommends fix → drafts comms
# All in ~20 seconds, ~$0.10 per incident

import os, json, time
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()


# === ALL TOOLS FROM PREVIOUS WEEKS ===
# (In production, these call real APIs. Here they're simulated.)

TOOLS_MAP = {
    "check_service_health": lambda service_name: {
        "payment-gateway": {"status": "degraded", "error_rate": 4.7, "p99_ms": 2100, "pods": "3/5", "last_deploy": "v2.3.1 (20 min ago)"},
        "auth-service": {"status": "healthy", "error_rate": 0.01, "p99_ms": 42, "pods": "4/4"},
        "fraud-detection": {"status": "healthy", "error_rate": 0.05, "p99_ms": 230, "pods": "6/6"},
    }.get(service_name, {"error": f"Unknown: {service_name}"}),
    
    "list_pods": lambda namespace: {"pods": [
        {"name": "payment-gw-abc12", "status": "Running", "restarts": 0},
        {"name": "payment-gw-def34", "status": "CrashLoopBackOff", "restarts": 47},
        {"name": "payment-gw-ghi56", "status": "CrashLoopBackOff", "restarts": 32},
        {"name": "payment-gw-jkl78", "status": "Running", "restarts": 0},
        {"name": "payment-gw-mno90", "status": "Running", "restarts": 0},
    ]} if namespace == "payments" else {"pods": []},
    
    "get_pod_logs": lambda pod_name: {"logs": [
        "WARN  Loading 2.1M transactions into memory", "WARN  Full GC — heap at 97%",
        "ERROR java.lang.OutOfMemoryError: Java heap space",
        "ERROR   at BatchReconciliation.loadAllTransactions:142"
    ]} if "def34" in pod_name else {"logs": ["INFO Health check passed"]},
    
    "describe_pod": lambda pod_name: {"status": "CrashLoopBackOff", "last_state": "OOMKilled (exit 137)",
        "resources": {"limits": {"memory": "512Mi"}}, "restarts": 47} if "def34" in pod_name else {"status": "Running"},
    
    "get_recent_deploys": lambda service_name: {"deploys": [
        {"version": "v2.3.1", "time": "today 14:00", "changes": "Added BatchReconciliation"},
    ]},
    
    "search_runbooks": lambda query: {"results": [{"title": "OOMKilled Recovery",
        "content": "1) kubectl top pods 2) Increase memory to 2Gi 3) Rollout restart 4) Refactor to streaming"}]}
    if any(w in query.lower() for w in ["oom", "memory"]) else {"results": []},
}

TOOL_DEFS = [
    {"name": n, "description": f"SRE tool: {n}", "input_schema": {"type": "object",
     "properties": {"service_name": {"type": "string"}} if "service" in n or "deploy" in n 
     else {"namespace": {"type": "string"}} if "list" in n
     else {"pod_name": {"type": "string"}} if "pod" in n
     else {"query": {"type": "string"}},
     "required": list({"service_name": {"type": "string"}} if "service" in n or "deploy" in n 
     else {"namespace": {"type": "string"}} if "list" in n
     else {"pod_name": {"type": "string"}} if "pod" in n
     else {"query": {"type": "string"}}).pop() and [] or [list({"service_name": {"type": "string"}} if "service" in n or "deploy" in n 
     else {"namespace": {"type": "string"}} if "list" in n
     else {"pod_name": {"type": "string"}} if "pod" in n
     else {"query": {"type": "string"}})[0]]
    }} for n in TOOLS_MAP
]

# Simpler tool definitions:
TOOL_DEFS = [
    {"name": "check_service_health", "description": "Check service health.", "input_schema": {"type": "object", "properties": {"service_name": {"type": "string"}}, "required": ["service_name"]}},
    {"name": "list_pods", "description": "List pods.", "input_schema": {"type": "object", "properties": {"namespace": {"type": "string"}}, "required": ["namespace"]}},
    {"name": "get_pod_logs", "description": "Get pod logs.", "input_schema": {"type": "object", "properties": {"pod_name": {"type": "string"}}, "required": ["pod_name"]}},
    {"name": "describe_pod", "description": "Describe pod details.", "input_schema": {"type": "object", "properties": {"pod_name": {"type": "string"}}, "required": ["pod_name"]}},
    {"name": "get_recent_deploys", "description": "Deployment history.", "input_schema": {"type": "object", "properties": {"service_name": {"type": "string"}}, "required": ["service_name"]}},
    {"name": "search_runbooks", "description": "Search runbooks.", "input_schema": {"type": "object", "properties": {"query": {"type": "string"}}, "required": ["query"]}},
]


def triage_alert(alert):
    """Complete triage pipeline: classify → investigate → synthesize → communicate."""
    
    start = time.time()
    
    print(f"\n{'🚨' * 30}")
    print(f"SRE AI ASSISTANT — INCIDENT TRIAGE")
    print(f"{'🚨' * 30}\n")
    
    # === STEP 1: Quick Classification (Haiku — fast & cheap) ===
    print("📊 Step 1: Classifying alert...")
    
    classify_resp = client.messages.create(
        model="claude-haiku-4-5-20241022", max_tokens=200, temperature=0,
        system='Classify. Return JSON only: {"severity":"P1-P4","category":"outage|degradation|warning","impact":"none|few|many|all"}',
        messages=[{"role": "user", "content": f"Alert: {alert['name']} on {alert['service']}. {alert['message']}"}]
    )
    
    try:
        t = classify_resp.content[0].text.strip()
        if t.startswith("```"): t = t.split("\n",1)[1].rsplit("```",1)[0]
        classification = json.loads(t)
    except:
        classification = {"severity": "P2", "category": "unknown", "impact": "unknown"}
    
    print(f"   {classification['severity']} — {classification['category']} — Impact: {classification['impact']}")
    
    # === STEP 2: Autonomous Investigation (Sonnet — smart) ===
    print(f"\n🔍 Step 2: Autonomous investigation...")
    
    messages = [{"role": "user", "content": f"Investigate: {alert['name']} on {alert['service']}. {alert['message']}"}]
    investigation = ""
    tool_count = 0
    
    for i in range(8):
        resp = client.messages.create(
            model="claude-sonnet-4-5-20250514", max_tokens=1500, temperature=0,
            system="You are an SRE agent. Use tools to investigate. When done, provide: ROOT CAUSE, EVIDENCE, FIX, PREVENTION.",
            tools=TOOL_DEFS, messages=messages
        )
        
        if resp.stop_reason == "end_turn":
            investigation = "".join(b.text for b in resp.content if b.type == "text")
            break
        
        if resp.stop_reason == "tool_use":
            results = []
            for b in resp.content:
                if b.type == "tool_use":
                    func = TOOLS_MAP.get(b.name, lambda **kw: {"error": "unknown"})
                    r = func(**b.input) if callable(func) else func
                    results.append({"type": "tool_result", "tool_use_id": b.id, "content": json.dumps(r)})
                    tool_count += 1
                    print(f"   🔧 {b.name}({json.dumps(b.input)[:50]})")
            messages.append({"role": "assistant", "content": resp.content})
            messages.append({"role": "user", "content": results})
    
    # === STEP 3: Generate Communications ===
    print(f"\n📢 Step 3: Generating communications...")
    
    comms = client.messages.create(
        model="claude-sonnet-4-5-20250514", max_tokens=800, temperature=0.1,
        system="Generate 3 comms from this analysis. Format: ---BRIEF--- (3AM phone) ---ENGINEERING--- (Slack) ---MANAGEMENT--- (email)",
        messages=[{"role": "user", "content": f"Alert: {alert['name']}. Investigation:\n{investigation}"}]
    )
    
    duration = time.time() - start
    
    # === DISPLAY ===
    print(f"\n\n{'═' * 60}")
    print(f"📋 TRIAGE COMPLETE — {classification['severity']}")
    print(f"{'═' * 60}\n")
    print(investigation)
    print(f"\n{'═' * 60}")
    print(f"📢 COMMUNICATIONS")
    print(f"{'═' * 60}\n")
    print(comms.content[0].text)
    print(f"\n{'═' * 60}")
    print(f"⏱️  Duration: {duration:.1f}s | Tools: {tool_count} | Severity: {classification['severity']}")
    print(f"{'═' * 60}")


# === RUN ===
if __name__ == "__main__":
    triage_alert({
        "name": "ErrorRateHigh",
        "service": "payment-gateway",
        "severity": "critical",
        "message": "Error rate 4.7% exceeds threshold 1%. 2 pods in CrashLoopBackOff. P99 latency 2100ms.",
        "namespace": "payments"
    })
```

### Practice (10 min)

Run the assistant and time it. Then write a 3-sentence summary of what it does — this becomes your interview elevator pitch.

---

*This is Part 5 of the guide. Upcoming:*
- *Weeks 20-25: OpenClaw & Autonomous Agents (setup, SRE skills, security)*
- *Weeks 26-28: Career & Interview Prep*

*Say "next" to continue with the OpenClaw phase.*
