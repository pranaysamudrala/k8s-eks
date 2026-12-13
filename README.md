# k8s-eks: Production Workloads on Amazon EKS

Hands-on runbooks for running stateful workloads on **Amazon EKS**. Each guide is a copy-paste walkthrough from a fresh cluster to a working service.

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![Amazon EKS](https://img.shields.io/badge/Amazon_EKS-FF9900?logo=amazoneks&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

## 📚 Guides

| Guide | What you get |
| --- | --- |
| [**PostgreSQL on EKS**](./postgres.md) | PostgreSQL 17 cluster managed by the [Crunchy Postgres Operator](https://github.com/CrunchyData/postgres-operator-examples), installed with Kustomize, storing data on EBS through IRSA, with pgBackRest backups and an optional Network Load Balancer |

## 🏗️ PostgreSQL architecture

```
            ┌────────────────── EKS cluster ───────────────────┐
psql / app ►│ NLB (optional) ─► Service ─► Postgres pods       │
            │                                                  │
            │ Crunchy PGO operator ─► PostgresCluster          │
            │                      └─► pgBackRest repo         │
            │                                                  │
            │ Data + backups on EBS volumes                    │
            │ (EBS CSI driver + IRSA role)                     │
            └──────────────────────────────────────────────────┘
```

## ✅ Prerequisites

- A running EKS cluster and `kubectl` configured for it
- The **Amazon EBS CSI driver** add-on enabled, with an IAM role for it (IRSA)
- `git` and `kubectl` 1.14+ (Kustomize is built into kubectl)

## ⚡ What the Postgres guide covers

1. Clone the Crunchy operator examples
2. Annotate the operator's service account with the EBS CSI role ARN
3. Configure `postgres.yaml`: Postgres version, users, databases, 20Gi data volume and backup repo
4. Create the namespace and install the operator
5. Deploy the Postgres cluster and its pgBackRest backup repository
6. Retrieve the `postgres` password from the generated secret
7. Connect, create an app user, create a database and grant privileges
8. *(Optional)* Expose Postgres through an AWS **Network Load Balancer**

👉 **Start here: [postgres.md](./postgres.md)**

## 🧭 Coming next

- [ ] Prometheus + Grafana monitoring on EKS
- [ ] Ingress with the AWS Load Balancer Controller and TLS
- [ ] Cluster provisioning with `eksctl` / Terraform
