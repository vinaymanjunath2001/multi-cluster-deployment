# 🚀 Multi-Cluster Deployment using GitOps (ArgoCD + EKS)

This project demonstrates how to implement a **GitOps-based multi-cluster deployment** using **Amazon EKS** and **ArgoCD**.

We create a **Hub-Spoke architecture** and manage deployments using **Git as the single source of truth**.

---

## 🧠 Architecture Overview

* **Hub Cluster** → Central control plane (ArgoCD installed here)
* **Spoke Clusters** → Application workloads deployed
* **GitHub Repo** → Stores Kubernetes manifests
* **ArgoCD** → Continuously syncs Git → Kubernetes

---

## 📌 Prerequisites

Ensure the following tools are installed:

### 🔹 kubectl

Command line tool for Kubernetes cluster management
👉 https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html

### 🔹 eksctl

CLI tool to create and manage EKS clusters
👉 https://docs.aws.amazon.com/eks/latest/userguide/eksctl.html

### 🔹 AWS CLI

Used to interact with AWS services
👉 https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-install.html

After installation, configure it:
👉 https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config

```bash
aws configure
```

---

### 🔹 ArgoCD CLI (Optional)

👉 https://argo-cd.readthedocs.io/en/stable/cli_installation/#installation

---

## ☁️ EKS Setup

### ✅ Create Clusters

```bash
eksctl create cluster --name hub-cluster --region us-west-1

eksctl create cluster --name spoke-cluster-1 --region us-west-1

eksctl create cluster --name spoke-cluster-2 --region us-west-1
```

---

### ❌ Delete Clusters

```bash
eksctl delete cluster --name hub-cluster --region us-west-1

eksctl delete cluster --name spoke-cluster-1 --region us-west-1

eksctl delete cluster --name spoke-cluster-2 --region us-west-1
```

---

## 🚀 ArgoCD Setup

### 📦 Install ArgoCD

```bash
kubectl create namespace argocd

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

---

### 🌐 Run ArgoCD in HTTP Mode (Insecure)

Refer:
👉 https://github.com/argoproj/argo-cd/blob/54f1572d46d8d611018f4854cf2f24a24a3ac088/docs/operator-manual/argocd-cmd-params-cm.yaml#L82

---

### 🌍 Expose ArgoCD Server

```bash
kubectl edit svc argocd-server -n argocd
```

Change:

```yaml
type: ClusterIP
```

To:

```yaml
type: NodePort
```

---

## 🔗 GitOps Workflow

1. Push Kubernetes manifests to GitHub
2. Configure ArgoCD Application
3. ArgoCD pulls manifests from Git
4. Deploys automatically to cluster
5. Keeps cluster state in sync

---

## 📝 Medium Blog

Detailed explanation available here:
👉 https://medium.com/@vinaymanjunath2004/multi-cluster-deployment-using-gitops-argocd-77dc23fc7c86

---

## 🎯 Key Learnings

* Kubernetes multi-cluster architecture
* GitOps using ArgoCD
* EKS cluster provisioning
* CI/CD for Kubernetes deployments
* Infrastructure automation

---

## 🙌 Conclusion

This project showcases a **real-world DevOps workflow** where:

✔ Git acts as the source of truth
✔ ArgoCD ensures continuous deployment
✔ EKS provides scalable infrastructure
