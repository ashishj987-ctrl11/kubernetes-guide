# Day 34: Pods, ReplicaSets & Deployments (Minikube on AWS EC2)

## Lab Environment
- **Cloud Host:** AWS EC2 (Ubuntu Linux) with 20 GB EBS volume & 2 GB swap
- **Cluster:** Single-node Minikube (`--driver=docker`)
- **Manifests:** Sourced from official Kubernetes documentation

## Key Takeaways & Verification
1. **Standalone Pod (`pod.yml`):** Deployed Nginx, verified internal Pod IP via `minikube ssh` + `curl`, and confirmed standalone Pods do not auto-recover when deleted.
2. **Deployment & ReplicaSet (`deployment.yml`):**
   - **Auto-Healing:** Deleted active Pods and verified the ReplicaSet controller automatically recreated them.
   - **Horizontal Scaling:** Updated `replicas: 3` and applied declaratively (`kubectl apply -f deployment.yml`).
