<h1> 3-Tier Expense Dashboard — Full Local Kubernetes Setup </h1>

<p> Architecture </p>


Browser

  │
  ▼

[Tier 1] Next.js Frontend        (K8s Deployment + Service)

  │  (HTTP REST calls)
  ▼

[Tier 2] Express.js API          (K8s Deployment + Service)

  │  (SQL via pg)
  ▼

[Tier 3] PostgreSQL Database     (K8s StatefulSet + PVC)

All running inside a single Minikube cluster on your machine.

<p> Prerequisites </p> 
Install these on your machine:

- Docker
- Minikube
- kubectl
- Node.js 18+


<p> Project Structure </p>

expense-app/
├── frontend/               # Next.js app
│   ├── Dockerfile
│   ├── package.json
│   └── app/
│       └── page.tsx
├── backend/                # Express API
│   ├── Dockerfile
│   ├── package.json
│   └── index.js
├── k8s/                    # Kubernetes manifests
│   ├── namespace.yaml
│   ├── postgres-secret.yaml
│   ├── postgres-statefulset.yaml
│   ├── postgres-service.yaml
│   ├── backend-deployment.yaml
│   ├── backend-service.yaml
│   ├── frontend-deployment.yaml
│   ├── frontend-service.yaml
│   └── ingress.yaml
└── README.md


<h1> Deploy Everything </h1>

# 1. Start Minikube
minikube start --driver=docker

# 2. Point Docker to Minikube's daemon (so images are available inside the cluster)
eval $(minikube docker-env)

# 3. Build Docker images
docker build -t expense-backend:latest ./backend
docker build -t expense-frontend:latest ./frontend

# 4. Enable Ingress addon
minikube addons enable ingress

# 5. Apply all K8s manifests
kubectl apply -f k8s/

# 6. Wait for pods to be ready
kubectl get pods -n expense-app -w

# 7. Add local DNS entry
echo "$(minikube ip) expense.local" | sudo tee -a /etc/hosts

# 8. Open in browser
open http://expense.local


<p> How Data Flows </p>

User types ₹5000 in "Housing"

        │
        ▼

Next.js onBlur → POST /expenses

        │
        ▼

Express API → INSERT INTO expenses (upsert)

        │
        ▼

PostgreSQL stores: { month:4, year:2026, category:'housing', amount:5000 }

        │
        ▼

Next.js re-fetches → GET /expenses?month=4&year=2026

        │
        ▼

Dashboard re-renders with saved data ✅

<p> Useful Commands </p> 

# View all pods
kubectl get pods -n expense-app

# View logs
kubectl logs -n expense-app deployment/backend
kubectl logs -n expense-app deployment/frontend

# Connect to PostgreSQL directly
kubectl exec -it -n expense-app postgres-0 -- psql -U postgres -d expenses

# Restart a deployment
kubectl rollout restart deployment/backend -n expense-app

# Tear everything down
kubectl delete namespace expense-app
minikube stop
