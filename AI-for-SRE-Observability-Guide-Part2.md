# AI for SRE & Observability — Part 2

## Weeks 6–8: Prometheus+Grafana, Splunk+ClickHouse, OTel+LGTM

*Each week follows the same pattern: Learn the Tool → Then Learn AI for the Tool*

---

# Week 6: Prometheus, Grafana & AI

*This is a 2-session week. Session 1: Learn Prometheus & Grafana from scratch. Session 2: AI integration.*

---

## Session 1: Prometheus & Grafana from Scratch

### Learn (15 min)

#### What Problem Does Monitoring Solve?

Your services run 24/7. You need to know:
- Is the service up or down?
- How fast is it responding?
- How many errors is it producing?
- Is it running out of memory or CPU?

Without monitoring, you only find out something is broken when a customer calls. With monitoring, you find out in seconds.

#### What is Prometheus?

Prometheus is a **metrics database**. It stores numbers over time.

```
At 14:00:00 → payment-gateway had 1,234 total requests
At 14:00:15 → payment-gateway had 1,289 total requests
At 14:00:30 → payment-gateway had 1,347 total requests
```

These numbers are called **time series** — a value that changes over time.

Prometheus works by **pulling** (scraping) metrics from your services every 15 seconds:

```
Prometheus                        Your Service
   │                                  │
   │──── GET /metrics ───────────────►│
   │                                  │
   │◄─── Here are my current numbers ─│
   │     http_requests_total = 1234   │
   │     http_errors_total = 58       │
   │     memory_usage_bytes = 384Mi   │
   │                                  │
   │ (stores these with a timestamp)  │
   │                                  │
   │──── GET /metrics (15s later) ───►│
   │◄─── http_requests_total = 1289   │
   ...
```

#### What is Thanos?

At Visa, you don't have one Prometheus — you have many, one per cluster. Thanos sits on top and lets you query ALL of them as if they were one:

```
┌─────────────────────────────────────────────────┐
│                    THANOS                         │
│         (unified query across all clusters)       │
└──────────┬──────────┬──────────┬────────────────┘
           │          │          │
    ┌──────┴───┐ ┌────┴─────┐ ┌─┴──────────┐
    │Prometheus│ │Prometheus│ │Prometheus   │
    │us-east-1 │ │us-west-2 │ │eu-west-1   │
    └──────────┘ └──────────┘ └────────────┘
```

When you query Thanos, it fetches data from all Prometheus instances, deduplicates, and returns a unified result.

#### What is a Metric?

A metric is a named number with labels:

```
http_requests_total{service="payment-gateway", status_code="200", method="POST"} = 1234
│                   │                          │                   │               │
│                   └── labels (dimensions)    │                   │               │
│                       that describe WHO       │                   │               │
└── metric name                                 └── more labels     └── the value
```

**Metric types:**

| Type | What It Is | Example |
|------|-----------|---------|
| **Counter** | Only goes up (total count) | `http_requests_total` = 1234 requests since start |
| **Gauge** | Goes up and down (current value) | `memory_usage_bytes` = 384000000 bytes right now |
| **Histogram** | Distribution of values | `http_request_duration_seconds` = how long requests took |

**Key insight:** Counters always go up. To get "requests per second," you use `rate()` which calculates the speed of increase.

#### What is PromQL?

PromQL (Prometheus Query Language) is how you ask questions about your metrics. Think of it like SQL for time series.

```
English: "How many requests per second is payment-gateway getting?"
PromQL:  rate(http_requests_total{service="payment-gateway"}[5m])

English: "What percentage of requests are errors?"
PromQL:  sum(rate(http_requests_total{status_code=~"5.."}[5m])) 
         / sum(rate(http_requests_total[5m])) * 100

English: "What's the 99th percentile response time?"
PromQL:  histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```

**PromQL building blocks:**

```
1. Select a metric:
   http_requests_total

2. Filter with labels:
   http_requests_total{service="payment-gateway"}

3. Apply a function:
   rate(http_requests_total{service="payment-gateway"}[5m])
   │                                                  │
   │ rate() = calculate per-second increase            │
   └── [5m] = look at the last 5 minutes of data ─────┘

4. Aggregate:
   sum(rate(http_requests_total{service="payment-gateway"}[5m])) by (status_code)
   │                                                              │
   │ sum() = add up                                               │
   └── by (status_code) = group the results by status_code ───────┘
```

#### What is Grafana?

Grafana is a **visualization tool**. It takes PromQL queries and draws graphs, tables, gauges, and dashboards.

```
You write PromQL → Grafana sends it to Thanos → Thanos returns data → Grafana draws a graph
```

Grafana has:
- **Panels** — a single graph, gauge, or table
- **Dashboards** — a collection of panels arranged on a page
- **Data sources** — connections to where data lives (Thanos, ClickHouse, Splunk, etc.)
- **Alerts** — rules that fire when metrics cross thresholds
- **Variables** — dropdowns that let you switch between services/namespaces

#### The Grafana UI

When you open Grafana (usually at `https://grafana.your-company.com`):

```
┌──────────────────────────────────────────────────────┐
│ 🏠 Home  │ Dashboards  │ Explore  │ Alerting  │ ⚙️  │  ← Top navigation
├──────────────────────────────────────────────────────┤
│                                                      │
│  ┌────────────────────┐  ┌────────────────────────┐ │
│  │ Panel: Error Rate  │  │ Panel: Latency P99     │ │
│  │ PromQL query here  │  │ PromQL query here      │ │
│  │ 📈 [graph]         │  │ 📈 [graph]             │ │
│  └────────────────────┘  └────────────────────────┘ │
│                                                      │
│  ┌────────────────────┐  ┌────────────────────────┐ │
│  │ Panel: Pod Count   │  │ Panel: Memory Usage    │ │
│  │ 📊 [gauge]         │  │ 📈 [graph]             │ │
│  └────────────────────┘  └────────────────────────┘ │
│                                                      │
└──────────────────────────────────────────────────────┘
```

**Explore mode** is where you test PromQL queries interactively — type a query, see results immediately.

### Do: Hands-On with PromQL (15 min)

Since you may not have a Prometheus running locally, we'll simulate it in Python AND show what you'd type in Grafana Explore.

Create `week6/promql_practice.py`:

```python
# week6/promql_practice.py — PromQL concepts demonstrated in Python
# This teaches the LOGIC of PromQL so you understand what each query does

import time

# === SIMULATED METRICS (like what Prometheus stores) ===
# Each entry: (timestamp, value)

# Counter: http_requests_total — only goes UP
requests_over_time = [
    (0,  1000),   # at t=0, total requests = 1000
    (15, 1015),   # at t=15s, total = 1015 (15 new requests in 15 seconds)
    (30, 1032),   # 17 new
    (45, 1050),   # 18 new
    (60, 1068),   # 18 new
]

# === CONCEPT 1: rate() ===
# rate() calculates "how fast is the counter increasing?"
# Formula: (last_value - first_value) / time_range_seconds

print("=== CONCEPT 1: rate() ===")
print("http_requests_total over 60 seconds:")
for ts, val in requests_over_time:
    print(f"  t={ts:>3}s: {val}")

first = requests_over_time[0][1]
last = requests_over_time[-1][1]
time_range = requests_over_time[-1][0] - requests_over_time[0][0]
rate_value = (last - first) / time_range

print(f"\nrate(http_requests_total[60s]) = ({last} - {first}) / {time_range}")
print(f"  = {rate_value:.2f} requests/second")
print(f"  = {rate_value * 60:.0f} requests/minute")

# What you'd type in Grafana Explore:
print(f'\n📋 Grafana query: rate(http_requests_total{{service="payment-gateway"}}[5m])')


# === CONCEPT 2: Labels and filtering ===
print("\n\n=== CONCEPT 2: Labels ===")

metrics = [
    {"name": "http_requests_total", "service": "payment-gateway", "status": "200", "value": 50000},
    {"name": "http_requests_total", "service": "payment-gateway", "status": "500", "value": 2350},
    {"name": "http_requests_total", "service": "auth-service", "status": "200", "value": 120000},
    {"name": "http_requests_total", "service": "auth-service", "status": "500", "value": 12},
]

print("All http_requests_total metrics:")
for m in metrics:
    print(f'  {{service="{m["service"]}", status="{m["status"]}"}} = {m["value"]}')

# Filter: only payment-gateway
print(f'\nFiltered: {{service="payment-gateway"}}')
filtered = [m for m in metrics if m["service"] == "payment-gateway"]
for m in filtered:
    print(f'  status={m["status"]}: {m["value"]}')

# Filter: only errors (status 5xx)
print(f'\nFiltered: {{status=~"5.."}} (regex: starts with 5)')
errors = [m for m in metrics if m["status"].startswith("5")]
for m in errors:
    print(f'  {m["service"]}: {m["value"]}')


# === CONCEPT 3: Aggregation (sum, avg) ===
print("\n\n=== CONCEPT 3: sum() and by () ===")

total_all = sum(m["value"] for m in metrics)
print(f"sum(http_requests_total) = {total_all}  (total across everything)")

# sum by (service)
by_service = {}
for m in metrics:
    svc = m["service"]
    by_service[svc] = by_service.get(svc, 0) + m["value"]

print(f"\nsum(http_requests_total) by (service):")
for svc, total in by_service.items():
    print(f"  {svc}: {total}")


# === CONCEPT 4: Error rate calculation ===
print("\n\n=== CONCEPT 4: Error Rate ===")
print("The most important SRE metric!\n")

# For payment-gateway:
total_requests = 50000 + 2350
error_requests = 2350
error_rate = (error_requests / total_requests) * 100

print(f"payment-gateway:")
print(f"  Total requests: {total_requests}")
print(f"  Error requests: {error_requests}")
print(f"  Error rate: {error_rate:.2f}%")

print(f"""
📋 In Grafana, the PromQL for this is:

  sum(rate(http_requests_total{{service="payment-gateway",status_code=~"5.."}}[5m]))
  /
  sum(rate(http_requests_total{{service="payment-gateway"}}[5m]))
  * 100

  Read it as:
  (errors per second) / (all requests per second) × 100 = error percentage
""")


# === CONCEPT 5: histogram_quantile (P99 latency) ===
print("=== CONCEPT 5: Percentiles (P99 latency) ===")
print("""
Histogram metrics store "how many requests took X milliseconds":
  
  Bucket le="0.05"  (≤ 50ms):   8,000 requests
  Bucket le="0.1"   (≤ 100ms):  9,200 requests  
  Bucket le="0.25"  (≤ 250ms):  9,800 requests
  Bucket le="0.5"   (≤ 500ms):  9,950 requests
  Bucket le="1.0"   (≤ 1000ms): 9,990 requests
  Bucket le="+Inf"  (all):      10,000 requests
  
  P99 = "99% of requests are faster than X"
  99% of 10,000 = 9,900th request → falls in the 0.25 bucket → P99 ≈ 250ms

📋 Grafana query:
  histogram_quantile(0.99, 
    sum(rate(http_request_duration_seconds_bucket{service="payment-gateway"}[5m])) 
    by (le)
  )
""")


# === CHEAT SHEET ===
print("\n" + "=" * 70)
print("PROMQL CHEAT SHEET FOR YOUR DAILY WORK")
print("=" * 70)

cheat_sheet = [
    ("Request rate (per second)", 
     'rate(http_requests_total{service="payment-gateway"}[5m])'),
    ("Error rate (%)", 
     'sum(rate(http_requests_total{service="payment-gateway",status_code=~"5.."}[5m])) / sum(rate(http_requests_total{service="payment-gateway"}[5m])) * 100'),
    ("P99 latency", 
     'histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{service="payment-gateway"}[5m])) by (le))'),
    ("Pod restarts (last hour)",
     'increase(kube_pod_container_status_restarts_total{namespace="payments"}[1h])'),
    ("Memory usage (% of limit)",
     'container_memory_usage_bytes{namespace="payments"} / on(pod,namespace,container) kube_pod_container_resource_limits{resource="memory"} * 100'),
    ("Services that are down",
     'up{namespace="payments"} == 0'),
    ("Top 5 highest error rates",
     'topk(5, sum(rate(http_requests_total{status_code=~"5.."}[5m])) by (service) / sum(rate(http_requests_total[5m])) by (service) * 100)'),
]

for desc, query in cheat_sheet:
    print(f"\n  📌 {desc}")
    print(f"     {query}")
```

---

## Session 2: AI for Prometheus & Grafana

### Learn (10 min)

Now that you understand what PromQL does and how Grafana works, here's where AI transforms your workflow:

| Task (without AI) | Time | Task (with AI) | Time |
|-------------------|------|----------------|------|
| Write a PromQL query from scratch | 5-15 min | Describe in English → get query | 10 sec |
| Debug why a query returns empty | 10-30 min | Paste query + error → get fix | 15 sec |
| Understand a colleague's complex query | 5-10 min | Paste query → get explanation | 10 sec |
| Build a complete Grafana dashboard JSON | 1-2 hours | Describe panels → get JSON | 2 min |
| Write an alert rule with proper thresholds | 15-30 min | Describe condition → get rule YAML | 30 sec |

### Do (30 min)

#### Exercise 6.1: AI PromQL Assistant (Interactive)

Create `week6/promql_assistant.py`:

```python
# week6/promql_assistant.py — Interactive PromQL assistant that knows your environment

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are an SRE's PromQL assistant for a Visa payment infrastructure running on Thanos.

ENVIRONMENT:
- Thanos query frontend (multi-cluster Prometheus federation)
- Clusters: visa-prod-us-east-1, visa-prod-us-west-2, visa-prod-eu-west-1
- Services: payment-gateway, auth-service, fraud-detection, notification-service
- Namespaces: payments, auth, risk, comms, monitoring

AVAILABLE METRICS:
- http_requests_total{service, namespace, status_code, method, cluster, pod}
- http_request_duration_seconds_bucket{service, namespace, le, cluster} (histogram)
- kube_pod_status_phase{pod, namespace, phase, cluster}
- kube_pod_container_status_restarts_total{pod, namespace, container, cluster}
- container_memory_usage_bytes{pod, namespace, container, cluster}
- container_cpu_usage_seconds_total{pod, namespace, container, cluster}
- kube_pod_container_resource_limits{pod, namespace, container, resource, cluster}
- up{job, namespace, cluster}
- visa_vda_transaction_total{service, type, status} (custom Visa metric)
- visa_vda_transaction_duration_seconds_bucket{service, type, le} (custom histogram)

INSTRUCTIONS:
1. When asked for a query, provide the EXACT PromQL
2. Explain each part in a comment above the query
3. Mention Thanos-specific considerations (dedup, store latency)
4. If asked to debug, identify the specific issue
5. If asked to explain, break down every function and operator
6. If asked for a dashboard, provide Grafana panel JSON

RESPONSE FORMAT:
Always structure as:
- The PromQL query in a code block
- Brief explanation of each part
- Any warnings or tips
"""

print("=" * 60)
print("🔍 PromQL Assistant (type 'quit' to exit)")
print("=" * 60)
print("\nExamples:")
print("  'error rate for payment-gateway'")
print("  'which pods restarted in the last hour'")
print("  'explain: rate(http_requests_total[5m])'")
print("  'debug: query returns no data' + paste your query")
print("  'dashboard panel for latency monitoring'")
print()

conversation = []

while True:
    user_input = input("You: ").strip()
    if user_input.lower() in ("quit", "exit", "q"):
        print("Goodbye!")
        break
    if not user_input:
        continue
    
    conversation.append({"role": "user", "content": user_input})
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=800,
        temperature=0,
        system=SYSTEM,
        messages=conversation
    )
    
    answer = response.content[0].text
    conversation.append({"role": "assistant", "content": answer})
    
    tokens = response.usage.input_tokens + response.usage.output_tokens
    print(f"\nAssistant: {answer}")
    print(f"  [{tokens} tokens]\n")
```

#### Exercise 6.2: Grafana Dashboard Generator

Create `week6/dashboard_generator.py`:

```python
# week6/dashboard_generator.py — Generate complete Grafana dashboard JSON with AI

import os, json
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You generate Grafana dashboard JSON for SRE monitoring.

When the user describes what they want to monitor, generate a COMPLETE, valid Grafana dashboard JSON that can be imported directly.

Use these conventions:
- Data source: "Thanos" (type: prometheus)
- Time range: last 1 hour by default
- Refresh: 30s
- Use variables for namespace and service where possible
- Panel types: timeseries (graphs), stat (single number), gauge, table
- Use meaningful colors: green for good, red for bad
- Include thresholds where appropriate

Each panel needs:
- title
- type
- gridPos (h, w, x, y for layout)
- targets with PromQL expr
- fieldConfig with thresholds if applicable

Return ONLY valid JSON, no markdown code fences, no explanation outside the JSON."""

# What dashboard do we want?
dashboard_request = """Create a Grafana dashboard called "Payment Gateway Health" with these panels:

Row 1 (overview stats):
1. Current Error Rate (%) — stat panel, red if > 1%
2. P99 Latency (ms) — stat panel, red if > 500ms
3. Request Rate (req/s) — stat panel
4. Active Pods — stat panel, red if < 3

Row 2 (time series):
5. Error Rate Over Time (%) — timeseries, last 1 hour
6. Latency Percentiles (P50, P95, P99) — timeseries with 3 queries

Row 3 (resource usage):
7. Memory Usage by Pod (%) — timeseries
8. CPU Usage by Pod — timeseries

Row 4 (details):
9. Recent Pod Restarts — table showing pod name, restart count
10. Deployment History — table showing recent deploys

All panels should filter by service="payment-gateway" and namespace="payments".
"""

print("Generating Grafana dashboard...")
print(f"Request: {dashboard_request[:80]}...\n")

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=4000,
    temperature=0,
    system=SYSTEM,
    messages=[{"role": "user", "content": dashboard_request}]
)

dashboard_json = response.content[0].text

# Try to parse it (validate it's real JSON)
try:
    # Strip any markdown fences if present
    clean = dashboard_json.strip()
    if clean.startswith("```"):
        clean = clean.split("\n", 1)[1]
    if clean.endswith("```"):
        clean = clean.rsplit("```", 1)[0]
    
    dashboard = json.loads(clean)
    
    # Save it
    with open("week6/payment-gateway-dashboard.json", "w") as f:
        json.dump(dashboard, f, indent=2)
    
    # Report
    panels = []
    if "panels" in dashboard:
        panels = dashboard["panels"]
    elif "dashboard" in dashboard and "panels" in dashboard["dashboard"]:
        panels = dashboard["dashboard"]["panels"]
    
    print(f"✅ Valid JSON generated!")
    print(f"   Panels: {len(panels)}")
    print(f"   Saved to: week6/payment-gateway-dashboard.json")
    print(f"\n   To import in Grafana:")
    print(f"   1. Go to Dashboards → Import")
    print(f"   2. Paste the JSON or upload the file")
    print(f"   3. Select your Thanos data source")
    print(f"   4. Click Import")
    
    print(f"\n   Panel summary:")
    for p in panels:
        title = p.get("title", "Untitled")
        ptype = p.get("type", "unknown")
        print(f"   📊 {title} ({ptype})")

except json.JSONDecodeError as e:
    print(f"⚠️  Generated text is not valid JSON. Saving raw output.")
    print(f"   Parse error: {e}")
    with open("week6/dashboard_raw.txt", "w") as f:
        f.write(dashboard_json)
    print(f"   Raw output saved to: week6/dashboard_raw.txt")

print(f"\n[Tokens: {response.usage.input_tokens + response.usage.output_tokens}]")
```

#### Exercise 6.3: Alert Rule Generator

Create `week6/alert_generator.py`:

```python
# week6/alert_generator.py — Generate Prometheus alert rules from plain English

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You generate Prometheus alerting rules in YAML format for an SRE team.

Environment: Thanos-based monitoring at Visa.

When creating alert rules:
- Use PrometheusRule CRD format (for Prometheus Operator)
- Include meaningful annotations: summary, description, runbook_url
- Set appropriate 'for' duration (don't alert on brief spikes)
- Use severity labels: critical, warning, info
- Include the team label: team="vda-platform"
- Use multi-window burn rates for SLO-based alerts where appropriate

Return ONLY valid YAML, no markdown fences."""

alert_requests = [
    "Alert if payment-gateway error rate exceeds 1% for 5 minutes. Severity: critical.",
    
    "Alert if any pod in the payments namespace has restarted more than 5 times in the last 15 minutes. Severity: warning.",
    
    "Alert if payment-gateway P99 latency exceeds 500ms for 10 minutes. Severity: warning. Critical if it exceeds 2000ms for 5 minutes.",
    
    "Alert if any pod in payments namespace is using more than 90% of its memory limit for 10 minutes. Severity: warning.",
    
    "SLO-based burn rate alert: payment-gateway has a 99.9% success rate SLO. Alert using multi-window burn rate (1h and 5m windows). Critical severity.",
]

print("=" * 70)
print("PROMETHEUS ALERT RULE GENERATOR")
print("=" * 70)

for i, request in enumerate(alert_requests, 1):
    print(f"\n{'─' * 70}")
    print(f"Request {i}: {request}")
    print(f"{'─' * 70}\n")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=800,
        temperature=0,
        system=SYSTEM,
        messages=[{"role": "user", "content": request}]
    )
    
    print(response.content[0].text)
```

### Practice (10 min)

Create `week6/grafana_quiz.py` that:
1. Shows you a PromQL query
2. You type what you think it does in English
3. Claude grades your answer and explains what it actually does

This reinforces your PromQL understanding by testing it.

---

# Week 7: Splunk, ClickHouse & AI

*Session 1: Learn Splunk & ClickHouse from scratch. Session 2: AI integration.*

---

## Session 1: Splunk & ClickHouse from Scratch

### Learn (15 min)

#### What is Splunk?

Prometheus stores **numbers** (metrics). Splunk stores **text** (logs).

Every time your service does something, it writes a log line:

```
2024-10-15T14:23:01Z ERROR payment-gateway pod/payment-gw-def34 java.lang.OutOfMemoryError: Java heap space at BatchReconciliation.loadAllTransactions:142
```

This log line tells a story: at 14:23:01, the payment-gateway had an OutOfMemoryError in the BatchReconciliation code.

Splunk collects these log lines from all your services, indexes them (makes them searchable), and lets you search through millions of them in seconds.

#### How Splunk Search Works

Splunk has its own search language called SPL (Search Processing Language). It works like a pipeline — data flows through commands connected by pipes `|`:

```
index=app_logs sourcetype=payment_gateway level=ERROR
| stats count by host, message
| sort -count
| head 20
```

Reading this left to right:
1. `index=app_logs` — Look in the app_logs data store
2. `sourcetype=payment_gateway` — Only payment-gateway logs
3. `level=ERROR` — Only error-level messages
4. `| stats count by host, message` — Count occurrences, grouped by host and message
5. `| sort -count` — Sort by count, highest first (the `-` means descending)
6. `| head 20` — Show only the top 20

**Common SPL commands:**

```
search          Find events matching criteria
stats           Calculate statistics (count, avg, sum, max, min)
timechart       Create a time-based chart
eval            Create calculated fields
where           Filter results
table           Select specific fields to display
dedup           Remove duplicate events
sort            Order results
top             Most common values
rare            Least common values
rex             Extract fields using regex
```

**Example searches for your SRE work:**

```splunk
# 1. All errors from payment-gateway in the last hour
index=app_logs sourcetype=payment_gateway level=ERROR earliest=-1h

# 2. Error count by service in the last 24 hours
index=app_logs level=ERROR earliest=-24h
| stats count by sourcetype
| sort -count

# 3. OOM errors specifically
index=app_logs "OutOfMemoryError" earliest=-1h
| table _time, host, sourcetype, message

# 4. Request latency over time
index=app_logs sourcetype=payment_gateway metric_name=response_time
| timechart avg(response_time) by service

# 5. Top 10 error messages
index=app_logs level=ERROR sourcetype=payment_gateway earliest=-4h
| top 10 message
```

#### What is ClickHouse?

ClickHouse is a **column-oriented database** designed for fast analytics on huge datasets. At Visa, you may be migrating some log/analytics workloads from Splunk to ClickHouse because:

| | Splunk | ClickHouse |
|--|--------|------------|
| Language | SPL (custom) | SQL (standard) |
| Cost | Very expensive license | Open source, free |
| Speed | Fast for search | Extremely fast for aggregation |
| Scale | Petabytes | Petabytes |
| Best for | Ad-hoc log search, dashboards | Structured log analytics, metrics |

ClickHouse uses **SQL** — if you've seen SQL before, ClickHouse will feel familiar. If not, here's the basics:

#### SQL in 5 Minutes

SQL asks questions about tables of data. A table looks like a spreadsheet:

```
Table: logs
┌─────────────────────┬─────────┬─────────────────┬───────────────────┐
│ timestamp           │ level   │ service         │ message           │
├─────────────────────┼─────────┼─────────────────┼───────────────────┤
│ 2024-10-15 14:23:01 │ ERROR   │ payment-gateway │ OutOfMemoryError  │
│ 2024-10-15 14:23:02 │ ERROR   │ payment-gateway │ timeout 30s       │
│ 2024-10-15 14:23:03 │ INFO    │ auth-service    │ Login successful  │
│ 2024-10-15 14:23:04 │ WARN    │ payment-gateway │ heap at 97%       │
└─────────────────────┴─────────┴─────────────────┴───────────────────┘
```

**SQL commands:**

```sql
-- Select everything
SELECT * FROM logs;

-- Select specific columns
SELECT timestamp, service, message FROM logs;

-- Filter rows
SELECT * FROM logs WHERE level = 'ERROR';

-- Filter with multiple conditions
SELECT * FROM logs 
WHERE level = 'ERROR' AND service = 'payment-gateway';

-- Count things
SELECT count(*) FROM logs WHERE level = 'ERROR';

-- Group and count
SELECT service, count(*) as error_count
FROM logs
WHERE level = 'ERROR'
GROUP BY service
ORDER BY error_count DESC;

-- Time-based filtering (ClickHouse syntax)
SELECT * FROM logs
WHERE timestamp >= now() - INTERVAL 1 HOUR
  AND level = 'ERROR';
```

**ClickHouse-specific features for SRE:**

```sql
-- Errors per minute over time
SELECT 
    toStartOfMinute(timestamp) as minute,
    count(*) as errors
FROM logs
WHERE level = 'ERROR' 
  AND timestamp >= now() - INTERVAL 1 HOUR
GROUP BY minute
ORDER BY minute;

-- Top error messages with count
SELECT 
    message,
    count(*) as count,
    min(timestamp) as first_seen,
    max(timestamp) as last_seen
FROM logs
WHERE level = 'ERROR' AND service = 'payment-gateway'
GROUP BY message
ORDER BY count DESC
LIMIT 10;

-- String search (like grep)
SELECT * FROM logs
WHERE message LIKE '%OutOfMemory%'
ORDER BY timestamp DESC
LIMIT 50;
```

### Do: Hands-On with SPL and SQL (15 min)

Create `week7/log_queries.py`:

```python
# week7/log_queries.py — Practice building Splunk and ClickHouse queries

# === SIMULATED LOG DATA ===
logs = [
    {"ts": "14:23:01", "level": "ERROR", "svc": "payment-gateway", "pod": "gw-def34", "msg": "OutOfMemoryError: Java heap space"},
    {"ts": "14:23:02", "level": "ERROR", "svc": "payment-gateway", "pod": "gw-abc12", "msg": "Transaction tx-def456 timeout 30s"},
    {"ts": "14:23:03", "level": "ERROR", "svc": "payment-gateway", "pod": "gw-abc12", "msg": "Circuit breaker OPEN card-network"},
    {"ts": "14:22:30", "level": "WARN",  "svc": "payment-gateway", "pod": "gw-def34", "msg": "Loading 2.1M transactions into memory"},
    {"ts": "14:22:45", "level": "WARN",  "svc": "payment-gateway", "pod": "gw-def34", "msg": "Full GC — heap at 97%"},
    {"ts": "14:23:01", "level": "ERROR", "svc": "fraud-detection", "pod": "fd-xyz99", "msg": "Redis cache miss velocity data"},
    {"ts": "14:23:10", "level": "INFO",  "svc": "auth-service",    "pod": "auth-001", "msg": "Health check passed"},
    {"ts": "14:23:11", "level": "INFO",  "svc": "auth-service",    "pod": "auth-002", "msg": "Health check passed"},
]

print("=== RAW LOG DATA ===")
for log in logs:
    print(f"  {log['ts']} [{log['level']:<5}] {log['svc']:<20} {log['msg']}")


# QUERY 1: All errors (like: index=app_logs level=ERROR)
print("\n=== QUERY 1: All errors ===")
print("Splunk: index=app_logs level=ERROR")
print("SQL:    SELECT * FROM logs WHERE level = 'ERROR'")
errors = [l for l in logs if l["level"] == "ERROR"]
for e in errors:
    print(f"  {e['ts']} {e['svc']}: {e['msg']}")


# QUERY 2: Error count by service (like: | stats count by sourcetype)
print("\n=== QUERY 2: Error count by service ===")
print("Splunk: ... | stats count by sourcetype | sort -count")
print("SQL:    SELECT service, count(*) FROM logs WHERE level='ERROR' GROUP BY service ORDER BY count DESC")
counts = {}
for e in errors:
    counts[e["svc"]] = counts.get(e["svc"], 0) + 1
for svc, count in sorted(counts.items(), key=lambda x: -x[1]):
    print(f"  {svc}: {count}")


# QUERY 3: OOM errors (like: "OutOfMemoryError")
print("\n=== QUERY 3: OOM errors ===")
print('Splunk: index=app_logs "OutOfMemoryError"')
print("SQL:    SELECT * FROM logs WHERE message LIKE '%OutOfMemory%'")
oom = [l for l in logs if "OutOfMemory" in l["msg"]]
for o in oom:
    print(f"  {o['ts']} {o['pod']}: {o['msg']}")


# QUERY 4: Timeline of events for a specific pod
print("\n=== QUERY 4: Pod timeline ===")
print('Splunk: index=app_logs host="gw-def34" | sort _time')
print("SQL:    SELECT * FROM logs WHERE pod = 'gw-def34' ORDER BY timestamp")
pod_logs = sorted([l for l in logs if l["pod"] == "gw-def34"], key=lambda x: x["ts"])
for l in pod_logs:
    print(f"  {l['ts']} [{l['level']}] {l['msg']}")
print("\n  ☝️ Notice the story: Loading data → GC → OOM. Classic pattern!")


# QUERY 5: Splunk → ClickHouse translation table
print("\n\n=== SPL → SQL CHEAT SHEET ===")
translations = [
    ("search index=app_logs level=ERROR", 
     "SELECT * FROM logs WHERE level = 'ERROR'"),
    ("... | stats count by sourcetype", 
     "SELECT service, count(*) FROM logs GROUP BY service"),
    ("... | timechart count by level", 
     "SELECT toStartOfMinute(ts) as min, level, count(*) FROM logs GROUP BY min, level"),
    ("... | sort -count | head 20", 
     "... ORDER BY count DESC LIMIT 20"),
    ("... | dedup host", 
     "SELECT DISTINCT ON (host) * FROM logs"),
    ('... | rex "(?<error_type>\\w+Error)"', 
     "SELECT extractAll(message, '(\\w+Error)') FROM logs"),
    ("... | where count > 100", 
     "... HAVING count(*) > 100"),
]

for splunk, sql in translations:
    print(f"\n  SPL: {splunk}")
    print(f"  SQL: {sql}")
```

---

## Session 2: AI for Splunk & ClickHouse

### Do (30 min)

#### Exercise 7.1: SPL ↔ SQL Translator

Create `week7/query_translator.py`:

```python
# week7/query_translator.py — Translate between Splunk SPL and ClickHouse SQL

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are an expert at both Splunk SPL and ClickHouse SQL, working in a Visa SRE environment.

SPLUNK ENVIRONMENT:
- Indexes: app_logs, infra_logs, security_logs, payment_logs
- Sourcetypes: payment_gateway, auth_service, fraud_detection, k8s_events
- Common fields: _time, host, sourcetype, level, service, message, pod, namespace, trace_id

CLICKHOUSE ENVIRONMENT:
- Database: visa_logs
- Tables: application_logs, k8s_events, payment_transactions, metric_samples
- application_logs schema: 
    timestamp DateTime64(3), level String, service String, pod String, 
    namespace String, message String, trace_id String, cluster String
- payment_transactions schema:
    timestamp DateTime64(3), transaction_id String, service String,
    amount Decimal64(2), status String, duration_ms UInt32, card_type String

TASK:
When given a Splunk query, translate to ClickHouse SQL.
When given a SQL query, translate to Splunk SPL.
Always explain key differences between the two versions.
"""

# Translation examples
cases = [
    {
        "direction": "SPL → SQL",
        "input": """index=app_logs sourcetype=payment_gateway level=ERROR earliest=-1h
| stats count by host, message
| sort -count
| head 20"""
    },
    {
        "direction": "SPL → SQL",
        "input": """index=app_logs sourcetype=payment_gateway "OutOfMemoryError" earliest=-4h
| timechart span=5m count by pod
| where count > 0"""
    },
    {
        "direction": "SPL → SQL",
        "input": """index=payment_logs sourcetype=payment_gateway earliest=-24h
| eval response_group=case(status<300, "2xx", status<400, "3xx", status<500, "4xx", true(), "5xx")
| stats count by response_group
| eval percentage=round(count/sum(count)*100, 2)"""
    },
    {
        "direction": "SQL → SPL",
        "input": """SELECT 
    toStartOfFiveMinutes(timestamp) as interval,
    service,
    countIf(level = 'ERROR') as errors,
    count(*) as total,
    round(errors / total * 100, 2) as error_pct
FROM visa_logs.application_logs
WHERE timestamp >= now() - INTERVAL 1 HOUR
GROUP BY interval, service
HAVING error_pct > 1
ORDER BY interval, error_pct DESC"""
    },
]

for i, case in enumerate(cases, 1):
    print(f"\n{'=' * 70}")
    print(f"Translation {i}: {case['direction']}")
    print(f"{'=' * 70}")
    print(f"\nInput:\n{case['input']}")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=800,
        temperature=0,
        system=SYSTEM,
        messages=[{
            "role": "user",
            "content": f"Translate this {case['direction']}:\n\n{case['input']}"
        }]
    )
    
    print(f"\n{response.content[0].text}")
```

#### Exercise 7.2: Log Analysis with AI

Create `week7/log_analyzer.py`:

```python
# week7/log_analyzer.py — Feed real-looking logs to Claude, get incident analysis

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

# Simulated log dump (like what you'd get from: kubectl logs deployment/payment-gateway --tail=30)
log_dump = """2024-10-15T14:22:00Z INFO  [main] payment-gateway Starting BatchReconciliation scheduled job
2024-10-15T14:22:01Z INFO  [batch-worker-1] BatchReconciliation Querying transactions for date 2024-10-14
2024-10-15T14:22:05Z INFO  [batch-worker-1] BatchReconciliation Found 2,147,483 transactions to reconcile
2024-10-15T14:22:06Z WARN  [batch-worker-1] BatchReconciliation Loading all transactions into memory for processing
2024-10-15T14:22:30Z WARN  [gc-monitor] JVM GC pause: Young GC took 450ms (heap: 78%)
2024-10-15T14:22:45Z WARN  [gc-monitor] JVM GC pause: Full GC took 2,100ms (heap: 92%)
2024-10-15T14:22:58Z WARN  [gc-monitor] JVM GC pause: Full GC took 3,800ms (heap: 97%)
2024-10-15T14:23:01Z ERROR [batch-worker-1] java.lang.OutOfMemoryError: Java heap space
    at java.util.ArrayList.grow(ArrayList.java:265)
    at java.util.ArrayList.ensureCapacity(ArrayList.java:200)
    at com.visa.vda.reconciliation.BatchReconciliation.loadAllTransactions(BatchReconciliation.java:142)
    at com.visa.vda.reconciliation.BatchReconciliation.run(BatchReconciliation.java:87)
    at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1128)
2024-10-15T14:23:01Z ERROR [http-worker-3] Transaction tx-abc123 failed: upstream service unavailable
2024-10-15T14:23:02Z ERROR [http-worker-5] Transaction tx-def456 failed: upstream timeout after 30000ms
2024-10-15T14:23:02Z WARN  [circuit-breaker] Circuit breaker OPEN for card-network-gateway (12/10 failures in 60s window)
2024-10-15T14:23:03Z ERROR [http-worker-1] Transaction tx-ghi789 rejected: circuit breaker open
2024-10-15T14:23:04Z ERROR [http-worker-2] Transaction tx-jkl012 rejected: circuit breaker open
2024-10-15T14:23:05Z INFO  [k8s-probe] Liveness probe failed — pod will be restarted
2024-10-15T14:23:06Z WARN  [k8s] Container OOMKilled (exit code 137) — memory limit 512Mi exceeded"""

print("=" * 70)
print("LOG ANALYSIS WITH AI")
print("=" * 70)
print(f"\nAnalyzing {len(log_dump.splitlines())} log lines...\n")

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=1500,
    temperature=0,
    system="""You are a senior SRE analyzing production logs for a Visa payment service.

Analyze the logs provided and produce:
1. TIMELINE: Key events in chronological order with timestamps
2. ROOT CAUSE: What went wrong and why (be specific)
3. IMPACT: What users/services were affected
4. CHAIN OF EVENTS: How the failure cascaded
5. IMMEDIATE FIX: Commands to run right now
6. LONG-TERM FIX: Code/config changes to prevent recurrence
7. SPLUNK QUERY: A Splunk search to find similar incidents
8. PROMQL ALERT: A PromQL alert rule to catch this earlier""",
    messages=[{
        "role": "user",
        "content": f"Analyze these production logs from payment-gateway:\n\n{log_dump}"
    }]
)

print(response.content[0].text)
print(f"\n[Tokens: {response.usage.input_tokens + response.usage.output_tokens}]")
```

### Practice (10 min)

Create `week7/interactive_translator.py` — a loop where you paste a Splunk or SQL query and AI translates it to the other format. Test with 3 queries you've actually used at work.

---

# Week 8: OpenTelemetry & the LGTM Stack

*Session 1: Learn OTel and LGTM from scratch. Session 2: AI integration.*

---

## Session 1: OpenTelemetry & LGTM from Scratch

### Learn (15 min)

#### The Observability Problem

You already know metrics (Prometheus) and logs (Splunk). But there's a third type of data that's critical for understanding distributed systems: **traces**.

When a user makes a payment, the request travels through multiple services:

```
User → payment-gateway → auth-service → fraud-detection → card-network → payment-gateway → User
```

If this request is slow, which service caused the delay? Metrics can't tell you (they show averages, not individual requests). Logs might tell you, but you'd have to correlate log lines across 5 different services manually. **Traces** connect all these steps together:

```
Trace ID: abc-123-def
├── payment-gateway: receive request          [0ms - 250ms]
│   ├── auth-service: validate token          [10ms - 45ms]
│   ├── fraud-detection: check transaction    [50ms - 280ms]   ← SLOW!
│   │   ├── redis: get velocity data          [55ms - 60ms]
│   │   └── ml-model: score transaction       [65ms - 275ms]   ← THE BOTTLENECK
│   └── card-network: process payment         [285ms - 320ms]
└── total: 320ms
```

Now you can see: the ML model in fraud-detection took 210ms. That's where to focus.

#### The Three Pillars of Observability

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   METRICS   │    │    LOGS     │    │   TRACES    │
│             │    │             │    │             │
│ "What is    │    │ "What       │    │ "What path  │
│  happening?"│    │  happened?" │    │  did this   │
│             │    │             │    │  request    │
│ Error rate  │    │ Error msgs  │    │  take?"     │
│ Latency P99 │    │ Stack traces│    │             │
│ Pod memory  │    │ Audit trail │    │ Service map │
│             │    │             │    │ Bottlenecks │
├─────────────┤    ├─────────────┤    ├─────────────┤
│ Prometheus  │    │ Splunk /    │    │ Tempo /     │
│ / Thanos    │    │ ClickHouse  │    │ Jaeger      │
│             │    │ / Loki      │    │             │
└─────────────┘    └─────────────┘    └─────────────┘
```

#### What is OpenTelemetry (OTel)?

OpenTelemetry is a **standard** for collecting all three types of observability data (metrics, logs, traces) from your applications.

Before OTel, every tool had its own way of collecting data:
- Prometheus had its own client libraries
- Jaeger had its own tracing SDK
- Each vendor (Datadog, New Relic, Splunk) had their own agents

OTel unifies all of this. You instrument your code once with OTel, and send data to ANY backend.

```
Your Service
    │
    ├── OTel SDK (collects metrics, logs, traces)
    │
    └── OTel Collector (receives, processes, exports)
            │
            ├── → Prometheus/Thanos (metrics)
            ├── → Loki (logs)
            ├── → Tempo (traces)
            └── → Grafana (visualization)
```

**Key OTel concepts:**

| Concept | What It Is | Example |
|---------|-----------|---------|
| **Span** | One operation in a trace | "auth-service: validate token" (took 35ms) |
| **Trace** | A collection of spans | The full path of one request through all services |
| **Trace ID** | Unique ID linking all spans | "abc-123-def" — appears in every span of one request |
| **Span ID** | Unique ID for one span | "span-789" — this specific operation |
| **Parent Span** | The span that called this one | payment-gateway is parent of auth-service |
| **Attributes** | Key-value metadata on a span | service.name="payment-gateway", http.status=200 |
| **Resource** | Who is sending the data | service.name, pod.name, k8s.namespace |

#### What is the LGTM Stack?

LGTM = **L**oki + **G**rafana + **T**empo + **M**imir. It's the open-source observability stack that handles all three pillars:

```
┌────────────────────────────────────────────────────┐
│                   GRAFANA                           │
│         (visualization & dashboards)                │
│    Dashboards │ Explore │ Alerts │ Correlations     │
└──────┬────────┬─────────┬──────────────────────────┘
       │        │         │
 ┌─────┴──┐ ┌──┴────┐ ┌──┴─────┐
 │ MIMIR  │ │ LOKI  │ │ TEMPO  │
 │(metrics)│ │(logs) │ │(traces)│
 │ ≈Thanos │ │       │ │        │
 └────┬────┘ └───┬───┘ └───┬────┘
      │          │         │
      └──────────┴────┬────┘
                      │
            ┌─────────┴──────────┐
            │  OTel COLLECTOR     │
            │ (receives all data) │
            └─────────┬──────────┘
                      │
            ┌─────────┴──────────┐
            │  YOUR SERVICES      │
            │ (instrumented with  │
            │  OTel SDK)          │
            └────────────────────┘
```

| Component | Role | Replaces |
|-----------|------|----------|
| **Mimir** | Long-term metrics storage | Thanos / Cortex |
| **Loki** | Log aggregation (like grep for logs) | Splunk / Elasticsearch |
| **Tempo** | Distributed trace storage | Jaeger / Zipkin |
| **Grafana** | Visualization for all three | Grafana (you already know this!) |

**Loki is special:** Unlike Splunk which indexes every word in every log, Loki only indexes **labels** (like service name, pod name). The log content itself is stored compressed and searched at query time. This makes it MUCH cheaper than Splunk.

**Loki's query language (LogQL):**

```logql
# All error logs from payment-gateway
{service="payment-gateway"} |= "ERROR"

# Same but parse the level field
{service="payment-gateway"} | json | level = "ERROR"

# Count errors per minute
count_over_time({service="payment-gateway"} |= "ERROR" [1m])

# Error rate as a metric
sum(rate({service="payment-gateway"} |= "ERROR" [5m]))
```

LogQL is like PromQL + grep combined.

### Do: Trace Analysis (15 min)

Create `week8/trace_analysis.py`:

```python
# week8/trace_analysis.py — Understand distributed traces in Python

import json

# === SIMULATED TRACE ===
# This is what a trace looks like when exported from OTel / viewed in Tempo

trace = {
    "trace_id": "abc123def456",
    "spans": [
        {
            "span_id": "span-001",
            "parent_span_id": None,
            "service": "payment-gateway",
            "operation": "POST /api/v1/payments",
            "start_ms": 0,
            "end_ms": 320,
            "status": "OK",
            "attributes": {"http.method": "POST", "http.status_code": 200, "transaction.id": "tx-abc123"}
        },
        {
            "span_id": "span-002",
            "parent_span_id": "span-001",
            "service": "auth-service",
            "operation": "validate_token",
            "start_ms": 10,
            "end_ms": 45,
            "status": "OK",
            "attributes": {"auth.method": "JWT", "user.id": "user-12345"}
        },
        {
            "span_id": "span-003",
            "parent_span_id": "span-001",
            "service": "fraud-detection",
            "operation": "score_transaction",
            "start_ms": 50,
            "end_ms": 280,
            "status": "OK",
            "attributes": {"fraud.score": 0.12, "fraud.decision": "ALLOW"}
        },
        {
            "span_id": "span-004",
            "parent_span_id": "span-003",
            "service": "fraud-detection",
            "operation": "redis_get_velocity",
            "start_ms": 55,
            "end_ms": 60,
            "status": "OK",
            "attributes": {"cache.hit": True, "redis.command": "GET"}
        },
        {
            "span_id": "span-005",
            "parent_span_id": "span-003",
            "service": "fraud-detection",
            "operation": "ml_model_inference",
            "start_ms": 65,
            "end_ms": 275,
            "status": "OK",
            "attributes": {"model.name": "fraud-scorer-v3", "model.latency_ms": 210}
        },
        {
            "span_id": "span-006",
            "parent_span_id": "span-001",
            "service": "card-network-gateway",
            "operation": "process_payment",
            "start_ms": 285,
            "end_ms": 320,
            "status": "OK",
            "attributes": {"card.network": "VISA", "amount": 49.99}
        },
    ]
}

print("=" * 70)
print(f"TRACE ANALYSIS: {trace['trace_id']}")
print("=" * 70)

# Total duration
root_span = [s for s in trace["spans"] if s["parent_span_id"] is None][0]
total_ms = root_span["end_ms"] - root_span["start_ms"]
print(f"\nTotal duration: {total_ms}ms")
print(f"Root operation: {root_span['operation']}")
print(f"Status: {root_span['status']}")

# Visualize the trace as a waterfall
print(f"\n{'─' * 70}")
print(f"WATERFALL VIEW")
print(f"{'─' * 70}")
print(f"{'Service':<25} {'Operation':<25} {'Duration':>8}  Timeline (0-{total_ms}ms)")
print(f"{'─' * 70}")

scale = 50  # characters wide for the timeline
for span in trace["spans"]:
    duration = span["end_ms"] - span["start_ms"]
    depth = 0
    parent = span["parent_span_id"]
    # Calculate depth
    while parent:
        depth += 1
        parent_span = next((s for s in trace["spans"] if s["span_id"] == parent), None)
        parent = parent_span["parent_span_id"] if parent_span else None
    
    # Draw timeline bar
    bar_start = int(span["start_ms"] / total_ms * scale)
    bar_width = max(1, int(duration / total_ms * scale))
    bar = " " * bar_start + "█" * bar_width
    
    indent = "  " * depth
    svc = f"{indent}{span['service']}"
    
    print(f"{svc:<25} {span['operation']:<25} {duration:>6}ms  |{bar}")

# Find the bottleneck
print(f"\n{'─' * 70}")
print(f"BOTTLENECK ANALYSIS")
print(f"{'─' * 70}")

sorted_spans = sorted(trace["spans"], key=lambda s: s["end_ms"] - s["start_ms"], reverse=True)
for i, span in enumerate(sorted_spans[:3]):
    duration = span["end_ms"] - span["start_ms"]
    pct = (duration / total_ms) * 100
    print(f"  #{i+1}: {span['service']}/{span['operation']} — {duration}ms ({pct:.0f}% of total)")

bottleneck = sorted_spans[0]
print(f"\n  🔍 Primary bottleneck: {bottleneck['service']}/{bottleneck['operation']}")
print(f"     Duration: {bottleneck['end_ms'] - bottleneck['start_ms']}ms")
if bottleneck.get("attributes"):
    print(f"     Attributes: {json.dumps(bottleneck['attributes'], indent=6)}")
```

---

## Session 2: AI for OTel & LGTM

### Do (30 min)

#### Exercise 8.1: AI Trace Analyzer

Create `week8/ai_trace_analyzer.py`:

```python
# week8/ai_trace_analyzer.py — Feed traces to Claude, get performance analysis

import os, json
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are an SRE performance analyst who specializes in distributed tracing with OpenTelemetry.

When given a trace (JSON with spans), analyze:
1. CRITICAL PATH: Which spans are on the critical path (determine total latency)?
2. BOTTLENECK: Which span contributes most to total latency? Why might this be slow?
3. PARALLELISM: Which spans ran in parallel? Could more run in parallel?
4. ANOMALIES: Any unusual patterns (very long spans, unexpected errors, missing spans)?
5. OPTIMIZATION: Specific recommendations to reduce total latency
6. QUERIES: Provide Tempo/TraceQL queries to find similar slow traces

Be specific with numbers and percentages."""

# A problematic trace — payment is slow
slow_trace = {
    "trace_id": "slow-trace-789",
    "total_duration_ms": 2450,
    "spans": [
        {"service": "payment-gateway", "operation": "POST /payments", "start": 0, "end": 2450, "status": "OK"},
        {"service": "auth-service", "operation": "validate_jwt", "start": 10, "end": 55, "status": "OK"},
        {"service": "fraud-detection", "operation": "score_transaction", "start": 60, "end": 1850, "status": "OK",
         "attributes": {"fraud.score": 0.89, "fraud.decision": "REVIEW"}},
        {"service": "fraud-detection", "operation": "redis_get", "start": 65, "end": 570, "status": "OK",
         "attributes": {"cache.hit": False, "cache.miss_reason": "key_expired"}},
        {"service": "fraud-detection", "operation": "db_query_history", "start": 575, "end": 1200, "status": "OK",
         "attributes": {"db.rows_returned": 45000, "db.query": "SELECT * FROM transactions WHERE user_id=? AND date > ?"}},
        {"service": "fraud-detection", "operation": "ml_inference", "start": 1205, "end": 1845, "status": "OK",
         "attributes": {"model.name": "fraud-v3", "model.features_count": 45000}},
        {"service": "card-network", "operation": "authorize", "start": 1855, "end": 2100, "status": "OK"},
        {"service": "payment-gateway", "operation": "db_write_result", "start": 2105, "end": 2440, "status": "OK",
         "attributes": {"db.operation": "INSERT", "db.table": "payment_results"}},
    ]
}

print("=" * 70)
print(f"AI TRACE ANALYSIS")
print(f"Trace: {slow_trace['trace_id']} ({slow_trace['total_duration_ms']}ms)")
print("=" * 70)

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=1500,
    temperature=0,
    system=SYSTEM,
    messages=[{
        "role": "user",
        "content": f"Analyze this slow payment trace:\n\n{json.dumps(slow_trace, indent=2)}"
    }]
)

print(f"\n{response.content[0].text}")
print(f"\n[Tokens: {response.usage.input_tokens + response.usage.output_tokens}]")
```

#### Exercise 8.2: OTel Instrumentation Generator

Create `week8/otel_instrumentation.py`:

```python
# week8/otel_instrumentation.py — AI generates OTel instrumentation code for your services

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You generate OpenTelemetry instrumentation code for Python services.

Environment:
- Python services running in Kubernetes
- OTel Collector deployed as a DaemonSet
- Exports to: Mimir (metrics), Loki (logs), Tempo (traces)
- OTLP endpoint: otel-collector.monitoring:4317 (gRPC)

When generating instrumentation:
1. Use the latest OTel Python SDK conventions
2. Include proper resource attributes (service.name, k8s.namespace, etc.)
3. Add custom spans for important business operations
4. Include metrics (counter for requests, histogram for latency)
5. Set up log correlation (trace_id in log messages)
6. Add error recording on spans
7. Include proper cleanup/shutdown
"""

requests_to_instrument = [
    """Generate OTel instrumentation for a Flask-based payment-gateway service that:
- Traces incoming HTTP requests automatically
- Creates custom spans for: database queries, external API calls, fraud scoring
- Records metrics: request count, latency histogram, error count
- Correlates logs with trace IDs
- Adds these resource attributes: service.name, k8s.namespace, k8s.pod.name
- Exports via OTLP to the collector""",

    """Generate a Python script that reads OTel trace data from Tempo's API and:
- Finds the slowest traces for payment-gateway in the last hour
- Identifies the most common bottleneck service
- Calculates average latency per span
- Outputs a summary report""",
]

for i, request in enumerate(requests_to_instrument, 1):
    print(f"\n{'=' * 70}")
    print(f"Request {i}")
    print(f"{'=' * 70}")
    print(f"{request[:80]}...\n")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=2000,
        temperature=0,
        system=SYSTEM,
        messages=[{"role": "user", "content": request}]
    )
    
    print(response.content[0].text)
```

#### Exercise 8.3: LogQL / Loki Query Generator

Create `week8/logql_generator.py`:

```python
# week8/logql_generator.py — Generate Loki LogQL queries with AI

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are a Loki/LogQL expert for an SRE team.

LOKI ENVIRONMENT:
- Labels: {service, namespace, pod, cluster, level}
- Log format: JSON with fields: timestamp, level, message, trace_id, pod, service
- Deployed alongside Grafana in the LGTM stack

LOGQL REFERENCE:
- Stream selector: {label="value"}
- Line filter: |= "contains", != "not contains", |~ "regex", !~ "not regex"
- Parser: | json | logfmt | regexp
- Label filter: | level = "ERROR"
- Metric queries: count_over_time, rate, sum, avg
- Range: [5m], [1h], [24h]

EXAMPLES:
- All errors: {service="payment-gateway"} |= "ERROR"
- JSON parse then filter: {service="payment-gateway"} | json | level = "ERROR"
- Error rate: sum(rate({service="payment-gateway"} |= "ERROR" [5m]))
- Errors by pod: sum by (pod)(count_over_time({service="payment-gateway"} |= "ERROR" [1h]))

Provide the LogQL query and explain each part."""

questions = [
    "Show me all OOM errors from payment-gateway pods in the last hour",
    "What's the error rate per minute for each service in the payments namespace?",
    "Find all log lines containing a specific trace ID: abc-123-def",
    "Show me the top 10 most frequent error messages from payment-gateway today",
    "Find all logs where response time exceeded 1000ms (the field is duration_ms in JSON logs)",
    "Compare error rates between the us-east-1 and eu-west-1 clusters for payment-gateway",
]

print("=" * 70)
print("LOGQL QUERY GENERATOR")
print("=" * 70)

for i, q in enumerate(questions, 1):
    print(f"\n{'─' * 70}")
    print(f"Q{i}: {q}")
    print(f"{'─' * 70}\n")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=500,
        temperature=0,
        system=SYSTEM,
        messages=[{"role": "user", "content": q}]
    )
    
    print(response.content[0].text)
```

### Practice (10 min)

Create `week8/observability_advisor.py` — an interactive tool where you describe a production problem, and the AI tells you:
1. Which data source to check first (metrics, logs, or traces)
2. The specific query to run (PromQL, SPL/SQL, or LogQL)
3. What to look for in the results
4. Next steps based on likely outcomes

---

*This is Part 2 of the guide. Upcoming:*
- *Week 9: AI for Kubernetes (K8s from scratch + AI)*
- *Week 10: AI for AWS & Terraform*
- *Week 11: AI for Incident Response*
- *Weeks 12-19: Building AI-Powered SRE Tools*
- *Weeks 20-25: OpenClaw & Autonomous Agents*
- *Weeks 26-28: Career & Interview Prep*

*Say "next" to continue with Weeks 9-11.*
