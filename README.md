# demo-avp-app

Public-ready starter repository for deploying a Helm chart through Argo CD with Argo CD Vault Plugin (AVP) and Azure Key Vault.

## What this repo does

This repo deploys:

- a Kubernetes `Secret` rendered by AVP from Azure Key Vault
- a `Deployment` that mounts that Secret at `/mnt/secrets`
- a `Service`

Working flow:

`Azure Key Vault -> Argo CD Vault Plugin -> Kubernetes Secret -> Pod mount`

## Folder structure

```text
.
├── argocd/
│   ├── application.yaml
│   └── cmp-plugin-avp-helm.yaml
└── charts/
    └── demo-avp-app/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── _helpers.tpl
            ├── secret.yaml
            ├── deployment.yaml
            ├── service.yaml
            └── NOTES.txt
```

## 1) Pre-requisites

You should already have:

- AKS running
- Argo CD running
- AVP sidecar working on `argocd-repo-server`
- Azure Workload Identity configured for `argocd-repo-server`
- Key Vault secret created:
  - Vault name: `sagar-kv-canada-test`
  - Secret name: `user-details`
  - JSON value:
    `{"name":"Sagar","surname":"Fale","company_name":"PSL"}`

## 2) Important Argo CD plugin change for Helm

For Helm charts with AVP, the generate command should render Helm first and then pipe the output to AVP. Argo CD documents Helm as a supported source type, and AVP documents the Helm pattern as `helm template ... | argocd-vault-plugin generate -`. citeturn845945search0turn845945search4turn845945search2

Apply this plugin definition:

```bash
kubectl apply -n argocd -f argocd/cmp-plugin-avp-helm.yaml
kubectl rollout restart deployment argocd-repo-server -n argocd
kubectl rollout status deployment argocd-repo-server -n argocd
```

## 3) Create the Argo CD Application

Edit `argocd/application.yaml` and replace:

- `YOUR_GITHUB_REPO_URL`
- optionally `targetRevision`

Then apply:

```bash
kubectl apply -n argocd -f argocd/application.yaml
```

Argo CD Applications can be created declaratively in the `argocd` namespace. citeturn845945search3turn845945search17

## 4) Push this repo to GitHub

Create an empty public repo in GitHub, then run:

```bash
git init
git branch -M main
git add .
git commit -m "Initial AVP + Helm + Argo CD demo"
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

If you use a private repo instead, Argo CD needs repository credentials configured. citeturn845945search15

## 5) Verify

```bash
kubectl get applications -n argocd
kubectl get secret user-details -n default
kubectl get deploy demo-avp-app -n default
kubectl get svc demo-avp-app -n default

kubectl exec -it deploy/demo-avp-app -n default -- ls /mnt/secrets
kubectl exec -it deploy/demo-avp-app -n default -- cat /mnt/secrets/name
kubectl exec -it deploy/demo-avp-app -n default -- cat /mnt/secrets/surname
kubectl exec -it deploy/demo-avp-app -n default -- cat /mnt/secrets/company_name
```

Expected values:

- `Sagar`
- `Fale`
- `PSL`

## 6) Notes

- AVP injects secrets during manifest generation in `argocd-repo-server`, and those rendered manifests are accessible from repo-server/Redis, so control access carefully. citeturn845945search7turn845945search11
- CMP sidecar plugins should use their own tmp volume rather than sharing repo-server's tmp volume. citeturn845945search16turn845945search2
