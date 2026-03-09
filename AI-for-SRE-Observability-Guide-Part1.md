# AI for SRE & Observability — Complete Hands-On Guide

## From Zero Programming Experience → AI-Powered SRE Workflows → OpenClaw Automation

**For:** Siddharth — SRE at Visa (VDA/VDW)
**Stack:** Thanos/Prometheus + Grafana, Splunk, ClickHouse, OTel + LGTM, K8s, AWS, Terraform
**Schedule:** 45 min–1 hr, 3–4 days/week
**Duration:** 28 weeks
**Prerequisite:** None. We start from "what is a terminal?"

---

## How This Guide Works

Each week has exactly 3 blocks that fit into a single 45–60 minute session:

| Block | Time | What You Do |
|-------|------|-------------|
| Learn | 10 min | Read the concept — plain English, no jargon without explanation |
| Do | 30 min | Type the code, run it, see the output |
| Practice | 10 min | Small challenge to lock it in |

**Rules:**
- Every single piece of code is typed by you, not copied. This is how your brain learns.
- Every exercise produces visible output. If nothing shows up, something is wrong.
- Questions are expected. When stuck, that IS the learning.

---

## Master Syllabus

| Phase | Weeks | What You Learn |
|-------|-------|---------------|
| **0: Programming Foundations** | 0–3 | Terminal, Python from zero, files, JSON, HTTP |
| **1: AI Meets Your SRE Stack** | 4–11 | AI for PromQL, Grafana, Splunk, ClickHouse, OTel, K8s, AWS, Terraform, incidents |
| **2: Building AI-Powered SRE Tools** | 12–19 | Prompt engineering, tool use, RAG, MCP, agents, production service |
| **3: OpenClaw & Autonomous Agents** | 20–25 | OpenClaw setup, SRE skills, custom automation, agent ecosystem, security |
| **4: Career & Interview Prep** | 26–28 | Portfolio, STAR stories, system design whiteboard |

---

# PHASE 0: PROGRAMMING FOUNDATIONS

*You don't need to already know how to code. This phase takes you from zero to comfortable with Python and the terminal. Every SRE should be able to do this, and it makes the AI sections 10x more powerful.*

---

# Week 0: Your Computer as a Tool

## Learn (10 min)

### What is a Terminal?

Your computer has two ways to interact with it:

1. **Graphical (GUI):** You click buttons, drag files, use menus. This is what you do most of the day.
2. **Terminal (CLI):** You type commands as text. The computer reads your command and responds with text.

Why do SREs use terminals? Because typed commands are:
- **Repeatable** — you can run the same command 1000 times
- **Scriptable** — you can save commands in a file and run them later
- **Remote** — you can type commands on a server 5000 miles away
- **Fast** — no waiting for menus to load

You already use a terminal when you run `kubectl` commands. This week makes you comfortable with it.

### Opening the Terminal

| Your Computer | How to Open |
|---------------|-------------|
| Mac | Press `Cmd + Space`, type "Terminal", press Enter |
| Windows | Press `Win + R`, type `cmd`, press Enter. Or search for "Windows Terminal" |
| Linux | Press `Ctrl + Alt + T` |

When the terminal opens, you see a **prompt** — a line of text ending with `$` or `>` that waits for you to type something.

```
siddharth@laptop ~ $
```

This means: "I'm ready. Type a command."

### Your First Commands

The terminal understands specific commands. Here are the ones you'll use constantly:

**`pwd`** — "Print Working Directory." Shows where you currently are.
```
$ pwd
/Users/siddharth
```
Think of it like "What folder am I in right now?"

**`ls`** — "List." Shows files and folders in your current location.
```
$ ls
Desktop    Documents    Downloads    Pictures
```

**`cd`** — "Change Directory." Moves you to a different folder.
```
$ cd Desktop
$ pwd
/Users/siddharth/Desktop
```

**`cd ..`** — Go up one level (back to the parent folder).
```
$ cd ..
$ pwd
/Users/siddharth
```

**`mkdir`** — "Make Directory." Creates a new folder.
```
$ mkdir sre-ai-guide
$ cd sre-ai-guide
$ pwd
/Users/siddharth/sre-ai-guide
```

**`touch`** — Creates an empty file.
```
$ touch hello.txt
$ ls
hello.txt
```

**`cat`** — Shows the contents of a file.
```
$ cat hello.txt
```
(Nothing shows — the file is empty. That's correct!)

### File Paths

Every file on your computer has an **address** called a path:

```
/Users/siddharth/Desktop/report.txt
│      │          │       │
│      │          │       └── The file
│      │          └── Folder
│      └── Your home folder
└── The root (top) of the filesystem
```

Two types:
- **Absolute path:** Starts from root `/`. Example: `/Users/siddharth/Desktop/report.txt`
- **Relative path:** Starts from where you are now. Example: `Desktop/report.txt`

**SRE connection:** When you run `kubectl logs -f pod-name > /tmp/pod.log`, you're using a path (`/tmp/pod.log`) to tell the system where to save the file.

## Do (30 min)

### Exercise 0.1: Navigate Your Computer

Open your terminal and type each command below, one at a time. After each command, observe what happens.

```bash
# 1. Where am I?
pwd

# 2. What's here?
ls

# 3. Create our project folder
mkdir sre-ai-guide

# 4. Go inside it
cd sre-ai-guide

# 5. Confirm where you are
pwd

# 6. Create some files
mkdir week0
cd week0
touch notes.txt

# 7. Write something into the file
echo "Today I started learning AI for SRE" > notes.txt

# 8. Read the file
cat notes.txt

# 9. Add another line (>> means APPEND, > means OVERWRITE)
echo "I use Thanos, Grafana, Splunk, ClickHouse at Visa" >> notes.txt
cat notes.txt
```

You should see:
```
Today I started learning AI for SRE
I use Thanos, Grafana, Splunk, ClickHouse at Visa
```

### Exercise 0.2: Install Python

Python is the programming language we'll use throughout this guide. Let's install it.

**Check if Python is already installed:**
```bash
python3 --version
```

If you see `Python 3.10.x` or higher, you're good. If not:

| System | Install Command |
|--------|----------------|
| Mac | `brew install python3` (install Homebrew first from https://brew.sh if needed) |
| Windows | Download from https://python.org → Install → CHECK "Add to PATH" |
| Linux (Ubuntu) | `sudo apt update && sudo apt install python3 python3-pip python3-venv` |

**Verify:**
```bash
python3 --version
pip3 --version
```

Both should print version numbers.

### Exercise 0.3: Your First Python Command

Python has an **interactive mode** where you type one line and immediately see the result:

```bash
python3
```

You'll see:
```
Python 3.11.5 (default, ...)
>>> 
```

The `>>>` is Python's prompt. Type these:

```python
>>> 2 + 3
5

>>> "Hello " + "Siddharth"
'Hello Siddharth'

>>> len("Kubernetes")
10

>>> print("I am learning AI for SRE!")
I am learning AI for SRE!

>>> exit()
```

`exit()` takes you back to the regular terminal.

### Exercise 0.4: Your First Python File

Instead of typing one line at a time, you can save commands in a **file** and run the whole thing.

```bash
# Make sure you're in the week0 folder
cd ~/sre-ai-guide/week0
```

Create a file called `hello.py`. You need a text editor. The simplest options:

```bash
# Option 1: nano (built into Mac/Linux)
nano hello.py

# Option 2: VS Code (if installed)
code hello.py
```

Type this into the file:

```python
# hello.py — My first Python program
print("=== SRE AI Guide ===")
print("Student: Siddharth")
print("Role: SRE at Visa")
print("Stack: Thanos, Grafana, Splunk, ClickHouse, OTel, K8s, AWS")
print("")
print("Today's date:", "March 2026")
print("Week: 0 — Getting Started")
print("Status: Learning! 🚀")
```

Save and exit (in nano: `Ctrl+O` to save, `Ctrl+X` to exit).

Run it:
```bash
python3 hello.py
```

You should see your information printed. **Congratulations — you just wrote and ran a program.**

## Practice (10 min)

Create a file called `system_info.py` that prints:

1. Your name
2. How many services you monitor (just pick a number)
3. The result of `24 * 365` (hours in a year)
4. The message "That's how many hours our services need to be up!"

Expected output:
```
Name: Siddharth
Services monitored: 12
Hours in a year: 8760
That's how many hours our services need to be up!
```

Hint: `print("Hours in a year:", 24 * 365)`

---

# Week 1: Python from Zero

## Learn (10 min)

### Variables — Naming Things

A variable is a **name that holds a value**. Like a labeled box.

```python
name = "Siddharth"          # A text value (string)
pods_running = 47            # A number (integer)
error_rate = 4.7             # A decimal number (float)
is_healthy = True            # A yes/no value (boolean)
```

Why do we need variables? Because we reuse values:

```python
service = "payment-gateway"
print("Checking:", service)
print("Service", service, "is degraded")
print("Alert for", service, "acknowledged")
```

Without variables, you'd type "payment-gateway" three times and risk typos.

### Strings — Working with Text

Strings are text wrapped in quotes. Most SRE work involves strings — log messages, service names, alert descriptions.

```python
alert = "ErrorRateHigh on payment-gateway"

# Length
print(len(alert))           # 36

# Uppercase
print(alert.upper())        # ERRORRATEHIGH ON PAYMENT-GATEWAY

# Check if something is inside
print("payment" in alert)   # True
print("redis" in alert)     # False

# Split into parts
parts = alert.split(" ")
print(parts)                # ['ErrorRateHigh', 'on', 'payment-gateway']

# f-strings — the BEST way to build text with variables
service = "payment-gateway"
error_rate = 4.7
print(f"Service {service} has error rate {error_rate}%")
# Output: Service payment-gateway has error rate 4.7%
```

**SRE connection:** Every log line is a string. Every alert message is a string. Every PromQL query you write is a string. Python lets you build, search, and transform them.

### Numbers and Math

```python
pods_total = 5
pods_healthy = 3
pods_failing = pods_total - pods_healthy    # 2

health_percentage = (pods_healthy / pods_total) * 100   # 60.0

print(f"{pods_healthy}/{pods_total} pods healthy ({health_percentage}%)")
# Output: 3/5 pods healthy (60.0%)
```

### Print and Input

```python
# Output
print("Hello")                    # Prints text
print("Pods:", 5)                 # Prints text and a number
print(f"Rate: {4.7}%")           # Prints formatted text

# Input (asks you to type something)
name = input("What is your name? ")
print(f"Hello, {name}!")
```

## Do (30 min)

### Exercise 1.1: Variables for Your SRE World

Create `week1/sre_variables.py`:

```python
# week1/sre_variables.py — Variables that describe your SRE world

# === YOUR SERVICES ===
service_name = "payment-gateway"
namespace = "payments"
cluster = "visa-prod-us-east-1"
team = "vda-platform"

# === CURRENT STATE ===
pods_total = 5
pods_running = 3
pods_failing = 2
error_rate = 4.7
p99_latency_ms = 2100
slo_target = 99.9

# === CALCULATIONS ===
pod_health_pct = (pods_running / pods_total) * 100
slo_current = 100 - error_rate
slo_breach = slo_current < slo_target

# === REPORT ===
print("=" * 50)
print(f"SERVICE HEALTH REPORT")
print("=" * 50)
print(f"Service:    {service_name}")
print(f"Namespace:  {namespace}")
print(f"Cluster:    {cluster}")
print(f"Team:       {team}")
print()
print(f"Pods:       {pods_running}/{pods_total} running ({pod_health_pct}%)")
print(f"Error rate: {error_rate}%")
print(f"P99 latency: {p99_latency_ms}ms")
print()
print(f"SLO target:  {slo_target}%")
print(f"SLO current: {slo_current}%")
print(f"SLO breach:  {'🔴 YES' if slo_breach else '🟢 NO'}")
print("=" * 50)
```

Run it:
```bash
cd ~/sre-ai-guide
mkdir -p week1
# Create the file using your text editor, then:
python3 week1/sre_variables.py
```

Expected output:
```
==================================================
SERVICE HEALTH REPORT
==================================================
Service:    payment-gateway
Namespace:  payments
Cluster:    visa-prod-us-east-1
Team:       vda-platform

Pods:       3/5 running (60.0%)
Error rate: 4.7%
P99 latency: 2100ms

SLO target:  99.9%
SLO current: 95.3%
SLO breach:  🔴 YES
==================================================
```

### Exercise 1.2: String Operations on Log Lines

Create `week1/log_parser.py`:

```python
# week1/log_parser.py — Parse a log line like you would at Visa

# A real-looking log line from payment-gateway
log_line = "2024-10-15T14:23:01Z ERROR payment-gateway pod/payment-gw-def34 java.lang.OutOfMemoryError: Java heap space at BatchReconciliation.loadAllTransactions:142"

print("=== LOG LINE ANALYSIS ===")
print(f"Full line: {log_line}")
print(f"Length: {len(log_line)} characters")
print()

# Split by space to get parts
parts = log_line.split(" ")
timestamp = parts[0]
level = parts[1]
service = parts[2]
pod = parts[3]

print(f"Timestamp: {timestamp}")
print(f"Level:     {level}")
print(f"Service:   {service}")
print(f"Pod:       {pod}")
print()

# Check for known error patterns
is_oom = "OutOfMemoryError" in log_line
is_crash = "CrashLoop" in log_line
is_timeout = "timeout" in log_line.lower()

print(f"OOM detected:     {'✅ YES' if is_oom else '❌ No'}")
print(f"Crash detected:   {'✅ YES' if is_crash else '❌ No'}")
print(f"Timeout detected: {'✅ YES' if is_timeout else '❌ No'}")
print()

# Extract the error message (everything after the pod name)
error_msg = " ".join(parts[4:])
print(f"Error message: {error_msg}")

# SRE severity assessment
if is_oom:
    severity = "P2 — Memory exhaustion, pod crashing"
elif is_crash:
    severity = "P2 — Pod in crash loop"
elif is_timeout:
    severity = "P3 — Service timeout"
elif level == "ERROR":
    severity = "P3 — Application error"
else:
    severity = "P4 — Informational"

print(f"Severity: {severity}")
```

Run it and verify the output makes sense.

### Exercise 1.3: User Input — Interactive SRE Tool

Create `week1/sre_calculator.py`:

```python
# week1/sre_calculator.py — Interactive SLO calculator

print("=== SLO BUDGET CALCULATOR ===")
print()

# Get input from user
slo_str = input("Enter your SLO target (e.g., 99.9): ")
slo_target = float(slo_str)     # Convert text to a decimal number

period = input("Time period (monthly/quarterly/yearly): ")

# Calculate error budget
error_budget_pct = 100 - slo_target

# Calculate allowed downtime
if period == "monthly":
    total_minutes = 30 * 24 * 60    # 43,200 minutes
elif period == "quarterly":
    total_minutes = 90 * 24 * 60    # 129,600 minutes
elif period == "yearly":
    total_minutes = 365 * 24 * 60   # 525,600 minutes
else:
    print(f"Unknown period: {period}")
    total_minutes = 30 * 24 * 60

allowed_downtime_min = total_minutes * (error_budget_pct / 100)

print()
print(f"SLO target:       {slo_target}%")
print(f"Error budget:     {error_budget_pct}%")
print(f"Period:           {period}")
print(f"Total minutes:    {total_minutes:,}")
print(f"Allowed downtime: {allowed_downtime_min:.1f} minutes")
print(f"                  ({allowed_downtime_min/60:.1f} hours)")
```

Run it and try different inputs: `99.9`, `99.99`, `99.95` with different periods.

## Practice (10 min)

Create `week1/alert_builder.py` that:
1. Asks the user for: service name, error rate, pod count
2. Determines severity: error_rate > 5 = P1, > 1 = P2, > 0.5 = P3, else P4
3. Prints a formatted alert message

---

# Week 2: Python Data Structures & Logic

## Learn (10 min)

### Lists — Collections of Things

A list holds multiple values in order. Think: a list of your pods, a list of alerts, a list of services.

```python
# A list of services you monitor
services = ["payment-gateway", "auth-service", "fraud-detection", "notification-service"]

print(services[0])          # payment-gateway (first item, index 0)
print(services[-1])         # notification-service (last item)
print(len(services))        # 4

# Add to the list
services.append("card-network-gateway")
print(len(services))        # 5

# Loop through every item
for service in services:
    print(f"  Checking: {service}")
```

### Dictionaries — Key-Value Pairs

A dictionary maps names to values. Think: a pod's properties, an alert's fields, a service's metrics.

```python
# A service as a dictionary
service = {
    "name": "payment-gateway",
    "status": "degraded",
    "error_rate": 4.7,
    "pods_total": 5,
    "pods_running": 3,
    "namespace": "payments"
}

print(service["name"])         # payment-gateway
print(service["error_rate"])   # 4.7

# Add a new field
service["p99_ms"] = 2100

# Loop through all key-value pairs
for key, value in service.items():
    print(f"  {key}: {value}")
```

### If/Else — Making Decisions

```python
error_rate = 4.7

if error_rate > 5:
    severity = "P1"
    action = "PAGE immediately"
elif error_rate > 1:
    severity = "P2"
    action = "PAGE within 5 minutes"
elif error_rate > 0.1:
    severity = "P3"
    action = "Alert, no page"
else:
    severity = "P4"
    action = "Review next business day"

print(f"Error rate {error_rate}% → {severity}: {action}")
```

### Functions — Reusable Blocks

A function is a named block of code you can call whenever you need it:

```python
def classify_alert(error_rate):
    """Classify an alert based on error rate."""
    if error_rate > 5:
        return "P1"
    elif error_rate > 1:
        return "P2"
    elif error_rate > 0.1:
        return "P3"
    else:
        return "P4"

# Use it multiple times
print(classify_alert(4.7))    # P2
print(classify_alert(0.05))   # P4
print(classify_alert(12.3))   # P1
```

## Do (30 min)

### Exercise 2.1: Service Inventory

Create `week2/service_inventory.py`:

```python
# week2/service_inventory.py — Your actual Visa services as data structures

# Each service is a dictionary
services = [
    {
        "name": "payment-gateway",
        "namespace": "payments",
        "status": "degraded",
        "pods_total": 5,
        "pods_running": 3,
        "error_rate": 4.7,
        "p99_ms": 2100,
        "last_deploy": "v2.3.1 — 20 min ago",
        "slo": 99.9,
    },
    {
        "name": "auth-service",
        "namespace": "auth",
        "status": "healthy",
        "pods_total": 4,
        "pods_running": 4,
        "error_rate": 0.01,
        "p99_ms": 42,
        "last_deploy": "v1.8.0 — 3 days ago",
        "slo": 99.99,
    },
    {
        "name": "fraud-detection",
        "namespace": "risk",
        "status": "healthy",
        "pods_total": 6,
        "pods_running": 6,
        "error_rate": 0.05,
        "p99_ms": 230,
        "last_deploy": "v3.1.2 — 1 day ago",
        "slo": 99.5,
    },
    {
        "name": "notification-service",
        "namespace": "comms",
        "status": "healthy",
        "pods_total": 3,
        "pods_running": 3,
        "error_rate": 0.02,
        "p99_ms": 55,
        "last_deploy": "v2.0.1 — 5 days ago",
        "slo": 99.0,
    },
]


def classify_severity(error_rate):
    """Classify alert severity based on error rate."""
    if error_rate > 5:
        return "P1", "🔴"
    elif error_rate > 1:
        return "P2", "🟠"
    elif error_rate > 0.1:
        return "P3", "🟡"
    else:
        return "P4", "🟢"


def check_slo(service):
    """Check if a service is breaching its SLO."""
    current = 100 - service["error_rate"]
    target = service["slo"]
    return current < target


# === DASHBOARD ===
print("=" * 70)
print(f"{'SERVICE DASHBOARD':^70}")
print("=" * 70)
print()

healthy_count = 0
degraded_count = 0
breaching_slo = []

for svc in services:
    severity, icon = classify_severity(svc["error_rate"])
    slo_breach = check_slo(svc)
    pods_str = f"{svc['pods_running']}/{svc['pods_total']}"
    
    print(f"  {icon} {svc['name']:<25} {svc['status']:<12} "
          f"Pods: {pods_str:<6} Error: {svc['error_rate']:<6}% "
          f"P99: {svc['p99_ms']}ms  [{severity}]")
    
    if svc["status"] == "healthy":
        healthy_count += 1
    else:
        degraded_count += 1
    
    if slo_breach:
        breaching_slo.append(svc["name"])

print()
print("-" * 70)
print(f"  Summary: {healthy_count} healthy, {degraded_count} degraded")

if breaching_slo:
    print(f"  ⚠️  SLO breaches: {', '.join(breaching_slo)}")
else:
    print(f"  ✅ All services within SLO")
print("=" * 70)
```

### Exercise 2.2: Alert Processing Pipeline

Create `week2/alert_processor.py`:

```python
# week2/alert_processor.py — Process a batch of alerts like PagerDuty would

alerts = [
    {"name": "ErrorRateHigh", "service": "payment-gateway", "value": 4.7, "severity": "critical"},
    {"name": "PodCrashLoopBackOff", "service": "payment-gateway", "value": 47, "severity": "critical"},
    {"name": "PodCrashLoopBackOff", "service": "payment-gateway", "value": 32, "severity": "critical"},
    {"name": "LatencyP99High", "service": "payment-gateway", "value": 2100, "severity": "warning"},
    {"name": "CertExpiryWarning", "service": "auth-service", "value": 14, "severity": "warning"},
    {"name": "DiskUsageHigh", "service": "monitoring", "value": 82, "severity": "warning"},
]


def group_by_service(alert_list):
    """Group alerts by service name."""
    groups = {}
    for alert in alert_list:
        svc = alert["service"]
        if svc not in groups:
            groups[svc] = []
        groups[svc].append(alert)
    return groups


def find_most_severe(alert_list):
    """Find the most severe alert in a list."""
    severity_order = {"critical": 0, "warning": 1, "info": 2}
    most_severe = alert_list[0]
    for alert in alert_list:
        if severity_order.get(alert["severity"], 3) < severity_order.get(most_severe["severity"], 3):
            most_severe = alert
    return most_severe


# === PROCESS ===
print(f"Processing {len(alerts)} alerts...\n")

groups = group_by_service(alerts)

for service, service_alerts in groups.items():
    worst = find_most_severe(service_alerts)
    
    print(f"📋 {service} — {len(service_alerts)} alert(s)")
    print(f"   Worst: {worst['name']} ({worst['severity']})")
    
    for a in service_alerts:
        icon = "🔴" if a["severity"] == "critical" else "🟡"
        print(f"   {icon} {a['name']}: {a['value']}")
    print()

# Deduplication: same alert_name + service = same root cause
unique_alerts = {}
for alert in alerts:
    key = f"{alert['name']}_{alert['service']}"
    if key not in unique_alerts:
        unique_alerts[key] = alert

print(f"Raw alerts: {len(alerts)}")
print(f"After dedup: {len(unique_alerts)}")
print(f"Incident groups: {len(groups)}")
```

## Practice (10 min)

Add a function `estimate_impact(service_name, error_rate)` that returns:
- "Revenue impact" if service is payment-gateway and error_rate > 1
- "User-facing impact" if error_rate > 0.5
- "Internal only" otherwise

Call it for each service group and add the impact to the output.

---

# Week 3: Python for SRE

## Learn (10 min)

### Files — Reading and Writing Data

SRE work involves files constantly — config files, log files, JSON responses.

```python
# Write a file
with open("alert.txt", "w") as f:
    f.write("ErrorRateHigh on payment-gateway\n")
    f.write("PodCrashLoopBackOff on payment-gw-def34\n")

# Read a file
with open("alert.txt", "r") as f:
    content = f.read()
    print(content)

# Read line by line
with open("alert.txt", "r") as f:
    for line in f:
        print(f"  Processing: {line.strip()}")
```

### JSON — The Language of APIs

JSON is how APIs send and receive data. It looks like Python dictionaries:

```python
import json

# Python dict → JSON string
service = {"name": "payment-gateway", "status": "degraded", "error_rate": 4.7}
json_str = json.dumps(service, indent=2)
print(json_str)

# JSON string → Python dict
data = json.loads('{"name": "auth-service", "status": "healthy"}')
print(data["name"])     # auth-service

# Read JSON file
with open("service.json", "r") as f:
    data = json.load(f)

# Write JSON file
with open("output.json", "w") as f:
    json.dump(service, f, indent=2)
```

### HTTP Requests — Talking to APIs

Every AI API, every monitoring tool, every cloud service speaks HTTP.

```python
import requests    # You may need: pip3 install requests

# GET request (fetch data)
response = requests.get("https://httpbin.org/json")
print(response.status_code)    # 200
print(response.json())         # The response as a Python dict

# POST request (send data)
response = requests.post(
    "https://httpbin.org/post",
    json={"query": "rate(http_requests_total[5m])"}
)
print(response.json())
```

### pip and Virtual Environments

`pip` installs Python packages (libraries other people wrote that you can use).

```bash
# Install a package
pip3 install requests

# Create an isolated environment (keeps your project clean)
python3 -m venv venv
source venv/bin/activate      # Mac/Linux
# venv\Scripts\activate       # Windows

# Now install inside the environment
pip install requests anthropic
pip list                       # See what's installed

# When done
deactivate
```

## Do (30 min)

### Exercise 3.1: JSON Alert File

Create `week3/json_alerts.py`:

```python
# week3/json_alerts.py — Work with alerts as JSON data

import json

# Simulated alert payload (like what PagerDuty sends)
alerts = [
    {
        "id": "alert-001",
        "name": "ErrorRateHigh",
        "service": "payment-gateway",
        "severity": "critical",
        "message": "Error rate 4.7% exceeds threshold 1%",
        "timestamp": "2024-10-15T14:23:00Z",
        "labels": {"namespace": "payments", "team": "vda-platform"},
        "value": 4.7
    },
    {
        "id": "alert-002",
        "name": "PodCrashLoopBackOff",
        "service": "payment-gateway",
        "severity": "critical",
        "message": "Pod payment-gw-def34 restarted 47 times",
        "timestamp": "2024-10-15T14:23:05Z",
        "labels": {"namespace": "payments", "pod": "payment-gw-def34"},
        "value": 47
    },
    {
        "id": "alert-003",
        "name": "CertExpiryWarning",
        "service": "auth-service",
        "severity": "warning",
        "message": "TLS certificate expires in 14 days",
        "timestamp": "2024-10-15T14:00:00Z",
        "labels": {"namespace": "auth"},
        "value": 14
    }
]

# Save to a file
with open("week3/alerts.json", "w") as f:
    json.dump(alerts, f, indent=2)
print(f"✅ Saved {len(alerts)} alerts to alerts.json")

# Read it back
with open("week3/alerts.json", "r") as f:
    loaded = json.load(f)

# Process
print(f"\n=== ALERT SUMMARY ===")
for alert in loaded:
    icon = "🔴" if alert["severity"] == "critical" else "🟡"
    team = alert["labels"].get("team", "unknown")
    print(f"  {icon} [{alert['id']}] {alert['name']} on {alert['service']}")
    print(f"     {alert['message']}")
    print(f"     Team: {team} | Time: {alert['timestamp']}")
    print()

# Filter: only critical alerts
critical = [a for a in loaded if a["severity"] == "critical"]
print(f"Critical alerts: {len(critical)} of {len(loaded)}")

# Filter: only payment-gateway
payment = [a for a in loaded if a["service"] == "payment-gateway"]
print(f"Payment-gateway alerts: {len(payment)} of {len(loaded)}")
```

### Exercise 3.2: HTTP Request to a Real API

Create `week3/first_api_call.py`:

```python
# week3/first_api_call.py — Make an HTTP request

import requests
import json

# Test with a public API first
print("=== Testing HTTP Request ===")
response = requests.get("https://httpbin.org/get")
print(f"Status: {response.status_code}")
print(f"Headers we sent: {json.dumps(dict(response.json()['headers']), indent=2)}")

# Simulating what a Prometheus query looks like as an API call
# (This is the structure — you'd point at your real Thanos endpoint at work)
print("\n=== PromQL API Request Structure ===")
thanos_url = "http://thanos-query.monitoring:9090"    # Your Thanos endpoint
query = 'rate(http_requests_total{service="payment-gateway"}[5m])'

print(f"Endpoint: {thanos_url}/api/v1/query")
print(f"Method: GET")
print(f"Parameter: query={query}")

# What the request would look like:
request_example = {
    "url": f"{thanos_url}/api/v1/query",
    "params": {"query": query},
    "headers": {"Accept": "application/json"}
}
print(f"\nFull request:")
print(json.dumps(request_example, indent=2))

# What a typical Prometheus response looks like:
mock_response = {
    "status": "success",
    "data": {
        "resultType": "vector",
        "result": [
            {
                "metric": {"__name__": "http_requests_total", "service": "payment-gateway", "status": "200"},
                "value": [1697376180, "1234.56"]
            },
            {
                "metric": {"__name__": "http_requests_total", "service": "payment-gateway", "status": "500"},
                "value": [1697376180, "58.73"]
            }
        ]
    }
}

print(f"\nMock Prometheus response:")
for result in mock_response["data"]["result"]:
    status_code = result["metric"]["status"]
    rate = float(result["value"][1])
    print(f"  Status {status_code}: {rate:.2f} req/s")
```

### Exercise 3.3: Environment Setup for AI Work

Create `week3/setup_ai_env.sh`:

```bash
#!/bin/bash
# week3/setup_ai_env.sh — Set up your AI development environment

echo "=== Setting up AI for SRE environment ==="

# Create project structure
mkdir -p ~/sre-ai-guide/{week0,week1,week2,week3}
cd ~/sre-ai-guide

# Create virtual environment
python3 -m venv venv
source venv/bin/activate

# Install packages we'll need
pip install anthropic          # Claude AI API
pip install openai             # OpenAI API (for comparison)
pip install requests           # HTTP requests
pip install python-dotenv      # Environment variable management

# Create .env file for API keys (NEVER commit this to git!)
if [ ! -f .env ]; then
    echo "# API Keys — NEVER share these or commit to git" > .env
    echo "ANTHROPIC_API_KEY=your-key-here" >> .env
    echo "# OPENAI_API_KEY=your-key-here" >> .env
    echo ""
    echo "⚠️  Created .env file. Edit it and add your real API key."
    echo "   Get a key from: https://console.anthropic.com/"
else
    echo "✅ .env file already exists"
fi

# Create .gitignore
echo "venv/" > .gitignore
echo ".env" >> .gitignore
echo "__pycache__/" >> .gitignore

# Verify installation
python3 -c "
import anthropic
import requests
from dotenv import load_dotenv
print('✅ All packages installed successfully')
print(f'   anthropic version: {anthropic.__version__}')
"

echo ""
echo "=== Setup complete! ==="
echo "To activate the environment in the future, run:"
echo "  cd ~/sre-ai-guide && source venv/bin/activate"
```

Run it:
```bash
chmod +x week3/setup_ai_env.sh
bash week3/setup_ai_env.sh
```

## Practice (10 min)

Create `week3/verify_setup.py` that:
1. Loads the `.env` file using `dotenv`
2. Checks if the Anthropic API key is set (not "your-key-here")
3. Prints ✅ or ❌ for each check
4. If the key is real, makes a test call to Claude: "Say hello in one sentence"

---

# PHASE 1: AI MEETS YOUR SRE STACK

*Now that you can write Python, let's see how AI directly impacts every tool in your daily workflow.*

---

# Week 4: AI Fundamentals — What LLMs Are & Your First API Call

## Learn (10 min)

### What is an LLM?

A Large Language Model (LLM) is software trained on billions of pages of text. It learned patterns in language so deeply that it can:

- **Generate** text (write code, docs, queries)
- **Analyze** text (parse logs, classify alerts)
- **Transform** text (translate Splunk to ClickHouse SQL, PromQL to English)
- **Reason** about text (diagnose issues from log patterns)

**Think of it this way:** Imagine someone who read every runbook, every Stack Overflow answer, every Kubernetes doc, every incident report ever written. They can't recall specific facts perfectly, but they understand patterns incredibly well. That's roughly what an LLM does.

### How It Works (5-Second Version)

1. You send text (a "prompt") to the model
2. The model predicts the best next words, one at a time
3. It returns the generated text

That's it. Everything in this guide — agents, RAG, MCP — builds on this simple loop.

### Models You'll Use

| Model | Speed | Cost | Use For |
|-------|-------|------|---------|
| Claude Haiku | Very fast (~0.5s) | Very cheap ($0.001) | Alert classification, quick checks |
| Claude Sonnet | Fast (~2s) | Moderate ($0.01) | Investigation, code generation, analysis |
| Claude Opus | Slower (~5s) | Expensive ($0.05) | Complex reasoning, system design |

**For 90% of SRE work, Sonnet is the sweet spot.** Fast enough for interactive use, smart enough for complex analysis.

### Tokens = The Currency of AI

LLMs don't read words — they read **tokens** (roughly ¾ of a word).

```
"kubectl get pods"        → 4 tokens
"CrashLoopBackOff"        → 5 tokens  
"payment-gateway"         → 4 tokens
A 100-line log file       → ~2,000 tokens
A full runbook page       → ~1,000 tokens
```

You pay per token: input tokens (what you send) + output tokens (what you get back).

**SRE cost math:**
- Ask Claude to analyze a 100-line log file and explain the error
- Input: ~2,000 tokens ($0.006), Output: ~500 tokens ($0.0075)
- Total: ~$0.01 per analysis
- 50 analyses per day = $0.50/day = $15/month

That's nothing compared to the engineering time it saves.

## Do (30 min)

### Exercise 4.1: Your First Claude API Call

Make sure you've completed Week 3's setup (venv + API key in `.env`).

Create `week4/first_call.py`:

```python
# week4/first_call.py — Your first conversation with Claude

import os
from dotenv import load_dotenv
import anthropic

# Load your API key from .env file
load_dotenv()
client = anthropic.Anthropic()  # Automatically reads ANTHROPIC_API_KEY

# === CALL 1: Simple question ===
print("=== First API Call ===\n")

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=200,
    messages=[
        {"role": "user", "content": "What does OOMKilled mean in Kubernetes? Explain in 2 sentences."}
    ]
)

# The response has structured data
print(f"Claude says: {response.content[0].text}")
print(f"\nTokens used: {response.usage.input_tokens} in + {response.usage.output_tokens} out")
print(f"Stop reason: {response.stop_reason}")

# === CALL 2: With a system prompt (sets Claude's role) ===
print("\n\n=== With System Prompt ===\n")

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=300,
    system="You are a senior SRE at Visa who monitors payment services using Thanos, Grafana, Splunk, and ClickHouse. Give practical, specific answers. Include actual commands when relevant.",
    messages=[
        {"role": "user", "content": "A pod named payment-gw-def34 has been OOMKilled 47 times. What are my immediate steps?"}
    ]
)

print(f"Claude (as SRE): {response.content[0].text}")
print(f"\nTokens: {response.usage.input_tokens} in + {response.usage.output_tokens} out")
```

### Exercise 4.2: Temperature Experiment

Create `week4/temperature.py`:

```python
# week4/temperature.py — See how temperature affects responses

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

question = "Suggest a PromQL query to check if payment-gateway error rate is above 1%."

for temp in [0.0, 0.5, 1.0]:
    print(f"\n{'=' * 50}")
    print(f"Temperature: {temp}")
    print(f"{'=' * 50}")
    
    # Run the same question twice at each temperature
    for run in [1, 2]:
        response = client.messages.create(
            model="claude-sonnet-4-5-20250514",
            max_tokens=150,
            temperature=temp,
            messages=[{"role": "user", "content": question}]
        )
        print(f"\n  Run {run}: {response.content[0].text[:150]}...")

print("\n\n💡 Notice:")
print("  temp=0.0 → Same answer both times (deterministic)")
print("  temp=0.5 → Slightly different")
print("  temp=1.0 → Very different each time")
print("  For SRE work, always use 0.0 to 0.3")
```

### Exercise 4.3: Cost Calculator

Create `week4/cost_calculator.py`:

```python
# week4/cost_calculator.py — Track what your AI usage costs

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

# Pricing per million tokens (approximate, check docs for current)
PRICING = {
    "claude-sonnet-4-5-20250514": {"input": 3.0, "output": 15.0},
    "claude-haiku-4-5-20241022": {"input": 0.25, "output": 1.25},
}

def ask_and_track(model, question, system=None):
    """Ask Claude a question and track the cost."""
    kwargs = {
        "model": model,
        "max_tokens": 500,
        "temperature": 0,
        "messages": [{"role": "user", "content": question}]
    }
    if system:
        kwargs["system"] = system
    
    response = client.messages.create(**kwargs)
    
    # Calculate cost
    pricing = PRICING.get(model, PRICING["claude-sonnet-4-5-20250514"])
    cost = (response.usage.input_tokens * pricing["input"] + 
            response.usage.output_tokens * pricing["output"]) / 1_000_000
    
    return {
        "answer": response.content[0].text,
        "input_tokens": response.usage.input_tokens,
        "output_tokens": response.usage.output_tokens,
        "cost_usd": cost
    }


# Test with both models
question = "What PromQL query shows the 99th percentile latency for payment-gateway over the last hour?"
system = "You are an SRE. Respond with just the PromQL query and a one-line explanation."

print("=== Model Cost Comparison ===\n")

for model_name, model_id in [("Sonnet", "claude-sonnet-4-5-20250514"), 
                               ("Haiku", "claude-haiku-4-5-20241022")]:
    result = ask_and_track(model_id, question, system)
    
    print(f"--- {model_name} ---")
    print(f"  Answer: {result['answer'][:120]}...")
    print(f"  Tokens: {result['input_tokens']} in + {result['output_tokens']} out")
    print(f"  Cost:   ${result['cost_usd']:.6f}")
    print()

# Daily cost estimate
daily_queries = 50
print(f"\n📊 Daily cost estimate ({daily_queries} queries/day):")
for model_name, price_per_query in [("Sonnet", 0.01), ("Haiku", 0.001)]:
    daily = daily_queries * price_per_query
    monthly = daily * 22  # work days
    print(f"  {model_name}: ${daily:.2f}/day, ${monthly:.2f}/month")
```

## Practice (10 min)

Create `week4/sre_assistant.py` — a loop that keeps asking you questions and sends them to Claude with an SRE system prompt. Type "quit" to exit.

```python
while True:
    question = input("\nYou: ")
    if question.lower() == "quit":
        break
    # Send to Claude with SRE system prompt
    # Print the response
```

---

# Week 5: AI for PromQL — Generate, Debug, Explain Queries

## Learn (10 min)

### Why AI + PromQL is a Game-Changer

You write PromQL queries every day against Thanos. Some are easy, some make your head spin. AI can:

1. **Generate:** "Give me a PromQL query for the 99th percentile latency of payment-gateway, grouped by pod"
2. **Debug:** "This query returns empty. Why?" → AI spots the wrong label name
3. **Explain:** Paste a complex query → AI explains it in plain English
4. **Translate:** "Convert this Splunk query to PromQL"
5. **Optimize:** "This query is slow against Thanos. How can I make it faster?"

### The Key Insight

A good system prompt turns Claude into a PromQL expert who knows YOUR specific environment:

```python
system = """You are an SRE PromQL expert working with Thanos at Visa.

Environment:
- Thanos query frontend with multi-cluster federation
- Key metrics: http_requests_total, http_request_duration_seconds, 
  kube_pod_status_phase, container_memory_usage_bytes
- Common labels: service, namespace, cluster, pod, status_code
- Naming convention: visa_vda_ prefix for custom metrics

When writing PromQL:
- Always include {namespace="payments"} for payment queries
- Use rate() over [5m] as default window
- Consider Thanos deduplication with max_over_time for gaps
- Prefer histogram_quantile for latency percentiles
"""
```

With this system prompt, Claude understands your environment and writes queries that actually work.

## Do (30 min)

### Exercise 5.1: PromQL Generator

Create `week5/promql_generator.py`:

```python
# week5/promql_generator.py — Ask questions, get PromQL queries

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are an expert PromQL consultant for an SRE team using Thanos (multi-cluster Prometheus) at Visa.

Environment details:
- Thanos query frontend at thanos-query.monitoring:9090
- Clusters: visa-prod-us-east-1, visa-prod-us-west-2, visa-prod-eu-west-1
- Key services: payment-gateway, auth-service, fraud-detection, notification-service
- Namespaces: payments, auth, risk, comms, monitoring
- Standard metrics available:
  - http_requests_total{service, namespace, status_code, method, cluster}
  - http_request_duration_seconds{service, namespace, le, cluster} (histogram)
  - kube_pod_status_phase{pod, namespace, phase, cluster}
  - kube_pod_container_status_restarts_total{pod, namespace, container, cluster}
  - container_memory_usage_bytes{pod, namespace, container, cluster}
  - container_cpu_usage_seconds_total{pod, namespace, container, cluster}
  - up{job, namespace, cluster}

When answering:
1. Write the exact PromQL query
2. Explain each part briefly
3. Mention any Thanos-specific considerations (dedup, store lag)
4. If the question is ambiguous, state your assumptions
"""

# Questions that match your daily work
questions = [
    "What is the current error rate for payment-gateway across all clusters?",
    "Show me the p99 latency for payment-gateway over the last hour, broken down by cluster",
    "Which pods in the payments namespace have restarted more than 5 times in the last hour?",
    "What's the memory utilization percentage for all payment-gateway pods?",
    "Create an alert rule: fire if payment-gateway error rate exceeds 1% for 5 minutes",
]

for i, question in enumerate(questions, 1):
    print(f"\n{'=' * 70}")
    print(f"Question {i}: {question}")
    print(f"{'=' * 70}\n")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=500,
        temperature=0,
        system=SYSTEM,
        messages=[{"role": "user", "content": question}]
    )
    
    print(response.content[0].text)
    print(f"\n  [Tokens: {response.usage.input_tokens + response.usage.output_tokens}]")
```

### Exercise 5.2: PromQL Debugger

Create `week5/promql_debugger.py`:

```python
# week5/promql_debugger.py — Paste a broken query, get it fixed

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are a PromQL debugging expert for Thanos.

When the user gives you a PromQL query and describes the problem:
1. Identify the specific issue
2. Show the corrected query
3. Explain what was wrong and why the fix works
4. If multiple issues exist, list all of them

Common issues in this environment:
- Wrong label names (service vs job)
- Missing namespace selector (causes cross-namespace results)
- rate() on a gauge instead of counter
- histogram_quantile missing the le label
- Thanos store lag causing missing recent data
"""

# Broken queries to debug
debug_cases = [
    {
        "query": 'rate(http_requests_total{service="payment-gw"}[5m])',
        "problem": "Returns empty results. I know the service is running."
    },
    {
        "query": 'histogram_quantile(0.99, http_request_duration_seconds{service="payment-gateway"})',
        "problem": "Error: parse error — unexpected end of input"
    },
    {
        "query": 'rate(container_memory_usage_bytes{namespace="payments"}[5m])',
        "problem": "Getting weird negative values. Memory shouldn't be negative."
    },
]

for i, case in enumerate(debug_cases, 1):
    print(f"\n{'=' * 70}")
    print(f"Debug Case {i}")
    print(f"{'=' * 70}")
    print(f"  Query:   {case['query']}")
    print(f"  Problem: {case['problem']}")
    print()
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=500,
        temperature=0,
        system=SYSTEM,
        messages=[{
            "role": "user",
            "content": f"Debug this PromQL query:\n\nQuery: {case['query']}\nProblem: {case['problem']}"
        }]
    )
    
    print(response.content[0].text)
```

### Exercise 5.3: PromQL Explainer

Create `week5/promql_explainer.py`:

```python
# week5/promql_explainer.py — Paste a complex query, get plain English explanation

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You explain PromQL queries in plain English for SREs.

For each query:
1. Give a one-sentence summary of what it does
2. Break down each function/operator with a simple explanation
3. Describe what the output looks like (single number? graph? table?)
4. Rate the query complexity: Simple / Medium / Advanced
"""

complex_queries = [
    # Error rate percentage
    """sum(rate(http_requests_total{service="payment-gateway",status_code=~"5.."}[5m])) / sum(rate(http_requests_total{service="payment-gateway"}[5m])) * 100""",
    
    # P99 latency across clusters
    """histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{service="payment-gateway"}[5m])) by (le, cluster))""",
    
    # Pods using more than 90% of their memory limit
    """(container_memory_usage_bytes{namespace="payments"} / on(pod,namespace,container) kube_pod_container_resource_limits{namespace="payments",resource="memory"}) > 0.9""",
    
    # Multi-window burn rate for SLO
    """(sum(rate(http_requests_total{service="payment-gateway",status_code=~"5.."}[1h])) / sum(rate(http_requests_total{service="payment-gateway"}[1h]))) > (14.4 * 0.001) and (sum(rate(http_requests_total{service="payment-gateway",status_code=~"5.."}[5m])) / sum(rate(http_requests_total{service="payment-gateway"}[5m]))) > (14.4 * 0.001)""",
]

for i, query in enumerate(complex_queries, 1):
    print(f"\n{'=' * 70}")
    print(f"Query {i}:")
    print(f"  {query[:90]}{'...' if len(query) > 90 else ''}")
    print(f"{'=' * 70}\n")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=500,
        temperature=0,
        system=SYSTEM,
        messages=[{
            "role": "user",
            "content": f"Explain this PromQL query in plain English:\n\n{query}"
        }]
    )
    
    print(response.content[0].text)
```

## Practice (10 min)

Create `week5/interactive_promql.py` — a loop where you type a question in English and Claude returns the PromQL query. Test it with 3 queries you'd actually use at work.

---

*This is Part 1 of the guide. Upcoming weeks continue with:*
- *Week 6: AI for Grafana*
- *Week 7: AI for Splunk & ClickHouse*
- *Week 8: AI for OpenTelemetry & LGTM*
- *Week 9: AI for Kubernetes*
- *Week 10: AI for AWS & Terraform*
- *Week 11: AI for Incident Response*
- *Weeks 12-19: Building AI-Powered SRE Tools*
- *Weeks 20-25: OpenClaw & Autonomous Agents*
- *Weeks 26-28: Career & Interview Prep*

*Say "next" to continue with Weeks 6-8.*
