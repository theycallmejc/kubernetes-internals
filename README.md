# 🚀 Kubernetes Internals - Jwala's Learning Journey

Learn Kubernetes from **Ground Up** with **simple explanations**, **hands-on labs**, **real-world projects**, and **clear examples**.  
Perfect for anyone who wants to truly **understand how Kubernetes works**.

---

## 📘 About This Repository

This is my personal learning journey through Kubernetes. I've organized it as a **12-day progression** that takes you from **basic concepts** to **production-ready deployments**.  
Each day covers a new topic with **simple explanations**, **practical commands**, and **real examples** you can run.

---

## 🎯 Learning Path

| Day | Topic | What You'll Learn |
|-----|--------|-------------|
| 📖 Day 1 | [Introduction to Kubernetes](./Day-01-Introduction-to-Kubernetes) | What is Kubernetes & why it matters |
| 🏗️ Day 2 | [Kubernetes Architecture](./Day-2-Kubernetes-Architecture) | Control Plane, Nodes, and how they work |
| 🔧 Day 3 | [Cluster Setup](./Day-03-Kubernetes-Cluster-Setup) | Setting up your first cluster |
| 🎯 Day 4 | [Kind Demo](./Day-04-Kind-Demo) | Running Kubernetes locally |
| 📝 Day 5 | [YAML Basics](./Day-05_YAML-in-2-Minutes) | Understanding manifest files |
| 📦 Day 6 | [Pods, Deployments & ReplicaSets](./Day-06-Pods-Deployments-ReplicaSets) | Running containers |
| 🌐 Day 7 | [Services & Networking](./day7_kubernetes_zero_to_hero_Services) | Load balancing and discovery |
| 🏷️ Day 8 | [Namespaces, Labels & ConfigMaps](./day8_Namspaces-lables-selector-configmap-secret) | Organization and config |
| 🔌 Day 9 | [Networking, Ingress & Storage](./day-9-CNI%20Networking%2C%20Ingress%20%26%20NGINX%20Ingress%2C%20Persistent%20Volumes%20%26%20PVC%2C%20and%20Liveness%20%26%20Readiness%20Probes) | Advanced networking |
| 🏢 Day 10 | [3-Tier Application Project](./day10-project-3-Tier) | Real-world deployment |
| ⭐ Day 11 | [Best Practices & Patterns](./day11-k8s-zero-to-hero) | Production patterns |
| 📊 Day 12 | [Monitoring with Prometheus & Grafana](./day12-prometheus-grafana) | Observability |

---

## 🧠 Key Concepts Explained Simply

### Pod 📦
**What:** The smallest unit in Kubernetes (like a container wrapper)  
**Why:** Pods can hold multiple containers that need to work together  
**Example:** `Pod = Shipping container with your app inside`

### Deployment 🚀
**What:** Describes desired state (how many copies, which version, etc.)  
**Why:** Automatically manages your pods for you  
**Example:** `"I want 3 copies of my web app" → Deployment handles it`

### Service 🌐
**What:** A stable network address for your pods  
**Why:** Pods come and go, Services stay consistent  
**Example:** `Service = Restaurant phone number (stays same), Pod = Restaurant building (might move)`

### Namespace 📁
**What:** Virtual clusters for organizing resources  
**Why:** Separate dev, staging, and production in one cluster  
**Example:** `Namespace = Folder organizing different projects`

### ConfigMap & Secret 🔐
**What:** Store configuration and sensitive data  
**Why:** Keep code separate from its settings  
**Example:** `ConfigMap = Database URL, Secret = Password`

### Ingress 🚪
**What:** External traffic entry point to your cluster  
**Why:** Lets the outside world reach your services  
**Example:** `Ingress = Front door directing visitors to right rooms`

### Persistent Volume 💾
**What:** Storage that survives when pods restart  
**Why:** Pods are temporary, data needs to persist  
**Example:** `Pod = Temp session, PV = Permanent hard drive`

---

## ⚙️ Prerequisites

Before you start:
- Basic understanding of Docker 🐳  
- Installed **kubectl** command-line tool
- **Kubernetes cluster** (use Kind, Minikube, or cloud provider)
- Text editor (VS Code recommended)

---

## 📂 Repository Structure

```
kubernetes-internals/
│
├── Day-01-Introduction-to-Kubernetes/     # Start here!
├── Day-2-Kubernetes-Architecture/
├── Day-03-Kubernetes-Cluster-Setup/
├── Day-04-Kind-Demo/
├── Day-05_YAML-in-2-Minutes/
├── Day-06-Pods-Deployments-ReplicaSets/
├── day7_kubernetes_zero_to_hero_Services/
├── day8_Namspaces-lables-selector-configmap-secret/
├── day-9-CNI Networking.../
├── day10-project-3-Tier/
├── day11-k8s-zero-to-hero/
└── day12-prometheus-grafana/
```

---

## 🚀 Quick Start

```bash
# Check your cluster
kubectl cluster-info

# See what's running
kubectl get pods --all-namespaces

# Deploy a simple app
kubectl create deployment my-app --image=nginx

# Expose it
kubectl expose deployment my-app --type=LoadBalancer --port=80

# Watch it live
kubectl get pods --watch
```

---

## 💡 How to Use This Repository

1. **Start with Day 1** if you're new to Kubernetes
2. **Read the explanations** - they're intentionally simple
3. **Run the commands** - don't just read, practice!
4. **Try the examples** - each day has hands-on labs
5. **Move to the next day** - concepts build on each other
6. **Revisit when confused** - refer back to earlier days

---

## 📖 Tips for Success

✅ **Hands-on learning** - Run every command yourself  
✅ **Understand YAML** - It's the language of Kubernetes  
✅ **Read error messages** - They tell you what's wrong  
✅ **Use kubectl describe** - Your best debugging tool  
✅ **Check logs** - `kubectl logs` shows you what happened  
✅ **Start small** - Master one concept before moving on  
✅ **Break things** - That's how you learn!

---

## 🎓 What You'll Understand

- ✨ How Kubernetes actually works behind the scenes
- 🏗️ The architecture and how components interact
- 🚀 How to deploy and scale applications
- 🌐 How networking works in Kubernetes
- 💾 How to persist data
- 📊 How to monitor your cluster
- 🔒 How to manage configuration and secrets
- 🏢 How to deploy real-world applications

---

## 📝 Learning Philosophy

I believe in:
- **Simple before complex** - Start with concepts, then details
- **Hands-on practice** - Theory + practice = understanding
- **Real examples** - Learn with actual scenarios
- **Personal notes** - This is my journey, learn from it
- **Continuous learning** - Kubernetes evolves, keep updating

---

## 🤝 Contributing & Feedback

This is a personal learning repository. Feel free to:
- Use this for your own learning
- Reference it in your projects
- Suggest improvements
- Create your own version

---

## 📚 Resources

- [Kubernetes Official Docs](https://kubernetes.io/docs/)
- [kubectl Cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Kind - Local Kubernetes](https://kind.sigs.k8s.io/)
- [Minikube](https://minikube.sigs.k8s.io/)

---

## 👤 About This Repository

**Created by:** Jwala  
**Purpose:** Personal learning journey through Kubernetes  
**Status:** 📚 Actively Learning & Updating  
**Last Updated:** 2026-07-26

**"The best way to learn Kubernetes is to understand it, not memorize it."** - Jwala
