# 🏗️ Kubernetes Cluster Architecture

## 1. Control Plane (Master Node)
* **`kube-apiserver`:** Central REST API front door; the only component that talks directly to `etcd`.
* **`etcd`:** Distributed key-value store holding the entire cluster state and configuration.
* **`kube-scheduler`:** Watches unscheduled Pods and assigns them to the best Worker Node based on resources, taints/tolerations, and affinity.
* **`kube-controller-manager`:** Runs core reconciliation loops (Node, ReplicaSet, EndpointSlice, Job controllers).
* **`cloud-controller-manager`:** Integrates with AWS/Azure/GCP APIs to provision LoadBalancers and manage cloud routes.

## 2. Worker Nodes
* **`kubelet`:** Node agent that ensures containers described in PodSpecs are running and healthy.
* **Container Runtime (`containerd` / `CRI-O`):** Pulls images and executes containers.
* **`kube-proxy`:** Maintains host network rules (`iptables`/`IPVS`) to route Service traffic to Pods.
