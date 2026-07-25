# 📚 Kubernetes Concepts Guide - Simplified Explanations

**By:** Jwala  
**Purpose:** Simple reference for all core Kubernetes concepts  
**Level:** Beginner-friendly

---

## 🎯 Table of Contents

1. [Basic Building Blocks](#basic-building-blocks)
2. [Workload Management](#workload-management)
3. [Networking](#networking)
4. [Configuration](#configuration)
5. [Storage](#storage)
6. [Observability](#observability)
7. [Commands Reference](#commands-reference)

---

## Basic Building Blocks

### Pod 📦

**What is it?**  
The smallest deployable unit in Kubernetes - a wrapper around your container(s).

**Simple Explanation:**
```
Pod = Container + Kubernetes management overhead
```

**Key Points:**
- Usually contains 1 container
- Gets its own IP address
- All containers in a pod share network namespace
- Pods are ephemeral (temporary)

**When to use:**
- Never create pods directly!
- Always use Deployments

**Example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
  - name: app
    image: nginx:latest
```

**Commands:**
```bash
kubectl get pods
kubectl describe pod my-app
kubectl logs my-app
kubectl delete pod my-app
```

---

### Node 🏗️

**What is it?**  
A physical or virtual machine that runs containers.

**Simple Explanation:**
```
Node = Worker machine in your cluster
```

**Key Points:**
- Runs one or more pods
- Has a kubelet agent
- Sends status reports to control plane
- Can have labels and taints

**Commands:**
```bash
kubectl get nodes
kubectl describe node <node-name>
kubectl label node <node> key=value
kubectl taint node <node> key=value:NoSchedule
```

---

### Cluster 🌐

**What is it?**  
Multiple nodes working together with a control plane.

**Simple Explanation:**
```
Cluster = Control Plane + Worker Nodes
```

**Types:**
- Single-node (development only)
- Multi-node (production)

**Commands:**
```bash
kubectl cluster-info
kubectl get nodes
```

---

## Workload Management

### Deployment 🚀

**What is it?**  
The main way to run applications. Manages ReplicaSets and handles updates.

**Simple Explanation:**
```
"I want 3 copies of my app, with auto-healing and easy updates"
```

**Key Features:**
- ✅ Multiple replicas
- ✅ Rolling updates (gradual replacement)
- ✅ Rollbacks (go back to previous version)
- ✅ Auto-healing (restart failed pods)
- ✅ Easy scaling

**When to use:**
- Default choice for running apps
- Always use this!

**Example:**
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
        image: nginx:latest
```

**Commands:**
```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl scale deployment my-app --replicas=5
kubectl set image deployment/my-app my-app=nginx:1.21
kubectl rollout status deployment/my-app
kubectl rollout undo deployment/my-app
```

---

### ReplicaSet 🔄

**What is it?**  
Ensures exact number of pod replicas are running.

**Simple Explanation:**
```
"Make sure 3 pods are always running"
```

**Important Note:**
- Don't use ReplicaSets directly
- Deployments create ReplicaSets automatically
- Only use ReplicaSets in rare cases

**Commands:**
```bash
kubectl get rs
kubectl scale rs my-rs --replicas=5
```

---

### StatefulSet 🗂️

**What is it?**  
Like Deployment but for stateful applications (databases, cache clusters).

**Simple Explanation:**
```
Deployment = Stateless app (web server)
StatefulSet = Stateful app (database, cache)
```

**Key Features:**
- Pods have stable names (pod-0, pod-1, etc.)
- Persistent storage per pod
- Ordered deployment and scaling
- Stable network identity

**When to use:**
- Databases (MySQL, PostgreSQL)
- Cache clusters (Redis, Memcached)
- Message queues (RabbitMQ, Kafka)

**Example:**
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 3
  selector:
    matchLabels:
      app: mysql
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql:8.0
```

---

### DaemonSet 👥

**What is it?**  
Runs one pod on every node.

**Simple Explanation:**
```
"I want this running on ALL nodes"
```

**When to use:**
- Monitoring agents (collect metrics from all nodes)
- Log collectors (collect logs from all nodes)
- Network plugins (need one on each node)

**Example:**
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-monitor
spec:
  selector:
    matchLabels:
      app: monitor
  template:
    metadata:
      labels:
        app: monitor
    spec:
      containers:
      - name: monitor
        image: monitor-agent:latest
```

---

### Job & CronJob ⏰

**What is it?**  
Run tasks once (Job) or on schedule (CronJob).

**Simple Explanation:**
```
Job = Run once and complete
CronJob = Run on schedule (like cron jobs in Linux)
```

**When to use:**
- Database backups
- Data processing
- Batch jobs
- Scheduled cleanup

**Example:**
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: backup
spec:
  template:
    spec:
      containers:
      - name: backup
        image: backup-tool:latest
      restartPolicy: Never
```

---

## Networking

### Service 🌐

**What is it?**  
Stable network address for pods (load balancer).

**Simple Explanation:**
```
Service = Phone number for your app
Pod = Phone (keeps changing)
```

**Key Points:**
- Provides stable IP and DNS name
- Load balances traffic
- Pod changes don't matter, Service stays the same

**Types:**
1. **ClusterIP** - Internal only (default)
2. **NodePort** - External access via node port
3. **LoadBalancer** - External load balancer
4. **ExternalName** - Points to external service

**Example:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

**Commands:**
```bash
kubectl get svc
kubectl describe svc my-app
kubectl expose deployment my-app --type=LoadBalancer --port=80
```

---

### Ingress 🚪

**What is it?**  
HTTP/HTTPS entry point for external traffic.

**Simple Explanation:**
```
Ingress = Front door to your cluster
Service = Door to specific room
```

**Key Features:**
- Route based on hostname
- Route based on URL path
- TLS termination
- Load balancing at HTTP level

**Example:**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
spec:
  rules:
  - host: myapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: my-app
            port:
              number: 80
```

---

### NetworkPolicy 🔐

**What is it?**  
Firewall rules for pod-to-pod communication.

**Simple Explanation:**
```
"Only backend pods can talk to database pods"
```

**Key Features:**
- Ingress rules (what can talk to this pod)
- Egress rules (what this pod can talk to)
- Label-based rules

**Example:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-policy
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: backend
```

---

## Configuration

### ConfigMap 🗝️

**What is it?**  
Store non-sensitive configuration data.

**Simple Explanation:**
```
ConfigMap = Container for configuration files
```

**Use for:**
- Database URLs
- App settings
- Configuration files
- Environment variables

**Example:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_URL: "postgres://db:5432"
  LOG_LEVEL: "info"
  config.yaml: |
    server:
      port: 8080
```

**Usage in Pod:**
```yaml
spec:
  containers:
  - name: app
    image: my-app
    env:
    - name: DATABASE_URL
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DATABASE_URL
    volumeMounts:
    - name: config
      mountPath: /etc/config
  volumes:
  - name: config
    configMap:
      name: app-config
```

**Commands:**
```bash
kubectl create configmap app-config --from-literal=key=value
kubectl get configmap
kubectl describe configmap app-config
```

---

### Secret 🔐

**What is it?**  
Store sensitive data (passwords, tokens, keys).

**Simple Explanation:**
```
Secret = Secure storage for sensitive data
```

**Use for:**
- Passwords
- API tokens
- SSH keys
- Database credentials

**Types:**
- Opaque (default, key-value pairs)
- docker-registry (for image pull)
- basic-auth
- ssh-auth
- tls

**Example:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: dXNlcm5hbWU=  # base64 encoded
  password: cGFzc3dvcmQ=  # base64 encoded
```

**Commands:**
```bash
kubectl create secret generic db-secret --from-literal=password=mypass
kubectl get secret
kubectl describe secret db-secret
```

**⚠️ Important:** Secrets are base64 encoded, not encrypted by default!

---

### Namespace 📁

**What is it?**  
Virtual cluster for organizing and isolating resources.

**Simple Explanation:**
```
Namespace = Folder for organizing resources
```

**Default Namespaces:**
- `default` - Where you deploy by default
- `kube-system` - Kubernetes system components
- `kube-public` - Publicly readable data

**When to use:**
- Separate dev, staging, production
- Multi-team clusters
- Resource quotas per team

**Example:**
```bash
kubectl create namespace production
kubectl apply -f deployment.yaml -n production
kubectl get pods -n production
```

---

## Storage

### Volume 💾

**What is it?**  
Persistent or temporary storage for pods.

**Simple Explanation:**
```
Pod = Temporary session
Volume = Permanent hard drive
```

**Types:**
1. **emptyDir** - Temporary, deleted with pod
2. **hostPath** - File on host machine
3. **persistentVolumeClaim** - Persistent storage

**Example:**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    emptyDir: {}
```

---

### PersistentVolume (PV) & PersistentVolumeClaim (PVC) 🗄️

**What are they?**  
Long-term storage that survives pod restarts.

**Simple Explanation:**
```
PV = Available storage
PVC = Request for storage
```

**How it works:**
1. Admin creates PV (storage resource)
2. Dev creates PVC (storage request)
3. Kubernetes matches them
4. Pod uses PVC

**Example:**
```yaml
# Admin creates PV
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
  - ReadWriteOnce

---

# Dev creates PVC
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi

---

# Pod uses PVC
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - name: data
      mountPath: /data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: my-pvc
```

---

### StorageClass 🎫

**What is it?**  
Defines how storage is provisioned.

**Simple Explanation:**
```
"When someone asks for storage, provision it automatically"
```

**Use for:**
- Automatic storage provisioning
- Different storage types (fast SSD, slow HDD)
- Cloud storage (EBS, GCE Persistent Disk)

---

## Observability

### Logs 📝

**What are they?**  
Output from your containers.

**Commands:**
```bash
# See logs from a pod
kubectl logs my-pod

# See logs from specific container (if multiple)
kubectl logs my-pod -c container-name

# Follow logs (like tail -f)
kubectl logs my-pod -f

# See logs from all pods in deployment
kubectl logs -l app=my-app
```

---

### Events 📢

**What are they?**  
Kubernetes notifications about what's happening.

**Commands:**
```bash
# See events in current namespace
kubectl get events

# See events in specific namespace
kubectl get events -n kube-system

# Describe shows recent events
kubectl describe pod my-pod
```

---

### Metrics & Monitoring 📊

**Common tools:**
- Prometheus (metrics collection)
- Grafana (visualization)
- Loki (log aggregation)

**Commands:**
```bash
# See resource usage
kubectl top nodes
kubectl top pods
```

---

## Commands Reference

### Essential Commands

```bash
# Check cluster
kubectl cluster-info
kubectl get nodes

# Work with pods
kubectl get pods
kubectl describe pod <name>
kubectl logs <pod>
kubectl exec -it <pod> -- /bin/bash
kubectl delete pod <name>

# Work with deployments
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl scale deployment <name> --replicas=5
kubectl set image deployment/<name> <container>=<image>
kubectl rollout status deployment/<name>
kubectl rollout undo deployment/<name>

# Work with services
kubectl get svc
kubectl expose deployment <name> --type=LoadBalancer --port=80
kubectl describe svc <name>

# Work with namespaces
kubectl get namespaces
kubectl create namespace <name>
kubectl get pods -n <namespace>
kubectl apply -f deployment.yaml -n <namespace>

# Debug
kubectl describe <resource> <name>
kubectl logs <pod>
kubectl get events
kubectl exec -it <pod> -- /bin/bash
```

---

## 📚 Learning Order

1. **Pods** - Understand the basic unit
2. **Deployments** - How to run apps
3. **Services** - How to expose apps
4. **Namespaces** - How to organize
5. **ConfigMaps & Secrets** - How to configure
6. **Volumes** - How to persist data
7. **StatefulSets** - For databases
8. **Ingress** - For external access
9. **NetworkPolicy** - For security

---

## 💡 Pro Tips

✅ Always use Deployments, not pods  
✅ Use namespaces to organize  
✅ Use labels for grouping  
✅ Keep services simple  
✅ Use ConfigMaps for config  
✅ Use Secrets for sensitive data  
✅ Always use resource requests/limits  
✅ Monitor everything  

---

## 🎯 Remember

**"Kubernetes is just managing containers automatically."**

Every concept ultimately:
- Creates/manages containers
- Or configures how they communicate
- Or manages how they're updated
- Or stores their data

Keep it simple! 🚀

---

**Last Updated:** 2026-07-26  
**Created by:** Jwala
