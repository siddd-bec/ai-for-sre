# AI for SRE & Observability — Part 4

## Weeks 12–15: Building AI-Powered SRE Tools

*Now you combine Python + your tool knowledge + AI into real, usable tools.*

---

# Week 12: Prompt Engineering for SRE

*How to write prompts that give you reliable, structured, production-quality output every time.*

---

## Session 1: Prompt Engineering Foundations

### Learn (15 min)

#### Why Prompts Matter

You've been using Claude for a few weeks now. Sometimes the answer is perfect, sometimes it's vague or wrong. The difference is almost always the **prompt** — what you asked and how you asked it.

Think of it like talking to a new team member:

```
BAD: "Check the service."
→ Which service? Check what? How should they report back?

GOOD: "Check payment-gateway in the payments namespace. 
       Look at pod status, error rate, and recent deploys. 
       Report back with severity P1-P4 and recommended action."
→ Clear scope, clear method, clear output format.
```

Same principle applies to AI. A vague prompt gives vague results. A specific prompt gives specific results.

#### The CRISP Framework

Use this for every SRE prompt:

```
C — Context:     What's the environment? (Visa, Thanos, K8s, payment services)
R — Role:        Who should the AI be? (Senior SRE, PromQL expert, K8s specialist)
I — Instructions: What exactly should it do? (step by step)
S — Specifics:   Constraints, edge cases, what NOT to do
P — Product:     What format should the output be? (JSON, YAML, table, commands)
```

**Example — transforming a bad prompt into a CRISP prompt:**

```
BAD PROMPT:
  "Fix my pod"

CRISP PROMPT:
  Context: "I'm an SRE at Visa. We run payment-gateway on EKS (us-east-1).
            The service processes credit card transactions."
  
  Role: "You are a Kubernetes troubleshooting expert."
  
  Instructions: "Analyze this kubectl output and:
                 1. Identify what's wrong
                 2. Determine root cause
                 3. Provide the exact fix command"
  
  Specifics: "Always include -n payments flag.
              Never suggest deleting the deployment.
              If unsure, recommend checking logs first."
  
  Product: "Format as:
            DIAGNOSIS: [one line]
            ROOT CAUSE: [one line]
            FIX: [exact kubectl command]
            VERIFY: [command to confirm fix worked]"
```

#### System Prompts — Setting the Stage

The **system prompt** is the instruction set that shapes ALL of Claude's responses in a conversation. It's like onboarding your AI teammate:

```python
system = """You are a senior SRE at Visa on the VDA platform team.

ENVIRONMENT:
- EKS clusters: visa-prod-us-east-1, visa-prod-us-west-2
- Monitoring: Thanos (multi-cluster Prometheus), Grafana, Splunk, ClickHouse
- Stack: OTel + LGTM (Loki, Grafana, Tempo, Mimir)
- Services: payment-gateway, auth-service, fraud-detection, notification-service
- Namespaces: payments, auth, risk, comms, monitoring

RULES:
- Always include namespace (-n) in kubectl commands
- Prefer rollout restart over pod deletion
- Never suggest changes that could cause downtime without warning
- For PromQL, use 5m rate windows by default
- Estimate cost impact for any scaling recommendations
- If asked about production changes, include a rollback plan

OUTPUT FORMAT:
- Use bullet points for lists
- Include exact, copy-pasteable commands
- Mark severity as P1/P2/P3/P4
- End with "NEXT STEPS:" section
"""
```

This system prompt turns Claude from a generic assistant into YOUR SRE teammate who knows your environment.

#### Structured Output — Getting JSON Every Time

For building tools, you need Claude to return data in a predictable format, not free-form text:

```python
system = """Return ONLY valid JSON. No explanations, no markdown fences.

Schema:
{
  "severity": "P1|P2|P3|P4",
  "diagnosis": "one sentence",
  "root_cause": "one sentence",
  "fix_commands": ["command1", "command2"],
  "rollback_command": "command",
  "estimated_fix_time_minutes": number,
  "affected_services": ["service1"],
  "notify_teams": ["team1"]
}"""
```

### Do (30 min)

#### Exercise 12.1: Building a Reusable Prompt Library

Create `week12/prompt_library.py`:

```python
# week12/prompt_library.py — Reusable SRE prompt templates

import os, json
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()


# === PROMPT TEMPLATES ===
# Each template is a function that builds a complete prompt

PROMPTS = {}

def register_prompt(name, description):
    """Decorator to register a prompt template."""
    def decorator(func):
        PROMPTS[name] = {"description": description, "builder": func}
        return func
    return decorator


@register_prompt("classify_alert", "Classify an alert into P1-P4 with structured output")
def classify_alert(alert_name, service, message, value=None):
    return {
        "system": """You classify production alerts for Visa's payment infrastructure.
Return ONLY valid JSON:
{
  "severity": "P1|P2|P3|P4",
  "category": "outage|degradation|resource_pressure|configuration|security",
  "affected_users": "none|few|many|all",
  "immediate_action": "brief action to take",
  "confidence": 0.0-1.0
}

Severity guide:
  P1: Complete outage or data loss risk. Revenue impact.
  P2: Significant degradation. Many users affected.
  P3: Minor degradation. Limited impact.
  P4: Warning. No current user impact.""",
        "message": f"Classify: {alert_name} on {service}. Message: {message}. Value: {value}"
    }


@register_prompt("diagnose_pod", "Diagnose a pod issue from kubectl output")
def diagnose_pod(kubectl_output):
    return {
        "system": """You diagnose Kubernetes pod issues for Visa's payment services.
Return ONLY valid JSON:
{
  "diagnosis": "one sentence",
  "root_cause": "specific technical cause",
  "severity": "P1|P2|P3|P4",
  "fix": {
    "immediate": ["kubectl command 1", "kubectl command 2"],
    "verify": "kubectl command to verify fix",
    "rollback": "kubectl command to rollback if fix fails"
  },
  "prevention": "what to change to prevent recurrence",
  "promql_alert": "PromQL query to catch this earlier"
}""",
        "message": f"Diagnose this pod issue:\n\n{kubectl_output}"
    }


@register_prompt("generate_promql", "Generate a PromQL query from English description")
def generate_promql(description):
    return {
        "system": """You generate PromQL queries for Thanos at Visa.
Available metrics: http_requests_total, http_request_duration_seconds_bucket, 
kube_pod_status_phase, kube_pod_container_status_restarts_total,
container_memory_usage_bytes, container_cpu_usage_seconds_total, up.
Common labels: service, namespace, cluster, pod, status_code.

Return ONLY valid JSON:
{
  "query": "the PromQL query",
  "explanation": "what it does in plain English",
  "grafana_panel_type": "timeseries|stat|gauge|table",
  "alert_threshold": "suggested alert threshold or null"
}""",
        "message": f"Generate PromQL for: {description}"
    }


@register_prompt("write_postmortem", "Generate a blameless postmortem from incident data")
def write_postmortem(timeline, root_cause, impact_data):
    return {
        "system": """Write a blameless postmortem. NEVER blame individuals.
Use the 5 Whys technique. Action items must be SMART (Specific, Measurable,
Assignable, Realistic, Time-bound).

Format as markdown with sections:
# Postmortem: [Title]
## Summary
## Impact
## Timeline  
## Root Cause (5 Whys)
## What Went Well
## What Didn't Go Well
## Action Items
## Lessons Learned""",
        "message": f"Timeline:\n{timeline}\n\nRoot cause: {root_cause}\n\nImpact: {json.dumps(impact_data)}"
    }


@register_prompt("translate_query", "Translate between SPL, SQL, PromQL, and LogQL")
def translate_query(query, source_lang, target_lang):
    return {
        "system": f"""You translate observability queries between languages.
Source: {source_lang}
Target: {target_lang}

Return ONLY valid JSON:
{{
  "original": "the input query",
  "translated": "the translated query",
  "notes": "any differences or caveats",
  "equivalent_accuracy": "exact|approximate|partial"
}}""",
        "message": f"Translate this {source_lang} query to {target_lang}:\n\n{query}"
    }


# === EXECUTOR ===

def run_prompt(name, model="claude-sonnet-4-5-20250514", parse_json=True, **kwargs):
    """Run a registered prompt template and return the result."""
    if name not in PROMPTS:
        raise ValueError(f"Unknown prompt: {name}. Available: {list(PROMPTS.keys())}")
    
    prompt_data = PROMPTS[name]["builder"](**kwargs)
    
    response = client.messages.create(
        model=model,
        max_tokens=1500,
        temperature=0,
        system=prompt_data["system"],
        messages=[{"role": "user", "content": prompt_data["message"]}]
    )
    
    text = response.content[0].text
    tokens = response.usage.input_tokens + response.usage.output_tokens
    
    if parse_json:
        try:
            clean = text.strip()
            if clean.startswith("```"):
                clean = clean.split("\n", 1)[1].rsplit("```", 1)[0]
            result = json.loads(clean)
            return {"data": result, "tokens": tokens, "raw": text}
        except json.JSONDecodeError:
            return {"data": None, "tokens": tokens, "raw": text, "error": "JSON parse failed"}
    
    return {"data": text, "tokens": tokens}


# === TEST ALL PROMPTS ===

if __name__ == "__main__":
    print("=" * 70)
    print("SRE PROMPT LIBRARY — Testing All Templates")
    print("=" * 70)
    
    # List available prompts
    print(f"\n📚 Registered prompts ({len(PROMPTS)}):")
    for name, info in PROMPTS.items():
        print(f"  • {name}: {info['description']}")
    
    # Test 1: Classify alert
    print(f"\n\n{'─' * 70}")
    print("TEST 1: classify_alert")
    print(f"{'─' * 70}")
    result = run_prompt("classify_alert",
        alert_name="ErrorRateHigh",
        service="payment-gateway",
        message="Error rate 4.7% exceeds threshold 1%",
        value=4.7
    )
    print(json.dumps(result["data"], indent=2))
    print(f"[{result['tokens']} tokens]")
    
    # Test 2: Generate PromQL
    print(f"\n\n{'─' * 70}")
    print("TEST 2: generate_promql")
    print(f"{'─' * 70}")
    result = run_prompt("generate_promql",
        description="P99 latency for payment-gateway over the last hour, broken down by cluster"
    )
    print(json.dumps(result["data"], indent=2))
    print(f"[{result['tokens']} tokens]")
    
    # Test 3: Translate query
    print(f"\n\n{'─' * 70}")
    print("TEST 3: translate_query")
    print(f"{'─' * 70}")
    result = run_prompt("translate_query",
        query='index=app_logs sourcetype=payment_gateway level=ERROR | stats count by host | sort -count | head 20',
        source_lang="Splunk SPL",
        target_lang="ClickHouse SQL"
    )
    print(json.dumps(result["data"], indent=2))
    print(f"[{result['tokens']} tokens]")
    
    # Test 4: Fast classification with Haiku
    print(f"\n\n{'─' * 70}")
    print("TEST 4: classify_alert (Haiku — fast & cheap)")
    print(f"{'─' * 70}")
    result = run_prompt("classify_alert",
        model="claude-haiku-4-5-20241022",
        alert_name="CertExpiryWarning",
        service="auth-service",
        message="TLS certificate expires in 14 days",
        value=14
    )
    print(json.dumps(result["data"], indent=2))
    print(f"[{result['tokens']} tokens — much cheaper with Haiku!]")
```

#### Exercise 12.2: Prompt Guardrails — Handling Bad Output

Create `week12/guardrails.py`:

```python
# week12/guardrails.py — Retry logic and validation for AI output

import os, json, time
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()


def ask_with_guardrails(system, message, expected_fields=None, 
                         max_retries=3, model="claude-sonnet-4-5-20250514"):
    """
    Call Claude with retry logic and output validation.
    
    If the response isn't valid JSON or missing expected fields,
    retry with a correction prompt.
    """
    messages = [{"role": "user", "content": message}]
    
    for attempt in range(max_retries):
        try:
            response = client.messages.create(
                model=model,
                max_tokens=1000,
                temperature=0,
                system=system,
                messages=messages
            )
            
            text = response.content[0].text.strip()
            
            # Strip markdown fences
            if text.startswith("```"):
                text = text.split("\n", 1)[1].rsplit("```", 1)[0].strip()
            
            # Parse JSON
            data = json.loads(text)
            
            # Validate expected fields
            if expected_fields:
                missing = [f for f in expected_fields if f not in data]
                if missing:
                    # Ask Claude to fix it
                    messages.append({"role": "assistant", "content": response.content[0].text})
                    messages.append({"role": "user", "content": 
                        f"Your JSON is missing required fields: {missing}. "
                        f"Please return the complete JSON with ALL required fields: {expected_fields}"})
                    print(f"  ⚠️ Attempt {attempt+1}: Missing fields {missing}, retrying...")
                    continue
            
            print(f"  ✅ Attempt {attempt+1}: Valid response")
            return {"success": True, "data": data, "attempts": attempt + 1}
        
        except json.JSONDecodeError as e:
            # Ask Claude to fix the JSON
            messages.append({"role": "assistant", "content": response.content[0].text})
            messages.append({"role": "user", "content": 
                "Your response was not valid JSON. Please return ONLY valid JSON, "
                "no markdown fences, no explanation."})
            print(f"  ⚠️ Attempt {attempt+1}: Invalid JSON ({e}), retrying...")
        
        except anthropic.APIError as e:
            wait = 2 ** attempt  # Exponential backoff: 1s, 2s, 4s
            print(f"  ⚠️ Attempt {attempt+1}: API error ({e}), waiting {wait}s...")
            time.sleep(wait)
    
    return {"success": False, "data": None, "attempts": max_retries, "error": "Max retries exceeded"}


# === TEST ===
if __name__ == "__main__":
    print("=== Testing Guardrails ===\n")
    
    result = ask_with_guardrails(
        system="Return ONLY valid JSON with these fields: severity, diagnosis, fix_command, estimated_time_minutes",
        message="Pod payment-gw-def34 is CrashLoopBackOff with 47 restarts. Last state: OOMKilled, memory limit 512Mi.",
        expected_fields=["severity", "diagnosis", "fix_command", "estimated_time_minutes"]
    )
    
    if result["success"]:
        print(f"\nResult (after {result['attempts']} attempt(s)):")
        print(json.dumps(result["data"], indent=2))
    else:
        print(f"\nFailed after {result['attempts']} attempts: {result.get('error')}")
```

### Practice (10 min)

Add a new prompt template to the library: `generate_runbook` — takes a problem description and generates a step-by-step runbook with kubectl commands, PromQL queries to monitor, and escalation criteria.

---

# Week 13: Tool Use — Claude Calls YOUR Functions

*The foundation of AI agents: Claude decides which functions to call and when.*

---

## Learn (15 min)

### What is Tool Use?

Up until now, YOU ask Claude a question and Claude returns text. Tool use flips the script: Claude can call **your functions** to get real data and take actions.

```
WITHOUT TOOL USE:
  You: "What's the error rate for payment-gateway?"
  Claude: "I don't have access to your metrics. You'd need to check Grafana."
  → Useless. Claude is guessing.

WITH TOOL USE:
  You: "What's the error rate for payment-gateway?"
  Claude: [THINKS: I need real data. Let me call check_service_health()]
  Claude → calls check_service_health("payment-gateway")
  Your code → returns {"error_rate": 4.7, "status": "degraded", "pods": "3/5"}
  Claude: "Payment-gateway error rate is 4.7% and degraded. 2 of 5 pods are down.
           This is a P2 — I recommend checking pod logs for OOM errors."
  → Useful! Claude used real data.
```

### How Tool Use Works

```
1. You DEFINE tools (functions Claude can call)
2. You send a message + tool definitions to Claude
3. Claude DECIDES if it needs to call a tool
4. If yes: Claude returns a tool_use response (function name + arguments)
5. Your code EXECUTES the function and gets the result
6. You send the result back to Claude
7. Claude uses the result to form its final answer
8. Repeat steps 3-7 if Claude needs more tools (the AGENTIC LOOP)
```

```python
# Step 1: Define your tools
tools = [
    {
        "name": "check_service_health",
        "description": "Check health of a Visa payment service. Returns status, error rate, latency, pod count.",
        "input_schema": {
            "type": "object",
            "properties": {
                "service_name": {
                    "type": "string",
                    "description": "Service to check",
                    "enum": ["payment-gateway", "auth-service", "fraud-detection"]
                }
            },
            "required": ["service_name"]
        }
    }
]

# Step 2: Send message with tools
response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=1000,
    tools=tools,
    messages=[{"role": "user", "content": "How is payment-gateway doing?"}]
)

# Step 3: Claude responds with tool_use
# response.stop_reason == "tool_use"
# response.content includes: {"type": "tool_use", "name": "check_service_health", 
#                              "input": {"service_name": "payment-gateway"}}
```

### Do (30 min)

#### Exercise 13.1: SRE Tool-Use Agent

Create `week13/sre_tools.py`:

```python
# week13/sre_tools.py — Claude calls your SRE functions to investigate issues

import os, json
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()


# === YOUR SRE FUNCTIONS (simulated — replace with real APIs at work) ===

def check_service_health(service_name):
    """Check health of a service."""
    data = {
        "payment-gateway": {"status": "degraded", "error_rate": 4.7, "p99_ms": 2100, "pods": "3/5", "last_deploy": "v2.3.1 (20 min ago)"},
        "auth-service": {"status": "healthy", "error_rate": 0.01, "p99_ms": 42, "pods": "4/4", "last_deploy": "v1.8.0 (3 days ago)"},
        "fraud-detection": {"status": "healthy", "error_rate": 0.05, "p99_ms": 230, "pods": "6/6", "last_deploy": "v3.1.2 (1 day ago)"},
    }
    return data.get(service_name, {"error": f"Unknown service: {service_name}"})

def list_pods(namespace):
    """List pods in a namespace."""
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
    """Get recent logs from a pod."""
    if "def34" in pod_name or "ghi56" in pod_name:
        return {"logs": [
            "WARN  Loading 2.1M transactions into memory",
            "WARN  Full GC — heap at 97%",
            "ERROR java.lang.OutOfMemoryError: Java heap space",
            "ERROR   at BatchReconciliation.loadAllTransactions:142"
        ]}
    return {"logs": ["INFO Health check passed", "INFO Request processed"]}

def get_recent_deploys(service_name):
    """Get recent deployment history."""
    return {"deploys": [
        {"version": "v2.3.1", "time": "today 14:00", "changes": "Added BatchReconciliation"},
        {"version": "v2.3.0", "time": "yesterday", "changes": "Timeout fix"},
    ]}

def search_runbooks(query):
    """Search SRE runbooks."""
    if "oom" in query.lower() or "memory" in query.lower():
        return {"results": [{"title": "OOMKilled Recovery", "steps": [
            "1. kubectl top pods -n <ns> to verify memory usage",
            "2. kubectl edit deployment — increase resources.limits.memory",
            "3. kubectl rollout restart deployment/<name>",
            "4. Long-term: refactor to streaming/pagination"
        ]}]}
    return {"results": []}


# Map function names to actual functions
TOOL_FUNCTIONS = {
    "check_service_health": check_service_health,
    "list_pods": list_pods,
    "get_pod_logs": get_pod_logs,
    "get_recent_deploys": get_recent_deploys,
    "search_runbooks": search_runbooks,
}


# === TOOL DEFINITIONS (what Claude sees) ===

TOOLS = [
    {"name": "check_service_health",
     "description": "Check health of a Visa service: status, error rate, latency, pod count, last deploy.",
     "input_schema": {"type": "object", "properties": {
         "service_name": {"type": "string", "enum": ["payment-gateway", "auth-service", "fraud-detection"]}
     }, "required": ["service_name"]}},
    
    {"name": "list_pods",
     "description": "List all pods in a K8s namespace with status, restarts, memory.",
     "input_schema": {"type": "object", "properties": {
         "namespace": {"type": "string"}
     }, "required": ["namespace"]}},
    
    {"name": "get_pod_logs",
     "description": "Get recent logs from a specific pod. Use for crash investigation.",
     "input_schema": {"type": "object", "properties": {
         "pod_name": {"type": "string"}
     }, "required": ["pod_name"]}},
    
    {"name": "get_recent_deploys",
     "description": "Get deployment history for a service.",
     "input_schema": {"type": "object", "properties": {
         "service_name": {"type": "string"}
     }, "required": ["service_name"]}},
    
    {"name": "search_runbooks",
     "description": "Search SRE runbooks for troubleshooting procedures.",
     "input_schema": {"type": "object", "properties": {
         "query": {"type": "string"}
     }, "required": ["query"]}},
]


# === THE AGENTIC LOOP ===

def investigate(question, max_iterations=8):
    """
    Send a question to Claude with tools.
    Claude autonomously decides which tools to call and when to stop.
    """
    system = """You are an SRE investigating a production issue at Visa.
Use the available tools to gather data. Follow this investigation order:
1. Check service health first (get the overview)
2. List pods if there are pod issues
3. Get logs from unhealthy pods
4. Check recent deployments
5. Search runbooks for the specific issue found

After gathering enough data, provide your analysis:
SEVERITY: P1/P2/P3/P4
ROOT CAUSE: [specific cause with evidence]
IMMEDIATE FIX: [exact commands]
LONG-TERM FIX: [prevention]"""
    
    messages = [{"role": "user", "content": question}]
    all_tool_calls = []
    
    print(f"\n🔍 Investigating: {question}\n")
    
    for iteration in range(max_iterations):
        response = client.messages.create(
            model="claude-sonnet-4-5-20250514",
            max_tokens=1500,
            temperature=0,
            system=system,
            tools=TOOLS,
            messages=messages
        )
        
        # If Claude is done (no more tool calls)
        if response.stop_reason == "end_turn":
            final_text = "".join(b.text for b in response.content if b.type == "text")
            print(f"\n{'═' * 60}")
            print("📋 ANALYSIS:")
            print(f"{'═' * 60}\n")
            print(final_text)
            print(f"\n📊 Investigation used {len(all_tool_calls)} tool calls in {iteration+1} iterations")
            return final_text
        
        # Claude wants to call tools
        if response.stop_reason == "tool_use":
            tool_results = []
            
            for block in response.content:
                if block.type == "tool_use":
                    tool_name = block.name
                    tool_args = block.input
                    
                    print(f"  🔧 [{iteration+1}] Calling: {tool_name}({json.dumps(tool_args)})")
                    
                    # Execute the function
                    func = TOOL_FUNCTIONS.get(tool_name)
                    if func:
                        result = func(**tool_args)
                    else:
                        result = {"error": f"Unknown tool: {tool_name}"}
                    
                    all_tool_calls.append({"tool": tool_name, "args": tool_args})
                    
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": json.dumps(result)
                    })
            
            # Send results back to Claude
            messages.append({"role": "assistant", "content": response.content})
            messages.append({"role": "user", "content": tool_results})
    
    return "Max iterations reached"


# === TEST ===
if __name__ == "__main__":
    investigate("Payment gateway is showing high error rates. Error rate is 4.7% and climbing. Investigate and tell me what's wrong and how to fix it.")
```

### Practice (10 min)

Add a new tool `describe_pod(pod_name)` that returns detailed pod info (resource limits, last state, events). Run the investigation again and see if Claude uses the new tool.

---

# Week 14: RAG — AI That Searches Your Runbooks

*Give Claude access to your team's knowledge base so it answers from YOUR documents, not generic training data.*

---

## Learn (15 min)

### What is RAG?

RAG = **Retrieval-Augmented Generation**. Instead of Claude answering from its training data (generic), it first searches YOUR documents, then answers using what it found.

```
WITHOUT RAG:
  You: "How do we handle OOMKilled at Visa?"
  Claude: "Generally, you should increase memory limits..." (generic advice)

WITH RAG:
  You: "How do we handle OOMKilled at Visa?"
  RAG searches your runbooks → finds "VDA OOMKilled Recovery Procedure v3.2"
  Claude: "Per your runbook v3.2: 1) Check kubectl top pods 2) Increase limits 
           using our standard Terraform module 3) Page the platform team if the 
           service is payment-gateway..." (YOUR specific procedures)
```

### How RAG Works

```
Your runbooks/docs → CHUNK (split into pieces) → EMBED (convert to numbers) → STORE (vector DB)

At query time:
  Question → EMBED → SEARCH vector DB → TOP 3 matches → STUFF into prompt → Claude answers
```

**Embedding** = converting text into a list of numbers (a vector) that represents its meaning. Similar texts have similar numbers.

```
"OOMKilled pod recovery"  → [0.82, -0.15, 0.47, ...]
"Out of memory fix"       → [0.80, -0.14, 0.45, ...]  ← similar! (close numbers)
"Redis connection pool"   → [0.12, 0.67, -0.33, ...]  ← different (far numbers)
```

### Do (30 min)

#### Exercise 14.1: Build a Runbook RAG System

Create `week14/runbook_rag.py`:

```python
# week14/runbook_rag.py — RAG system over your SRE runbooks

import os, json
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

# === STEP 1: Your runbooks (in production, load from files/wiki/Confluence) ===
RUNBOOKS = {
    "oom-recovery": {
        "title": "OOMKilled Pod Recovery — VDA Platform",
        "content": """When a pod is OOMKilled (exit code 137), follow these steps:

1. VERIFY: kubectl top pods -n <namespace> to confirm memory usage
2. IDENTIFY THE CAUSE: kubectl logs <pod> --previous -n <namespace>
   Look for: OutOfMemoryError, large allocations, memory leak patterns
3. IMMEDIATE FIX: Increase memory limit
   kubectl set resources deployment/<name> -n <namespace> -c <container> --limits=memory=2Gi
   kubectl rollout restart deployment/<name> -n <namespace>
4. VERIFY FIX: kubectl get pods -n <namespace> — all should be Running
5. LONG-TERM: File a JIRA to refactor the code (pagination, streaming)
6. MONITORING: Add PromQL alert:
   container_memory_usage_bytes / container_memory_limit_bytes > 0.85
   
ESCALATION: If the service is payment-gateway or fraud-detection, 
page the platform team lead. These are revenue-critical."""
    },
    "crashloop-debug": {
        "title": "CrashLoopBackOff Debugging — VDA Platform",
        "content": """Pod stuck in CrashLoopBackOff means the container keeps crashing and K8s keeps restarting it.

COMMON CAUSES:
1. OOMKilled — check: kubectl describe pod <name> | grep -i oom
   Fix: See oom-recovery runbook
2. Application Error — check: kubectl logs <pod> --previous
   Fix: rollback deployment or fix config
3. Missing ConfigMap/Secret — check: kubectl describe pod | grep -i mount
   Fix: Verify configmap exists: kubectl get configmap -n <ns>
4. Image Pull Error — check: kubectl describe pod | grep -i image
   Fix: Verify image exists in ECR, check imagePullSecrets

STANDARD INVESTIGATION:
  kubectl describe pod <name> -n <ns>    ← Look at Events section
  kubectl logs <name> --previous -n <ns> ← Logs from the CRASHED instance
  kubectl get events -n <ns> --sort-by='.lastTimestamp'"""
    },
    "high-latency": {
        "title": "High Latency Investigation — VDA Platform",
        "content": """When P99 latency exceeds SLO:

1. SCOPE: Is it all endpoints or specific ones?
   PromQL: histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{service="<svc>"}[5m])) by (le, method, path))
   
2. RESOURCE CHECK: kubectl top pods -n <ns>
   High CPU → scale up or optimize code
   High memory → possible GC pressure
   
3. UPSTREAM DEPENDENCIES: Check latency of services we call
   payment-gateway → auth-service, fraud-detection, card-network
   If upstream is slow, our latency increases
   
4. RECENT CHANGES: kubectl rollout history deployment/<name>
   If latency started after a deploy → rollback
   
5. DATABASE: Check connection pool and query latency
   Splunk: index=app_logs sourcetype=payment_gateway "slow query" earliest=-1h
   
6. TRAFFIC SPIKE: Compare current QPS to baseline
   PromQL: sum(rate(http_requests_total{service="<svc>"}[5m]))
   If 2x normal → consider scaling"""
    },
    "redis-failure": {
        "title": "Redis Failure Recovery — VDA Platform",
        "content": """When Redis is down or degraded:

1. CHECK: redis-cli -h <host> ping
   If no response → Redis is down
   
2. MEMORY: redis-cli info memory
   If used_memory > maxmemory → eviction happening
   Fix: Increase maxmemory or change eviction policy
   
3. CONNECTIONS: redis-cli info clients
   If connected_clients near max → connection exhaustion
   Fix: Increase maxclients, check for connection leaks
   
4. REPLICATION: redis-cli info replication
   If replica lag > 10s → replication issues
   
5. FAILOVER: If primary is down
   redis-cli -h <replica> REPLICAOF NO ONE
   Update service endpoint to point to new primary
   
IMPACT ON PAYMENT-GATEWAY: Redis is used for session cache and rate limiting.
If Redis is down, payment-gateway falls back to database (slower, higher latency).
Monitor: error rate and latency should be your indicators."""
    },
    "deployment-rollback": {
        "title": "Deployment Rollback Procedure — VDA Platform",
        "content": """When a deployment causes issues:

1. CONFIRM: Is the issue correlated with the deploy?
   kubectl rollout history deployment/<name> -n <ns>
   Compare deploy time with when metrics degraded
   
2. ROLLBACK:
   kubectl rollout undo deployment/<name> -n <ns>
   This reverts to the PREVIOUS revision
   
   To rollback to a specific version:
   kubectl rollout undo deployment/<name> -n <ns> --to-revision=N
   
3. VERIFY:
   kubectl rollout status deployment/<name> -n <ns>
   Wait until: deployment successfully rolled out
   
4. MONITOR: Watch error rate and latency for 15 minutes
   PromQL: rate(http_requests_total{service="<svc>",status_code=~"5.."}[5m])
   
5. COMMUNICATE: Update #incidents Slack channel
   
NOTE: Rollback preserves the bad revision in history.
To deploy a fix later, create a new version (don't re-deploy the bad one)."""
    },
}


# === STEP 2: Simple keyword-based retrieval (Week 9 of GenAI bootcamp uses embeddings) ===
# For now, we use keyword matching. Your GenAI bootcamp covers ChromaDB + embeddings.

def search_runbooks(query, top_k=2):
    """Search runbooks by keyword relevance."""
    query_lower = query.lower()
    scores = []
    
    for key, runbook in RUNBOOKS.items():
        # Count keyword matches in title and content
        text = (runbook["title"] + " " + runbook["content"]).lower()
        
        # Score based on query word matches
        score = 0
        for word in query_lower.split():
            if len(word) > 2:  # Skip tiny words
                score += text.count(word)
        
        # Boost for key terms
        boost_terms = {"oom": 5, "crash": 5, "latency": 5, "redis": 5, "rollback": 5, 
                       "memory": 3, "restart": 3, "deploy": 3, "error": 2}
        for term, boost in boost_terms.items():
            if term in query_lower and term in text:
                score += boost
        
        scores.append((key, runbook, score))
    
    # Sort by score, return top_k
    scores.sort(key=lambda x: -x[2])
    return [(key, rb, sc) for key, rb, sc in scores[:top_k] if sc > 0]


def ask_with_rag(question):
    """Answer a question using RAG over runbooks."""
    
    # Step 1: Search runbooks
    results = search_runbooks(question)
    
    if not results:
        context = "No relevant runbooks found."
    else:
        context = "\n\n---\n\n".join([
            f"RUNBOOK: {rb['title']}\n{rb['content']}" for _, rb, _ in results
        ])
    
    # Step 2: Ask Claude with the runbook context
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=1000,
        temperature=0,
        system="""You are an SRE assistant at Visa. Answer questions using ONLY the provided runbook context.
If the runbooks don't cover the question, say so and give general guidance.
Always include specific commands from the runbooks.
Cite which runbook you're referencing.""",
        messages=[{
            "role": "user",
            "content": f"<runbooks>\n{context}\n</runbooks>\n\n<question>{question}</question>"
        }]
    )
    
    return {
        "answer": response.content[0].text,
        "runbooks_used": [rb["title"] for _, rb, _ in results],
        "tokens": response.usage.input_tokens + response.usage.output_tokens
    }


# === TEST ===
if __name__ == "__main__":
    questions = [
        "Pod payment-gw-def34 is OOMKilled. What do I do?",
        "Our P99 latency just spiked to 2 seconds. How do I investigate?",
        "Redis seems to be down. What's the impact on payment-gateway?",
        "We just deployed v2.3.1 and errors spiked. How do I rollback?",
        "How do I debug a pod stuck in CrashLoopBackOff?",
    ]
    
    for q in questions:
        print(f"\n{'=' * 70}")
        print(f"❓ {q}")
        print(f"{'=' * 70}\n")
        
        result = ask_with_rag(q)
        
        print(f"📚 Runbooks used: {result['runbooks_used']}")
        print(f"\n{result['answer']}")
        print(f"\n[{result['tokens']} tokens]")
```

### Practice (10 min)

Add two more runbooks (database connection issues, certificate expiry) and test that the search correctly finds them for relevant questions.

---

# Week 15: MCP — Give Claude Access to Your Infrastructure

*MCP (Model Context Protocol) standardizes how Claude connects to your tools — a universal adapter.*

---

## Learn (15 min)

### What is MCP?

In Week 13, you defined tools manually in Python. MCP is a **standard protocol** that lets any AI (Claude, GPT, etc.) connect to any tool server using the same interface.

```
WITHOUT MCP:
  Claude API → your custom tool code → each tool is different
  Every AI provider needs different integration code
  
WITH MCP:
  Claude → MCP Client → MCP Server (standard protocol) → Your tools
  Any AI can connect to any MCP server
  Build once, use everywhere
```

Think of MCP like USB: before USB, every device had its own connector. After USB, one standard connector works for everything.

```
MCP Architecture:
┌────────────┐     ┌────────────┐     ┌─────────────────────┐
│ HOST       │     │ CLIENT     │     │ SERVER              │
│ (Claude    │────►│ (Protocol  │────►│ (Your SRE tools)    │
│  Desktop   │     │  handler)  │     │                     │
│  or your   │     │            │     │ Tools:              │
│  Python    │     │            │     │  check_service_health│
│  app)      │     │            │     │  list_pods          │
│            │     │            │     │  search_runbooks    │
│            │     │            │     │                     │
│            │     │            │     │ Resources:          │
│            │     │            │     │  runbook://oom      │
│            │     │            │     │  runbook://latency  │
│            │     │            │     │                     │
│            │     │            │     │ Prompts:            │
│            │     │            │     │  investigate-service│
└────────────┘     └────────────┘     └─────────────────────┘
```

**MCP has three primitives:**
- **Tools:** Functions Claude can call (like Week 13, but standardized)
- **Resources:** Data Claude can read (like runbooks, configs, dashboards)
- **Prompts:** Pre-built prompt templates for common tasks

### Do (30 min)

#### Exercise 15.1: Build Your SRE MCP Server

Create `week15/sre_mcp_server.py`:

```python
# week15/sre_mcp_server.py — A custom MCP server exposing SRE tools
# 
# To use with Claude Desktop:
# 1. Add to Claude Desktop's config:
#    {"mcpServers": {"sre": {"command": "python", "args": ["path/to/sre_mcp_server.py"]}}}
# 2. Restart Claude Desktop
# 3. Claude can now use your SRE tools directly!
#
# For this exercise, we'll test it directly in Python.

import json


class SREMCPServer:
    """
    MCP Server that exposes SRE tools, runbook resources, and investigation prompts.
    
    In production, this would use the MCP Python SDK with stdio transport.
    Here we implement the logic directly so you understand what's happening.
    """
    
    def __init__(self):
        self.tools = self._define_tools()
        self.resources = self._define_resources()
        self.prompts = self._define_prompts()
    
    def _define_tools(self):
        """Define available tools."""
        return {
            "check_service_health": {
                "description": "Check health of a Visa payment service",
                "parameters": {"service_name": {"type": "string", "required": True}},
                "handler": self._check_service_health
            },
            "list_pods": {
                "description": "List pods in a Kubernetes namespace",
                "parameters": {"namespace": {"type": "string", "required": True}},
                "handler": self._list_pods
            },
            "get_pod_logs": {
                "description": "Get recent logs from a pod",
                "parameters": {"pod_name": {"type": "string", "required": True}},
                "handler": self._get_pod_logs
            },
            "search_runbooks": {
                "description": "Search SRE runbooks for procedures",
                "parameters": {"query": {"type": "string", "required": True}},
                "handler": self._search_runbooks
            },
            "run_promql": {
                "description": "Execute a PromQL query against Thanos",
                "parameters": {"query": {"type": "string", "required": True}},
                "handler": self._run_promql
            },
        }
    
    def _define_resources(self):
        """Define browsable resources (runbooks Claude can read)."""
        return {
            "runbook://oom-recovery": {
                "name": "OOMKilled Recovery Runbook",
                "description": "Steps for handling OOMKilled pods",
                "content": "1) kubectl top pods 2) Increase memory limits 3) Rollout restart 4) Verify 5) File JIRA for code fix"
            },
            "runbook://crashloop-debug": {
                "name": "CrashLoopBackOff Debug Runbook",
                "description": "Debug pods stuck in CrashLoopBackOff",
                "content": "Check: OOM? App error? Config? Image? Use: kubectl describe pod, kubectl logs --previous"
            },
            "runbook://high-latency": {
                "name": "High Latency Investigation Runbook",
                "description": "Investigate P99 latency spikes",
                "content": "1) Scope the issue 2) Check resources 3) Check upstreams 4) Check recent deploys 5) Check DB 6) Check traffic"
            },
        }
    
    def _define_prompts(self):
        """Define investigation prompt templates."""
        return {
            "investigate-service": {
                "description": "Full investigation of a degraded service",
                "template": """Investigate {service_name} in the {namespace} namespace.

Follow these steps in order:
1. check_service_health to get the overview
2. list_pods to find unhealthy pods
3. get_pod_logs on any crashing pods
4. search_runbooks for the specific error found
5. Provide: Severity, Root Cause, Fix, Prevention"""
            },
            "daily-health-report": {
                "description": "Generate a daily health report",
                "template": """Check health of ALL services: payment-gateway, auth-service, fraud-detection.
For each, report: status, error rate, latency, pod health.
Summarize: overall health, any concerns, recommended actions."""
            },
        }
    
    # === Tool handlers (simulated) ===
    
    def _check_service_health(self, service_name):
        data = {
            "payment-gateway": {"status": "degraded", "error_rate": 4.7, "p99_ms": 2100, "pods": "3/5"},
            "auth-service": {"status": "healthy", "error_rate": 0.01, "p99_ms": 42, "pods": "4/4"},
            "fraud-detection": {"status": "healthy", "error_rate": 0.05, "p99_ms": 230, "pods": "6/6"},
        }
        return data.get(service_name, {"error": f"Unknown: {service_name}"})
    
    def _list_pods(self, namespace):
        if namespace == "payments":
            return [
                {"name": "payment-gw-abc12", "status": "Running", "restarts": 0},
                {"name": "payment-gw-def34", "status": "CrashLoopBackOff", "restarts": 47},
                {"name": "payment-gw-ghi56", "status": "CrashLoopBackOff", "restarts": 32},
            ]
        return []
    
    def _get_pod_logs(self, pod_name):
        if "def34" in pod_name:
            return ["ERROR OutOfMemoryError: Java heap space", "at BatchReconciliation.loadAllTransactions:142"]
        return ["INFO Health check passed"]
    
    def _search_runbooks(self, query):
        q = query.lower()
        results = []
        for uri, resource in self.resources.items():
            if any(word in resource["content"].lower() for word in q.split() if len(word) > 3):
                results.append({"uri": uri, "title": resource["name"], "summary": resource["content"][:100]})
        return results or [{"message": "No matching runbooks found"}]
    
    def _run_promql(self, query):
        return {"status": "success", "note": f"Would execute: {query}", 
                "mock_result": [{"metric": {"service": "payment-gateway"}, "value": 4.7}]}
    
    # === MCP Protocol methods ===
    
    def handle_request(self, method, params=None):
        """Handle an MCP protocol request."""
        
        if method == "tools/list":
            return [{"name": n, "description": t["description"], 
                     "inputSchema": {"type": "object", "properties": {
                         k: {"type": v["type"]} for k, v in t["parameters"].items()
                     }}} for n, t in self.tools.items()]
        
        elif method == "tools/call":
            tool_name = params.get("name")
            args = params.get("arguments", {})
            tool = self.tools.get(tool_name)
            if tool:
                result = tool["handler"](**args)
                return {"content": [{"type": "text", "text": json.dumps(result, indent=2)}]}
            return {"error": f"Unknown tool: {tool_name}"}
        
        elif method == "resources/list":
            return [{"uri": uri, "name": r["name"], "description": r["description"]}
                    for uri, r in self.resources.items()]
        
        elif method == "resources/read":
            uri = params.get("uri")
            resource = self.resources.get(uri)
            if resource:
                return {"contents": [{"uri": uri, "text": resource["content"]}]}
            return {"error": f"Unknown resource: {uri}"}
        
        elif method == "prompts/list":
            return [{"name": n, "description": p["description"]} for n, p in self.prompts.items()]
        
        return {"error": f"Unknown method: {method}"}


# === TEST ===
if __name__ == "__main__":
    server = SREMCPServer()
    
    print("=" * 70)
    print("SRE MCP SERVER — Testing All Capabilities")
    print("=" * 70)
    
    # List tools
    print("\n📦 Available Tools:")
    tools = server.handle_request("tools/list")
    for t in tools:
        print(f"  🔧 {t['name']}: {t['description']}")
    
    # List resources
    print("\n📚 Available Resources:")
    resources = server.handle_request("resources/list")
    for r in resources:
        print(f"  📄 {r['uri']}: {r['name']}")
    
    # List prompts
    print("\n💬 Available Prompts:")
    prompts = server.handle_request("prompts/list")
    for p in prompts:
        print(f"  📝 {p['name']}: {p['description']}")
    
    # Call a tool
    print("\n\n--- Tool Call: check_service_health ---")
    result = server.handle_request("tools/call", {"name": "check_service_health", "arguments": {"service_name": "payment-gateway"}})
    print(result["content"][0]["text"])
    
    # Read a resource
    print("\n--- Resource Read: oom-recovery ---")
    result = server.handle_request("resources/read", {"uri": "runbook://oom-recovery"})
    print(result["contents"][0]["text"])
    
    # Search runbooks
    print("\n--- Tool Call: search_runbooks ---")
    result = server.handle_request("tools/call", {"name": "search_runbooks", "arguments": {"query": "OOM memory pod crash"}})
    print(result["content"][0]["text"])
    
    print(f"""
\n{'=' * 70}
WHAT YOU BUILT:
  ✅ MCP Server with 5 tools (health check, pods, logs, runbooks, PromQL)
  ✅ 3 browsable runbook resources
  ✅ 2 investigation prompt templates
  
TO CONNECT TO CLAUDE DESKTOP:
  Add to ~/.config/claude/claude_desktop_config.json:
  {{
    "mcpServers": {{
      "sre": {{
        "command": "python",
        "args": ["{os.path.abspath(__file__)}"]
      }}
    }}
  }}
  
  Then restart Claude Desktop and ask:
  "Check the health of payment-gateway"
  Claude will call YOUR tools and answer with real data!
{'=' * 70}
""")
```

### Practice (10 min)

Add a 6th tool to the MCP server: `get_recent_deploys(service_name)`. Test it through the handle_request interface. Then think about: what other tools from your daily work would be useful to expose via MCP?

---

*This is Part 4 of the guide. Upcoming:*
- *Weeks 16-19: Agents, Multi-Agent Systems, Production Service, Capstone*
- *Weeks 20-25: OpenClaw & Autonomous Agents*
- *Weeks 26-28: Career & Interview Prep*

*Say "next" to continue with Weeks 16-19.*
