# Step-by-step deployment

## 0. Prereqs
- AWS account, region `ap-south-1`
- Domain + ACM cert
- UIDAI sandbox credentials (AUA + license key) — stored in AWS Secrets Manager
- Sponsor bank PSP keys for NPCI

## 1. Bootstrap infra
```bash
cd infra/terraform
terraform init && terraform apply
```
Creates: VPC, EKS, RDS (Postgres Multi-AZ), ElastiCache (Redis), MSK (Kafka), KMS, S3 (audit, WORM), CloudHSM cluster.

## 2. Cluster add-ons
```bash
helm install ingress-nginx ingress-nginx/ingress-nginx
helm install cert-manager jetstack/cert-manager --set installCRDs=true
helm install argocd argo/argo-cd
helm install kube-prom prometheus-community/kube-prometheus-stack
helm install loki grafana/loki-stack
```

## 3. App deploy via ArgoCD
Point ArgoCD at `infra/k8s/` — services auto-sync.

## 4. Secrets
```bash
aws secretsmanager create-secret --name auth/db_url --secret-string "..."
# IRSA binds pods to read only their secrets
```

## 5. Smoke
```bash
curl https://api.oneidentity.in/v1/health
```

## 6. Go-live checklist
- [ ] CERT-In empanelled audit passed
- [ ] RBI sandbox sign-off
- [ ] Sponsor bank UAT closed
- [ ] DR drill executed (failover ap-south-1 → ap-south-2)
- [ ] On-call rota + runbooks live
- [ ] DPDP consent flow legally reviewed
