# Persistent Volumes

Pods in a cluster have the smallest runnable instance of an application or service of some kind, which is made up of at least one container. Containers are given volumes in order to store data , and these volumes are by default ephemeral. Once a container goes down so does its volume and whatever data was written there is lost forever. This is a huge problem for workloads that need persistent data, imagine if your entire database was gone forever because its Pod crashed and restarted. For this reason Kubernetes contains solutions for persistence such as StatefulSets and PersistentVolumes. PersistentVolumes are volumes which are not destroyed once its associated Pod(s) are down, and they point to real data on a disk. They are created by a StorageClass, and are bound to pods through a PersistentVolumeClaim. Provisioning data from a disk and managing it can be complicated. Often times we would want to have multiple replicas of our volumes for redundancy, have automated backups, have some data that is present in one node be read by a pod in another node, move one volume from one node to another etc. The driver which provides my cluster with that functionality is [Longhorn](https://longhorn.io/).

Longhorn is distributed block storage that runs entirely as pods inside the cluster.  It creates virtual disks out of the disk space of a node and provides them as PersistentVolumes to the cluster. Its solely responsible for providing my workloads with PersistentVolumes and managing them. Longhorn can be configured to do all sorts of things, here i will show how I've added it to my cluster and how its configured. First and foremost, i had to configure my nodes to enable `openiscsi` and `iscsi_tcp` so that Longhorn can expose virtual disks over the network and read them over TCP, `nfs` so file systems can be exposed over the network,  and `dm_crypt` and `cryptsetup` for encrypted volumes. Next i added Longhorn through an application that is managed by ArgoCD:

`clusters/gentoo/apps/infra/longhorn.yaml`
![[Pasted image 20261205144610.png]]
![[Pasted image 20261205144630.png]]

As it is apparent its quite long, but that is because its doing a lot of things at once.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: longhorn
  namespace: argocd
  annotations:
    argocd.argoproj.io/sync-wave: "-15"
```

Is fairly simple, its creating an Application Resource whose name is `longhorn` in the namespace `argocd` with a sync wave value of `-15`, making it one of the first things to get synced since other apps depend on longhorn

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

This is configuring how syncing will work, nothing about Longhorn itself yet. Automated syncing is enabled. `prune: true` just means if something disappears from the app it will get deleted. `selfHeal: true` means that ArgoCD will change app controlled resourced back to the GitOps definition if someone were to change it manually. `project: infra` specifies which AppProject this app belongs in.

```yaml
  sources:
    - chart: longhorn
      repoURL: https://charts.longhorn.io/
      targetRevision: v1.11.1
      helm:
        releaseName: longhorn
        valuesObject:
```

Specifies that the source for this app is going to be the helm chart that is found in the defined link, with that specific version and release name. `valuesObject` then goes and actually configures the helm chart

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

`defaultSettings` specify which of the 105 default values you wish to override. Here i have overridden only 5. If you recall we added a label to our nodes before ``node.longhorn.io/create-default-disk=true``. The `createDefaultDiskLabeledNodes: true` setting will let Longhorn create a disk on all nodes which have that label. `defaultDataPath` defines the path under which Longhorn disks will exist on all nodes. `storageMinimalAvailablePercentage: 15` never place a new replica on a disk with less than 15% free. `storageOverProvisioningPercentage: 200` is set because actual data used within a scheduled disk is far smaller than what the disk is reserving. For a more serious setup i suspect this is not a good idea, but its good enough for my use case (experimenting).

```yaml
          ingress:
            enabled: false
          longhornUI:
            replicas: 1
```

I have disabled ingress here, since i will be exposing the dashboard over tailscale instead. The number of replicas for the deployment which will serve the `longhornUI` is set to 1, no need for anything more than that unless we want redundancy for a dashboard i barely ever use.

```yaml
          persistence:
            defaultClass: false
            defaultClassReplicaCount: 1
            defaultFsType: ext4
            reclaimPolicy: Retain
```

This configures a StorageClass created by the chart thats called `longhorn`. currently i don't use this StorageClass. Further elaboration can be found near the end.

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

This creates a Kubernetes Resource that attaches is to this Application so it can be managed by ArgoCD here. Its a Longhorn RecurringJob, which is then turned into a k8s CronJob. It runs every day on 3:17 AM on every volume but with a concurrency limit of 2. Whenever a Pod deletes a file within a disk, the filesystem in the disk keeps track of the freed space, but the underlying disk doesn't yet know that there is free space within the volume. This normally isn't an issue, but it was particularly causing problems with postgres WAL files, which were causing Longhorn to constantly report that the volume was filling up. Upon creating this job i found out that every volume was reporting largely inflated numbers.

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

Creates my own custom StorageClass. Its almost identical to the default one provided by the chart, but creating my own lets me manage it through ArgoCD and gives me more control for future customization. Its called `longhorn-rwo`, and uses Longhorn as the provisioning driver. `reclaimPolicy: retain` means that PersistentVolumes are not deleted once their PersistentVolumeClaims are deleted. `volumeBindingMode: WaitForFirstConsumer` creates a PersistentVolume only once the corresponding PersistentVolumeClaim exists. `numberofReplicas: "1"` keeps the number of replicated disks to just once (we don't need replication for just 2 nodes. it should come in handy once more nodes join the cluster and redundancy is needed.). `staleReplicaTimeout: "30"` deals with the number of minutes to keep a failed replica before Longhorn deletes it. `dataLocality: disabled` doesn't move replicas when its pod moves. 

