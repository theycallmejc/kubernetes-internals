# 📦 Day 6: Pods, Deployments & ReplicaSets - Jwala's Guide

**Level:** Beginner | **Time:** ~2 hours | **Focus:** Running your first applications

Today we learn the **three core objects** for running apps in Kubernetes. These are the most important concepts you'll use daily.

---

## 🎯 What You'll Learn Today

- ✅ What is a Pod? (The basic unit)
- ✅ What is a ReplicaSet? (Keeping multiple copies running)
- ✅ What is a Deployment? (Managing updates)
- ✅ How to create and manage each
- ✅ Real examples and hands-on practice

---

## 📦 Part 1: Pods (The Basics)

### What is a Pod?

A **Pod is the smallest thing you can deploy** in Kubernetes. Think of it as a wrapper around a container.

```
┌─────────────────┐
│      Pod        │
│  ┌───────────┐  │
│  │ Container │  │
│  │  (Docker) │  │
│  └───────────┘  │
└─────────────────┘
```

### Simple Explanation

- **Pod** = Container + Kubernetes management
- Usually 1 container per pod
- Can have multiple containers (advanced use case)
- Pods are **temporary** - they can be deleted

### Key Points

✅ Pods have their own IP address  
✅ Containers inside a pod share storage  
✅ Pods are created and destroyed automatically  
✅ Don't create pods directly (use Deployments instead!)  

### Example

```bash
# DON'T do this directly:
kubectl run my-pod --image=nginx

# You'll learn the RIGHT way below ⬇️
```

---

## 🔄 Part 2: ReplicaSets (Multiple Copies)

### What is a ReplicaSet?

A **ReplicaSet ensures a specific number of Pod copies are always running**.

```
ReplicaSet: "I want 3 copies of this app"
         ↓
Kubernetes: Creates 3 pods
         ↓
One pod crashes → Kubernetes creates a new one
         ↓
Still 3 pods running ✅
```

### Simple Explanation

**ReplicaSet = Automated pod manager**

If you say "I want 3 copies":
- 3 pods run
- One dies → Automatically replaced
- You deploy new version → All get updated

### Why Use ReplicaSets?

1. **Reliability** - If pod dies, a new one starts
2. **Load distribution** - Spread requests across pods
3. **Easy scaling** - Just change the number

### Example YAML

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: my-app-rs
spec:
  replicas: 3  # Want 3 copies
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: nginx:latest
```

### Commands

```bash
# Create a replicaset
kubectl apply -f replicaset.yaml

# See running pods
kubectl get pods

# Scale to 5 copies
kubectl scale rs my-app-rs --replicas=5

# Check status
kubectl get rs
```

---

## 🚀 Part 3: Deployments (The Right Way)

### What is a Deployment?

A **Deployment is the best way to run your apps**. It manages ReplicaSets automatically.

```
┌──────────────┐
│ Deployment   │
└──────┬───────┘
       │ manages
       ↓
┌──────────────┐
│ ReplicaSet   │
└──────┬───────┘
       │ creates/manages
       ↓
┌──────────────┐
│ Pods (3x)    │
└──────────────┘
```

### Why Deployments?

**Deployments handle:**
- ✅ Creating ReplicaSets for you
- ✅ Rolling updates (gradual app updates)
- ✅ Rollbacks (go back to previous version)
- ✅ Scaling up or down
- ✅ Self-healing (restart failed pods)

### Simple Explanation

**Use Deployments, not ReplicaSets directly.**

Deployment says:
> "Run 3 copies of my app. If I deploy a new version, gradually replace them. If something goes wrong, rollback."

### Example YAML

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: nginx:1.20
        ports:
        - containerPort: 80
```

### Common Commands

```bash
# Create deployment
kubectl apply -f deployment.yaml

# See deployments
kubectl get deployments

# See pods created by deployment
kubectl get pods

# See replica sets
kubectl get rs

# Update image to new version
kubectl set image deployment/my-app my-app=nginx:1.21

# Check rollout status
kubectl rollout status deployment/my-app

# Rollback to previous version
kubectl rollout undo deployment/my-app

# Scale deployment
kubectl scale deployment my-app --replicas=5
```

---

## 🔄 How They Work Together

### Example: Deploy, Update, Rollback

```
1. Deploy v1 of app (3 replicas)
   kubectl apply -f deployment.yaml
       ↓
2. Deployment creates ReplicaSet
   ReplicaSet creates 3 Pods
       ↓
   ┌─────────────────────┐
   │ 3 pods running v1   │
   └─────────────────────┘

3. You want to update to v2
   kubectl set image deployment/my-app my-app=nginx:1.21
       ↓
   Deployment creates NEW ReplicaSet
   Gradually kills old pods, creates new ones
       ↓
   ┌─────────────────────┐
   │ 3 pods running v2   │
   └─────────────────────┘

4. Oh no! v2 has bugs!
   kubectl rollout undo deployment/my-app
       ↓
   Deployment rolls back to previous ReplicaSet
       ↓
   ┌─────────────────────┐
   │ 3 pods running v1   │
   └─────────────────────┘
```

---

## 📊 Quick Comparison

| Aspect | Pod | ReplicaSet | Deployment |
|--------|-----|------------|-----------|
| **Creates** | Containers | Pods | ReplicaSets |
| **Self-heals** | No | Yes | Yes |
| **Rolling updates** | No | No | **Yes** ✅ |
| **Use directly?** | No | No | **Yes** ✅ |
| **Typical purpose** | Temporary | Rare | **Most common** ✅ |

---

## 🎮 Hands-On Exercise

### Step 1: Create a Deployment

```yaml
# my-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.20
```

```bash
kubectl apply -f my-app.yaml
kubectl get deployments
kubectl get pods
```

### Step 2: Scale It Up

```bash
kubectl scale deployment nginx-app --replicas=5
kubectl get pods  # See 5 now
```

### Step 3: Update the Version

```bash
kubectl set image deployment/nginx-app nginx=nginx:1.21
kubectl rollout status deployment/nginx-app  # Watch it happen
```

### Step 4: Rollback

```bash
kubectl rollout undo deployment/nginx-app
kubectl rollout status deployment/nginx-app
```

---

## 📝 Key Takeaways

1. **Pods** = Smallest unit (usually 1 container each)
2. **ReplicaSets** = Keep multiple pods running (don't use directly)
3. **Deployments** = Best way to run apps (use this!)
4. **Deployments handle** rolling updates and rollbacks
5. **Deployments create** ReplicaSets, which create Pods

---

## ❓ Common Questions

**Q: Can a pod have multiple containers?**  
A: Yes, but rarely. Usually one container per pod.

**Q: What if I don't specify replicas?**  
A: It defaults to 1 - only one copy.

**Q: Can I delete a deployment?**  
A: Yes, but all its pods will be deleted too.

**Q: How does rolling update work?**  
A: Deployment gradually replaces old pods with new ones, so no downtime.

---

## 🎯 Next Steps

- ✅ You can now deploy and manage applications!
- ⏭️ **Day 7** will teach you **Services** (how to access your apps)
- ⏭️ **Day 8** will teach you **ConfigMaps** (managing configuration)

---

**Remember:** If you only learn one thing today: **Always use Deployments!** 🚀
twd-cluster-control-plane   Ready    control-plane   1m    v1.29.2
```

---

## 🌱 Step 2: Create Namespace
Namespaces are used to logically separate environments.

```bash
kubectl create ns day6
```

✅ **Output:**
```
namespace/day6 created
```

---

## 🧩 Step 3: Understanding Pods

### 🔍 What is a Pod?
A **Pod** is the smallest deployable unit in Kubernetes — it encapsulates one or more containers that share the same storage and network.

### 📄 nginx-pod.yaml
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: day6
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
```

### ▶️ Create Pod
```bash
kubectl apply -f nginx-pod.yaml
```

### 🔎 Verify Pod
```bash
kubectl -n day6 get pods -o wide
```

✅ **Output:**
```
NAME         READY   STATUS    RESTARTS   AGE   IP          NODE
nginx-pod    1/1     Running   0          1m    10.244.0.5  twd-cluster-control-plane
```

---

## 🧩 Step 4: ReplicaSets

### 🔍 What is a ReplicaSet?
A **ReplicaSet** ensures a specified number of identical Pods are always running.  
If one fails, it automatically creates a new one.

### 📄 rs-nginx.yaml
```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: rs-nginx
  namespace: day6
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
```

### ▶️ Apply ReplicaSet
```bash
kubectl apply -f rs-nginx.yaml
kubectl -n day6 get rs,pods
```

✅ **Output:**
```
NAME               DESIRED   CURRENT   READY   AGE
rs-nginx           3         3         3       1m
```

If you delete a Pod:
```bash
kubectl -n day6 delete pod <pod-name>
kubectl -n day6 get pods
```
🧠 ReplicaSet automatically recreates it!

---

## 🧩 Step 5: Deployments

### 🔍 What is a Deployment?
A **Deployment** is a higher-level abstraction over ReplicaSets.  
It manages updates, rollbacks, and scaling.

### 📄 deploy-nginx.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deploy-nginx
  namespace: day6
spec:
  replicas: 3
  selector:
    matchLabels:
      app: d-nginx
  template:
    metadata:
      labels:
        app: d-nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
```

### ▶️ Apply Deployment
```bash
kubectl apply -f deploy-nginx.yaml
kubectl -n day6 get deploy,rs,pods
```

✅ **Output:**
```
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
deploy-nginx       3/3     3            3           1m
```

---

## 🌐 Step 6: Expose Deployment (NodePort Service)

### ▶️ Create Service
```bash
kubectl -n day6 expose deployment deploy-nginx --type=NodePort --port=80
kubectl -n day6 get svc
```

Open browser → `http://localhost:30080`  
✅ You should see the Nginx welcome page.

---

## ⚡ Step 7: Scaling & Rolling Updates

### 🧱 Scale Deployment
```bash
kubectl -n day6 scale deployment deploy-nginx --replicas=5
kubectl -n day6 get pods
```

### 🔄 Rolling Update
```bash
kubectl -n day6 set image deployment/deploy-nginx nginx=nginx:1.27
kubectl -n day6 rollout status deployment deploy-nginx
```

### 🔙 Rollback
```bash
kubectl -n day6 rollout undo deployment deploy-nginx
```

---

## 🧹 Step 8: Cleanup
```bash
kubectl delete ns day6
```

✅ Deletes all Pods, ReplicaSets, Deployments, and Services inside `day6` namespace.

---

## 🧭 Summary Table

| Resource | Description | Self-Healing | Rollback | Scaling |
|-----------|--------------|---------------|-----------|----------|
| Pod | Runs container(s) | ❌ | ❌ | ❌ |
| ReplicaSet | Maintains number of Pods | ✅ | ❌ | ✅ |
| Deployment | Manages ReplicaSets | ✅ | ✅ | ✅ |

---

## 📚 Full Workflow Recap

1️⃣ Setup Kind cluster using `kind-config.yaml`  
2️⃣ Create a new namespace `day6`  
3️⃣ Deploy a Pod (`nginx-pod.yaml`)  
4️⃣ Manage Pods using ReplicaSet (`rs-nginx.yaml`)  
5️⃣ Automate scaling and versioning with Deployment (`deploy-nginx.yaml`)  
6️⃣ Expose using NodePort service  
7️⃣ Scale, update, rollback, and clean up  

---

<p align="center">
  <b>💻 Follow the Full Series →</b><br>
  <a href="https://www.youtube.com/playlist?list=PL9YnOxYKGRNM977HPsLGTdpXbyI6adgC2">
    <img src="https://img.shields.io/badge/YouTube%20Series-Tech%20With%20Diwana-red?style=for-the-badge&logo=youtube" />
  </a>
</p>
