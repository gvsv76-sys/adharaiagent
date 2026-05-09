# DevOps & Deployment

## Stack
Docker · Kubernetes (EKS, ap-south-1) · Helm · Terraform · GitHub Actions · ArgoCD · Prometheus + Grafana + Loki.

## Sample Dockerfile (FastAPI service)
```dockerfile
FROM python:3.12-slim AS base
WORKDIR /app
RUN pip install --no-cache-dir poetry==1.8.3
COPY pyproject.toml poetry.lock ./
RUN poetry install --no-root --only main
COPY . .
USER 1000
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Sample K8s deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: auth-svc, namespace: oneidentity }
spec:
  replicas: 3
  selector: { matchLabels: { app: auth-svc } }
  template:
    metadata: { labels: { app: auth-svc } }
    spec:
      serviceAccountName: auth-svc
      containers:
        - name: auth
          image: ghcr.io/oneidentity/auth:1.0.0
          ports: [{ containerPort: 8000 }]
          env:
            - name: DB_URL
              valueFrom: { secretKeyRef: { name: auth-secrets, key: db_url } }
          resources:
            requests: { cpu: 200m, memory: 256Mi }
            limits:   { cpu: 1,    memory: 512Mi }
          readinessProbe: { httpGet: { path: /health, port: 8000 } }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: auth-default-deny }
spec:
  podSelector: { matchLabels: { app: auth-svc } }
  policyTypes: [Ingress, Egress]
```

## GitHub Actions (excerpt)
```yaml
name: ci
on: [push]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.12' }
      - run: pip install poetry && poetry install
      - run: poetry run pytest --cov
      - run: poetry run bandit -r services/
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: docker/build-push-action@v6
        with: { push: true, tags: ghcr.io/oneidentity/auth:${{ github.sha }} }
```

## Terraform (skeleton)
```hcl
provider "aws" { region = "ap-south-1" }

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  cluster_name = "oneidentity-prod"
  cluster_version = "1.30"
  vpc_id  = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets
  eks_managed_node_groups = {
    default = { instance_types = ["m6i.large"], min_size = 3, max_size = 12 }
  }
}

module "rds" {
  source = "terraform-aws-modules/rds/aws"
  engine = "postgres"
  engine_version = "16"
  instance_class = "db.r6g.large"
  storage_encrypted = true
  multi_az = true
}
```

## Observability
- **Metrics**: `/metrics` Prometheus scrape on every service.
- **Logs**: structured JSON → Loki, no PII.
- **Traces**: OpenTelemetry → Tempo, sampled 10%, 100% on errors.
- **Dashboards**: per-service golden signals + business KPIs (txn success rate, fraud-block rate, P99 NPCI latency).
