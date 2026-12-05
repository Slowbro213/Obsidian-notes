# GitOps

GitOps is an approach to handling and managing infrastructure with Git as the single source of truth. This requires a tool which will transform the declarations stored within Git into reality. In our NixOS section, this tool was a manual command I ran from my workstation; for Kubernetes that tool is ArgoCD.

ArgoCD works by watching Application Resources, a custom resource (defined by a CRD, Custom Resource Definition) which points to a Git source somewhere and a path within that Git repo. ArgoCD then takes that source, sees the desired state as given by the source and the actual state as given by the Kubernetes API and reconciles the two. In my ArgoCD setup, the reconciler periodically watches the source specified within an Application for changes, and tries to apply the diff if there is any. But if the definition of an Application changes, ArgoCD doesn't do anything to watch THOSE changes on its own unless the definition of an Application is also present in the source of another Application. This creates a problem if you want to manage Applications through Git and not just the sources specified within the Applications, since any manual change to an Application would require a manual `kubectl apply -f` command. We can solve this issue through the App of Apps approach, where every app in our cluster exists in the source of a root app, which is the only app that needs manual creation and that (optimally) doesn't need to ever change. The root app for our cluster is the following:

`clusters/gentoo/root-app.yaml`
![[Pasted image 20261204194055.png]]


In the above file I have defined an Application whose source is the GitHub repository of my homelab. What is watched within my repo is the `clusters/gentoo/apps` path. That path holds the definitions for all of my Apps within my cluster. `recurse: true` simply ensures that files inside subdirectories (such as `infra/` or `tailscale/`) will also be included, rather than only the files directly in `clusters/gentoo/apps`. Here is a look into the layout for this part of the cluster:

![[Pasted image 20261204195952.png]]

Each one of those directories has its own files (except for `secrets`; I anticipated it needing more than one file here, but it turned out not to be necessary), and each of those files has its own Application definition. The defined `syncPolicy` within the root app, and the same one within every child Application, ensures that syncing happens automatically: ArgoCD checks the Git source every few minutes, so pushing to it will lead to an update all on its own. For a short overview of the kinds of apps I have running here:
- `infra` contains apps which are responsible for general infrastructure functionality, such as monitoring, ingress and services used by multiple apps such as Postgres and S3.
- `secrets` contains the `vault-sync-secrets` app, which is responsible for syncing secrets stored in Vault with Kubernetes Secrets which are then fed to Pods.
- `tailscale` holds all the services which are exposed through Tailscale. These are largely just admin dashboards that only I am allowed to access.

`projects.yaml` is the only file here which doesn't hold an Application. Its job is to hold AppProject definitions, which group multiple Applications and constrain which sources they are allowed to pull from, what kinds of Resources they are allowed to create, and in which namespaces. The best example of this Resource in use is the `frontends` AppProject. Within this cluster, I keep the code of the apps I make and deploy in Git repos, and in those Git repos I specify what kind of k8s Resources to create so that my app can be properly deployed. Assuming that, for whatever reason, some Git repo of mine might get breached, limits need to be placed on just what k8s definitions in those repos can and cannot say, so that an attacker won't have too much power over my cluster. Hence, before deploying a new app of mine, I must first edit the AppProject definition to allow my new app to be pulled into the cluster. What happens after it is pulled is handled by the Security section.

`clusters/gentoo/apps/projects.yaml`
![[Pasted image 20261204204520.png]]

Through the `argocd.argoproj.io/sync-wave` annotation on each Application I can also define the order in which apps get synced. Most apps require a secret or a database to exist before they can be deployed successfully. For that reason, apps such as those for secrets and data services have lower sync-waves, so they sync first.

`clusters/gentoo/apps` only holds the Application definitions, but the resources actually created by those apps live elsewhere, in the `apps` directory.

![[Pasted image 20261204204920.png]]

It is in here that we can find what is actually created by each Application. As an example, I will use the `whoami` Application, a toy app I deployed at the very beginning of this homelab to test if everything was running correctly.

`clusters/gentoo/apps/whoami.yaml`
![[Pasted image 20261204205107.png]]

The above file is an Application whose source is my homelab with the `apps/whoami` path. Under that path we can find a Kustomize file:

`apps/whoami/kustomization.yaml`
![[Pasted image 20261204205403.png]]
This holds 3 other resources: a Deployment, a Service and an Ingress. A Deployment simply creates and manages the Pods which will run our `whoami` app. The Service exposes this Deployment under a stable name and endpoint, while the Ingress sets up routing rules for incoming external HTTP/HTTPS traffic.  
Here they are in order:

`apps/whoami/deployment.yaml`
![[Pasted image 20261204205803.png]]

`apps/whoami/service.yaml`
![[Pasted image 20261204205838.png]]

`apps/whoami/ingress.yaml`
![[Pasted image 20261204205907.png]]

Applications of the cluster show up in the GUI like so:

(Screenshot of the ArgoCD GUI) 
![[Pasted image 20261204191842.png]]

Within the Application we can see what kind of Resources are being managed by the app:

(Screenshot of the `whoami` app)
![[Pasted image 20261205092029.png]]

It can also present us with a chart showing how the network flows within our cluster about this app!

![[Pasted image 20261205092150.png]]