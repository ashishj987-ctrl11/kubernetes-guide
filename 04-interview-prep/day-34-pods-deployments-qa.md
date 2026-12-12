# Day 34: Pods, ReplicaSets & Deployments — Architecture & Interview Q&A

## 1. High-Level Lab Architecture (AWS EC2 + Docker + Minikube)

```mermaid
flowchart TB
    User["DevOps Engineer (MobaXterm SSH)"] -->|kubectl apply -f| EC2["AWS EC2 Instance (Ubuntu Linux)"]
    subgraph EC2_Layer ["EC2 Host Layer (20GB EBS + 2GB Swap)"]
        CLI["kubectl CLI"] --> Docker["Docker Engine (--driver=docker)"]
        subgraph Minikube_Node ["Minikube Single-Node Cluster"]
            API["kube-apiserver"] --> Controller["Deployment & ReplicaSet Controller"]
            Controller --> Pod1["Pod: nginx-1 (10.244.0.x)"]
            Controller --> Pod2["Pod: nginx-2 (10.244.0.y)"]
            Controller --> Pod3["Pod: nginx-3 (10.244.0.z)"]
        end
    end
```

---

## 2. Deployment Hierarchy & Auto-Healing Reconciliation Loop

```mermaid
flowchart LR
    Deploy["Deployment (nginx-deployment)"] -->|Manages & Updates| RS["ReplicaSet (replicas: 3)"]
    RS -->|Monitors Actual vs Desired State| P1["Pod 1 (Running)"]
    RS -->|Monitors Actual vs Desired State| P2["Pod 2 (Running)"]
    RS -->|Auto-Heals if Deleted| P3["Pod 3 (Recreated)"]
```

---

## 3. Top DevOps Interview Questions & Answers

### Q1: What is the difference between a Pod, a ReplicaSet, and a Deployment?
* **Pod:** The smallest deployable unit in Kubernetes that encapsulates one or more containers sharing the same network namespace (IP/ports) and storage volumes. Standalone Pods do **not** self-heal if they crash or get deleted.
* **ReplicaSet:** Ensures a specified number of identical Pod replicas are running at all times, providing **auto-healing** and **horizontal scaling**.
* **Deployment:** A higher-level abstraction that manages ReplicaSets and handles application lifecycle updates, adding **zero-downtime rolling updates** and **rollbacks** (`kubectl rollout undo`).

### Q2: How does Kubernetes achieve Auto-Healing when a Pod is deleted?
* The **ReplicaSet Controller** runs a continuous control loop (reconciliation loop) comparing the **Desired State** (defined in the YAML manifest, e.g., `replicas: 3`) against the **Actual State** in the cluster.
* When a Pod is deleted or crashes, the controller detects the drift (`2 != 3`) and instructs the API Server and Scheduler to spin up a replacement Pod with a new unique name and IP address.

### Q3: What is the difference between `kubectl create -f` and `kubectl apply -f`?
* **`kubectl create -f` (Imperative):** Tells Kubernetes to create a brand-new resource. If the resource already exists, it fails with an `AlreadyExists` error.
* **`kubectl apply -f` (Declarative):** Creates the resource if it does not exist, or calculates the diff and updates the existing resource in-place (storing the `last-applied-configuration` annotation).

### Q4: Why can't you reach a Pod's IP address directly from outside the cluster?
* Pod IPs (`10.244.0.x`) are private, ephemeral internal cluster IPs assigned by the Container Network Interface (CNI). Because Pods are destroyed and recreated with new IPs during scaling or healing, Kubernetes uses a **Service** (`ClusterIP`, `NodePort`, or `LoadBalancer`) to expose a stable network endpoint.

### Q5: How do you troubleshoot a Pod stuck in `Pending` or `CrashLoopBackOff`?
1. Run `kubectl get pods` to check the status and restart count.
2. Run **`kubectl describe pod <pod-name>`** to inspect the **Events** log at the bottom (which surfaces scheduling failures, insufficient CPU/RAM, or image pull errors).
3. Run **`kubectl logs <pod-name>`** (or `kubectl logs <pod-name> --previous` for crashed containers) to inspect standard output/error logs from the container.
