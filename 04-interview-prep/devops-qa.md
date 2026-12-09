# 🎯 Kubernetes & Container DevOps Interview Q&A

### 1. What is a container vs. a Virtual Machine?
A container bundles an app and its dependencies into an isolated process sharing the host OS kernel (via Linux **namespaces** and **cgroups**), whereas a VM virtualizes hardware and boots a full guest OS.

### 2. What issues with Docker do Podman and Buildah solve?
They eliminate Docker's root-privileged background daemon (`dockerd`), run natively rootless via user namespaces, separate container runtime (Podman) from image building (Buildah), and natively support Kubernetes Pods.

### 3. `ENTRYPOINT` vs. `CMD` in Docker?
`ENTRYPOINT` defines the fixed main executable (runtime args append to it); `CMD` provides default arguments or a fallback command that gets overwritten by `docker run` arguments.

### 4. What are Distroless images?
Minimal container images containing only the app and runtime dependencies—no shell (`bash`/`sh`) or package manager—reducing image size, CVE noise, and attack surface.

### 5. `kube-controller-manager` vs. `cloud-controller-manager`?
`kube-controller-manager` manages internal cluster loops (ReplicaSets, Nodes, Endpoints). `cloud-controller-manager` handles cloud provider APIs (provisioning LoadBalancers, cloud routes, verifying terminated cloud VMs).
