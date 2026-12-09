# 🌐 Kubernetes Networking: Services, kube-proxy & Ingress

## Service Types (Layer 4)
* **`ClusterIP` (Default):** Internal-only cluster IP for microservice-to-microservice traffic.
* **`NodePort`:** Exposes a static port (`30000–32767`) on every worker node IP.
* **`LoadBalancer`:** Provisions an external cloud load balancer with a public IP.

## Ingress (Layer 7 HTTP/HTTPS)
* Consolidates multiple internal `ClusterIP` Services behind **one external LoadBalancer**.
* Routes traffic by **hostname** (`https://example.com`) and **URL path** (`/api`, `/web`).
* Centralizes **SSL/TLS termination** (often automated with `cert-manager`).
