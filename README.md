# TVK Argo CD Example

Learn how to install, configure and upgrade Trilio for Kubernetes (TVK) with Argo CD

This guide installs TVK on a source cluster and a DR site cluster, backs up an application on the source cluster
every day, and restores it on the site cluster. Argo CD syncs everything from git: the TVK operator, the TVK install,
and the backup configuration.

All YAML files in this guide are in this repo. The repo protects a MySQL application in the `mysql` namespace;
this guide uses `my-app`. Replace it with the namespace of your application.

```mermaid
flowchart LR
    git[("Git repo")] --> argo["Argo CD"]
    argo --> src
    argo --> dr

    subgraph src ["Source cluster"]
        direction TB
        op1["tvk-operator-source<br/>operator + TVK install"]
        cfg1["tvk-config-source<br/>License, Target,<br/>Policies, BackupPlans"]
        app["Your application"]
    end

    subgraph dr ["DR site cluster"]
        direction TB
        op2["tvk-operator-site<br/>operator + TVK install"]
        cfg2["tvk-config-site<br/>Target (browsing)"]
    end

    cfg1 -- "writes backups" --> storage[("Shared backup storage")]
    storage -- "reads backups" --> cfg2
```

Each cluster has two Argo CD Applications:

- **tvk-operator** installs the TVK operator chart and the TrilioVaultManager, which tells the operator to install TVK.
- **tvk-config** creates the License, Target, Policies and BackupPlans.

Keeping them separate means that removing the configuration never removes the TVK CRDs, so it never deletes
TVK resources.

## Installation Guide

### Prerequisites

- Argo CD with both clusters registered. This guide calls them `source-cluster` and `site-cluster`; use your own
  names in `destination.name`.
- Backup storage that both clusters can reach. This guide uses an NFS export.
- External Secrets on the source cluster, with a `ClusterSecretStore`. This guide calls it `platform-secrets`.
- A CSI StorageClass with VolumeSnapshot support on the source cluster.
- A TVK license key.

### Install

Follow the steps below to install TVK on both clusters

1. Add the TVK health checks and the annotation tracking method to Argo CD. Save the following as
   `argocd-cm-patch.yaml`:

   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: argocd-cm
     namespace: argocd
   data:
     application.resourceTrackingMethod: annotation

     # Target: Healthy only once TVK has validated it.
     resource.customizations.health.triliovault.trilio.io_Target: |
       hs = {status = "Progressing", message = "Waiting for Target validation"}
       if obj.status ~= nil and obj.status.status ~= nil then
         if obj.status.status == "Available" then
           hs.status = "Healthy"; hs.message = "Target is available"
         elseif obj.status.status == "Unavailable" then
           hs.status = "Degraded"; hs.message = "Target validation failed"
         end
       end
       return hs

     # License: Degraded unless TVK has activated it.
     resource.customizations.health.triliovault.trilio.io_License: |
       hs = {status = "Progressing", message = "Waiting for license validation"}
       if obj.status ~= nil and obj.status.status ~= nil then
         if obj.status.status == "Active" then
           hs.status = "Healthy"; hs.message = "License is active"
         elseif obj.status.status == "Warning" then
           hs.status = "Healthy"; hs.message = obj.status.message or "License warning"
         else
           hs.status = "Degraded"; hs.message = obj.status.message or obj.status.status
         end
       end
       return hs

     # TrilioVaultManager: the latest condition says whether the TVK install or upgrade worked.
     resource.customizations.health.triliovault.trilio.io_TrilioVaultManager: |
       hs = {status = "Progressing", message = "Waiting for TVK install"}
       if obj.status ~= nil and obj.status.conditions ~= nil and #obj.status.conditions > 0 then
         local c = obj.status.conditions[#obj.status.conditions]
         if c.type == "Deployed" or c.type == "Updated" then
           hs.status = "Healthy"; hs.message = "TVK " .. c.type
         elseif c.type == "ReleaseFailed" or c.type == "Irreconcilable" then
           hs.status = "Degraded"; hs.message = c.message or c.type
         end
       end
       return hs
   ```

   Then merge it into `argocd-cm`:

   ```
   kubectl -n argocd patch cm argocd-cm --type merge --patch-file argocd-cm-patch.yaml
   ```

   There is deliberately no health check for BackupPlans: a BackupPlan reports Unavailable while a backup runs,
   which would mark the Application Degraded.

2. Create the Helm values for the operator, `tvk-operator/values-source.yaml`:

   ```yaml
   installTVK:
     enabled: false   # the TrilioVaultManager is in git, see the next step
   ```

   Create the same file for the site cluster, `tvk-operator/values-site.yaml`.

3. Create the TrilioVaultManager, `tvk-operator/tvm/triliovaultmanager.yaml`:

   ```yaml
   apiVersion: triliovault.trilio.io/v1
   kind: TrilioVaultManager
   metadata:
     name: triliovault-manager
     namespace: trilio-system
     annotations:
       argocd.argoproj.io/sync-wave: "1"   # after the operator Deployment and its webhooks
       argocd.argoproj.io/sync-options: Prune=false,Delete=false,SkipDryRunOnMissingResource=true
   spec:
     applicationScope: Cluster
     tvkInstanceName: tvk
   ```

   The TrilioVaultManager is required: the operator installs TVK only when it exists. Both clusters share this file.

   The chart can create the TrilioVaultManager itself, but as a Helm hook, which Argo CD runs on every chart
   upgrade. TVK would then be uninstalled and reinstalled instead of upgraded, a rollback can leave the cluster
   without TVK, and TVK settings in the values file are ignored. That is why `installTVK.enabled` is `false`.

4. Create the operator Application, `tvk-operator/application-source.yaml`:

   ```yaml
   apiVersion: argoproj.io/v1alpha1
   kind: Application
   metadata:
     name: tvk-operator-source
     namespace: argocd
   spec:
     project: default
     sources:
       - repoURL: https://charts.k8strilio.net/trilio-stable/k8s-triliovault-operator
         chart: k8s-triliovault-operator
         targetRevision: 5.4.1   # pin; upgrade via PR
         helm:
           valueFiles:
             - $values/tvk-operator/values-source.yaml
       - repoURL: https://github.com/<your-org>/<your-repo>.git
         targetRevision: main
         ref: values
       - repoURL: https://github.com/<your-org>/<your-repo>.git
         targetRevision: main
         path: tvk-operator/tvm   # the TrilioVaultManager (required)
     destination:
       name: source-cluster
       namespace: trilio-system
     syncPolicy:
       automated: { prune: false, selfHeal: true }
       syncOptions:
         - CreateNamespace=true
         - ServerSideApply=true
       retry:
         limit: 5   # the TrilioVaultManager waits for the operator's webhooks
         backoff: { duration: 30s, factor: 2, maxDuration: 5m }
   ```

   Create `tvk-operator/application-site.yaml` the same way, with the name `tvk-operator-site`,
   `values-site.yaml`, and `destination.name: site-cluster`.

5. Create the root Application, `root-app.yaml`:

   ```yaml
   apiVersion: argoproj.io/v1alpha1
   kind: Application
   metadata:
     name: tvk-gitops-root
     namespace: argocd
   spec:
     project: default
     source:
       repoURL: https://github.com/<your-org>/<your-repo>.git
       targetRevision: main
       path: .
       directory:
         recurse: true
         include: '*/application*.yaml'   # only the Application manifests
     destination:
       name: in-cluster   # the cluster Argo CD runs in
       namespace: argocd
     syncPolicy:
       automated: { prune: false, selfHeal: true }   # never deletes a child Application on a bad commit
   ```

   Commit all files to your repo, then apply the root Application:

   ```
   kubectl -n argocd apply -f root-app.yaml
   ```

   The root Application creates every `*/application*.yaml` in the repo and keeps them in sync with git.
   From now on, change Applications only through git: the root Application overwrites manual changes.

6. Check the TVK install on each cluster:

   ```
   kubectl -n trilio-system get triliovaultmanagers
   NAME                  TRILIOVAULT-VERSION   SCOPE     STATUS
   triliovault-manager   5.4.1                 Cluster   Deployed
   ```

Once the operator is running, it installs TVK from the TrilioVaultManager. Continue with the
[Configuration Guide](#configuration-guide) to add the License, Target and backups.

### Upgrade

Upgrades go through git. Follow the steps below to upgrade TVK

1. Check that the TrilioVaultManager is valid for the new chart version:

   ```
   helm show crds k8s-triliovault-operator --repo https://charts.k8strilio.net/trilio-stable/k8s-triliovault-operator --version 5.4.1
   ```

   Argo CD rejects fields that the chart's CRD does not have. Every field in the TrilioVaultManager must exist in
   the new version.

2. Update `targetRevision` in both operator Applications:

   ```yaml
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

## Configuration Guide

All configuration is in git. Edit a file, open a pull request, and Argo CD applies it after the merge.

### Create the configuration Application

Create `tvk-config/application-source.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: tvk-config-source
  namespace: argocd
  annotations:
    argocd.argoproj.io/compare-options: ServerSideDiff=true
spec:
  project: default
  source:
    repoURL: https://github.com/<your-org>/<your-repo>.git
    targetRevision: main
    path: tvk-config/source
    directory:
      recurse: true
  destination:
    name: source-cluster
  syncPolicy:
    automated: { prune: false, selfHeal: true }   # set prune: true once trusted
    syncOptions:
      - SkipDryRunOnMissingResource=true
      - ServerSideApply=true
    retry:
      limit: 10   # keeps retrying while the operator, CRDs and webhooks come up
      backoff: { duration: 30s, factor: 2, maxDuration: 5m }
```

Create `tvk-config/application-site.yaml` the same way, with the name `tvk-config-site`, `path: tvk-config/site`,
and `destination.name: site-cluster`.

Argo CD creates the resources in the sections below in waves. Each wave waits until the one before it is healthy:

```
Wave  Resource
-1    Namespace (site), License ExternalSecret (source)
 1    Target, waits until Available
 2    Policies and Hooks
 3    BackupPlans
 4    License (source), Degraded until TVK activates it
```

### Add the License

1. Store the license key in your secret store, for example at `tvk/source`, property `license`.

2. Create `tvk-config/source/license.yaml`:

   ```yaml
   apiVersion: external-secrets.io/v1
   kind: ExternalSecret
   metadata:
     name: tvk-license
     namespace: trilio-system   # must match the License namespace
     annotations:
       argocd.argoproj.io/sync-wave: "-1"   # before the License
   spec:
     refreshInterval: 1h
     secretStoreRef:
       kind: ClusterSecretStore
       name: platform-secrets
     target:
       name: tvk-license
       creationPolicy: Owner
     data:
       - secretKey: trilioLicense      # key name TVK expects
         remoteRef: { key: tvk/source, property: license }
   ---
   apiVersion: triliovault.trilio.io/v1
   kind: License
   metadata:
     name: tvk-license
     namespace: trilio-system   # same namespace as the TrilioVaultManager
     annotations:
       argocd.argoproj.io/sync-wave: "4"   # last: an invalid License never blocks the rest
       argocd.argoproj.io/sync-options: Prune=false,Delete=false
   spec:
     secretRef:
       name: tvk-license        # the Secret above; must hold the key "trilioLicense"
       namespace: trilio-system
   ```

3. Check that the License is active:

   ```
   kubectl -n trilio-system get license
   NAME          STATUS   MESSAGE                           EXPIRATION TIME
   tvk-license   Active   License Activated successfully.   2030-01-07T00:00:00Z
   ```

External Secrets copies the key into the `tvk-license` Secret, and the License references it. No key is stored in
git. `spec.secretRef` needs TVK 5.3.0 or later.

### Add a Target

1. Create `tvk-config/source/targets/nfs-target.yaml`:

   ```yaml
   apiVersion: triliovault.trilio.io/v1
   kind: Target
   metadata:
     name: nfs-target
     namespace: my-app
     annotations:
       argocd.argoproj.io/sync-wave: "1"
       argocd.argoproj.io/sync-options: Prune=false,Delete=false
   spec:
     type: NFS
     vendor: Other
     nfsCredentials:
       nfsExport: 10.0.0.10:/backups   # your NFS server and path
       nfsOptions: nfsvers=4
     thresholdCapacity: 500Gi
   ```

2. Create the same Target for the site cluster, `tvk-config/site/targets/nfs-target.yaml`, and add browsing:

   ```yaml
     thresholdCapacity: 500Gi
     enableBrowsing: true   # site only: browse the source cluster's backups for restore
   ```

   On the site cluster nothing else creates the `my-app` namespace, so also create
   `tvk-config/site/namespace.yaml`:

   ```yaml
   apiVersion: v1
   kind: Namespace
   metadata:
     name: my-app
     annotations:
       argocd.argoproj.io/sync-wave: "-1"
       argocd.argoproj.io/sync-options: Prune=false,Delete=false
   ```

3. Check that the Target is available on both clusters:

   ```
   kubectl -n my-app get target
   NAME         TYPE   THRESHOLD CAPACITY   VENDOR   STATUS      BROWSING ENABLED
   nfs-target   NFS    500Gi                Other    Available
   ```

Both clusters must use the same storage, so keep the two Target files identical apart from `enableBrowsing`.
NFS Targets need no credentials Secret.

### Add Policies

1. Create the schedule, `tvk-config/source/policies/daily.yaml`:

   ```yaml
   apiVersion: triliovault.trilio.io/v1
   kind: Policy
   metadata:
     name: daily
     namespace: my-app
     annotations:
       argocd.argoproj.io/sync-wave: "2"
   spec:
     type: Schedule
     scheduleConfig:
       schedule:
         - "0 1 * * *"   # every day at 01:00 (cluster time)
   ```

2. Create the retention, `tvk-config/source/policies/keep-7.yaml`:

   ```yaml
   apiVersion: triliovault.trilio.io/v1
   kind: Policy
   metadata:
     name: keep-7
     namespace: my-app
     annotations:
       argocd.argoproj.io/sync-wave: "2"
   spec:
     type: Retention
     retentionConfig:
       latest: 7   # keep the last 7 backups
   ```

To change the schedule or retention later, edit these files. The BackupPlan uses the new Policy from its next
scheduled backup.

### Protect an application

1. Create a BackupPlan, `tvk-config/source/backupplans/my-app.yaml`:

   ```yaml
   apiVersion: triliovault.trilio.io/v1
   kind: BackupPlan
   metadata:
     name: my-app
     namespace: my-app
     annotations:
       argocd.argoproj.io/sync-wave: "3"
       argocd.argoproj.io/sync-options: Prune=false,Delete=false
   spec:
     backupConfig:
       target:
         name: nfs-target
         namespace: my-app
       retentionPolicy:
         name: keep-7
         namespace: my-app
       schedulePolicy:
         fullBackupPolicy:
           name: daily
           namespace: my-app
   ```

   Without `backupPlanComponents`, the BackupPlan backs up the whole namespace.

2. If the application writes data that must be flushed first, such as a database, add a Hook that quiesces it
   before the snapshot and resumes it after, `tvk-config/source/hooks/my-app-quiesce.yaml`:

   ```yaml
   apiVersion: triliovault.trilio.io/v1
   kind: Hook
   metadata:
     name: my-app-quiesce
     namespace: my-app
     annotations:
       argocd.argoproj.io/sync-wave: "2"
   spec:
     pre:
       execAction:
         command: ["/bin/sh", "-c", "<flush and freeze writes>"]
       timeoutSeconds: 30
     post:
       execAction:
         command: ["/bin/sh", "-c", "<resume writes>"]
       timeoutSeconds: 30
   ```

   Then reference it from the BackupPlan, selecting the pods it runs in:

   ```yaml
   spec:
     hookConfig:
       mode: Sequential
       hooks:
         - hook:
             name: my-app-quiesce
             namespace: my-app
           podSelector:
             labels:
               - matchLabels:
                   app.kubernetes.io/name: my-app
   ```

   Without a Hook, backups are crash-consistent.

3. Open a pull request and merge it.

The first backup runs at the next scheduled time. To protect another application, repeat these steps with its
namespace.

### Restore on the site cluster

The site cluster's Target has `enableBrowsing: true`, so it can browse the backups that the source cluster writes.
Restore from the TVK UI on the site cluster, or create a Restore resource with `kubectl`.

Backups, Restores and Snapshots are runtime records created by TVK: do not commit them to git, where Argo CD
would recreate or prune them. Restore on a schedule to prove that your backups work.

### Change TVK settings

TVK settings such as the ingress host, node placement and resources are in the TrilioVaultManager.

1. Edit `tvk-operator/tvm/triliovaultmanager.yaml`. To list the available fields, run:

   ```
   kubectl explain triliovaultmanager.spec
   ```

2. Open a pull request and merge it.

The operator applies the change in place. Both clusters share this file. If they need different settings, split it
per cluster or patch it with a Kustomize overlay.

### Remove backup resources

Argo CD never prunes or deletes Targets and BackupPlans (`Prune=false,Delete=false`), so a bad commit cannot
remove your backup configuration. To remove them, delete the files from git, then delete the resources in this order:

```
kubectl -n my-app delete backupplan my-app
kubectl -n my-app delete policy daily keep-7
kubectl -n my-app delete target nfs-target
```

The Applications start with `prune: false`. Turn it on once backups run cleanly.

## Repo layout

```
argocd-cm-patch.yaml          health checks, tracking method
root-app.yaml                 app-of-apps: manages every */application*.yaml
tvk-operator/
  application-source.yaml     operator + TVK install, source cluster
  application-site.yaml       operator + TVK install, site cluster
  values-source.yaml          operator Helm values (installTVK.enabled: false)
  values-site.yaml
  tvm/
    triliovaultmanager.yaml   the TVK install (required), shared by both clusters
tvk-config/
  application-source.yaml
  application-site.yaml
  source/
    license.yaml              ExternalSecret + License
    targets/nfs-target.yaml
    policies/daily.yaml
    policies/keep-7.yaml
    backupplans/mysql.yaml
  site/
    namespace.yaml
    targets/nfs-target.yaml   same as source + enableBrowsing
mysql/                        the example application
  application.yaml
  manifests/                  namespace, ExternalSecret, service, statefulset
```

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
| **Quiesce applications** | Add Hooks to flush and freeze applications that write data, such as databases. Without them, backups are only crash-consistent. |
| **Test restores** | Restore on the DR cluster on a schedule. A backup you have never restored is untested. |

To reuse resources across clusters, put shared resources such as the Target in a Kustomize base, and patch
per-cluster differences (like `enableBrowsing`) in overlays.

---

Example only: adjust before using in production.
