# 🚀 Deploying MongoDB + Mongo Express on DigitalOcean Kubernetes

## 📘 Project Overview

This project demonstrates how to deploy a **MongoDB ReplicaSet** (via Bitnami Helm Chart) and **Mongo Express** (a lightweight web-based MongoDB admin interface) in a **Kubernetes Cluster on DigitalOcean**.  
An **NGINX Ingress Controller** exposes the application publicly using a LoadBalancer and an automatically generated external IP.

---

## 🧱 Architecture Overview

```
Internet
   │
   ▼
DigitalOcean LoadBalancer (NodeBalancer)
   │
   ▼
NGINX Ingress Controller
   │
   ├──▶ mongo-express-service (Frontend)
   │         │
   │         ▼
   │      Mongo Express Pod
   │
   └──▶ mongodb (ReplicaSet via Helm)
             │
             ▼
     Persistent Volumes (do-block-storage)
```

---

## ⚙️ Step-by-Step Deployment

### 1️⃣ Create a DigitalOcean Kubernetes Cluster

1. Log into the [DigitalOcean Cloud Dashboard](https://cloud.digitalocean.com).
2. Create a **Kubernetes Cluster** (e.g., region `fra1`, 3 worker nodes, 2 vCPU / 4 GB RAM each).

---

### 2️⃣ Connect via KUBECONFIG

After the cluster is created, download the Kubeconfig file and set it as your current context:

```bash
export KUBECONFIG=~/Downloads/kubeconfig-do-cluster.yaml
kubectl get nodes
```

You should see all your nodes in the **Ready** state.

---

### 3️⃣ Install Helm

If Helm is not already installed on your local machine:

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

---

### 4️⃣ Deploy MongoDB (Bitnami Helm Chart)

Add the Bitnami Helm repository and update it:

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

Create a configuration file named **`helm-mongodb.yaml`**:

```yaml
architecture: replicaset
replicaCount: 3
persistence:
  storageClass: "do-block-storage"
auth:
  rootPassword: secret-root-pwd
```

Install MongoDB:

```bash
helm install mongodb bitnami/mongodb -f helm-mongodb.yaml
```

This command deploys a **3-node ReplicaSet** with persistent storage using DigitalOcean Block Storage (SSD).

---

### 5️⃣ Install the NGINX Ingress Controller

Add and install the official NGINX Ingress Helm chart:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

helm install ingress-nginx ingress-nginx/ingress-nginx   --set controller.publishService.enabled=true
```

DigitalOcean automatically provisions a **LoadBalancer (NodeBalancer)** with a public IP address.  
You can retrieve the external IP using:

```bash
kubectl get svc -n default
```

---

### 6️⃣ Deploy Mongo Express

Create a deployment file named **`helm-mongo-express.yaml`**:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-express
  labels:
    app: mongo-express
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo-express
  template:
    metadata:
      labels:
        app: mongo-express
    spec:
      containers:
        - name: mongo-express
          image: mongo-express
          ports:
            - containerPort: 8081
          env:
            - name: ME_CONFIG_BASICAUTH
              value: "false"
            - name: ME_CONFIG_MONGODB_ADMINUSERNAME
              value: root
            - name: ME_CONFIG_MONGODB_ADMINPASSWORD
              valueFrom:
                secretKeyRef:
                  name: mongodb
                  key: mongodb-root-password
            - name: DATABASE_URL
              value: mongodb-0.mongodb-headless:27017
            - name: ME_CONFIG_MONGODB_URL
              value: "mongodb://$(ME_CONFIG_MONGODB_ADMINUSERNAME):$(ME_CONFIG_MONGODB_ADMINPASSWORD)@$(DATABASE_URL)"
---
apiVersion: v1
kind: Service
metadata:
  name: mongo-express-service
spec:
  selector:
    app: mongo-express
  ports:
    - protocol: TCP
      port: 8081
      targetPort: 8081
```

Apply the deployment:

```bash
kubectl apply -f helm-mongo-express.yaml
```

---

### 7️⃣ Configure Ingress Resource

Create an ingress file named **`helm-ingress.yaml`**:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mongo-express
spec:
  ingressClassName: nginx
  rules:
    - host: app.138-68-114-247.nip.io
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: mongo-express-service
                port:
                  number: 8081
```

Apply the ingress configuration:

```bash
kubectl apply -f helm-ingress.yaml
```

The `nip.io` domain automatically maps your public IP address to a valid DNS hostname.

---

## 🌐 Accessing the Application

Check the ingress configuration:

```bash
kubectl get ingress
```

Expected output:

```
NAME            CLASS   HOSTS                      ADDRESS          PORTS   AGE
mongo-express   nginx   app.138-68-114-247.nip.io  138.68.114.247   80      2m
```

Open your browser and visit:

```
http://app.138-68-114-247.nip.io
```

✅ You should see the **Mongo Express web interface**.

---

## 🧩 Component Summary

| Component                | Type                     | Description                                            |
| ------------------------ | ------------------------ | ------------------------------------------------------ |
| **MongoDB (ReplicaSet)** | StatefulSet (Helm Chart) | Three-node ReplicaSet using DigitalOcean Block Storage |
| **Mongo Express**        | Deployment               | Web interface for MongoDB management                   |
| **Service**              | ClusterIP                | Internal networking between components                 |
| **Ingress**              | NGINX Ingress Controller | Handles external HTTP routing                          |
| **StorageClass**         | `do-block-storage`       | SSD-backed DigitalOcean block volumes                  |

---

## 🧠 Key Learning Points

- Provisioning a **Kubernetes cluster on DigitalOcean (DOKS)**
- Using **Helm Charts** for simplified application deployment
- Setting up an **NGINX Ingress Controller** with automatic LoadBalancer provisioning
- Managing persistent data using **DigitalOcean Block Storage (SSD)**
- Exposing apps securely via **Ingress and DNS mapping** (`nip.io`)

---

## 🧹 Cleanup

To remove all deployed resources:

```bash
helm uninstall mongodb
helm uninstall ingress-nginx
kubectl delete -f helm-mongo-express.yaml
kubectl delete -f helm-ingress.yaml
```

---
