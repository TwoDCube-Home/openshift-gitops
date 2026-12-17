# openshift-gitops

GitOps source of the configuration of the okd4 cluster
(`okd4.home.zoltanszepesi.com`, OpenShift Container Platform 5.0). The
cluster-scoped `openshift-gitops` Argo CD instance (Red Hat OpenShift GitOps
1.23, Argo CD 3.6) syncs it from `master` with automated sync, so a merge
changes the cluster.

## Layout

| Path | What it holds |
|---|---|
| `root-app.yaml` | Root Application `root` in `openshift-gitops` (App of Apps). It syncs `applications/`. Applied by hand once. |
| `applications/` | One Argo CD Application per directory below. |
| `openshift-gitops-rbac/` | ClusterRole `openshift-gitops-cert-manager-certificates` and RoleBindings in `openshift-ingress` and `openshift-config` that let the `openshift-gitops` application controller manage cert-manager Certificates in those namespaces. |
| `cluster-certificates/` | Certificate `openshift-ingress/ingress-cert` for `*.apps.okd4.home.zoltanszepesi.com` and Certificate `openshift-config/api-cert` for `api.okd4.home.zoltanszepesi.com`, both ECDSA P-384 from the ClusterIssuer `letsencrypt-prod`. Partial manifests of IngressController `openshift-ingress-operator/default` (`spec.defaultCertificate`) and APIServer `cluster` (`spec.servingCerts.namedCertificates`), which serve them. |
| `openshift-gitops-instance/` | Partial manifest of the ArgoCD resource `openshift-gitops/openshift-gitops` (`spec.installationID`), the instance that syncs this repository. |

## The `cluster-certificates` Application

- Sync wave 0 holds the Certificates and wave 1 holds the IngressController
  and APIServer manifests. Argo CD applies wave 1 once every Certificate is
  `Ready`.
- The IngressController and APIServer manifests are partial: server-side apply
  sets only the fields they list, and the Application compares them with
  Server-Side Diff (`argocd.argoproj.io/compare-options: ServerSideDiff=true`).
- All four objects carry `argocd.argoproj.io/sync-options: Delete=false,Prune=false`.
  Deleting the Application or pruning leaves them on the cluster.

## The `openshift-gitops-instance` Application

- The ArgoCD manifest is partial: server-side apply sets only
  `spec.installationID`, and the Application compares it with Server-Side
  Diff. The OpenShift GitOps Operator manages the rest of the resource; its
  reconciliation of the default instance fills in unset resource requirements
  and sets the node placement from the `GitopsService` resource, and leaves
  `spec.installationID` as it is.
- `installationID: openshift-gitops`: the operator copies it into the
  `installationID` key of `argocd-cm`. The instance writes the annotation
  `argocd.argoproj.io/installation-id: openshift-gitops` on every resource it
  applies, next to `argocd.argoproj.io/tracking-id`, and tracks a resource
  only when that annotation matches. The resources of the other Argo CD
  instances on the cluster (`dev`, `verseghy`, `verseghy-website-beta`) do not
  carry it, so this instance does not track them, also when one of their
  Applications has the same name as one here, such as `root` in `dev`
  (Red Hat OpenShift GitOps 1.23, "Enabling annotation-based resource tracking
  in Argo CD").
- The ArgoCD manifest carries `argocd.argoproj.io/sync-options: Delete=false,Prune=false`.
  Deleting the Application or pruning leaves the instance on the cluster.

## Prerequisites not managed here

These exist on the cluster and were created by hand:

- The cert-manager Operator for Red Hat OpenShift.
- ClusterIssuer `letsencrypt-prod`: ACME with the Let's Encrypt production
  directory, DNS-01 through Cloudflare, account key in Secret
  `cert-manager/letsencrypt-prod-account-key`. The `fluxer-tls` Certificate in
  [TwoDCube-Home/argocd](https://github.com/TwoDCube-Home/argocd) uses it too.
- Secret `cert-manager/cloudflare-api-token` (key `api-token`), the Cloudflare
  API token that the ClusterIssuer uses for the `zoltanszepesi.com` zone.

## Bootstrap

Apply the root Application once:

```sh
oc apply -f root-app.yaml
```

Then follow the sync:

```sh
oc get applications.argoproj.io -n openshift-gitops
oc get certificates.cert-manager.io -n openshift-ingress ingress-cert
oc get certificates.cert-manager.io -n openshift-config api-cert
oc get clusteroperators kube-apiserver
```

## Effects on the cluster

- `ingress-cert`: cert-manager issues the certificate again with a P-384 key.
  The router pods load the renewed Secret without a rollout (OCP 5.0,
  "Ingress certificate renewal and rotation").
- `api-cert` and the APIServer named certificate: adding the first named
  certificate makes the kube-apiserver-operator roll out a new revision of the
  API server pods, without node reboots. While `oc get clusteroperators
  kube-apiserver` shows `PROGRESSING` as `True`, no other API server
  configuration should change (OCP 5.0, "Add an API server named certificate
  for the first time").
- Clients of `https://api.okd4.home.zoltanszepesi.com:6443` then receive the
  Let's Encrypt certificate. A kubeconfig whose `certificate-authority-data`
  holds only the cluster's own CAs, such as the installer's kubeconfig, fails
  to verify it until ISRG Root X1 is added to that data or the user logs in
  again into a kubeconfig without a pinned CA. Kubeconfigs that skip TLS
  verification, and in-cluster clients (`api-int`, `kubernetes.default.svc`),
  are not affected.
- `installationID`: when the ID first reaches `argocd-cm`, the resources this
  instance manages do not carry the `installation-id` annotation yet, so the
  instance no longer tracks them. Argo CD 3.6 does not count the missing
  annotation as a difference: the Applications stay `Synced`, and automated
  sync does not write it. A sync of each Application, with prune off, writes
  it (in the Argo CD UI, Sync with Prune unchecked; with the CLI,
  `argocd app sync <application>` without `--prune`). All four Applications
  were synced this way after the ID was set on 2026-12-17, without a new
  kube-apiserver revision, a router rollout or a certificate reissue.

## Verification

Certificates:

```sh
for h in api.okd4.home.zoltanszepesi.com:6443 console-openshift-console.apps.okd4.home.zoltanszepesi.com:443; do
  openssl s_client -connect "$h" -servername "${h%:*}" </dev/null 2>/dev/null \
    | openssl x509 -noout -subject -issuer -text | grep -E 'subject=|issuer=|NIST CURVE'
done
```

Both should show a Let's Encrypt issuer and `NIST CURVE: P-384`.

Installation ID:

```sh
oc get configmap argocd-cm -n openshift-gitops -o jsonpath='{.data.installationID}{"\n"}'
oc get applications.argoproj.io root -n openshift-gitops \
  -o jsonpath='{range .status.resources[*]}{.namespace}/{.name}{"\n"}{end}'
oc get apiservers.config.openshift.io cluster \
  -o jsonpath='{.metadata.annotations.argocd\.argoproj\.io/installation-id}{"\n"}'
```

The first command prints `openshift-gitops`; the second lists only
Applications in `openshift-gitops`; the third prints `openshift-gitops`, as
the same annotation does on every resource that this repository manages.

## Conventions

- Plain YAML manifests, no Helm or Kustomize.
- Every Application uses automated sync without prune and `ServerSideApply=true`.
- Operator-owned singletons are managed through partial manifests and carry
  `Delete=false,Prune=false`.
- Comments describe what a manifest is and does.
- Changes go through pull requests.
