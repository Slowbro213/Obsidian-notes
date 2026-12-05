# Persistent Volumes

Pods are the smallest runnable instance of an application or service of some kind in a cluster, and each one is made up of at least one container. Containers are given volumes in order to store data, and these volumes are by default ephemeral. Once a Pod goes down, so does its volume, and whatever data was written there is lost forever. This is a huge problem for workloads that need persistent data; imagine if your entire database was gone forever because its Pod was deleted and recreated. For this reason, Kubernetes contains solutions for persistence such as StatefulSets and PersistentVolumes. PersistentVolumes are volumes which are not destroyed once their associated Pod(s) are down, and they point to real data on a disk. They are usually created through a StorageClass, and are bound to a PersistentVolumeClaim, which Pods use to mount them. Provisioning data from a disk and managing it can be complicated. Oftentimes we would want to have multiple replicas of our volumes for redundancy, have automated backups, have some data that is present in one node be read by a Pod in another node, move one volume from one node to another, etc. The driver which provides my cluster with that functionality is [Longhorn](https://longhorn.io/).

Longhorn is distributed block storage that runs entirely as Pods inside the cluster. It creates virtual disks out of the disk space of a node and provides them as PersistentVolumes to the cluster. It's solely responsible for providing my workloads with PersistentVolumes and managing them. Longhorn can be configured to do all sorts of things; here I will show how I've added it to my cluster and how it's configured. First and foremost, I had to configure my nodes to enable `openiscsi` and `iscsi_tcp` so that Longhorn can attach its virtual disks to a node as local block devices, `nfs` so file systems can be exposed over the network, and `dm_crypt` and `cryptsetup` for encrypted volumes. Next, I added Longhorn through an application that is managed by ArgoCD:

`clusters/gentoo/apps/infra/longhorn.yaml`
![[Pasted image 20261205144610.png]]
![[Pasted image 20261205144630.png]]

As is apparent, it's quite long, but that is because it's doing a lot of things at once.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: longhorn
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "-15"
```

This is fairly simple: it's creating an Application resource whose name is `longhorn` in the namespace `argocd` with a sync wave value of `-15`, making it one of the first things to get synced, since other apps depend on Longhorn.

```nix
spec:
  syncPolicy:
    automated:
      enabled: true
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
  project: infra
```

This is configuring how syncing will work, nothing about Longhorn itself yet. Automated syncing is enabled. `prune: true` just means if something disappears from the app it will get deleted. `selfHeal: true` means that ArgoCD will change app-controlled resources back to the GitOps definition if someone were to change them manually. `project: infra` specifies which AppProject this app belongs in.

```yaml
  sources:
    - chart: longhorn
      repoURL: https://charts.longhorn.io/
      targetRevision: v1.11.1
      helm:
        releaseName: longhorn
        valuesObject:
```

Specifies that the source for this app is going to be the helm chart that is found in the defined link, with that specific version and release name. `valuesObject` then goes and actually configures the Helm chart.

```yaml
          preUpgradeChecker:
            jobEnabled: false
```

Longhorn's guide for Argo CD and Flux says to switch it off.

```yaml
          defaultSettings:
            createDefaultDiskLabeledNodes: true
            defaultDataPath: /var/lib/longhorn
            defaultReplicaCount: 1
            storageMinimalAvailablePercentage: 15
            storageOverProvisioningPercentage: 200
```

`defaultSettings` specify which of the 105 default values you wish to override. Here I have overridden only 5. If you recall, we added a label to our nodes before: ``node.longhorn.io/create-default-disk=true``. The `createDefaultDiskLabeledNodes: true` setting will let Longhorn create a disk on all nodes which have that label. `defaultDataPath` defines the path under which Longhorn disks will exist on all nodes. `storageMinimalAvailablePercentage: 15` means Longhorn will never place a new replica on a disk with less than 15% free. `storageOverProvisioningPercentage: 200` is set because actual data used within a scheduled disk is far smaller than what the disk is reserving. For a more serious setup I suspect this is not a good idea, but it's good enough for my use case (experimenting).

```yaml
          ingress:
            enabled: false
          longhornUI:
            replicas: 1
```

I have disabled ingress here, since I will be exposing the dashboard over Tailscale instead. The number of replicas for the deployment which will serve the `longhornUI` is set to 1; there's no need for anything more than that unless we want redundancy for a dashboard I barely ever use.

```yaml
          persistence:
            defaultClass: false
            defaultClassReplicaCount: 1
            defaultFsType: ext4
            reclaimPolicy: Retain
```

This configures a StorageClass created by the chart that's called `longhorn`. Currently I don't use this StorageClass. Further elaboration can be found near the end.

```yaml
          extraObjects:
            - apiVersion: longhorn.io/v1beta2
              kind: RecurringJob
              metadata:
                name: daily-filesystem-trim
                namespace: longhorn-system
              spec:
                cron: "17 3 * * *"
                task: filesystem-trim
                groups:
                  - default
                retain: 0
                concurrency: 2
```

This creates a Kubernetes resource and attaches it to this Application so it can be managed by ArgoCD here. It's a Longhorn RecurringJob, which is then turned into a k8s CronJob. It runs every day at 3:17 AM on every attached volume but with a concurrency limit of 2. Whenever a Pod deletes a file within a disk, the filesystem in the disk keeps track of the freed space, but the underlying disk doesn't yet know that there is free space within the volume. This normally isn't an issue, but it was particularly causing problems with Postgres WAL files, which were causing Longhorn to constantly report that the volume was filling up. Upon creating this job, I found out that every volume was reporting largely inflated numbers.

```yaml
            - apiVersion: storage.k8s.io/v1
              kind: StorageClass
              metadata:
                name: longhorn-rwo
              provisioner: driver.longhorn.io
              allowVolumeExpansion: true
              reclaimPolicy: Retain
              volumeBindingMode: WaitForFirstConsumer
              parameters:
                numberOfReplicas: "1"
                staleReplicaTimeout: "30"
                fromBackup: ""
                fsType: ext4
                dataLocality: disabled
                unmapMarkSnapChainRemoved: ignored
                disableRevisionCounter: "true"
                dataEngine: v1
                backupTargetName: default
```

This creates my own custom StorageClass. It's almost identical to the default one provided by the chart, but creating my own lets me manage it through ArgoCD and gives me more control for future customization. Its called `longhorn-rwo`, and uses Longhorn as the provisioning driver. `reclaimPolicy: Retain` means that PersistentVolumes are not deleted once their PersistentVolumeClaims are deleted. `volumeBindingMode: WaitForFirstConsumer` creates a PersistentVolume only once a Pod that uses the PersistentVolumeClaim is scheduled. `numberOfReplicas: "1"` keeps the number of replicated disks to just one (replicating across my 2 nodes caused excessive load on the SSD of `tux` whenever its Wi-Fi connection went out, which happens often and risked cutting its life short. ). `staleReplicaTimeout: "30"` deals with the number of minutes to keep a failed replica before Longhorn deletes it. `dataLocality: disabled` doesn't move replicas when its pod moves. 

