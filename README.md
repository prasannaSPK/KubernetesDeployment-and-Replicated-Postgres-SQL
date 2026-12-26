# KubernetesDeployment-and-Replicated-Postgres-SQL

# Orders API: FastAPI, PostgreSQL, Docker and Kubernetes

A learning project: a REST API that creates and fetches orders, run first with Docker and then on a local Kubernetes cluster.

## What I did

### Docker
- Built the API with FastAPI and Pydantic validation
- Wrote a Dockerfile and built the image
- Ran the API and PostgreSQL with Docker Compose, using a health check and a volume
- Queried the database with `psql`

### Kubernetes (kind)
- Created a local cluster and loaded my image into it
- Deployed the API and database using Deployments and a Service
- Scaled the API to 3 replicas and saw deleted pods get replaced
- Set up PostgreSQL with 1 primary and 2 replicas using CloudNativePG
- Passed the database connection to the API from a Secret

## Run with Docker Compose
```bash
docker compose up --build -d
docker compose down
```

## Run on Kubernetes
```bash
kind create cluster --name lab
docker build -t orders-api:v2 .
kind load docker-image orders-api:v2 --name lab

kubectl apply --server-side -f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/release-1.31/releases/cnpg-1.31.0.yaml
kubectl rollout status deployment -n cnpg-system cnpg-controller-manager
kubectl apply -f pg.yaml
kubectl wait --for=condition=Ready cluster/pg --timeout=300s

kubectl create deployment api --image=orders-api:v2
kubectl patch deployment api -p '{"spec":{"template":{"spec":{"containers":[{"name":"orders-api","env":[{"name":"DATABASE_URL","valueFrom":{"secretKeyRef":{"name":"pg-app","key":"uri"}}}]}]}}}}'
kubectl scale deployment api --replicas=3
kubectl rollout status deployment/api
kubectl port-forward deployment/api 8000:8000
```
API docs: http://localhost:8000/docs

## What I learned
- A Dockerfile builds an image; Compose runs containers together
- Kubernetes keeps the desired number of pods running
- Stateless apps scale with replicas; databases need replication

## Next steps
Kubernetes YAML for the API, GKE, Artifact Registry and CI/CD


Only one new project file: pg.yaml (plus README.md if you added it). So seeing the same files is expected.

File	Changed for Kubernetes?
main_db.py	No
requirements.txt	No
Dockerfile	No
compose.yaml	No, and Kubernetes doesn't use it
pg.yaml	New: describes the three database instances

The other changes were made with kubectl commands, which save the settings inside the cluster, not in your folder:

Creating the api deployment
Scaling it to 3
Pointing it at the database Secret

<img width="3360" height="1128" alt="image" src="https://github.com/user-attachments/assets/79c9c6a8-e383-4a08-98aa-bbcd898b821e" />



<img width="3356" height="1120" alt="image" src="https://github.com/user-attachments/assets/dc4ea7bb-f937-422f-83c2-e77611f10389" />

