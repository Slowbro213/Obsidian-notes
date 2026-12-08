# Networking and Access

This cluster has to manage traffic from both internal and external sources. Internal traffic includes requests from services and requests I make to endpoints inside the cluster. External sources are usually users or bots on the public internet. Both sources carry risks of their own. Running internal Services that use images containing software I did not write carries a risk, and traffic from anyone on the internet carries tremendous risk. Measures have to be taken to ensure that everything can function normally without exposing unnecessary information or granting unnecessary access to third parties. Such measures come in the form of networking configurations. I have already discussed some lower-level networking configurations in the NixOS section. Here, I will discuss the higher-level configurations.

I'll start with the Pods and Services themselves. Pods are assumed to be replaceable, so Kubernetes gives them IP addresses that change when a Pod is destroyed and recreated. This makes it difficult to serve a backend directly from a Pod managed by a Deployment. The Kubernetes solution is a Service, which, depending on its type, provides a stable hostname and virtual IP address for other Pods to use. The Service's selector identifies which Pods it should send traffic to, and CoreDNS can map its hostname to its virtual IP address. The four Kubernetes Service types are ClusterIP, NodePort, LoadBalancer, and ExternalName.

ClusterIP Services are reachable only from within the cluster and open no ports on the host machine. This is the best choice for an application meant to be used only by other services in the cluster. A NodePort Service also opens a port on the host machine, making it reachable from outside the cluster. A headless Service is a variation on ClusterIP that omits the virtual IP address entirely. CoreDNS maps the hostname directly to the IP addresses of all the ready Pods behind the Service. When a headless Service is used with a StatefulSet, each Pod also gets its own stable hostname (for example, `vault-0.vault-internal`). This comes in handy for apps that run as a cluster and need to talk to specific instances, like Vault, whose Pods find each other by these names. A LoadBalancer Service is similar to a NodePort Service and also requests an external address. Cloud providers typically supply their own load balancer implementation. k3s instead ships **ServiceLB**, which runs a small Pod on every node. That Pod claims the Service's ports (here, 80 and 443) on the node's LAN IP address and forwards traffic to the backend Pods.

Within my cluster, there are only ClusterIP and headless Services, apart from the Traefik Service. This deliberately puts a gate in front of every request to a service inside the cluster, forcing the request to follow the rules set by Traefik.

### Traefik and Ingress

k3s comes with Traefik by default, so it's not something I manage through Argo CD. Traffic from outside the cluster follows the LoadBalancer route, while Pods inside the cluster skip this route and use Traefik's ClusterIP. Processes running as non-root users, such as Traefik, can't bind to ports below 1024, so the Service maps ports 80 and 443 to ports 8000 and 8443, respectively.

A request to a `whoami` Pod demonstrates the usual route a request takes after it reaches Traefik.

### Walkthrough: Traefik to `whoami`

```mermaid
flowchart LR
    C["Client"] -->|"https://whoami.gentoo.lan"| T["Traefik Pod<br>websecure :8443"]
    T -->|"1. Host header matches<br>Ingress whoami"| I["Ingress whoami"]
    I -->|"2. backend: Service whoami:80"| S["Service whoami<br>port 80 → targetPort 8080"]
    S -->|"3. EndpointSlice<br>lists Pod IPs"| T
    T -->|"4. HTTP to PodIP:8080"| NP{"5. NetworkPolicy<br>in namespace apps"}
    NP -->|"from traefik in kube-system,<br>TCP 8080: allowed"| P["whoami Pod :8080"]
    NP -.->|"anything else: dropped"| X["default-deny"]
```

1. **Arrival.** The request reaches Traefik, which terminates TLS using the `whoami-gentoo-lan-tls` Secret.
2. **Routing.** Ingress rules route requests based on their target host. In this case, a request for `whoami.gentoo.lan` goes to the `whoami` Service.

```yaml
spec:
  ingressClassName: traefik
  tls:
    - hosts: [whoami.gentoo.lan]
      secretName: whoami-gentoo-lan-tls
  rules:
    - host: whoami.gentoo.lan
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: whoami
                port:
                  number: 80
```

3. **Finding the Pod.** Traefik uses information about the target Pods and target port to forward the request to the correct Pod on the right port. It does not use the Service's virtual IP address.
4. **NetworkPolicy.** Network policies control which workloads can communicate with one another. Most namespaces here have a default-deny policy that blocks all ingress and egress. Additional policies allow specific traffic. In this case, the policy allows incoming traffic to the `whoami` Pods only from Traefik. Requests from any other Pod would be dropped.

```yaml
spec:
  podSelector:
    matchLabels:
      app: whoami
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              app.kubernetes.io/name: traefik
      ports:
        - protocol: TCP
          port: 8080
```

5. **Response.** `whoami` echoes the request, and the response returns along the same path. The HTTP response leaves through Traefik, which encrypts it with TLS.

Most apps in the cluster follow this pattern. They sit behind Traefik, which routes requests based on the host, and use network policies to block unnecessary traffic.

Internal Ingress resources in this cluster use TLS in most places. Some services still lack TLS, a known gap I'll address as the project advances. For the services that do use TLS, cert-manager issues certificates based on the `cert-manager.io/cluster-issuer` annotation and signs them with `gentoo-internal-ca`, a private CA.

### Public access

Apps in this cluster that are available on the public internet are exposed through a Cloudflare Tunnel. Since my entire setup is behind carrier-grade NAT (CGNAT), I can't simply expose a service through a port on one of my nodes the way I could with a VPS that has a static public IP address. I need a tunnel for traffic from the public internet to reach processes here. The tunnel uses `cloudflared`, a connector I deployed using Argo CD. `cloudflared` opens an outbound connection to Cloudflare, which then forwards requests through that connection. Here's the Application.

`clusters/gentoo/apps/infra/cloudflared.yaml`
![[Pasted image 20261208141502.png]]

This is the base Application resource managed by Argo CD. It points to the source for the `cloudflared` deployment.

`apps/cloudflared/deployment.yaml`
![[Pasted image 20261208141811.png]]![[Pasted image 20261208141846.png]]

I'll walk through the important parts of this configuration. Most of it is boilerplate that sets permissions and limits.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cloudflared
  namespace: cloudflare
  labels:
    app.kubernetes.io/name: cloudflared
```

This defines a Deployment named `cloudflared` in the `cloudflare` namespace.

```yaml
spec:
  replicas: 2
```

The Deployment runs two replicas to help prevent a node failure from cutting off connectivity to the outside world.

```yaml
      containers:
        - name: cloudflared
          image: cloudflare/cloudflared:2026.10.3
          imagePullPolicy: IfNotPresent
          command:
            - cloudflared
            - tunnel
            - --no-autoupdate
            - --loglevel
            - info
            - --metrics
            - 0.0.0.0:2000
            - run
          env:
            - name: TUNNEL_TOKEN
              valueFrom:
                secretKeyRef:
                  name: cloudflared-tunnel-token
                  key: token
```

The Pod's container uses the `cloudflare/cloudflared:2026.10.3` image, which contains the `cloudflared` executable. The container starts the process by running `cloudflared tunnel --no-autoupdate --loglevel info --metrics 0.0.0.0:2000 run`. The `TUNNEL_TOKEN` environment variable comes from a Kubernetes Secret. Cloudflare provides the token when I create the tunnel, and the connector uses it to establish the connection to Cloudflare. I configure the rest of the tunnel from the Cloudflare dashboard.

![[Pasted image 20261208155736.png]]

The dashboard shows that every tunnel forwards traffic to Traefik, which then routes each request to the correct Service in the cluster. TLS is terminated by the tunnel.

### Private access

I can access various admin dashboards in this cluster. They display sensitive information, including metrics, secrets, and configuration details, so I keep access private. Tailscale lets me register my devices with a tailnet. Using the **Tailscale Kubernetes operator**, I can expose services from the cluster at stable hostnames and limit access to devices on that tailnet. The operator is deployed as an Application managed by Argo CD.

`clusters/gentoo/apps/infra/tailscale-operator.yaml`
![[Pasted image 20261208161404.png]]

This Application uses a Helm chart as its source. The specified values only configure runtime permissions and limit what processes in the Pod can access. By default, the Helm chart uses a Secret named `operator-oauth` in the `tailscale` namespace. It contains the OAuth client ID and client secret the operator needs to connect to the tailnet. This Secret was created by hand, which is a known gap in how I manage secrets.

Each dashboard has its own Argo CD Application. These Applications are grouped under `clusters/gentoo/apps/tailscale`. Let's look at the one for Argo CD.

`clusters/gentoo/apps/tailscale/argocd.yaml`
![[Pasted image 20261208162300.png]]

This Application points to `apps/tailscale/argocd`. The directories under `apps/tailscale` contain the configurations that expose the dashboards. Here's the Ingress for the Argo CD dashboard.

`apps/tailscale/argocd/ingress.yaml`
![[Pasted image 20261208162437.png]]

Most configurations under `apps/*` also have a `kustomization.yaml` file that lists the YAML files they use. These files are usually short lists of paths, so I omit them unless they add useful context. The file above defines an Ingress resource handled by the Tailscale operator instead of Traefik, and network managed by Tailscale is the only bit of network which does not pass through Traefik. For each Ingress with `ingressClassName: tailscale`, the operator creates three resources in the `tailscale` namespace.

- A StatefulSet named `ts-<ingress-name>-<suffix>` with one Pod running `tailscale/tailscale:v1.96.5`.
- A headless Service with the same name.
- A **state Secret** named `ts-<ingress-name>-<suffix>-0` that holds the device's tailnet identity (`TS_KUBE_SECRET`) and its serve configuration.

The StatefulSet's Pod registers as a device on the tailnet and obtains a TLS certificate using Tailscale's HTTPS feature. It then routes requests from the tailnet to the `defaultBackend` defined in the Ingress. The Service forwards each request to the correct Pod.

```mermaid
sequenceDiagram
  participant L as Admin laptop on tailnet
  participant P as ts-argocd-tailscale Pod
  participant S as argocd-server ClusterIP
  participant A as argocd-server Pod
  L->>P: HTTPS to argocd-argocd-tailscale.tail27527e.ts.net, WireGuard-encrypted
  Note over P: TLS terminated with the Tailscale-issued ts.net certificate
  P->>S: HTTP to argocd-server:80 from Pod IP in tailscale namespace
  S->>A: kube-proxy DNAT to Pod port
  A-->>L: response back through the proxy
```


Users who can reach the dashboards still need to sign in to view their contents. The only exception is Longhorn, which has no sign-in page. This is a known gap I plan to address with Authentik.