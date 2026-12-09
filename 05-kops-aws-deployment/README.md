# ☁️ Deploying a Kubernetes Cluster on AWS using kOps

A complete, real-world implementation guide and architecture breakdown for provisioning, validating, testing, and tearing down a Kubernetes cluster (`v1.37+`) on AWS (`us-east-2`) using **kOps (Kubernetes Operations)**.

---

## 🏗️ AWS + kOps Architecture Diagram

```mermaid
flowchart TB
    DevOps([DevOps Engineer\nManagement EC2 / CLI]) -->|1. Creates State Store| S3[(AWS S3 Bucket\nCluster State & Configs)]
    DevOps -->|2. kops update cluster| AWSAPI[AWS Cloud API\nEC2 / VPC / NLB / IAM]
    DevOps -->|4. kubectl get / apply| NLB[AWS Network Load Balancer\napi.myfirstcluster.k8s.local]

    AWSAPI -->|Provisions| VPC
    subgraph VPC [AWS VPC - us-east-2a]
        NLB --> Master[Control Plane Node\nt3.medium EC2\napi-server, etcd, scheduler, controllers]
        Master <-->|Gossip DNS & CNI| Worker[Worker Node\nt3.small EC2\nkubelet, containerd, kube-proxy]
        Worker --> Pod1[NGINX Pod 1]
        Worker --> Pod2[NGINX Pod 2]
    end

    Master -.->|Reads / Writes State| S3
```

---

## 🛠️ Step-by-Step Deployment Workflow

### 1. Prerequisites & Security Best Practices
* **Management Host:** Ubuntu EC2 instance (`t3.micro`) with `aws-cli`, `kubectl`, and `kops` installed.
* **IAM Permissions:** `AmazonEC2FullAccess`, `AmazonS3FullAccess`, `IAMFullAccess`, and `AmazonVPCFullAccess`.
  * *Security Tip:* Attach permissions via an **EC2 IAM Role (Instance Profile)** rather than storing static IAM Access Keys on the server.

### 2. Create S3 State Store (`us-east-2` Region)
kOps uses an S3 bucket as its single source of truth to store cluster state, TLS certificates, and instance group specs:
```bash
export BUCKET_NAME="kops-state-store-\$(date +%s)"
aws s3api create-bucket \
  --bucket \$BUCKET_NAME \
  --region us-east-2 \
  --create-bucket-configuration LocationConstraint=us-east-2

aws s3api put-bucket-versioning \
  --bucket \$BUCKET_NAME \
  --versioning-configuration Status=Enabled
```

### 3. Generate SSH Key & Provision Gossip-Based Cluster
Using `.k8s.local` enables kOps's built-in **gossip protocol**, eliminating the need for a custom Route53 domain:
```bash
ssh-keygen -t rsa -b 2048 -f ~/.ssh/id_rsa -N ""

export NAME=myfirstcluster.k8s.local
export KOPS_STATE_STORE=s3://\$BUCKET_NAME

kops create cluster \
  --name=\$NAME \
  --state=\$KOPS_STATE_STORE \
  --zones=us-east-2a \
  --node-count=1 \
  --node-size=t3.small \
  --control-plane-size=t3.medium \
  --control-plane-volume-size=16 \
  --node-volume-size=16

kops update cluster --name=\(NAME --state=\)KOPS_STATE_STORE --yes --admin
```

### 4. Validate Cluster & Run End-to-End Workload Test
```bash
# Wait ~4-5 minutes for AWS NLB and Control Plane nodes to pass health checks
kops validate cluster --wait 10m
kubectl get nodes

# Deploy NGINX and verify internal ClusterIP & CoreDNS routing
kubectl create deployment nginx-test --image=nginx:alpine --replicas=2
kubectl expose deployment nginx-test --port=80 --type=ClusterIP
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never -- curl -I http://nginx-test
```

### 5. Clean Teardown (Zero Ongoing AWS Charges)
```bash
kops delete cluster --name=\(NAME --state=\)KOPS_STATE_STORE --yes
aws s3 rb s3://\$BUCKET_NAME --force
```

---

## 🐛 Real-World Troubleshooting Notes
1. **`IllegalLocationConstraintException` on S3 Creation:** Creating buckets outside `us-east-1` requires explicitly passing `--create-bucket-configuration LocationConstraint=<region>`.
2. **`i/o timeout` During `kops validate cluster`:** Normal for the first 3–5 minutes after `kops update cluster`; the AWS Network Load Balancer provisions before `kube-apiserver` finishes bootstrapping on the control-plane node.
3. **Node Sizing:** Modern Kubernetes control planes require at least `t3.medium` (4 GB RAM) to avoid OOM crashes during `etcd` and system pod initialization.
