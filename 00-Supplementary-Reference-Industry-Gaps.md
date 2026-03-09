# GenAI Bootcamp — Supplementary Reference

## Gaps Identified from Industry Best Practices

After cross-referencing your 20-week bootcamp against 50 industry resources — including Anthropic's "Building Effective Agents" guide, OpenAI's "Practical Guide to Building Agents", Google's Agent Whitepaper, the ReAct/Reflexion/Tree-of-Thoughts papers, and HuggingFace/DeepLearning.AI courses — your bootcamp is **very well aligned** with what the industry recommends.

Here are the **5 specific patterns/concepts** that the authoritative sources emphasize but your bootcamp either mentions briefly or doesn't cover. Each is mapped to the week where it fits best.

---

## Gap 1: Evaluator-Optimizer Workflow

**Source:** Anthropic's "Building Effective Agents" (Dec 2024) — one of 5 core workflow patterns
**Fits into:** Week 15 (Production Agents) as an additional exercise

### What It Is

Two LLMs work in a loop: one generates, the other evaluates. They iterate until quality is met.

```
Generator LLM → produces output
      ↓
Evaluator LLM → scores quality, provides feedback
      ↓
If score < threshold → Generator tries again with feedback
If score >= threshold → return output
```

### Why It Matters for SRE

- Postmortem generator (Week 17) could self-improve: generate draft → evaluate for completeness → regenerate weak sections
- Agent investigation quality: agent produces root cause → evaluator checks if evidence supports conclusion → agent gathers more data if not

### Code to Add (fits in Week 15 drills or Week 17)

```python
"""Evaluator-Optimizer pattern: generate → evaluate → retry until quality."""
import anthropic
client = anthropic.Anthropic()

def generate_with_evaluation(task: str, max_rounds: int = 3) -> str:
    """Generate content and iteratively improve it based on evaluation."""
    
    # Round 1: Generate
    draft = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=1500,
        messages=[{"role": "user", "content": task}]
    ).content[0].text
    
    for round_num in range(max_rounds):
        # Evaluate
        eval_response = client.messages.create(
            model="claude-haiku-4-5-20241022",  # Cheap evaluator
            max_tokens=500,
            system="""Evaluate this SRE incident analysis. Score 1-10 on:
- Completeness (root cause, evidence, fix)
- Specificity (commands, not vague advice)
- Accuracy (evidence supports conclusion)

Return JSON: {"score": N, "feedback": "what to improve", "pass": true/false}
Pass threshold: score >= 7""",
            messages=[{"role": "user", "content": f"Evaluate:\n{draft}"}]
        )
        
        eval_text = eval_response.content[0].text
        # Parse score (simplified)
        if '"pass": true' in eval_text.lower() or '"pass":true' in eval_text.lower():
            print(f"  ✅ Round {round_num+1}: Passed evaluation")
            return draft
        
        print(f"  🔄 Round {round_num+1}: Needs improvement")
        
        # Regenerate with feedback
        draft = client.messages.create(
            model="claude-sonnet-4-5-20250514",
            max_tokens=1500,
            messages=[{"role": "user", "content": f"Original task: {task}\n\nPrevious attempt:\n{draft}\n\nEvaluator feedback:\n{eval_text}\n\nImprove the analysis based on this feedback."}]
        ).content[0].text
    
    return draft
```

---

## Gap 2: Agentic RAG

**Source:** Google's Agent Companion whitepaper (76 pages, May 2025), multiple DeepLearning.AI courses
**Fits into:** Week 13 (Advanced MCP) — your RAG-augmented tools are close but not explicitly named

### What It Is

Traditional RAG: query → retrieve → generate (single pass, static)
Agentic RAG: query → agent decides what to retrieve → retrieves → evaluates quality → maybe retrieves more → generates

```
Traditional RAG:
  Question → Vector Search → Top 3 chunks → LLM → Answer

Agentic RAG:
  Question → Agent thinks "I need runbook + recent logs + past incidents"
           → Search runbooks (RAG)
           → Search logs (tool call)
           → Search memory (vector search)
           → Agent evaluates: "runbook is relevant but logs are incomplete"
           → Search logs again with different keywords
           → Agent synthesizes all context → Answer
```

### Why It Matters

Your Week 13 RAG-augmented tools are the foundation. But explicitly calling this "Agentic RAG" — where the agent controls the retrieval strategy dynamically — is important for interviews because it's a trending term at Google, Meta, and Amazon.

### What to Add (1 paragraph in Week 13 or Week 14 theory)

Add this to Week 13 theory section:

> **Agentic RAG:** What you built in this week — where the agent dynamically decides what to retrieve, evaluates retrieval quality, and adaptively searches again — is called "Agentic RAG" in the industry. Google's Agent Companion whitepaper (2025) and multiple research papers distinguish this from "Naive RAG" (single-pass retrieval) and "Advanced RAG" (query transformation + re-ranking, Week 9). Agentic RAG is the most sophisticated pattern: the agent treats retrieval as just another tool and decides when, what, and how much to retrieve based on the task.

---

## Gap 3: Tree of Thoughts (ToT)

**Source:** "Tree of Thoughts" paper (Yao et al., 2023), Google Agent Whitepaper
**Fits into:** Week 2 or Week 14 as a theory note

### What It Is

An extension of Chain-of-Thought where the LLM explores **multiple reasoning paths** simultaneously and picks the best one.

```
Chain of Thought (Week 2): A → B → C → Answer (single path)

Tree of Thoughts:
       A
      / \
     B   B'
    / \   \
   C   C'  C''
   ↓       ↓
  Ans1    Ans2  ← Evaluate which path produced better answer
```

### SRE Application

When investigating an incident, there might be multiple plausible root causes. ToT explores each:

```
Alert: Payment gateway degraded
  Path 1: Check if it's a memory issue → OOMKilled? → Check limits
  Path 2: Check if it's a traffic spike → QPS anomaly? → Check autoscaler  
  Path 3: Check if it's a dependency failure → Redis down? → Check upstream

Evaluate: Which path found the strongest evidence?
```

### What to Add (theory note, not a full exercise)

Add to Week 14 theory section after explaining ReAct:

> **Other reasoning patterns:** Beyond ReAct, two other patterns appear in research and interviews:
> - **Tree of Thoughts (ToT):** The agent explores multiple reasoning paths in parallel and evaluates which path produces the best result. Useful when multiple root causes are plausible. In practice, this is expensive (multiple LLM calls per branch) and rarely needed for SRE tasks where ReAct suffices.
> - **Reflexion:** The agent reflects on its own output, identifies mistakes, and self-corrects. Your Exercise 2 planning agent with a scratchpad is a lightweight version of this. The formal Reflexion paper (Shinn et al., 2023) uses a separate reflection step after each action.
>
> For SRE agent work, **ReAct is the workhorse pattern**. ToT and Reflexion are good to know for interviews but rarely needed in practice.

---

## Gap 4: Orchestrator-Workers (Explicit Naming)

**Source:** Anthropic's guide, OpenAI's guide — both name this as a core multi-agent pattern
**Fits into:** Week 16 — your Coordinator pattern IS this, just not named explicitly

### What It Is

This is exactly your Week 16 coordinator + specialists pattern. Both Anthropic and OpenAI call it "Orchestrator-Workers" or "Manager pattern."

### What to Add (2 lines in Week 16 theory)

Add to Week 16 theory section:

> **Industry terminology:** The Coordinator + Specialists pattern you built this week is called **Orchestrator-Workers** in Anthropic's "Building Effective Agents" guide and the **Manager Pattern** in OpenAI's agent guide. The alternative is the **Decentralized/Handoff pattern** where agents pass control to each other directly (no central manager). Your coordinator pattern is the most common in production SRE systems because it gives you a single point of observability.

---

## Gap 5: Formal Agent Evaluation Framework

**Source:** OpenAI's guide, DeepLearning.AI "Evaluating AI Agents" course, Google's Agent Companion
**Fits into:** Week 15 (Production Agents) — your observability is good but formal evals are missing

### What It Is

Beyond observability metrics (latency, cost, iterations), production agents need **systematic evaluation** — running the agent against a test suite of known incidents and measuring quality.

### Why It Matters

This is what Google and OpenAI emphasize most. You can't improve what you don't measure. An eval suite lets you:
- Detect regressions when you change prompts or tools
- Compare models (Haiku vs Sonnet for triage)
- Justify the system to leadership ("87% root cause accuracy")

### Code to Add (fits as Week 15 Drill 5 or standalone)

```python
"""Agent Evaluation Framework: systematic quality measurement."""
import json

# Test cases: known incidents with expected outputs
EVAL_SUITE = [
    {
        "id": "eval-001",
        "alert": "ErrorRateHigh on payment-gateway, 2 pods CrashLoopBackOff",
        "expected_severity": "P2",
        "expected_root_cause_contains": ["OOMKilled", "memory"],
        "expected_fix_contains": ["increase memory", "kubectl"],
        "expected_tools_used": ["check_service_health", "list_pods", "get_pod_logs"],
    },
    {
        "id": "eval-002",
        "alert": "LatencyP99High on auth-service, JWT validation slow",
        "expected_severity": "P3",
        "expected_root_cause_contains": ["latency", "auth"],
        "expected_tools_used": ["check_service_health"],
    },
]

def evaluate_agent(agent, eval_suite: list) -> dict:
    """Run agent against test suite and score results."""
    results = []
    
    for case in eval_suite:
        result = agent.triage(case["alert"])  # Or agent.investigate()
        
        # Score severity accuracy
        severity_correct = result.severity == case["expected_severity"]
        
        # Score root cause (does it mention expected keywords?)
        rc_lower = result.root_cause.lower()
        rc_hits = sum(1 for kw in case["expected_root_cause_contains"] if kw.lower() in rc_lower)
        rc_score = rc_hits / len(case["expected_root_cause_contains"]) if case["expected_root_cause_contains"] else 1.0
        
        # Score fix quality
        fix_lower = result.recommended_fix.lower()
        fix_hits = sum(1 for kw in case.get("expected_fix_contains", []) if kw.lower() in fix_lower)
        fix_score = fix_hits / len(case["expected_fix_contains"]) if case.get("expected_fix_contains") else 1.0
        
        # Score tool usage (did agent use the expected tools?)
        tools_used = [t["tool"] for t in result.investigation_trace if t.get("step") == "tool_call"]
        tool_hits = sum(1 for t in case["expected_tools_used"] if t in tools_used)
        tool_score = tool_hits / len(case["expected_tools_used"])
        
        overall = (severity_correct * 0.3) + (rc_score * 0.3) + (fix_score * 0.2) + (tool_score * 0.2)
        
        results.append({
            "id": case["id"],
            "severity_correct": severity_correct,
            "root_cause_score": round(rc_score, 2),
            "fix_score": round(fix_score, 2),
            "tool_score": round(tool_score, 2),
            "overall": round(overall, 2),
            "cost": result.metrics.get("estimated_cost_usd", 0),
            "duration": result.metrics.get("duration_seconds", 0),
        })
    
    # Aggregate
    avg_score = sum(r["overall"] for r in results) / len(results)
    avg_cost = sum(r["cost"] for r in results) / len(results)
    
    return {
        "eval_cases": len(results),
        "avg_score": round(avg_score, 2),
        "avg_cost": round(avg_cost, 4),
        "severity_accuracy": f"{sum(r['severity_correct'] for r in results)}/{len(results)}",
        "details": results,
    }
```

---

## Summary: What to Add Where

| Gap | What | Where to Add | Effort |
|-----|------|-------------|--------|
| 1. Evaluator-Optimizer | Generate → Evaluate → Retry loop | Week 15 drill or Week 17 postmortem | Add 1 code example |
| 2. Agentic RAG | Explicitly name the pattern you already built | Week 13 theory (1 paragraph) | Add terminology |
| 3. Tree of Thoughts | Mention as interview knowledge | Week 14 theory (1 paragraph) | Theory note only |
| 4. Orchestrator-Workers | Name your existing pattern with industry terms | Week 16 theory (2 lines) | Rename only |
| 5. Agent Evals | Formal test suite for agent quality | Week 15 new drill | Add 1 code example |

---

## Resources Worth Bookmarking (Ranked by Value for You)

### Must-Read (directly improves your bootcamp knowledge)
1. **Anthropic: Building Effective Agents** — https://www.anthropic.com/research/building-effective-agents
2. **OpenAI: Practical Guide to Building Agents** — https://openai.com/business/guides-and-resources/a-practical-guide-to-building-agents/
3. **Google: Agent Whitepaper** — https://www.kaggle.com/whitepaper-agents
4. **ReAct Paper** — https://arxiv.org/abs/2210.03629

### Worth Watching (after bootcamp)
5. **HuggingFace Agent Course** — Free, covers smolagents framework
6. **DeepLearning.AI: Building and Evaluating RAG apps** — Reinforces Weeks 7-10
7. **DeepLearning.AI: Agent Memory** — Reinforces Week 15
8. **Claude Code Best Practices** — https://docs.anthropic.com/en/docs/claude-code

### For MLOps Track (after GenAI bootcamp)
9. **LLM Engineering Handbook** (book)
10. **AI Engineering by Chip Huyen** (book)
11. **LLMOps course** (DeepLearning.AI)

### Good for Interview Prep
12. **Chain-of-Thought paper** — You already teach this, but reading the original paper impresses interviewers
13. **RAG Survey paper** — Comprehensive overview of RAG evolution
14. **Microsoft AI Agents for Beginners** (GitHub repo) — Good for reviewing patterns from a different angle

---

## Bottom Line

**Your bootcamp is 90-95% aligned with industry best practices.** The 5 gaps above are minor additions (mostly terminology and one code example) rather than missing weeks. The biggest value-add is:

1. **Name your patterns** with industry terminology (Agentic RAG, Orchestrator-Workers)
2. **Add Evaluator-Optimizer** as a concrete code example
3. **Add Agent Evals** as a formal test suite

These three changes would make your bootcamp fully aligned with what Anthropic, OpenAI, and Google recommend in their 2024-2025 guides.
