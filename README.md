# 🗄️ KidSkills - Kubernetes PersistentVolume & PersistentVolumeClaim

A Kubernetes PV/PVC implementation for the **KidSkills** kids skill development app, demonstrating how to persist data for MongoDB and the backend server using `hostPath` volumes (local) and AWS EBS (cloud).

## 📂 Project Structure

```
k8s-pv-project/
├── pv.yaml              # PersistentVolumes (MongoDB + Server)
├── pvc.yaml             # PersistentVolumeClaims (MongoDB + Server)
├── deployment.yaml      # Full app: Namespace + MongoDB + Server + Client
├── test-pod.yaml        # Test pod to verify PV/PVC binding
├── aws/                 # AWS EBS-based dynamic provisioning
│   ├── storageclass.yml # EBS StorageClass (gp3, encrypted)
│   ├── pvc.yml          # PVC using EBS StorageClass
│   └── pod.yml          # Test pod for AWS EBS
└── README.md
```

## 🐳 Docker Images Used

| Component | Image |
|-----------|-------|
| Server (Backend) | `santhiyakrishdevops/kids-skills-server:latest` |
| Client (Frontend) | `santhiyakrishdevops/kids-skills-client:latest` |
| Database | `mongo:7` |

---

## 🛠️ Prerequisites

- **Kubernetes cluster** (minikube, kind, EKS, GKE, AKS)
- **kubectl** installed and configured
- **Docker images** pushed to Docker Hub:
  ```bash
  docker push santhiyakrishdevops/kids-skills-server:latest
  docker push santhiyakrishdevops/kids-skills-client:latest
  ```

---

## 🚀 Deployment Steps (Local / minikube)

### Step 1: Start minikube (if using minikube)

```bash
minikube start
```

### Step 2: Create PersistentVolumes

```bash
kubectl apply -f pv.yaml
```

This creates two PVs:
- **`mongo-pv`** → 2Gi at `/mnt/data/mongo` (for MongoDB data)
- **`server-pv`** → 1Gi at `/mnt/data/server` (for server logs/uploads)

### Step 3: Create PersistentVolumeClaims

```bash
kubectl apply -f pvc.yaml
```

This creates two PVCs:
- **`mongo-pvc`** → Claims 2Gi from `mongo-pv`
- **`server-pvc`** → Claims 1Gi from `server-pv`

### Step 4: Verify PV/PVC Binding

```bash
# Check PVs
kubectl get pv

# Check PVCs
kubectl get pvc -n kids-skills
```

Expected output — both PVCs should show `Bound` status:

```
NAME         STATUS   VOLUME      CAPACITY   ACCESS MODES   STORAGECLASS
mongo-pvc    Bound    mongo-pv    2Gi        RWO            manual
server-pvc   Bound    server-pv   1Gi        RWO            manual
```

### Step 5: Deploy the Full Application

```bash
kubectl apply -f deployment.yaml
```

This deploys:
- ✅ `kids-skills` namespace
- ✅ MongoDB Deployment + Service (uses `mongo-pvc`)
- ✅ Server Deployment + Service (uses `server-pvc`, image: `santhiyakrishdevops/kids-skills-server`)
- ✅ Client Deployment + Service (image: `santhiyakrishdevops/kids-skills-client`)

### Step 6: Verify All Resources

```bash
# Check all resources in the namespace
kubectl get all -n kids-skills

# Check PV/PVC status
kubectl get pv,pvc -n kids-skills

# Check pod logs
kubectl logs -n kids-skills -l app=server
kubectl logs -n kids-skills -l app=client
kubectl logs -n kids-skills -l app=mongo
```

### Step 7: (Optional) Test PV/PVC with Test Pod

```bash
# Deploy test pod
kubectl apply -f test-pod.yaml

# Check test output
kubectl logs pv-test-pod -n kids-skills

# Expected output: "PV/PVC test successful!"

# Cleanup test pod
kubectl delete -f test-pod.yaml
```

### Step 8: Access the Application

```bash
# Port-forward to access client
kubectl port-forward -n kids-skills svc/client 8080:80

# Port-forward to access server API
kubectl port-forward -n kids-skills svc/server 5000:5000
```

- **Frontend**: http://localhost:8080
- **Backend API**: http://localhost:5000/api/health

---

## ☁️ AWS EBS Deployment Steps

For production deployments on AWS EKS with EBS volumes:

### Step 1: Install AWS EBS CSI Driver

```bash
# Using EKS add-on (recommended)
eksctl create addon --name aws-ebs-csi-driver --cluster your-cluster-name

# Or using Helm
helm repo add aws-ebs-csi-driver https://kubernetes-sigs.github.io/aws-ebs-csi-driver
helm install aws-ebs-csi-driver aws-ebs-csi-driver/aws-ebs-csi-driver --namespace kube-system
```

### Step 2: Create StorageClass

```bash
kubectl apply -f aws/storageclass.yml
```

This creates a StorageClass with:
- **Provisioner**: `ebs.csi.aws.com`
- **Volume Type**: `gp3` (recommended)
- **Encryption**: Enabled
- **Reclaim Policy**: `Retain`

### Step 3: Create PVC (Dynamic Provisioning)

```bash
kubectl apply -f aws/pvc.yml
```

> **Note:** With AWS EBS, you don't need to create PVs manually. The EBS CSI driver dynamically provisions EBS volumes when a PVC is created.

### Step 4: Deploy Application

```bash
kubectl apply -f aws/pod.yml
```

### Step 5: Verify

```bash
kubectl get pv,pvc
kubectl get pods
```

---

## 🔑 Key Concepts

### PV vs PVC

| Concept | PersistentVolume (PV) | PersistentVolumeClaim (PVC) |
|---------|----------------------|----------------------------|
| **What** | Actual storage resource | Request for storage |
| **Created by** | Cluster admin | Developer/App |
| **Scope** | Cluster-wide | Namespace-scoped |
| **Analogy** | A physical hard drive | "I need 2GB of storage" |

### Storage Flow

```
Pod → volumeMount → volumes → PVC → PV → Actual Storage (hostPath / EBS / NFS)
```

### Access Modes

| Mode | Short | Description |
|------|-------|-------------|
| ReadWriteOnce | RWO | Single node read/write |
| ReadOnlyMany | ROX | Multiple nodes read-only |
| ReadWriteMany | RWX | Multiple nodes read/write |

### Reclaim Policies

| Policy | Description |
|--------|-------------|
| Retain | Keep volume data after PVC deletion |
| Delete | Delete volume when PVC is deleted |
| Recycle | ⚠️ Deprecated — basic scrub (`rm -rf`) |

---

## 🧹 Cleanup

```bash
# Delete all resources
kubectl delete -f deployment.yaml
kubectl delete -f pvc.yaml
kubectl delete -f pv.yaml

# For AWS
kubectl delete -f aws/pod.yml
kubectl delete -f aws/pvc.yml
kubectl delete -f aws/storageclass.yml

# Delete namespace (removes everything inside)
kubectl delete namespace kids-skills
```

---

## 🎯 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check |
| GET | `/api/skills` | Get all skills |
| POST | `/api/skills/seed` | Seed default skills |
| GET | `/api/activities` | Get all activities |
| POST | `/api/activities` | Create activity |
| GET | `/api/children` | Get all children (leaderboard) |
| POST | `/api/children` | Create child profile |
| POST | `/api/children/:id/complete-activity` | Complete an activity |
