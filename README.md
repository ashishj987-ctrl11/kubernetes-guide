# 🚀 Kubernetes (K8s) Complete Guide & DevOps Interview Prep

A comprehensive, visual reference covering Kubernetes architecture, networking, core workloads, and real-world Senior DevOps interview questions.

---

## 🏗️ 1. Kubernetes Cluster Architecture

```mermaid
flowchart TB
    User([DevOps / kubectl]) -->|HTTPS / REST| APIServer

    subgraph ControlPlane [Control Plane / Master Node]
        APIServer[kube-apiserver] <--> ETCD[(etcd Key-Value Store)]
        APIServer <--> Scheduler[kube-scheduler]
        APIServer <--> KCM[kube-controller-manager]
        APIServer <--> CCM[cloud-controller-manager]
    end

    subgraph WorkerNode1 [Worker Node 1]
        Kubelet1[kubelet] <--> APIServer
        Kubelet1 --> Runtime1[containerd]
        Runtime1 --> Pod1[Pod: App v1]
        KubeProxy1[kube-proxy] <--> APIServer
    end

    subgraph WorkerNode2 [Worker Node 2]
        Kubelet2[kubelet] <--> APIServer
        Kubelet2 --> Runtime2[containerd]
        Runtime2 --> Pod2[Pod: App v1]
        KubeProxy2[kube-proxy] <--> APIServer
    end

    CCM -.-> CloudAPI[Cloud Provider API: AWS / Azure / GCP]
```

---

## 🌐 2. Traffic Flow: Ingress → Service → Pod

```mermaid
flowchart LR
    Client([Internet User]) -->|HTTPS: https://example.com| LB[Cloud Load Balancer]
    LB --> Ingress[Ingress Controller\nNGINX / Traefik]
    Ingress -->|Path: /api| Svc[Service: api-svc\nClusterIP]
    Svc -->|kube-proxy iptables/IPVS| PodA[Pod A]
    Svc -->|kube-proxy iptables/IPVS| PodB[Pod B]
```

---

## 📂 Repository Contents
* **[01-architecture](./01-architecture/):** Deep dive into Control Plane & Worker Node components.
* **[02-networking](./02-networking/):** Services, `kube-proxy`, CoreDNS, and Layer 7 Ingress.
* **[03-manifests](./03-manifests/):** Clean, annotated YAML templates for deployments and routing.
* **[04-interview-prep](./04-interview-prep/devops-qa.md):** Battle-tested interview answers for DevOps & SRE roles.
