# AI for SRE & Observability — Part 3

## Weeks 9–11: Kubernetes, AWS/Terraform, Incident Response

*Each week: Learn the Tool from Scratch → Then AI Integration*

---

# Week 9: Kubernetes & AI

*Session 1: K8s from scratch. Session 2: AI for K8s.*

---

## Session 1: Kubernetes from Scratch

### Learn (15 min)

#### What Problem Does Kubernetes Solve?

Imagine you have a payment-gateway service. In the old world:

```
OLD WAY:
  1. Buy a server
  2. Install your app on it
  3. Server dies at 3 AM → app is down → customers can't pay
  4. You SSH in, restart it, pray
```

Kubernetes (K8s) solves this:

```
KUBERNETES WAY:
  1. Tell K8s: "I want 5 copies of payment-gateway running"
  2. K8s finds 5 machines, starts your app on each
  3. One copy dies → K8s automatically starts a new one
  4. Traffic spike → K8s can add more copies
  5. You sleep through the night
```

K8s is a **container orchestrator** — it manages where your apps run, how many copies exist, and restarts them when they fail.

#### Key Concepts (Building Blocks)

Think of K8s like a city:

```
CLUSTER = The City
├── NODE = A Building (a physical/virtual machine)
│   ├── POD = An Apartment (smallest unit, runs your app)
│   │   └── CONTAINER = A Room (the actual process)
│   ├── POD
│   └── POD
├── NODE
│   ├── POD
│   └── POD
└── NODE
    └── POD
```

**Pod:** The smallest thing K8s manages. A pod runs one (sometimes more) containers. When you say "my pod crashed," you mean the container inside it crashed.

**Deployment:** A blueprint that says "I want 5 pods of payment-gateway version 2.3.1." K8s ensures exactly 5 are running at all times.

**Service:** A stable network address for your pods. Pods come and go (they get new IPs when restarted), but the Service address stays the same.

**Namespace:** A folder for organizing resources. `payments` namespace has payment-gateway pods. `auth` namespace has auth-service pods. Keeps things tidy.

**ConfigMap / Secret:** Configuration data. ConfigMap = non-sensitive settings. Secret = passwords, API keys (stored encrypted).

```
Your Setup at Visa:
┌─────────────────────────────────────────────┐
│ CLUSTER: visa-prod-us-east-1                │
│                                             │
│ Namespace: payments                         │
│ ├── Deployment: payment-gateway (5 replicas)│
│ │   ├── Pod: payment-gw-abc12              │
│ │   ├── Pod: payment-gw-def34  ← OOMKilled │
│ │   ├── Pod: payment-gw-ghi56  ← OOMKilled │
│ │   ├── Pod: payment-gw-jkl78              │
│ │   └── Pod: payment-gw-mno90              │
│ ├── Service: payment-gateway (ClusterIP)    │
│ ├── ConfigMap: payment-gw-config            │
│ └── Secret: payment-gw-secrets              │
│                                             │
│ Namespace: auth                             │
│ ├── Deployment: auth-service (4 replicas)   │
│ └── Service: auth-service                   │
│                                             │
│ Namespace: monitoring                       │
│ ├── Deployment: prometheus                  │
│ ├── Deployment: grafana                     │
│ └── Deployment: otel-collector              │
└─────────────────────────────────────────────┘
```

#### kubectl — Talking to Kubernetes

`kubectl` (pronounced "kube-control" or "kube-cuddle") is the command-line tool for K8s. Every SRE uses it daily.

```bash
# === VIEWING THINGS ===

# List all pods in a namespace
kubectl get pods -n payments
# Output:
# NAME                  READY   STATUS             RESTARTS   AGE
# payment-gw-abc12      1/1     Running            0          2h
# payment-gw-def34      0/1     CrashLoopBackOff   47         2h
# payment-gw-ghi56      0/1     CrashLoopBackOff   32         2h
# payment-gw-jkl78      1/1     Running            0          2h
# payment-gw-mno90      1/1     Running            0          2h

# Get more detail (wide output)
kubectl get pods -n payments -o wide

# List deployments
kubectl get deployments -n payments

# List services
kubectl get services -n payments

# List everything in a namespace
kubectl get all -n payments


# === INVESTIGATING ===

# Detailed info about a pod (events, conditions, resource usage)
kubectl describe pod payment-gw-def34 -n payments

# View logs from a pod
kubectl logs payment-gw-def34 -n payments

# View logs from a crashed pod (previous instance)
kubectl logs payment-gw-def34 -n payments --previous

# Follow logs in real-time (like tail -f)
kubectl logs -f payment-gw-def34 -n payments

# Check resource usage (CPU/memory)
kubectl top pods -n payments

# View events (warnings, errors)
kubectl get events -n payments --sort-by='.lastTimestamp'


# === FIXING THINGS ===

# Restart a deployment (rolling restart)
kubectl rollout restart deployment/payment-gateway -n payments

# Roll back to previous version
kubectl rollout undo deployment/payment-gateway -n payments

# Scale up/down
kubectl scale deployment/payment-gateway --replicas=8 -n payments

# Edit a resource live (opens in your editor)
kubectl edit deployment/payment-gateway -n payments

# Delete a pod (K8s will create a replacement)
kubectl delete pod payment-gw-def34 -n payments
```

#### YAML — How K8s Resources Are Defined

Every K8s resource is described in YAML (a human-readable data format):

```yaml
# deployment.yaml — What K8s reads to create your pods
apiVersion: apps/v1
kind: Deployment                    # What type of resource
metadata:
  name: payment-gateway             # Name
  namespace: payments               # Which namespace
  labels:
    app: payment-gateway
    team: vda-platform
spec:
  replicas: 5                       # How many pods
  selector:
    matchLabels:
      app: payment-gateway
  template:                         # Pod template
    metadata:
      labels:
        app: payment-gateway
    spec:
      containers:
      - name: payment-gateway
        image: visa/payment-gw:v2.3.1    # Docker image
        ports:
        - containerPort: 8080
        resources:
          requests:                       # Minimum guaranteed
            cpu: 500m                     # 500 millicores = 0.5 CPU
            memory: 1Gi                   # 1 gibibyte
          limits:                         # Maximum allowed
            cpu: 1000m                    # 1 full CPU
            memory: 2Gi                   # If exceeded → OOMKilled!
        livenessProbe:                    # "Is the container alive?"
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:                   # "Can it handle traffic?"
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
```

**Key YAML fields for SRE:**

| Field | What It Controls | Why It Matters |
|-------|-----------------|---------------|
| `replicas` | Number of pods | Availability — more = more resilient |
| `resources.requests` | Guaranteed CPU/memory | Scheduling — K8s needs this to place pods |
| `resources.limits` | Maximum CPU/memory | Safety — prevents runaway processes; exceeding memory → OOMKilled |
| `livenessProbe` | Health check | If it fails, K8s restarts the pod |
| `readinessProbe` | Traffic readiness | If it fails, K8s stops sending traffic to this pod |
| `image` | Which version of code | Deployments change this to roll out new versions |

### Do: kubectl Practice (15 min)

Create `week9/kubectl_practice.py`:

```python
# week9/kubectl_practice.py — Simulate kubectl commands and understand the output

import json

# === SIMULATED CLUSTER STATE ===
cluster = {
    "name": "visa-prod-us-east-1",
    "namespaces": {
        "payments": {
            "deployments": [
                {"name": "payment-gateway", "replicas": 5, "ready": 3, "image": "visa/payment-gw:v2.3.1"}
            ],
            "pods": [
                {"name": "payment-gw-abc12", "status": "Running",            "ready": "1/1", "restarts": 0,  "node": "worker-01", "cpu": "250m", "memory": "384Mi", "memory_limit": "512Mi"},
                {"name": "payment-gw-def34", "status": "CrashLoopBackOff",   "ready": "0/1", "restarts": 47, "node": "worker-02", "cpu": "0m",   "memory": "512Mi", "memory_limit": "512Mi"},
                {"name": "payment-gw-ghi56", "status": "CrashLoopBackOff",   "ready": "0/1", "restarts": 32, "node": "worker-03", "cpu": "0m",   "memory": "510Mi", "memory_limit": "512Mi"},
                {"name": "payment-gw-jkl78", "status": "Running",            "ready": "1/1", "restarts": 0,  "node": "worker-01", "cpu": "230m", "memory": "360Mi", "memory_limit": "512Mi"},
                {"name": "payment-gw-mno90", "status": "Running",            "ready": "1/1", "restarts": 0,  "node": "worker-04", "cpu": "280m", "memory": "390Mi", "memory_limit": "512Mi"},
            ],
            "services": [
                {"name": "payment-gateway", "type": "ClusterIP", "cluster_ip": "10.96.42.15", "port": 8080}
            ],
            "events": [
                {"type": "Warning", "reason": "OOMKilled",  "object": "pod/payment-gw-def34", "message": "Container exceeded 512Mi memory limit", "age": "20m"},
                {"type": "Warning", "reason": "BackOff",    "object": "pod/payment-gw-def34", "message": "Back-off restarting failed container", "age": "19m"},
                {"type": "Warning", "reason": "OOMKilled",  "object": "pod/payment-gw-ghi56", "message": "Container exceeded 512Mi memory limit", "age": "18m"},
                {"type": "Normal",  "reason": "Scheduled",  "object": "pod/payment-gw-mno90", "message": "Successfully assigned to worker-04", "age": "2h"},
                {"type": "Normal",  "reason": "Pulling",    "object": "pod/payment-gw-mno90", "message": "Pulling image visa/payment-gw:v2.3.1", "age": "2h"},
            ]
        },
        "auth": {
            "pods": [
                {"name": "auth-svc-001", "status": "Running", "ready": "1/1", "restarts": 0, "node": "worker-02", "cpu": "120m", "memory": "180Mi", "memory_limit": "512Mi"},
                {"name": "auth-svc-002", "status": "Running", "ready": "1/1", "restarts": 0, "node": "worker-03", "cpu": "115m", "memory": "175Mi", "memory_limit": "512Mi"},
            ]
        }
    }
}


def simulate_kubectl(command):
    """Simulate kubectl output."""
    parts = command.split()
    
    if "get" in parts and "pods" in parts:
        ns = parts[parts.index("-n") + 1] if "-n" in parts else "default"
        pods = cluster["namespaces"].get(ns, {}).get("pods", [])
        
        print(f"\n$ kubectl {command}")
        print(f"{'NAME':<25} {'READY':<8} {'STATUS':<22} {'RESTARTS':<10} {'NODE'}")
        for p in pods:
            print(f"{p['name']:<25} {p['ready']:<8} {p['status']:<22} {p['restarts']:<10} {p['node']}")
    
    elif "top" in parts and "pods" in parts:
        ns = parts[parts.index("-n") + 1] if "-n" in parts else "default"
        pods = cluster["namespaces"].get(ns, {}).get("pods", [])
        
        print(f"\n$ kubectl {command}")
        print(f"{'NAME':<25} {'CPU':<10} {'MEMORY':<10} {'MEM LIMIT':<10} {'MEM %'}")
        for p in pods:
            mem_val = int(p["memory"].replace("Mi", ""))
            lim_val = int(p["memory_limit"].replace("Mi", ""))
            mem_pct = round(mem_val / lim_val * 100)
            flag = " 🔴" if mem_pct > 90 else " 🟡" if mem_pct > 70 else ""
            print(f"{p['name']:<25} {p['cpu']:<10} {p['memory']:<10} {p['memory_limit']:<10} {mem_pct}%{flag}")
    
    elif "get" in parts and "events" in parts:
        ns = parts[parts.index("-n") + 1] if "-n" in parts else "default"
        events = cluster["namespaces"].get(ns, {}).get("events", [])
        
        print(f"\n$ kubectl {command}")
        print(f"{'TYPE':<10} {'REASON':<12} {'OBJECT':<28} {'MESSAGE':<45} {'AGE'}")
        for e in events:
            print(f"{e['type']:<10} {e['reason']:<12} {e['object']:<28} {e['message']:<45} {e['age']}")
    
    elif "get" in parts and "deployments" in parts:
        ns = parts[parts.index("-n") + 1] if "-n" in parts else "default"
        deps = cluster["namespaces"].get(ns, {}).get("deployments", [])
        
        print(f"\n$ kubectl {command}")
        print(f"{'NAME':<25} {'READY':<10} {'IMAGE'}")
        for d in deps:
            print(f"{d['name']:<25} {d['ready']}/{d['replicas']:<8} {d['image']}")


# === RUN COMMON KUBECTL COMMANDS ===
print("=" * 80)
print("KUBECTL COMMAND PRACTICE")
print("=" * 80)

commands = [
    "get pods -n payments",
    "top pods -n payments",
    "get events -n payments",
    "get deployments -n payments",
    "get pods -n auth",
]

for cmd in commands:
    simulate_kubectl(cmd)
    print()

# === WHAT AN SRE READS FROM THIS ===
print("\n" + "=" * 80)
print("WHAT AN SRE SEES IN 30 SECONDS")
print("=" * 80)

ns_data = cluster["namespaces"]["payments"]
total_pods = len(ns_data["pods"])
running = sum(1 for p in ns_data["pods"] if p["status"] == "Running")
crashing = sum(1 for p in ns_data["pods"] if "Crash" in p["status"] or "OOM" in p["status"])
high_restarts = [p for p in ns_data["pods"] if p["restarts"] > 5]
oom_events = [e for e in ns_data["events"] if "OOM" in e["reason"]]

print(f"""
  📊 Pods: {running}/{total_pods} running, {crashing} crashing
  🔄 High restarts: {', '.join(p['name'] + f' ({p["restarts"]}x)' for p in high_restarts)}
  ⚠️  OOM events: {len(oom_events)}
  
  🔍 Diagnosis: 2 pods are OOMKilled (memory limit 512Mi exceeded).
     The pods are using 100% of their memory limit.
     Likely cause: application memory leak or insufficient limits.
     
  🔧 Immediate fix:
     kubectl edit deployment/payment-gateway -n payments
     → Change resources.limits.memory from 512Mi to 2Gi
     → Or: kubectl set resources deployment/payment-gateway -n payments -c payment-gateway --limits=memory=2Gi
     
  Then: kubectl rollout restart deployment/payment-gateway -n payments
""")
```

---

## Session 2: AI for Kubernetes

### Do (30 min)

#### Exercise 9.1: kubectl Output Analyzer

Create `week9/kubectl_ai.py`:

```python
# week9/kubectl_ai.py — Paste kubectl output, AI diagnoses the problem

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are a Kubernetes troubleshooting expert for Visa's payment infrastructure.

When given kubectl output:
1. DIAGNOSIS: What's wrong? Be specific with pod names and numbers.
2. ROOT CAUSE: Why is this happening? (OOM, image pull, config error, etc.)
3. IMPACT: How does this affect the service? (capacity reduced, latency impact, etc.)
4. IMMEDIATE FIX: Exact kubectl commands to run right now
5. LONG-TERM FIX: What to change in the deployment YAML to prevent recurrence
6. MONITORING: PromQL queries and Grafana alerts to catch this earlier

Always provide copy-pasteable commands. Include namespace flags."""

# Simulated kubectl outputs
kubectl_outputs = {
    "get pods": """NAME                      READY   STATUS             RESTARTS   AGE
payment-gw-abc12          1/1     Running            0          2h
payment-gw-def34          0/1     CrashLoopBackOff   47         2h
payment-gw-ghi56          0/1     CrashLoopBackOff   32         2h
payment-gw-jkl78          1/1     Running            0          2h
payment-gw-mno90          1/1     Running            0          2h""",
    
    "describe pod": """Name:         payment-gw-def34
Namespace:    payments
Node:         worker-02/10.0.1.15
Status:       Running
Containers:
  payment-gateway:
    Image:          visa/payment-gw:v2.3.1
    State:          Waiting (CrashLoopBackOff)
    Last State:     Terminated (OOMKilled, exit code 137)
    Ready:          False
    Restart Count:  47
    Limits:
      cpu:     500m
      memory:  512Mi
    Requests:
      cpu:     200m
      memory:  256Mi
Events:
  Warning  OOMKilled  2m   kubelet  Container exceeded 512Mi memory limit
  Warning  BackOff    1m   kubelet  Back-off restarting failed container
  Normal   Pulled     30s  kubelet  Successfully pulled image""",
    
    "top pods": """NAME                      CPU(cores)   MEMORY(bytes)
payment-gw-abc12          250m         384Mi
payment-gw-def34          0m           512Mi
payment-gw-ghi56          0m           510Mi
payment-gw-jkl78          230m         360Mi
payment-gw-mno90          280m         390Mi"""
}

# Feed all kubectl output to AI
combined_output = ""
for cmd, output in kubectl_outputs.items():
    combined_output += f"\n$ kubectl {cmd} -n payments\n{output}\n"

print("=" * 70)
print("KUBERNETES AI DIAGNOSIS")
print("=" * 70)
print(combined_output)

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=1500,
    temperature=0,
    system=SYSTEM,
    messages=[{
        "role": "user",
        "content": f"Analyze this kubectl output from our payments namespace:\n{combined_output}"
    }]
)

print(f"\n{'─' * 70}")
print("AI DIAGNOSIS:")
print(f"{'─' * 70}\n")
print(response.content[0].text)
```

#### Exercise 9.2: YAML Generator

Create `week9/yaml_generator.py`:

```python
# week9/yaml_generator.py — Describe what you want, get production-ready K8s YAML

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You generate production-ready Kubernetes YAML manifests for Visa's SRE team.

STANDARDS:
- Always include resource requests AND limits
- Always include liveness and readiness probes
- Always include pod anti-affinity (spread across nodes)
- Always include namespace
- Use labels: app, team (vda-platform), version
- Include annotations for Prometheus scraping
- Use topologySpreadConstraints for zone awareness
- Memory request = 80% of limit (best practice)
- Include PodDisruptionBudget (PDB) for production services

NAMING CONVENTIONS:
- Namespace: payments, auth, risk, comms, monitoring
- Images: visa/<service>:<version>
- ConfigMaps: <service>-config
- Secrets: <service>-secrets
- Services: same name as deployment

Return ONLY valid YAML with --- separators between resources. No explanation outside YAML comments."""

requests = [
    """Create a complete deployment for a new service called 'transaction-validator':
- 3 replicas minimum, max 10 (HPA targeting 70% CPU)
- Image: visa/transaction-validator:v1.0.0
- Needs 500m CPU, 1Gi memory
- Health endpoint: /health on port 8080
- Readiness endpoint: /ready on port 8080
- Metrics endpoint: /metrics on port 9090
- Needs environment variables from ConfigMap and Secret
- PodDisruptionBudget: at least 2 pods always available
- Spread across availability zones""",
    
    """Create a CronJob for batch reconciliation that:
- Runs daily at 2 AM UTC
- Uses image visa/batch-reconciler:v1.2.0
- Needs 2Gi memory (it processes large datasets)
- Has a 1-hour deadline (kill if still running after 1h)
- Keeps last 3 successful and 1 failed job for debugging
- Writes output to /data/reconciliation/ (needs a PVC)
- Should NOT run if the previous job is still active""",
]

for i, request in enumerate(requests, 1):
    print(f"\n{'=' * 70}")
    print(f"Request {i}: {request[:80]}...")
    print(f"{'=' * 70}\n")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=3000,
        temperature=0,
        system=SYSTEM,
        messages=[{"role": "user", "content": request}]
    )
    
    print(response.content[0].text)
    
    # Save to file
    filename = f"week9/k8s-manifest-{i}.yaml"
    with open(filename, "w") as f:
        f.write(response.content[0].text)
    print(f"\n📁 Saved to {filename}")
```

#### Exercise 9.3: K8s Troubleshooting Chat

Create `week9/k8s_troubleshooter.py`:

```python
# week9/k8s_troubleshooter.py — Interactive K8s troubleshooting assistant

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are an interactive Kubernetes troubleshooting assistant for an SRE at Visa.

When the user describes a K8s issue or pastes kubectl output:
1. Ask clarifying questions if needed (but try to help immediately)
2. Explain what the output means in plain English
3. Provide exact kubectl commands to investigate further
4. Give the fix with exact commands
5. Explain WHY the fix works (teaching moment)

Common issues you handle:
- CrashLoopBackOff (OOM, config errors, missing dependencies)
- ImagePullBackOff (wrong image name, registry auth)
- Pending pods (insufficient resources, node selector issues)
- Evicted pods (node under pressure)
- High restart counts
- Services not routing traffic (selector mismatch)
- Ingress not working (certificate issues, path matching)
- PVC bound issues (storage class, access mode)

Always include the -n <namespace> flag in commands.
Prefer kubectl commands over editing YAML directly for immediate fixes."""

print("=" * 60)
print("🔧 K8s Troubleshooting Assistant")
print("=" * 60)
print("\nDescribe your issue or paste kubectl output.")
print("Type 'quit' to exit.\n")

conversation = []

while True:
    user_input = input("You: ").strip()
    if user_input.lower() in ("quit", "exit", "q"):
        break
    if not user_input:
        continue
    
    conversation.append({"role": "user", "content": user_input})
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=1000,
        temperature=0,
        system=SYSTEM,
        messages=conversation
    )
    
    answer = response.content[0].text
    conversation.append({"role": "assistant", "content": answer})
    print(f"\nAssistant: {answer}\n")
```

### Practice (10 min)

Create `week9/k8s_quiz.py` — Claude shows you a K8s scenario (e.g., "Pod is in Pending state, here's the describe output") and asks what you'd do. You type your answer, Claude grades it and shows the best approach.

---

# Week 10: AWS, Terraform & AI

*Session 1: AWS & Terraform from scratch. Session 2: AI integration.*

---

## Session 1: AWS & Terraform from Scratch

### Learn (15 min)

#### What is AWS?

AWS (Amazon Web Services) is a **cloud provider** — a company that rents you computers, storage, databases, and networks over the internet.

Instead of buying physical servers, you rent them by the hour:

```
OLD WAY:
  Buy a server ($5,000) → Wait 3 weeks for delivery → Set it up → Use it
  
AWS WAY:
  Type a command → Server is ready in 60 seconds → Use it → Stop paying when done
```

**AWS services you'll encounter as an SRE:**

| Service | What It Does | Analogy |
|---------|-------------|---------|
| **EC2** | Virtual machines (servers) | Renting a computer |
| **EKS** | Managed Kubernetes | K8s without managing the control plane |
| **S3** | Object storage (files) | An infinite hard drive |
| **RDS** | Managed databases | Database without managing backups/updates |
| **ALB/NLB** | Load balancers | Traffic cop directing requests to servers |
| **Route 53** | DNS (domain names) | Phone book that maps names to addresses |
| **IAM** | Permissions | Who is allowed to do what |
| **CloudWatch** | AWS-native monitoring | Logs and metrics for AWS resources |
| **VPC** | Virtual network | Your private network in the cloud |
| **ECR** | Container registry | Where Docker images are stored |

**At Visa, your K8s clusters likely run on EKS:**

```
┌─────────────── AWS Account ───────────────────┐
│                                                │
│  ┌──────────── VPC ───────────────────────┐   │
│  │                                         │   │
│  │  ┌─── EKS Cluster ─────────────────┐  │   │
│  │  │                                   │  │   │
│  │  │  Namespace: payments              │  │   │
│  │  │  ├── payment-gateway (5 pods)     │  │   │
│  │  │  └── Service → ALB ──→ Internet   │  │   │
│  │  │                                   │  │   │
│  │  │  Namespace: monitoring            │  │   │
│  │  │  ├── prometheus                   │  │   │
│  │  │  └── grafana                      │  │   │
│  │  │                                   │  │   │
│  │  │  Worker Nodes (EC2 instances)     │  │   │
│  │  │  ├── worker-01 (m5.xlarge)        │  │   │
│  │  │  ├── worker-02 (m5.xlarge)        │  │   │
│  │  │  └── worker-03 (m5.xlarge)        │  │   │
│  │  └───────────────────────────────────┘  │   │
│  │                                         │   │
│  │  RDS: payment-db (PostgreSQL)           │   │
│  │  S3: visa-logs-bucket                   │   │
│  │  ECR: visa/payment-gw images            │   │
│  └─────────────────────────────────────────┘   │
└────────────────────────────────────────────────┘
```

#### What is Terraform?

Terraform is **Infrastructure as Code (IaC)** — you describe your infrastructure in text files, and Terraform creates it for you.

```
WITHOUT TERRAFORM:
  1. Log into AWS console (web browser)
  2. Click through 20 screens to create a load balancer
  3. Forget what settings you used
  4. Colleague asks "how is production set up?" — you don't know exactly

WITH TERRAFORM:
  1. Write a file describing the load balancer
  2. Run: terraform apply
  3. Terraform creates it in AWS
  4. The file IS the documentation — anyone can read it
  5. To change it: edit the file, run terraform apply again
  6. To destroy it: terraform destroy
```

**Terraform basics:**

```hcl
# main.tf — A simple Terraform file

# Tell Terraform to use AWS
provider "aws" {
  region = "us-east-1"
}

# Create an S3 bucket
resource "aws_s3_bucket" "logs" {
  bucket = "visa-payment-logs"
  
  tags = {
    Team        = "vda-platform"
    Environment = "production"
  }
}

# Create a security group
resource "aws_security_group" "web" {
  name        = "payment-gateway-sg"
  description = "Allow HTTPS traffic"
  vpc_id      = var.vpc_id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**Terraform commands:**

```bash
terraform init      # Download provider plugins
terraform plan      # Show what WOULD change (dry run)
terraform apply     # Make the changes for real
terraform destroy   # Delete everything Terraform created
terraform state list # Show what Terraform is managing
terraform output    # Show output values
```

**Key Terraform concepts:**

| Concept | What It Is | Example |
|---------|-----------|---------|
| **Provider** | Which cloud to use | `provider "aws"` |
| **Resource** | Something to create | `resource "aws_s3_bucket" "logs"` |
| **Variable** | Input parameter | `variable "region" { default = "us-east-1" }` |
| **Output** | Value to display/export | `output "bucket_name" { value = aws_s3_bucket.logs.id }` |
| **Module** | Reusable group of resources | Like a function for infrastructure |
| **State** | What Terraform has created | Stored in `terraform.tfstate` (or remote backend) |
| **Plan** | Preview of changes | Shows what will be added/changed/destroyed |

### Do: Terraform Practice (15 min)

Create `week10/terraform_practice.py`:

```python
# week10/terraform_practice.py — Understand Terraform concepts in Python

import json

# === SIMULATED TERRAFORM STATE ===
# This is what terraform state looks like (simplified)

tf_state = {
    "resources": [
        {
            "type": "aws_eks_cluster",
            "name": "visa-prod",
            "attributes": {
                "name": "visa-prod-us-east-1",
                "version": "1.28",
                "status": "ACTIVE",
                "endpoint": "https://ABC123.eks.us-east-1.amazonaws.com",
                "role_arn": "arn:aws:iam::123456789:role/eks-cluster-role"
            }
        },
        {
            "type": "aws_eks_node_group",
            "name": "workers",
            "attributes": {
                "cluster_name": "visa-prod-us-east-1",
                "instance_types": ["m5.xlarge"],
                "desired_size": 5,
                "min_size": 3,
                "max_size": 10,
                "disk_size": 100
            }
        },
        {
            "type": "aws_s3_bucket",
            "name": "logs",
            "attributes": {
                "bucket": "visa-payment-logs-prod",
                "region": "us-east-1",
                "versioning": True
            }
        },
        {
            "type": "aws_rds_instance",
            "name": "payment_db",
            "attributes": {
                "identifier": "visa-payment-db-prod",
                "engine": "postgres",
                "engine_version": "15.4",
                "instance_class": "db.r6g.xlarge",
                "allocated_storage": 500,
                "multi_az": True,
                "backup_retention_period": 30
            }
        },
        {
            "type": "aws_lb",
            "name": "payment_alb",
            "attributes": {
                "name": "payment-gateway-alb",
                "internal": False,
                "load_balancer_type": "application",
                "dns_name": "payment-gateway-alb-123456.us-east-1.elb.amazonaws.com"
            }
        }
    ]
}

print("=" * 70)
print("TERRAFORM STATE — Your Infrastructure as Code")
print("=" * 70)

print(f"\nTotal resources managed by Terraform: {len(tf_state['resources'])}\n")

for resource in tf_state["resources"]:
    print(f"  📦 {resource['type']}.{resource['name']}")
    for key, value in resource["attributes"].items():
        print(f"     {key}: {value}")
    print()

# === TERRAFORM PLAN SIMULATION ===
print("=" * 70)
print("TERRAFORM PLAN — What Would Change?")
print("=" * 70)

changes = [
    {"action": "update", "resource": "aws_eks_node_group.workers",
     "change": "desired_size: 5 → 8", "reason": "Scaling up for Black Friday traffic"},
    {"action": "add", "resource": "aws_cloudwatch_metric_alarm.high_cpu",
     "change": "NEW alarm for CPU > 80%", "reason": "Adding monitoring for new capacity"},
    {"action": "no-op", "resource": "aws_s3_bucket.logs",
     "change": "No changes", "reason": "Already matches desired state"},
]

for change in changes:
    if change["action"] == "add":
        icon = "🟢 +"
    elif change["action"] == "update":
        icon = "🟡 ~"
    elif change["action"] == "destroy":
        icon = "🔴 -"
    else:
        icon = "  ·"
    
    print(f"  {icon} {change['resource']}")
    print(f"       {change['change']}")
    print(f"       Reason: {change['reason']}")
    print()

print("Plan: 1 to add, 1 to change, 0 to destroy.")
print("\nDo you want to perform these actions? (yes/no)")
print("  ☝️ In real Terraform, you'd type 'yes' and it makes these changes in AWS")
```

---

## Session 2: AI for AWS & Terraform

### Do (30 min)

#### Exercise 10.1: Terraform Module Generator

Create `week10/terraform_generator.py`:

```python
# week10/terraform_generator.py — Describe infrastructure, get Terraform code

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You generate production-grade Terraform code for AWS infrastructure at Visa.

CONVENTIONS:
- Use terraform >= 1.5 with AWS provider >= 5.0
- Use variables for all configurable values
- Include tags: Team, Environment, Service, ManagedBy="terraform"
- Use data sources to reference existing VPC/subnets
- Enable encryption at rest for all storage
- Enable logging/audit trails
- Follow least-privilege IAM
- Use remote state (S3 backend with DynamoDB locking)
- Include outputs for important values
- Comment each resource explaining its purpose

STRUCTURE:
- main.tf (resources)
- variables.tf (inputs)
- outputs.tf (outputs)
- versions.tf (provider requirements)

Return complete, valid HCL code."""

requests = [
    """Create Terraform for an EKS cluster with:
- Cluster name: visa-prod-us-east-1
- K8s version: 1.28
- 2 node groups: general (m5.xlarge, 3-10 nodes) and memory-optimized (r6g.xlarge, 2-5 nodes for payment services)
- Cluster autoscaler enabled
- CloudWatch logging for api, audit, authenticator
- OIDC provider for IRSA (IAM Roles for Service Accounts)
- Security group allowing pod-to-pod communication
- Use existing VPC (referenced by variable)""",

    """Create a Terraform module for monitoring infrastructure:
- S3 bucket for long-term log storage (lifecycle: move to Glacier after 90 days, delete after 365)
- CloudWatch log group for EKS audit logs (retention: 30 days)
- SNS topic for alert notifications
- CloudWatch alarms: EKS node CPU > 80%, memory > 85%, pod restart count > 10
- IAM role for Prometheus to read CloudWatch metrics""",
]

for i, request in enumerate(requests, 1):
    print(f"\n{'=' * 70}")
    print(f"Request {i}: {request[:80]}...")
    print(f"{'=' * 70}\n")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=3000,
        temperature=0,
        system=SYSTEM,
        messages=[{"role": "user", "content": request}]
    )
    
    print(response.content[0].text)
    
    with open(f"week10/terraform-{i}.tf", "w") as f:
        f.write(response.content[0].text)
    print(f"\n📁 Saved to week10/terraform-{i}.tf")
```

#### Exercise 10.2: Terraform Plan Analyzer

Create `week10/plan_analyzer.py`:

```python
# week10/plan_analyzer.py — Feed a terraform plan to AI, get risk analysis

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You analyze Terraform plans for an SRE team at Visa.

For each plan, assess:
1. RISK LEVEL: Low / Medium / High / Critical
2. WHAT CHANGES: Plain English summary of every change
3. BLAST RADIUS: What services/users could be affected if something goes wrong?
4. BREAKING CHANGES: Will any change cause downtime or service disruption?
5. ROLLBACK PLAN: How to undo these changes if they fail
6. REVIEW CHECKLIST: Specific things to verify before applying
7. RECOMMENDED DEPLOY WINDOW: When to apply (business hours, off-peak, maintenance window)

Be conservative — flag anything that could impact production payments."""

plan_output = """Terraform will perform the following actions:

  # aws_eks_node_group.workers will be updated in-place
  ~ resource "aws_eks_node_group" "workers" {
      ~ desired_size    = 5 -> 8
      ~ max_size        = 10 -> 15
        # (other attributes unchanged)
    }

  # aws_rds_instance.payment_db will be updated in-place
  ~ resource "aws_rds_instance" "payment_db" {
      ~ instance_class  = "db.r6g.xlarge" -> "db.r6g.2xlarge"
      ~ apply_immediately = false -> true
        # (other attributes unchanged)
    }

  # aws_security_group_rule.allow_redis will be created
  + resource "aws_security_group_rule" "allow_redis" {
      + type              = "ingress"
      + from_port         = 6379
      + to_port           = 6379
      + protocol          = "tcp"
      + source_security_group_id = "sg-0abc123def456"
      + security_group_id = "sg-0xyz789ghi012"
    }

  # aws_s3_bucket_policy.logs_policy will be destroyed
  - resource "aws_s3_bucket_policy" "logs_policy" {
      - bucket = "visa-payment-logs-prod"
      - policy = jsonencode({...})
    }

Plan: 1 to add, 2 to change, 1 to destroy."""

print("=" * 70)
print("TERRAFORM PLAN RISK ANALYSIS")
print("=" * 70)
print(plan_output)

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=1500,
    temperature=0,
    system=SYSTEM,
    messages=[{
        "role": "user",
        "content": f"Analyze this Terraform plan for production payment infrastructure:\n\n{plan_output}"
    }]
)

print(f"\n{'─' * 70}")
print("AI RISK ANALYSIS:")
print(f"{'─' * 70}\n")
print(response.content[0].text)
```

### Practice (10 min)

Create `week10/aws_advisor.py` — describe an AWS architecture problem in plain English (e.g., "Our EKS nodes keep running out of disk space"), and AI provides the Terraform changes plus kubectl commands to fix it.

---

# Week 11: Incident Response & AI

*Session 1: Incident response from scratch. Session 2: AI integration.*

---

## Session 1: Incident Response from Scratch

### Learn (15 min)

#### What is an Incident?

An incident is any event that disrupts or threatens to disrupt a service. At Visa, where payment processing is the business, incidents have real-world consequences:

```
3 AM: Your phone buzzes.
PagerDuty: "🔴 P1 — payment-gateway error rate 4.7%"

Translation: ~5 out of every 100 payment attempts are failing.
At Visa's scale, that could be thousands of failed transactions per minute.
Every minute you don't fix this = lost revenue + angry customers.
```

#### Severity Levels

| Level | Meaning | Who Gets Paged | Response Time | Example |
|-------|---------|---------------|---------------|---------|
| **P1** | Complete outage or critical degradation | Entire on-call team + management | Immediately | Payment processing down |
| **P2** | Significant degradation | On-call engineer + backup | Within 15 min | Error rate > 1%, latency > 2x normal |
| **P3** | Minor issue, limited impact | On-call engineer | Within 1 hour | Single pod crashing, non-critical service slow |
| **P4** | Cosmetic or low-impact | Day shift only | Next business day | Dashboard not loading, non-critical alert |

#### The Incident Lifecycle

```
1. DETECT          2. TRIAGE           3. INVESTIGATE       4. FIX
   Alert fires →      Classify          Gather data →        Apply fix →
   Page sent          severity          Find root cause      Verify fix
                                                             
5. COMMUNICATE     6. RESOLVE          7. POSTMORTEM
   Update            Confirm stable →    Write up what
   stakeholders      Close incident      happened & how
                                         to prevent it
```

#### Incident Response in Practice

**Step 1: Detection** — An alert fires.
```
PagerDuty Alert:
  Alert: ErrorRateHigh
  Service: payment-gateway
  Severity: critical
  Message: Error rate 4.7% exceeds threshold 1%
  Time: 2024-10-15 14:23:00 UTC
```

**Step 2: Triage** — Classify and acknowledge.
```
You (in Slack #incidents):
  "Acknowledging P2 — payment-gateway error rate 4.7%. Starting investigation."
```

**Step 3: Investigate** — Gather data systematically.
```bash
# Check service health
kubectl get pods -n payments
kubectl top pods -n payments

# Check recent deployments
kubectl rollout history deployment/payment-gateway -n payments

# Check logs
kubectl logs -l app=payment-gateway -n payments --tail=100 | grep ERROR

# Check metrics in Grafana
# → Error rate dashboard
# → Latency dashboard
# → Pod resource usage
```

**Step 4: Fix** — Apply the appropriate remedy.
```bash
# If recent deploy caused it → rollback
kubectl rollout undo deployment/payment-gateway -n payments

# If OOM → increase memory
kubectl set resources deployment/payment-gateway -n payments \
  -c payment-gateway --limits=memory=2Gi

# If traffic spike → scale up
kubectl scale deployment/payment-gateway -n payments --replicas=10
```

**Step 5: Communicate** — Keep stakeholders informed.
```
Slack #incidents:
  "[UPDATE 14:35] Root cause identified: OOMKilled from BatchReconciliation 
   loading 2.1M rows. Memory increased from 512Mi to 2Gi. Pods restarting.
   Error rate dropping. ETA for full recovery: 10 minutes."
```

**Step 6: Resolve** — Confirm stability.
```
Slack #incidents:
  "[RESOLVED 14:50] Error rate back to 0.02%. Latency within SLO. 
   Monitoring for 15 more minutes. Will write postmortem tomorrow."
```

**Step 7: Postmortem** — Learn from it (blameless!).

A postmortem documents:
- What happened (timeline)
- Why it happened (root cause — using 5 Whys)
- What we did well
- What we could improve
- Action items to prevent recurrence

#### The 5 Whys Technique

```
Why did transactions fail?
  → Because payment-gateway returned 500 errors.

Why did payment-gateway return 500s?
  → Because 2 of 5 pods were OOMKilled.

Why were pods OOMKilled?
  → Because they exceeded the 512Mi memory limit.

Why did they exceed the limit?
  → Because BatchReconciliation loaded 2.1M rows into an ArrayList in memory.

Why did it load all rows into memory?
  → Because the code used a bulk load instead of streaming/pagination.

ROOT CAUSE: BatchReconciliation code loads entire dataset into memory
            without pagination, exceeding the 512Mi pod memory limit.
```

### Do: Incident Simulation (15 min)

Create `week11/incident_simulation.py`:

```python
# week11/incident_simulation.py — Walk through a real incident step by step

import time

def slow_print(text, delay=0.02):
    """Print text character by character for dramatic effect."""
    for char in text:
        print(char, end="", flush=True)
        time.sleep(delay)
    print()

def section(title):
    print(f"\n{'=' * 60}")
    print(f"  {title}")
    print(f"{'=' * 60}\n")

# === INCIDENT SIMULATION ===
section("📱 INCIDENT START — 14:23 UTC")

slow_print("🔔 PagerDuty Alert: ErrorRateHigh on payment-gateway")
slow_print("   Severity: CRITICAL")
slow_print("   Error rate: 4.7% (threshold: 1%)")
slow_print("   Duration: 1 minute")
input("\n   [Press Enter to acknowledge the alert...]")

section("🔍 STEP 1: TRIAGE")
print("   First, communicate that you're on it:")
print()
slow_print('   Slack: "ACK — P2 payment-gateway error rate 4.7%. Investigating."')
input("\n   [Press Enter to start investigation...]")

section("🔍 STEP 2: INVESTIGATE — Pods")
print("   $ kubectl get pods -n payments\n")
pods = [
    ("payment-gw-abc12", "Running",            "1/1", "0"),
    ("payment-gw-def34", "CrashLoopBackOff",   "0/1", "47"),
    ("payment-gw-ghi56", "CrashLoopBackOff",   "0/1", "32"),
    ("payment-gw-jkl78", "Running",            "1/1", "0"),
    ("payment-gw-mno90", "Running",            "1/1", "0"),
]
print(f"   {'NAME':<25} {'STATUS':<22} {'READY':<8} {'RESTARTS'}")
for name, status, ready, restarts in pods:
    flag = " ← 🔴" if "Crash" in status else ""
    print(f"   {name:<25} {status:<22} {ready:<8} {restarts}{flag}")

print("\n   👀 Observation: 2 of 5 pods are in CrashLoopBackOff (47 and 32 restarts)")
input("\n   [Press Enter to check pod details...]")

section("🔍 STEP 3: INVESTIGATE — Pod Details")
print("   $ kubectl describe pod payment-gw-def34 -n payments\n")
slow_print("   Last State: Terminated — OOMKilled (exit code 137)")
slow_print("   Resources:")
slow_print("     Limits:   memory=512Mi, cpu=500m")
slow_print("     Requests: memory=256Mi, cpu=200m")
print("\n   👀 OOMKilled = Out of Memory Killed. Pod used > 512Mi memory.")
input("\n   [Press Enter to check logs...]")

section("🔍 STEP 4: INVESTIGATE — Logs")
print("   $ kubectl logs payment-gw-def34 -n payments --previous\n")
logs = [
    "14:22:06 WARN  Loading 2.1M transactions into memory",
    "14:22:45 WARN  Full GC — heap at 97%",
    "14:22:58 WARN  Full GC — heap at 97%",
    "14:23:01 ERROR java.lang.OutOfMemoryError: Java heap space",
    "14:23:01 ERROR   at BatchReconciliation.loadAllTransactions:142",
]
for line in logs:
    slow_print(f"   {line}")

print("\n   👀 Root cause found: BatchReconciliation loads 2.1M rows into memory.")
print("   The pod only has 512Mi but the data needs more than that.")
input("\n   [Press Enter to check deployment history...]")

section("🔍 STEP 5: INVESTIGATE — Recent Deployments")
print("   $ kubectl rollout history deployment/payment-gateway -n payments\n")
print("   REVISION  CHANGE-CAUSE")
print("   3         v2.3.1 — Added BatchReconciliation (today 14:00)")
print("   2         v2.3.0 — Timeout fix (yesterday)")
print("\n   👀 v2.3.1 deployed 23 minutes ago — introduced BatchReconciliation!")
input("\n   [Press Enter to apply fix...]")

section("🔧 STEP 6: FIX")
print("   Option A: Rollback (quick, removes the feature)")
print("   $ kubectl rollout undo deployment/payment-gateway -n payments")
print()
print("   Option B: Increase memory (keeps the feature working)")
print("   $ kubectl set resources deployment/payment-gateway -n payments \\")
print("       -c payment-gateway --limits=memory=2Gi")
print("   $ kubectl rollout restart deployment/payment-gateway -n payments")
print()
slow_print("   Choosing Option B (the feature is needed, just needs more memory)...")
input("\n   [Press Enter to verify fix...]")

section("✅ STEP 7: VERIFY")
slow_print("   14:38 — Pods restarting with new memory limit...")
slow_print("   14:42 — All 5 pods Running 1/1")
slow_print("   14:45 — Error rate: 0.8% and dropping")
slow_print("   14:50 — Error rate: 0.02% ✅ Back to normal")
slow_print("   14:50 — P99 latency: 180ms ✅ Within SLO")

section("📢 STEP 8: COMMUNICATE")
print('   Slack #incidents:')
print('   "[RESOLVED 14:50] Payment-gateway error rate back to normal.')
print('    Root cause: BatchReconciliation in v2.3.1 loaded 2.1M rows into')
print('    memory, exceeding 512Mi pod limit. Fixed by increasing limit to 2Gi.')
print('    Duration: 27 minutes. Postmortem to follow."')

section("📊 INCIDENT SUMMARY")
print(f"   Time to detect:    23 min (automated alert)")
print(f"   Time to ack:       5 min")
print(f"   Time to diagnose:  7 min")
print(f"   Time to fix:       12 min (from ack)")
print(f"   Total duration:    27 min")
print(f"   Severity:          P2")
print(f"   Impact:            ~4.7% of transactions failed for 27 min")
print(f"   Root cause:        BatchReconciliation OOM")
print(f"   Fix applied:       Memory limit 512Mi → 2Gi")
print(f"   Action items:      Refactor to streaming, add memory alerts")
```

---

## Session 2: AI for Incident Response

### Do (30 min)

#### Exercise 11.1: AI Incident Commander

Create `week11/ai_incident_commander.py`:

```python
# week11/ai_incident_commander.py — AI guides you through an incident step by step

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You are an AI Incident Commander assisting an SRE at Visa.

Your role is to GUIDE the investigation, not just answer questions. After each piece of information the SRE shares, you should:

1. Acknowledge what they found
2. Assess: Does this change the severity? Are we closer to root cause?
3. Direct: What's the NEXT step? Give the exact command to run.
4. Track: Maintain a running timeline and findings list

You have experience with:
- Kubernetes (pods, deployments, services, OOM, CrashLoop)
- Prometheus/Thanos (PromQL queries)
- Splunk/ClickHouse (log queries)
- AWS (EKS, RDS, ALB, S3)
- Payment processing systems at Visa

Communication style:
- Brief and decisive (we're in an incident, time matters)
- Always include the exact command or query to run next
- Flag when to escalate or communicate to stakeholders
- Track progress: "We know X, we don't know Y yet"

Start by acknowledging the alert and giving the first 3 commands to run."""

# Simulated alert
alert = """PagerDuty Alert just fired:
- Alert: ErrorRateHigh
- Service: payment-gateway
- Namespace: payments
- Severity: critical
- Error rate: 4.7% (threshold: 1%)
- Started: 2 minutes ago
- Cluster: visa-prod-us-east-1"""

print("=" * 60)
print("🚨 AI INCIDENT COMMANDER")
print("=" * 60)
print(f"\n{alert}")

conversation = [{"role": "user", "content": f"Alert just fired. Help me investigate:\n\n{alert}"}]

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=800,
    temperature=0,
    system=SYSTEM,
    messages=conversation
)

answer = response.content[0].text
conversation.append({"role": "assistant", "content": answer})
print(f"\n🤖 Commander: {answer}\n")

# Interactive loop — SRE shares findings, AI guides next steps
while True:
    finding = input("You (paste output or describe finding): ").strip()
    if finding.lower() in ("quit", "exit", "resolved"):
        print("\n🤖 Commander: Incident resolved. Remember to write the postmortem!")
        break
    if not finding:
        continue
    
    conversation.append({"role": "user", "content": finding})
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=800,
        temperature=0,
        system=SYSTEM,
        messages=conversation
    )
    
    answer = response.content[0].text
    conversation.append({"role": "assistant", "content": answer})
    print(f"\n🤖 Commander: {answer}\n")
```

#### Exercise 11.2: Postmortem Generator

Create `week11/postmortem_generator.py`:

```python
# week11/postmortem_generator.py — Feed incident timeline, get a blameless postmortem

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

SYSTEM = """You write blameless incident postmortems for an SRE team at Visa.

RULES:
1. NEVER blame individuals — focus on systems and processes
2. Use specific data, timestamps, and numbers
3. Apply the 5 Whys technique for root cause analysis
4. Action items must be SMART: Specific, Measurable, Assignable, Realistic, Time-bound
5. Include both "What Went Well" and "What Didn't Go Well"

FORMAT (follow exactly):
# Postmortem: [Title]
## Summary
## Impact  
## Timeline
## Root Cause Analysis (5 Whys)
## What Went Well
## What Didn't Go Well
## Action Items
## Lessons Learned"""

incident_data = """Incident: Payment Gateway OOM — October 15, 2024

Timeline:
- 14:00 — Deployment v2.3.1 rolled out (includes new BatchReconciliation daily job)
- 14:05 — BatchReconciliation triggered automatically on first run
- 14:22 — Pods payment-gw-def34 and payment-gw-ghi56 begin Full GC cycles, heap at 97%
- 14:23 — Both pods OOMKilled. CrashLoopBackOff begins. Error rate spikes to 4.7%
- 14:23 — PagerDuty alert fires: ErrorRateHigh, PodCrashLoopBackOff
- 14:28 — On-call engineer acknowledges alert
- 14:32 — Root cause identified via kubectl logs: BatchReconciliation loading 2.1M transactions into memory
- 14:35 — Memory limits increased from 512Mi to 2Gi
- 14:38 — kubectl rollout restart deployment/payment-gateway
- 14:42 — Pods come up successfully, error rate begins dropping
- 14:50 — Error rate returns to 0.02%, latency within SLO
- 15:08 — Incident resolved after 15 min monitoring period

Data:
- Error rate peak: 4.7% (normal: 0.02%)
- P99 latency peak: 2100ms (normal: 180ms)
- Pods affected: 2 of 5
- Pod restarts: 79 total
- Customer tickets: 12
- Revenue impact: ~$3,200 in failed transactions
- Time to detect: 23 min (automated)
- Time to mitigate: 12 min from acknowledgment
- Deployment v2.3.1 change: "Added BatchReconciliation for daily transaction reconciliation"
- Code issue: ArrayList.loadAll() loads entire dataset into memory without pagination"""

print("Generating postmortem...\n")

response = client.messages.create(
    model="claude-sonnet-4-5-20250514",
    max_tokens=2500,
    temperature=0.1,
    system=SYSTEM,
    messages=[{"role": "user", "content": f"Generate a blameless postmortem from this incident data:\n\n{incident_data}"}]
)

postmortem = response.content[0].text
print(postmortem)

# Save to file
with open("week11/postmortem.md", "w") as f:
    f.write(postmortem)
print(f"\n📁 Saved to week11/postmortem.md")
print(f"[Tokens: {response.usage.input_tokens + response.usage.output_tokens}]")
print(f"\n💡 This took ~5 seconds. Writing manually would take 2-4 hours.")
```

#### Exercise 11.3: Stakeholder Communication Drafter

Create `week11/comms_drafter.py`:

```python
# week11/comms_drafter.py — Generate incident communications for different audiences

import os
from dotenv import load_dotenv
import anthropic

load_dotenv()
client = anthropic.Anthropic()

incident = {
    "title": "Payment Gateway Degradation",
    "severity": "P2",
    "status": "Investigating",  # Investigating | Mitigating | Resolved
    "service": "payment-gateway",
    "error_rate": "4.7%",
    "duration": "12 minutes",
    "root_cause": "OOMKilled from BatchReconciliation loading 2.1M transactions into memory",
    "fix": "Memory limits increased from 512Mi to 2Gi",
    "impact": "~4.7% of transactions failed, 12 customer tickets"
}

audiences = {
    "engineering": {
        "channel": "Slack #incidents",
        "instruction": "Technical detail, specific commands used, exact metrics. Include PromQL queries engineers can use to monitor. Use SRE jargon freely."
    },
    "management": {
        "channel": "Email to VP Engineering",
        "instruction": "Business impact focus. Duration, revenue impact, customer impact. No jargon. Include what we're doing to prevent recurrence."
    },
    "customer_facing": {
        "channel": "Status page / Customer email",
        "instruction": "Empathetic, no internal details. Acknowledge the issue, explain the impact to them, confirm it's resolved, apologize. Do NOT mention pod names, OOM, or internal tools."
    }
}

for audience, config in audiences.items():
    print(f"\n{'=' * 70}")
    print(f"📢 {audience.upper()} — {config['channel']}")
    print(f"{'=' * 70}\n")
    
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=500,
        temperature=0.1,
        system=f"You write incident communications for: {config['instruction']}",
        messages=[{
            "role": "user",
            "content": f"Write a {incident['status'].lower()} update for this incident:\n\n{json.dumps(incident, indent=2)}"
        }]
    )
    
    print(response.content[0].text)
```

### Practice (10 min)

Run the incident simulation (Exercise 11.1), then immediately run the postmortem generator with the findings. Compare: how close is the AI postmortem to what you'd write manually?

---

*This is Part 3 of the guide. Upcoming:*
- *Weeks 12-15: Building AI-Powered SRE Tools (Prompt Engineering, Tool Use, RAG, MCP)*
- *Weeks 16-19: Agents, Multi-Agent Systems, Production Service, Capstone*
- *Weeks 20-25: OpenClaw & Autonomous Agents*
- *Weeks 26-28: Career & Interview Prep*

*Say "next" to continue with Weeks 12-15.*
