# WordPress + MySQL on Kubernetes with Longhorn

A two-tier WordPress deployment on Kubernetes, with persistent storage provided by [Longhorn](https://longhorn.io).

![Cluster resources in KubeView](docs/kubeview.png)

## Architecture

```
User ──► wordpress-svc (LoadBalancer :80) ──► WordPress ──► mysql-svc (:3306) ──► MySQL 5.7
                                                 │                                  │
                                         wordpress-pvc (RWX)             mysql-pvc (RWO)
                                                 └──────────── Longhorn ────────────┘
```

| File | Purpose |
|---|---|
| `secret.yaml.example` | Template for the database password |
| `mysql-sc.yaml`, `mysql-pvc.yaml` | Dynamically provisioned MySQL storage |
| `mysql-deploy.yaml`, `mysql-svc.yaml` | MySQL Deployment and Service |
| `wordpress-sc.yaml`, `wordpress-pv.yaml`, `wordpress-pvc.yaml` | Statically provisioned WordPress storage |
| `wordpress-app.yaml`, `loadbalancer.yaml` | WordPress Deployment and Service |


## Prerequisites

- A running Kubernetes cluster and `kubectl`
- Longhorn installed, with `open-iscsi` on every node and an NFSv4 client (`nfs-common` on Ubuntu) for RWX volumes
- A LoadBalancer implementation (for example, MetalLB on bare metal)

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/mjalloh66/Kubernetes_Project.git
cd Kubernetes_Project
```

### 2. Generate your own password

No real password is stored in this repository. Create your own:

```bash
DB_PASSWORD=$(openssl rand -hex 24)
ENCODED=$(printf '%s' "$DB_PASSWORD" | base64 | tr -d '\n')

cp secret.yaml.example secret.yaml
sed -i "s|YOUR_BASE64_ENCODED_PASSWORD_HERE|$ENCODED|" secret.yaml
```

On macOS, use `sed -i ''` instead of `sed -i`.

- Base64 is **encoding, not encryption**. Never commit `secret.yaml` (it is listed in `.gitignore`).
- Set the password **before the first deployment**. Changing the Secret later does not change the password inside an existing MySQL database.

To read it back from the cluster after deployment:

```bash
kubectl get secret mysql-pass -o jsonpath='{.data.password}' | base64 -d
```

### 3. Create the WordPress volume

In the Longhorn UI, go to **Volume → Create Volume**:

- Name: `wordpress`
- Size: `5 Gi`
- Access Mode: `ReadWriteMany`

### 4. Deploy

```bash
# Secret
kubectl apply -f secret.yaml

# Database
kubectl apply -f mysql-sc.yaml -f mysql-pvc.yaml
kubectl apply -f mysql-deploy.yaml -f mysql-svc.yaml
kubectl rollout status deployment/mysql-app

# WordPress
kubectl apply -f wordpress-sc.yaml -f wordpress-pv.yaml -f wordpress-pvc.yaml
kubectl apply -f wordpress-app.yaml -f loadbalancer.yaml
kubectl rollout status deployment/wordpress-app
```

### 5. Open the site

```bash
kubectl get svc wordpress-svc
```

Visit `http://<EXTERNAL-IP>` and complete the WordPress setup.

## Troubleshooting

```bash
kubectl get pods,svc,pvc,pv
kubectl describe pod <pod-name>
kubectl logs deployment/mysql-app
kubectl logs deployment/wordpress-app
```

## Limitations and roadmap

This is a learning project and is **not production-ready**.

- [ ] Upgrade MySQL (5.7 is end-of-life)
- [ ] Use a dedicated database user instead of `root`
- [ ] Add HTTPS
- [ ] Add health probes and resource limits
- [ ] Use the `Recreate` strategy for MySQL
- [ ] Configure Longhorn backups

## Author

**Majd Alloh**
