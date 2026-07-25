# 🏗️ Day 2: Kubernetes Architecture - Jwala's Guide

**Level:** Beginner | **Time:** ~1.5 hours | **Focus:** Understanding the structure

Today we learn **how Kubernetes is organized internally**. Think of it like learning how a company works: who reports to whom, and what each department does.

---

## 🎯 What You'll Learn Today

- ✅ The two main parts of Kubernetes
- ✅ What Control Plane components do
- ✅ What Worker Nodes do
- ✅ How they communicate
- ✅ Where your apps actually run

---

## 🏛️ Kubernetes Architecture Overview

Kubernetes is organized like a **company structure**:

```
┌──────────────────────────────────┐
│   Control Plane (Management)     │
│   - Makes decisions              │
│   - Stores data                  │
│   - Schedules work              │
└──────────────────────────────────┘
              ↓
┌──────────────────────────────────┐
│    Worker Nodes (Execution)      │
│    - Runs containers             │
│    - Reports status              │
└──────────────────────────────────┘
```

---

## 🧠 Part 1: Control Plane (The Brain)

The Control Plane makes all decisions. Think of it as the manager office.

### API Server 📡
**What it does:** Front door to Kubernetes. Everything goes through it.

**Simple explanation:**
- You run `kubectl get pods` 
- Your command goes to API Server
- API Server checks if you have permission
- API Server returns the answer

**Example:**
```bash
kubectl get pods  
    ↓
API Server processes it
    ↓
Shows you the pods
```

### etcd 💾
**What it does:** Database that stores everything about your cluster.

**Simple explanation:**
- Config data is stored here
- Pod definitions
- Secrets and passwords
- All cluster state

**Think of it as:**
The filing cabinet where all important papers are stored. If etcd crashes, you lose everything!

### Controller Manager 🎮
**What it does:** Watches and fixes things automatically.

**Simple explanation:**
- You say "I want 3 copies of my app"
- Controller Manager watches if 3 copies are running
- If one dies → it creates a new one
- If there are 4 → it deletes one

**It ensures:** Actual state matches desired state

### Scheduler 📅
**What it does:** Decides which node each Pod should run on.

**Simple explanation:**
- You deploy a new app
- Scheduler looks at all nodes
- Scheduler checks CPU, memory, etc.
- Scheduler picks the best node
- Pod runs on that node

**Think of it as:**
A smart dispatcher assigning delivery trucks to routes.

---

## 🔨 Part 2: Worker Nodes (The Workers)

Worker Nodes actually run your containers. Think of them as factories.

### Kubelet 👷
**What it does:** Agent on each node that makes sure containers are running.

**Simple explanation:**
- Receives instructions from Control Plane
- Starts/stops containers
- Reports status back to Control Plane
- "Hey Control Plane, this container is running!"

**Analogy:**
Floor manager who receives orders and executes them.

### Kube-Proxy 🔌
**What it does:** Handles networking - helps containers talk to each other.

**Simple explanation:**
- You have Service that load balances traffic
- Kube-proxy implements those rules
- Makes sure traffic goes to the right container

**Think of it as:**
The postal system routing letters to the right houses.

### Container Runtime 🐳
**What it does:** Actually runs the containers (usually Docker).

**Simple explanation:**
- Kubelet tells it "Start this container"
- Container runtime (Docker) starts it
- Container is now running

---

## 🔄 How They Work Together

### Example: You Deploy an App

```
Step 1: You run kubectl apply -f app.yaml
           ↓
Step 2: API Server receives it
           ↓
Step 3: API Server stores it in etcd
           ↓
Step 4: Controller Manager sees new app
           ↓
Step 5: Scheduler picks a node
           ↓
Step 6: Kubelet on that node gets the instruction
           ↓
Step 7: Container runtime starts the container
           ↓
Step 8: Container is running! 🎉
```

---

## 📊 Simple Component Diagram

```
                    You (kubectl)
                        ↓
              ┌─────────────────────┐
              │    API Server 📡    │ ← Frontend
              └─────────────────────┘
                        ↓
           ┌────────────────────────┐
           │   etcd Database 💾    │ ← Storage
           └────────────────────────┘
                        ↓
      ┌────────────────────────────────────┐
      │    Controller Manager 🎮           │ ← Decisions
      │    + Scheduler 📅                  │
      └────────────────────────────────────┘
              ↓              ↓
     ┌──────────────┐  ┌──────────────┐
     │   Node 1 👷  │  │   Node 2 👷  │  ← Workers
     │ Kubelet      │  │ Kubelet      │
     │ [Container]  │  │ [Container]  │
     └──────────────┘  └──────────────┘
```

---

## 🔑 Important Concepts

### Desired State vs Actual State

**Desired State:** What you want (in YAML)
```yaml
replicas: 3  # I want 3 copies
```

**Actual State:** What's currently running
```
Currently running: 2 copies
```

**Kubernetes:** "I see 2 but should have 3, creating one more!"

---

## 📋 What You Need to Remember

| Component | Part | Job |
|-----------|------|-----|
| API Server | Control | Front door, processes commands |
| etcd | Control | Database, stores everything |
| Controller Manager | Control | Watches and fixes |
| Scheduler | Control | Decides which node |
| Kubelet | Worker | Runs containers on node |
| Kube-proxy | Worker | Networking rules |

---

## 🎯 Key Takeaways

1. **Control Plane = Brain** - Makes decisions and stores data
2. **Worker Nodes = Body** - Actually runs containers
3. **They communicate constantly** - Sharing status and instructions
4. **Desired state matters** - Kubernetes always tries to match it
5. **Kubelet is crucial** - It's the bridge between Control Plane and containers

---

## ❓ Common Questions

**Q: What if Control Plane crashes?**  
A: Your running apps keep running, but you can't manage them until it recovers.

**Q: What if a Worker Node crashes?**  
A: Kubernetes detects it, kills pods on it, and reschedules them elsewhere.

**Q: Can a node be both Control Plane and Worker?**  
A: Yes! Called single-node clusters (for dev only, not production).

**Q: How does Scheduler know which node to choose?**  
A: It checks CPU, memory, taints, labels, and affinity rules.

---

## 🎯 Next Steps

- ✅ You now understand the **structure** of Kubernetes
- ⏭️ **Day 3** will teach you **how to set up** a cluster
- ⏭️ **Day 4** will let you see this **in action** locally!

---

**Pro Tip:** These components work together beautifully. The magic is in their coordination! 🪄

- **Container Runtime (Docker / containerd):**  
  The actual engine that runs containers inside Pods.

---

### 🌐 3. Networking & Ingress
- **Ingress Controller (NGINX):**  
  Manages external access to services inside the cluster (like a reverse proxy).  
  It routes traffic from the outside world to the right internal service.

- **Service:**  
  A stable endpoint that exposes a set of Pods. It ensures load balancing and discovery.

---

### 💾 4. Storage & Configuration
- **ConfigMap:**  
  Stores configuration data (non-sensitive) used by Pods.

- **Secret:**  
  Holds **sensitive data** (passwords, tokens, API keys) securely.

- **Persistent Volume (PV):**  
  Provides storage that **persists even if Pods restart**.

---

### 🧍‍♂️ 5. Clients (Users)
- Developers, admins, or automation tools interact using:
  - `kubectl` (CLI)
  - Kubernetes Dashboard (Web UI)
  - Kubernetes API directly (RESTful calls)

---

## 🎯 Key Highlights

✅ Fully declarative and self-healing architecture  
✅ Master–Worker separation for high scalability  
✅ Layered design for modular control  
✅ Extensible and cloud-agnostic  
✅ Auto-scaling, rolling updates, and zero downtime deployments  

---

## 🧩 Summary Flow
> **Clients → Ingress → Services → Pods → Containers → Config & Storage**  
> Managed by **Control Plane → API Server → etcd → Controller Manager → Scheduler**

---

## 📚 Reference Topics for Next Day
🔹 Day-3 → Kubernetes Components in Action (Deep Dive into Pods, Deployments, and Services)  
🔹 Day-4 → Networking & Service Discovery  

---

<p align="center">
  💙 Designed & Maintained by <strong>Tech With Diwana</strong>  
  <br>
  <i>Edited for Education — Kubernetes Zero to Hero Series</i>
</p>
