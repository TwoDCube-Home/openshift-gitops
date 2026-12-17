# CLAUDE.md

GitOps source of the okd4 cluster's configuration (OpenShift Container
Platform 5.0), synced from `master` by the cluster-scoped `openshift-gitops`
Argo CD instance. A merge changes the cluster. See `README.md` for the layout,
the Applications, the prerequisites managed outside this repository and the
effects of each Application.

## Keep this file and README.md updated

When an Application, a directory or a convention changes, update `README.md`
and this file in the same pull request.

## Working with the cluster

- Use `oc`, not `kubectl`.
- Change the cluster through a pull request here, not with `oc apply`,
  `oc patch`, `oc edit` or `oc scale`. Read-only commands (`oc get`,
  `oc describe`, `oc diff`, `oc apply --dry-run=server`) are fine.
- Never delete an Argo CD Application in `openshift-gitops`. Every Application
  carries `resources-finalizer.argocd.argoproj.io`, so deleting one deletes
  the resources it manages that lack `Delete=false`, and deleting `root`
  deletes every Application.
- `openshift-gitops-instance/` manages the ArgoCD resource of the instance
  that syncs this repository. Keep `spec.installationID: openshift-gitops`:
  the instance tracks only resources whose `argocd.argoproj.io/installation-id`
  annotation matches it, so a change leaves every resource untracked until
  its Application syncs again. The Applications still show `Synced` then, so
  automated sync does not write the new annotation; each one needs a sync
  with prune off.
- Never force-delete a pod.

## Conventions

- Plain YAML, automated sync without prune, `ServerSideApply=true`.
- Operator-owned singletons (IngressController, APIServer and other cluster
  configuration) are managed through partial manifests and carry
  `argocd.argoproj.io/sync-options: Delete=false,Prune=false`.
- Comments describe what a manifest is and does; the reasons for a change go
  into the commit message and the pull request.
- Check Red Hat documentation for the running versions
  (`oc get clusterversion`, `oc get csv -A`) before relying on an operator's
  behaviour.
