# 🚀 Kubernetes Quick Reference - Jwala's Cheatsheet

**Level:** Beginner to Intermediate  
**Purpose:** Quick lookup for commands and syntax

---

## 🎯 Most Used Commands

### Checking Cluster Status
```bash
kubectl cluster-info              # Cluster info
kubectl get nodes                 # List nodes
kubectl get nodes -o wide         # More details
kubectl describe node <node>      # Node details
```

### Pod Operations
```bash
kubectl get pods                  # List pods
kubectl get pods -A               # All namespaces
kubectl get pods -n <ns>          # Specific namespace
kubectl describe pod <pod>        # Pod details
kubectl logs <pod>                # Container logs
kubectl logs -f <pod>             # Follow logs
kubectl logs <pod> -c <container> # Specific container
kubectl exec -it <pod> -- bash    # Shell access
kubectl delete pod <pod>          # Delete pod
```

### Deployment Operations
```bash
kubectl create deployment <name> --image=<image>
kubectl get deployments
kubectl describe deployment <name>
kubectl apply -f deployment.yaml
kubectl scale deployment <name> --replicas=5
kubectl set image deployment/<name> <cont>=<image>:<tag>
kubectl rollout status deployment/<name>
kubectl rollout history deployment/<name>
kubectl rollout undo deployment/<name>
kubectl rollout undo deployment/<name> --to-revision=2
kubectl delete deployment <name>
```

### Service Operations
```bash
kubectl get svc
kubectl describe svc <svc>
kubectl expose deployment <name> --type=LoadBalancer --port=80
kubectl delete svc <svc>
```

### Namespace Operations
```bash
kubectl get namespaces
kubectl create namespace <name>
kubectl apply -f deployment.yaml -n <namespace>
kubectl get pods -n <namespace>
kubectl delete namespace <namespace>
```

### ConfigMap & Secret
```bash
# ConfigMap
kubectl create configmap <name> --from-literal=key=value
kubectl get configmap
kubectl describe configmap <name>
kubectl delete configmap <name>

# Secret
kubectl create secret generic <name> --from-literal=key=value
kubectl get secret
kubectl describe secret <name>
```

### Useful Flags
```bash
-n <ns>          # Specific namespace
-A               # All namespaces
-o yaml          # YAML output
-o json          # JSON output
-o wide          # More columns
--watch          # Watch for changes
-f <file>        # From file
--all            # All objects
```

---

## 📝 Common YAML Patterns

### Simple Deployment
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
        ports:
        - containerPort: 80
```

### Service (ClusterIP)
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

### Service (LoadBalancer)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

### Service (NodePort)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app
spec:
  type: NodePort
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30080
```

### ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  DATABASE_URL: "postgres://db:5432"
  LOG_LEVEL: "info"
```

### Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: dXNlcm5hbWU=
  password: cGFzc3dvcmQ=
```

### StatefulSet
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

### Ingress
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

### Namespace
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
```

---

## 🔍 Debugging Commands

```bash
# Get all resources
kubectl get all

# Get all in namespace
kubectl get all -n <namespace>

# Get events
kubectl get events
kubectl get events -n <namespace>

# Describe for detailed info
kubectl describe pod <pod>
kubectl describe deployment <deployment>
kubectl describe svc <svc>

# Logs
kubectl logs <pod>
kubectl logs <pod> --previous        # Previous container
kubectl logs -f <pod>                # Follow

# Exec into pod
kubectl exec -it <pod> -- bash
kubectl exec -it <pod> -c <cont> -- bash

# Port forward (for testing)
kubectl port-forward <pod> 8080:8080
kubectl port-forward svc/<svc> 8080:80

# Copy files
kubectl cp <pod>:/path <local-path>
kubectl cp <local-path> <pod>:/path
```

---

## 🏷️ Labels & Selectors

### Label Operations
```bash
# Add label
kubectl label pod <pod> key=value
kubectl label deployment <dep> key=value

# Remove label
kubectl label pod <pod> key-

# Get by label
kubectl get pods -l app=my-app
kubectl get pods -l env=production

# Show labels
kubectl get pods --show-labels
```

### Label Selectors in YAML
```yaml
# Exact match
selector:
  matchLabels:
    app: my-app

# Set-based
selector:
  matchExpressions:
  - key: env
    operator: In
    values:
    - dev
    - staging
```

---

## 📦 Useful Multi-Command Operations

```bash
# Delete everything in namespace
kubectl delete all --all -n <namespace>

# Apply multiple files
kubectl apply -f ./folder/

# Get all resources
kubectl get all

# Scale deployment to 0
kubectl scale deployment <name> --replicas=0

# Force delete pod
kubectl delete pod <pod> --grace-period=0 --force

# Watch pods (auto-refresh)
kubectl get pods --watch

# Get pod with custom columns
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase

# Tail logs from all pods
kubectl logs -l app=my-app -f

# Execute command in all pods
kubectl get pods -o name | xargs -I {} kubectl exec {} -- command
```

---

## 🎯 Workflow Examples

### Deploy an App
```bash
# 1. Create deployment manifest
cat > deployment.yaml << EOF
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
EOF

# 2. Apply
kubectl apply -f deployment.yaml

# 3. Verify
kubectl get deployments
kubectl get pods

# 4. Expose
kubectl expose deployment my-app --type=LoadBalancer --port=80

# 5. Check service
kubectl get svc my-app
```

### Update an App
```bash
# Update image
kubectl set image deployment/my-app my-app=nginx:1.21

# Check rollout
kubectl rollout status deployment/my-app

# Check history
kubectl rollout history deployment/my-app

# Rollback if needed
kubectl rollout undo deployment/my-app
```

### Scale an App
```bash
kubectl scale deployment my-app --replicas=5
kubectl get pods --watch  # Watch them spin up
```

### Debug a Pod
```bash
# Get pod status
kubectl describe pod my-pod

# Check logs
kubectl logs my-pod

# Check previous logs
kubectl logs my-pod --previous

# Get shell access
kubectl exec -it my-pod -- bash
```

---

## 🔐 Security Commands

```bash
# Check RBAC
kubectl auth can-i create pods
kubectl auth can-i delete nodes

# View RBAC bindings
kubectl get rolebindings
kubectl get clusterrolebindings

# View service accounts
kubectl get serviceaccounts
kubectl describe sa <sa>

# View RBAC roles
kubectl get roles
kubectl get clusterroles
```

---

## 📊 Resource Limits

### Set resource limits in deployment
```yaml
spec:
  containers:
  - name: app
    image: nginx
    resources:
      requests:
        memory: "64Mi"
        cpu: "250m"
      limits:
        memory: "128Mi"
        cpu: "500m"
```

### Common resource values
```
CPU:    100m = 0.1 CPU
        500m = 0.5 CPU
        1000m = 1 CPU

Memory: 128Mi, 256Mi, 512Mi, 1Gi, 2Gi, etc.
```

---

## 🚀 Pro Tips & Tricks

1. **Alias kubectl** for faster typing:
   ```bash
   alias k=kubectl
   alias kgp="kubectl get pods"
   alias kg="kubectl get"
   alias kd="kubectl describe"
   alias kl="kubectl logs"
   alias ke="kubectl exec"
   ```

2. **Use -w flag to watch**:
   ```bash
   kubectl get pods -w
   ```

3. **Combine selectors**:
   ```bash
   kubectl get pods -l app=my-app -n production
   ```

4. **Quick debugging**:
   ```bash
   kubectl describe pod <name>  # Shows events!
   ```

5. **Pipe for complex tasks**:
   ```bash
   kubectl get pods -o name | xargs kubectl delete
   ```

---

## ⚠️ Common Mistakes

❌ Using ReplicaSets directly (use Deployments!)  
❌ Creating pods directly (use Deployments!)  
❌ Forgetting `-n namespace` flag  
❌ Not using labels for organization  
❌ Storing secrets in ConfigMaps  
❌ Not setting resource limits  
❌ Forgetting to expose deployments  

---

## 📚 When to Use What

| Use Case | Object |
|----------|--------|
| Run stateless app | Deployment |
| Run database | StatefulSet |
| Internal networking | Service (ClusterIP) |
| External access | Service (LoadBalancer) or Ingress |
| Store config | ConfigMap |
| Store secrets | Secret |
| Run once | Job |
| Run on schedule | CronJob |
| Run on all nodes | DaemonSet |
| One copy per pod | Deployment |
| Storage | PersistentVolume + PersistentVolumeClaim |

---

## 🎯 Remember

- **Deployments** are your bread and butter
- **Services** expose your deployments
- **Namespaces** organize everything
- **ConfigMaps/Secrets** configure your apps
- **Labels** help you manage at scale

---

**Last Updated:** 2026-07-26  
**Created by:** Jwala  
**Status:** Quick Reference & Growing 📚
