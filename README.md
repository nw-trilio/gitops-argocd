# TVK Argo CD Example

Learn how to install, configure and upgrade Trilio for Kubernetes (TVK) with Argo CD

This example backs up a MySQL application daily on a source cluster and restores it on a DR site cluster.
Argo CD syncs everything from this repo: the TVK operator, the TVK install, and the backup configuration.

```
                         Argo CD (syncs from this repo)
                   ┌───────────────┴───────────────┐
source-cluster (runs the app)          site-cluster (DR, restores)
  tvk-operator-source  operator + TVM    tvk-operator-site  operator + TVM
  tvk-config-source    License, Target,  tvk-config-site    Namespace, Target (browsable)
                       Policies, BackupPlan
  mysql-source         MySQL StatefulSet
          │ writes backups                       ▲ reads backups
          └──────────► Shared Target ────────────┘
                (same backup storage on both clusters)
```

Each cluster has two Applications: one for the operator and one for the configuration. Removing the
configuration never removes the TVK CRDs, so it never deletes TVK resources.

## Installation Guide

### Prerequisites

- Argo CD with both clusters registered. This repo calls them `source-cluster` and `site-cluster`; any names
  work if they match `destination.name` in the Applications.
- Backup storage that both clusters can reach. This example uses an NFS export.
- External Secrets on the source cluster, with a `ClusterSecretStore` named `platform-secrets`.
- A CSI StorageClass with VolumeSnapshot support on the source cluster.
- A TVK license key.

### Install

Follow the steps below to install TVK on both clusters

1. Fork this repo and replace the example values:

   ```
   tvk-config/*/targets/nfs-target.yaml      nfsExport: your server and path
   tvk-config/source/license.yaml            secret store and remoteRef.key of the license key
   mysql/manifests/mysql-credentials.yaml    secret store and remoteRef.key of the MySQL credentials
   mysql/manifests/statefulset.yaml          image, StorageClass, PVC size
   */application*.yaml, root-app.yaml        repoURL of your fork
   ```

2. Add the TVK health checks to Argo CD:

   ```
   kubectl -n argocd patch cm argocd-cm --type merge --patch-file argocd-cm-patch.yaml
   ```

   Argo CD then reports a Target as Healthy only once TVK has validated it, and reports an invalid License or a
   failed TVK install as Degraded.

3. Store the license key in your secret store at `tvk/source`, property `license`.

   External Secrets copies it into the `tvk-license` Secret, which the License references. No key is stored in git.

4. Apply the root Application:

   ```
   kubectl -n argocd apply -f root-app.yaml
   ```

   The root Application creates every `*/application*.yaml` in the repo and keeps them in sync with git.
   From now on, change Applications only through git: the root Application overwrites manual changes.

5. Check that all Applications are synced and healthy:

   ```
   kubectl -n argocd get applications
   NAME                  SYNC STATUS   HEALTH STATUS
   mysql-source          Synced        Healthy
   tvk-config-site       Synced        Healthy
   tvk-config-source     Synced        Healthy
   tvk-gitops-root       Synced        Healthy
   tvk-operator-site     Synced        Healthy
   tvk-operator-source   Synced        Healthy
   ```

6. Check the TVK install on each cluster:

   ```
   kubectl -n trilio-system get triliovaultmanagers
   NAME                  TRILIOVAULT-VERSION   SCOPE     STATUS
   triliovault-manager   5.4.1                 Cluster   Deployed
   ```

Once the operator is running, it installs TVK from the TrilioVaultManager in `tvk-operator/tvm/`.
The configuration Applications retry until TVK is ready, then create the License, Target, Policies and BackupPlan.

### Upgrade

Upgrades go through git. Follow the steps below to upgrade TVK

1. Check that the TrilioVaultManager is valid for the new chart version:

   ```
   helm show crds k8s-triliovault-operator --repo https://charts.k8strilio.net/trilio-stable/k8s-triliovault-operator --version 5.4.1
   ```

   Argo CD rejects fields that the chart's CRD does not have. Every field in
   `tvk-operator/tvm/triliovaultmanager.yaml` must exist in the new version.

2. Update `targetRevision` in `tvk-operator/application-source.yaml` and `tvk-operator/application-site.yaml`:

   ```
       - repoURL: https://charts.k8strilio.net/trilio-stable/k8s-triliovault-operator
         chart: k8s-triliovault-operator
         targetRevision: 5.4.1   # pin; upgrade via PR
   ```

3. Open a pull request and merge it.

4. Check the new version:

   ```
   kubectl -n trilio-system get triliovaultmanagers
   NAME                  TRILIOVAULT-VERSION   SCOPE     STATUS
   triliovault-manager   5.4.1                 Cluster   Updated
   ```

The root Application applies the change and the operator Application syncs without a manual sync. Once the new
operator pod comes up, it upgrades TVK in place. Targets, Policies, BackupPlans and existing backups are kept.

To roll back, revert the pull request. If the TrilioVaultManager uses fields that only the newer version has,
remove them in the same pull request.

The TrilioVaultManager is in git, not created by the chart (`installTVK.enabled: false`). The chart creates it
as a Helm hook, which Argo CD runs on every chart upgrade. TVK would then be uninstalled and reinstalled
instead of upgraded, and a rollback can leave the cluster without TVK.

## Configuration Guide

All configuration is in git. Edit a file, open a pull request, and Argo CD applies it after the merge.

### Repo layout

```
argocd-cm-patch.yaml        # health checks (Target, License, TVM), tracking method
root-app.yaml               # app-of-apps: manages every */application*.yaml
tvk-operator/
  application-{source,site}.yaml
  values-{source,site}.yaml # Helm values for the operator (installTVK.enabled: false)
  tvm/
    triliovaultmanager.yaml # the TVK install (required), shared by both clusters
mysql/
  application.yaml          # mysql-source
  manifests/                # namespace, ExternalSecret, service, statefulset
tvk-config/
  application-{source,site}.yaml
  source/
    license.yaml            # ExternalSecret + License (secretRef)
    targets/nfs-target.yaml
    policies/{daily,keep-7}.yaml
    backupplans/mysql.yaml
  site/
    namespace.yaml
    targets/nfs-target.yaml # same as source + enableBrowsing
```

### Sync order

Argo CD creates the configuration in waves. Each wave waits until the one before it is healthy.

```
Wave  Resource
-1    mysql Namespace (site), License ExternalSecret (source)
 1    Shared Target, waits until Available
 2    Policies
 3    BackupPlans
 4    License (source), Degraded until TVK activates it
```

The License is last, so an invalid key marks the Application Degraded without blocking the rest.
In the operator Applications, the TrilioVaultManager is in wave 1, after the operator and its webhooks.

### Change TVK settings

TVK settings such as the ingress host, node placement and resources are in the TrilioVaultManager.

1. Edit `tvk-operator/tvm/triliovaultmanager.yaml`. To list the available fields, run:

   ```
   kubectl explain triliovaultmanager.spec
   ```

2. Open a pull request and merge it.

The operator applies the change in place. Both clusters share this file. If they need different settings, split it
per cluster or patch it with a Kustomize overlay.

### Change the schedule or retention

1. Edit `tvk-config/source/policies/daily.yaml` for the schedule, or `keep-7.yaml` for the number of backups kept:

   ```
   spec:
     type: Schedule
     scheduleConfig:
       schedule:
         - "0 1 * * *"   # every day at 01:00 (cluster time)
   ```

2. Open a pull request and merge it.

The BackupPlan uses the new Policy from its next scheduled backup.

### Protect another application

1. Add `tvk-config/source/backupplans/<app>.yaml`, using `mysql.yaml` as a template. Without
   `backupPlanComponents`, the BackupPlan backs up the whole namespace.

2. To make backups application-consistent, add a Hook that flushes and freezes the database, and reference it from
   the BackupPlan. Without a Hook, backups are crash-consistent.

3. Open a pull request and merge it.

Argo CD creates the BackupPlan in wave 3. The first backup runs at the next scheduled time.

### Restore on the site cluster

The site cluster has the same Target with `enableBrowsing: true`, so it can browse the backups the source cluster writes.

1. Keep both Target files identical, apart from `enableBrowsing`.

2. Restore from the TVK UI or with a Restore resource created with `kubectl`.

Restores, like Backups, are runtime records: do not commit them to git. Restore on a schedule to prove that
your backups work.

### Remove backup resources

Argo CD never prunes or deletes Targets and BackupPlans (`Prune=false,Delete=false`), so a bad commit cannot remove
your backup configuration. To remove them, delete the files from git, then delete the resources by hand in this order:

```
kubectl -n mysql delete backupplan mysql
kubectl -n mysql delete policy daily keep-7
kubectl -n mysql delete target nfs-target
```

The Applications start with `prune: false`. Turn it on once backups run cleanly.

## Guidelines

These apply to any TVK and Argo CD setup.

| Guideline | Why |
| --- | --- |
| **Git holds intent only** | Commit Targets, Policies, Hooks and BackupPlans. Backups, Restores and Snapshots are runtime records created by TVK; in git, Argo CD would recreate or prune them. |
| **Split operator and config** | Use one Application for the operator and one for the config, per cluster. Deleting or rebuilding the config then never removes the CRDs, which would delete every TVK resource. |
| **Manage the TVM in git** | Set `installTVK.enabled: false` and commit the TrilioVaultManager. The chart creates it as a Helm hook, which Argo CD runs on every chart upgrade: TVK is then uninstalled and reinstalled instead of upgraded, a rollback can leave no TVK at all, and TVK settings in the values file are ignored. |
| **Pin versions** | Pin the chart version and upgrade through a PR, so an upgrade is reviewed and can be rolled back. |
| **No secrets in git** | Use External Secrets or Sealed Secrets, and reference the Secret from the resource. The TVK License does this with `spec.secretRef` (TVK 5.3.0+). |
| **Protect backup resources** | Put `Prune=false,Delete=false` on Targets and BackupPlans, and start with `prune: false`. A bad commit then can't wipe your backup config. |
| **Order with sync waves** | Target, then Policies and Hooks, then BackupPlans. Each depends on the one before it. Put the License last, so an invalid key doesn't block the rest. |
| **Retry, don't block** | Use `SkipDryRunOnMissingResource=true` and `retry` on the config apps and on the TVM, so they sync once the operator's CRDs and webhooks are ready. |
| **Quiesce databases** | Add Hooks to flush and freeze databases. Without them, backups are only crash-consistent. |
| **Test restores** | Restore on the DR cluster on a schedule. A backup you have never restored is untested. |

To reuse resources across clusters, put shared resources such as the Target in a Kustomize base, and patch
per-cluster differences (like `enableBrowsing`) in overlays.

---

Example only: adjust before using in production.
