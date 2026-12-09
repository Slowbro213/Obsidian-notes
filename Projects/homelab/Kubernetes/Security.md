# Security

Whenever something you and others value is exposed to third parties in any way, it carries a risk of that thing being compromised. Responding to this risk and all the ways it may manifest can take different shapes. There are preventative measures, which will stop certain actions that could expose you to further risk. There are detective measures, which can alert you whenever an incident may have occurred. And there are corrective measures, which aim to fix whatever got broken from an incident. Within my cluster i have laid infrastructure in order to prevent and detect risks automatically, corrective measures on the other hand are more manual. All of these measures look to improve different layers of the cluster, such as what is allowed to be deployed and by who, what permissions and limits the things being deployed are allowed to have, what is allowed to talk to what, and a way to tell if something suspicious is going on.

AppProjects were discussed in the GitOps section, but they make a return here since they are responsible for controlling what is allowed to be deployed and where, and therefore fall under the preventative measures i have taken. We have already seen the AppProject called `frontends`, which deals with the actual apps that i expose to the internet. Here we will also look at the `infra` AppProject in the parts that matter:

`clusters/gentoo/apps/projects.yaml`
![[Pasted image 20261208222619.png]]

The above section creates an AppProject named `infra` in the `argocd` namespace.  `argocd.argoproj.io/sync-wave: "-100"` makes this resource sync by ArgoCD before any other resource. Every Application that deals with infrastructure is part of this AppProject, and all of them have a strict list of `sourceRepos` they may pull images from, which limits the possibility of something that has no been audited to some level from being pulled accidentally by a Helm Chart. `destinations` lists the namespaces `infra` apps are allowed to deploy to.

![[Pasted image 20261208223303.png]]

The above are two whitelists: `clusterResourceWhiteList` and `namespaceResourceWhiteList`. The former limits what kind of cluster resources (like a ClusterRole, a role that exists in the entire cluster as opposed to within a namespace) can exist in apps belonging to the `infra` AppProject. The latter limits what resources are allowed to exist in which namespaces. Much like `sourceRepos`, these also limit Applications in what they can do so a Helm Chart (or anyone really, its just easier to mess up with a prebuilt bundle of resources like a helm chart) cannot create resources they shouldn't.

Next there is admission control. Pods must have restrictions forced on them such that rouge processes in containers wont escape or run actions that may cause harm, but these restrictions may not always be set properly by Applications or Helm Charts due to human error. Such cases can be prevented however by utilizing admission control tools. The tools in my case are Pod Security Admission ( a feature of Kubernetes ) and Kyverno. Every create or update request which changes the state of the cluster must go to the Kubernetes API.  Kubernetes lets external services to hook into this process as admission webhooks and Kyverno is one of them. 

Kubernetes supports labelling namespaces such that everything within that namespace is then subject to PSA profiles and its levels. PSA contains 3 profiles and 3 levels:

Profiles:
- `priviledged`: no restrictions
- `baseline`: blocks some of the way for escaping the node such as privileged containers, sharing the host's network/PID/IPC namespaces, `hostPath volumes`, host ports, dangerous capabilities. Running as root is still allowed.
- `restricted`: same as `baseline` but must run as non-root, `allowPrivilegeEscalation: false`, drop all capabilities, a seccomp must be set and only safe volume types.

Levels:
- `enforce`: rejects pods that violate their profile
- `audit` records the violation in the built in audit log
- `warn` warns the client of the violation

These features have been used within the `app/security-baseline/namespaces.yaml` file:

![[Pasted image 20261209200849.png]]

The entire file is simply labeling different namespaces with things it needs for security, whether that be related to TLS or PSA.

With Kyverno i can write ClusterPolicy objects which depending on the setup can enforce and stop dangerous pods from ever being created. The rules can either:
- Validate an object, with a validation either rejecting the object entirely or just warning that it doesnt hold to the rule.
- Mutate an object, which changes its definition before its created
- Background scan them, rechecking for violations.
The policies being used in this cluster mainly come from the `kyverno-policies` chart, with 17 prebuilt policies that implement the same thing as PSA's `restricted` profile, and some of my own written policies. Kyverno's policies can enforce anything and even mutate them, unlike PSA which only deals with validating Pods.

Kyverno functions to fill in where PSA can't. On top of the previously mentioned capabilities of Kyverno which PSA lacks, profiles with `enforce` are all or nothing, they either pass the profile or they dont. You cant create a custom profile that is more restrictive than `baseline` in some ways but more liberal than `restricted` in others. 

Some examples where Kyverno has been used are:

Block unneeded LoadBalancer Services 

`apps/security-baseline/kyverno-policies`
![[Pasted image 20261209202358.png]]

LoadBalancer Services open ports in the host machine which unnecessarily exposes the cluster to outside traffic. All traffic must either pass through Traefik or the Tailscale Operator.

Disallow Pods with the `:latest` or a missing image tag

![[Pasted image 20261209202852.png]]

Pods with such images can unexpectedly pull new versions which might break existing functionality or even be malicious.


Mutating the `minio-post-job` Pod

![[Pasted image 20261209203551.png]]

Sine the `minio` namespace is subject to the enforced `restricted` profile, this means all pods running within it must have `allowPrivilegeEscalation: false` as well as dropping all capabilities. Since the job as it exists from the chart misses this configuration, Kyvernos mutating abilities were utilized as a fix.


Exempting services like `node-exporter` from some checks

![[Pasted image 20261209204414.png]]

The above is the Application managing the prebuilt Kyverno policies. Part of the Application are exclusions from Kyverno policies.

![[Pasted image 20261209204754.png]]

the `node-exporter` service is responsible for exporting node metrics to Prometheus. As such it needs some privileges that other processes shouldn't have. Ill walk through each exclusion here:
- `disallow-host-namespaces`: `node-exporter` needs access to the nodes network and processes for it to report statistics of them. The policy blocks configs like `hostNetwork: true` and `hostPID: true`. Without them, `node-exporter` would only report what it sees on it own container.
- `disallow-host-ports`: lets the `hostPort` config to be set, such that `node-exporter` export its statistics from the host machine to Prometheus
- `disallow-host-path` and `restrict-volume-types` both block `hostPath` type volumes, volumes which are mounted directly from the hosts disk. `node-exporter` explicitly needs to read whats in the hosts `/proc` and `/sys` paths of the host, therefore its excluded from the policies and the volumes are mounted as read-only.