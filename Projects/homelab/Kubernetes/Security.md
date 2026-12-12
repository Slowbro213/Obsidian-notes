# Security

## Security measures

Whenever something you and others value is exposed to third parties in any way, it carries a risk of that thing being compromised. Responding to this risk and all the ways it may manifest can take different shapes. There are **preventative measures**, which will stop certain actions that could expose you to further risk. There are **detective measures**, which can alert you whenever an incident may have occurred. And there are **corrective measures**, which aim to fix whatever got broken from an incident.

Within my cluster i have laid infrastructure in order to prevent and detect risks automatically, corrective measures on the other hand are more manual. All of these measures look to improve different layers of the cluster, such as what is allowed to be deployed and by who, what permissions and limits the things being deployed are allowed to have, what is allowed to talk to what, and a way to tell if something suspicious is going on.

## Argo CD AppProjects

AppProjects were discussed in the GitOps section, but they make a return here since they are responsible for controlling what is allowed to be deployed and where, and therefore fall under the preventative measures i have taken. We have already seen the AppProject called `frontends`, which deals with the actual apps that i expose to the internet. Here we will also look at the `infra` AppProject in the parts that matter:

`clusters/gentoo/apps/projects.yaml`

![[Pasted image 20261208222619.png]]

The above section creates an AppProject named `infra` in the `argocd` namespace. `argocd.argoproj.io/sync-wave: "-100"` makes this resource sync by ArgoCD before any other resource.

Every Application that deals with infrastructure is part of this AppProject, and all of them have a strict list of `sourceRepos` they may pull images from, which limits the possibility of something that has no been audited to some level from being pulled accidentally by a Helm Chart. `destinations` lists the namespaces `infra` apps are allowed to deploy to.

![[Pasted image 20261208223303.png]]

The above are two whitelists: `clusterResourceWhiteList` and `namespaceResourceWhiteList`. The former limits what kind of cluster resources (like a ClusterRole, a role that exists in the entire cluster as opposed to within a namespace) can exist in apps belonging to the `infra` AppProject. The latter limits what resources are allowed to exist in which namespaces.

Much like `sourceRepos`, these also limit Applications in what they can do so a Helm Chart (or anyone really, its just easier to mess up with a prebuilt bundle of resources like a helm chart) cannot create resources they shouldn't.

## Admission control

Next there is admission control. Pods must have restrictions forced on them such that rouge processes in containers wont escape or run actions that may cause harm, but these restrictions may not always be set properly by Applications or Helm Charts due to human error. Such cases can be prevented however by utilizing admission control tools. The tools in my case are Pod Security Admission ( a feature of Kubernetes ) and Kyverno.

Every create or update request which changes the state of the cluster must go to the Kubernetes API.  Kubernetes lets external services to hook into this process as admission webhooks and Kyverno is one of them.

### Pod Security Admission (PSA)

Kubernetes supports labelling namespaces such that everything within that namespace is then subject to PSA profiles and its levels. PSA contains 3 profiles and 3 levels:

#### Profiles

- `priviledged`: no restrictions
- `baseline`: blocks some of the way for escaping the node such as privileged containers, sharing the host's network/PID/IPC namespaces, `hostPath volumes`, host ports, dangerous capabilities. Running as root is still allowed.
- `restricted`: same as `baseline` but must run as non-root, `allowPrivilegeEscalation: false`, drop all capabilities, a seccomp must be set and only safe volume types.

#### Levels

- `enforce`: rejects pods that violate their profile
- `audit` records the violation in the built in audit log
- `warn` warns the client of the violation

These features have been used within the `app/security-baseline/namespaces.yaml` file:

![[Pasted image 20261209200849.png]]

The entire file is simply labeling different namespaces with things it needs for security, whether that be related to TLS or PSA.

### Kyverno

With Kyverno i can write ClusterPolicy objects which depending on the setup can enforce and stop dangerous pods from ever being created. You've probably seen parts of yaml definitions where i have specified things like resource limits and what not. That's because largely speaking Kyverno wont let Pods or Workloads without those specified. The rules can either:

- Validate an object, with a validation either rejecting the object entirely or just warning that it doesnt hold to the rule.
- Mutate an object, which changes its definition before its created
- Background scan them, rechecking for violations.

The policies being used in this cluster mainly come from the `kyverno-policies` chart, with 17 prebuilt policies that implement the same thing as PSA's `restricted` profile, and some of my own written policies. Kyverno's policies can enforce anything and even mutate them, unlike PSA which only deals with validating Pods.

Kyverno functions to fill in where PSA can't. On top of the previously mentioned capabilities of Kyverno which PSA lacks, profiles with `enforce` are all or nothing, they either pass the profile or they dont. You cant create a custom profile that is more restrictive than `baseline` in some ways but more liberal than `restricted` in others.

Some examples where Kyverno has been used are:

#### Block unneeded LoadBalancer Services

`apps/security-baseline/kyverno-policies`

![[Pasted image 20261209202358.png]]

LoadBalancer Services open ports in the host machine which unnecessarily exposes the cluster to outside traffic. All traffic must either pass through Traefik or the Tailscale Operator.

#### Disallow Pods with the `:latest` or a missing image tag

![[Pasted image 20261209202852.png]]

Pods with such images can unexpectedly pull new versions which might break existing functionality or even be malicious.

#### Mutating the `minio-post-job` Pod

![[Pasted image 20261209203551.png]]

Sine the `minio` namespace is subject to the enforced `restricted` profile, this means all pods running within it must have `allowPrivilegeEscalation: false` as well as dropping all capabilities. Since the job as it exists from the chart misses this configuration, Kyvernos mutating abilities were utilized as a fix.

#### Exempting services like `node-exporter` from some checks

![[Pasted image 20261209204414.png]]

The above is the Application managing the prebuilt Kyverno policies. Part of the Application are exclusions from Kyverno policies.

![[Pasted image 20261209204754.png]]

the `node-exporter` service is responsible for exporting node metrics to Prometheus. As such it needs some privileges that other processes shouldn't have. Ill walk through each exclusion here:

- `disallow-host-namespaces`: `node-exporter` needs access to the nodes network and processes for it to report statistics of them. The policy blocks configs like `hostNetwork: true` and `hostPID: true`. Without them, `node-exporter` would only report what it sees on it own container.
- `disallow-host-ports`: lets the `hostPort` config to be set, such that `node-exporter` export its statistics from the host machine to Prometheus
- `disallow-host-path` and `restrict-volume-types` both block `hostPath` type volumes, volumes which are mounted directly from the hosts disk. `node-exporter` explicitly needs to read whats in the hosts `/proc` and `/sys` paths of the host, therefore its excluded from the policies and the volumes are mounted as read-only.


## Network Isolation

Pods needs to talk or be talked to by only some other pods in order to properly function. Two unrelated services rarely ever need to communicate to each other. Keeping their network traffic isolated between each other can prevent compromised pods from influencing other parts of the cluster, hence i have taken measures in this area as well. This isolation is enforced through Network Policies, something formerly mentioned in the Networking and Access section. Much like other isolating measures, it is a good idea to implement it through a whitelist or an allowlist, which automatically blocks everything except for the elements contained in the list. This functionality is achieved by creating a default deny NetworkPolicy which blocks everything, and then creating Network Policies for the actions that are permitted. Every namespace in this cluster except for `default`, `kube-public` and `kube-node-lease` (those dont have pods) has a default deny Network Policy in it, with other Network Policies on them to permit lawful communication between Pods.


## Runtime Detection

So far we've discussed preventing potentially vulnerable things from being deployed, as well as preventing potentially compromised processes from influencing some parts of the cluster. All of these are preventative measures, but i also need to monitor and alert activity within the cluster. That is Runtime Detection, and to implement it i have utilized a tool called Falco. 

Falco is managed in this cluster using an Application and is therefore synced by ArgoCD. The Application is as follows:

`clusters/gentoo/apps/infra/falco.yaml`
![[Pasted image 20261210201824.png]]

The above Application installs the `falco` Helm Chart from the specified source, with the override values existing in its own separate file. Many Applications follow this pattern where the value overrides are in their own file, but its not necessarily a defined standard of my repo. The overridden values are:

`apps/falco/values.yaml`
![[Pasted image 20261210203934.png]]

The above section selects what Falco runs and what it observes. `tty: true` gives the Falco container a pseudo-terminal which is relevant a bit further below. 

```yaml
controller:
  kind: daemonset
```

Makes the chart deploy Falco as a DaemonSet. DaemonSets are workloads which deploy a Pod onto every node in the cluster. This kind of workload works together with the driver and other configs i will be covering so it will all be explained in full further down.

```yaml
driver:
  enabled: true
  kind: modern_ebpf
  modernEbpf:
    leastPrivileged: true
```

Sets the driver for Falco to `modern_ebpf`. `leastPrivileged: true` gives Falco some capabilities like `BPF`, `PERFMON`, `SYS_RESOURCE`, and `SYS_PTRACE`. 

Falco works by using modern [eBPF](https://ebpf.io/)  to hook into the Linux Kernels tracepoints, defined points of the kernel where tracing programs can monitor events. Every action which interacts with the OS, such as file or network operations, do so by syscalls, and these tracepoints can let programs see details about these events such as what they were and who made them. Every container of every Pod within a node shares the same kernel, that being the kernel of the host. Hence in order to monitor every container, a Falco Pod is put on each node such that every kernel can be monitored. Falco also stores rules which can be matched against events it records so that i can respond in real time when something suspicious happens.

```yaml
collectors:
  enabled: true
  containerEngine:
    enabled: true
    engines:
      docker:
        enabled: false
      podman:
        enabled: false
      containerd:
        enabled: false
      cri:
        enabled: true
        sockets:
          - /run/k3s/containerd/containerd.sock
  kubernetes:
    enabled: false
```

`collectors.containerEngine` enables container metadata lookup through `containerd` via the CRI running the cluster.

![[Pasted image 20261210214512.png]]

The above sections tells Falco what to emit and enables metrics. `priority: notice` tells Falco the lowest priority level to emit. `json_output: true` tells Falco to emit structured JSON.
`http_output.enabled: false` is the raw value. When `falcosidekick.enabled` is true, the chart overrides it and sets the destination to `http://falco-falcosidekick:2801`. That URL and `enabled: true` are present in the live ConfigMap. `webserver` configures the metrics server for Falco.

The `metrics` block configures the metrics server, enabling certain metrics, configuring the service type, and setting up a service Monitor which Prometheus what to scrape. Prometheus will be covered more in depth in the Monitoring and Logging section.

![[Pasted image 20261210220324.png]]

The above sections sets up an exception for `buildah`, the privileged image building process, such that actions taken by it wont alert Falco. `falcosidekick` on the other hand is enabled and configured in order to send alerts to AlertManager (also something that will be discussed in Monitoring and Logging) whenever a stored rule matches some recorded event. AlertManager then alerts me in my Discord server that something is going on and needs my attention.
