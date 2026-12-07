# Networking and Access

This cluster has to manage traffic from both internal and external sources. Internal sources can include things like services or me and are only ever reachable from within the cluster itself. External sources are usually external users from the public internet or bots. Both sources carry a risk of their own. Internal Services running images with software that you have not made carries a risk, and traffic from anybody on the internet carries tremendous risk. Measures have to be taken to ensure that everything can function normally, without exposing unnecessary information or access to a third-party. Such measures come in the form of networking configurations. I have already discussed some networking configurations at the lower level within the NixOS section, but here i will discuss the higher level configs.

First would be the Pods and Services themselves. Pods are assumed to be replaceable, and as such k8s gives them IPs which change when a Pod is destroyed and created again. This makes serving any kind of backend directly from a Pod managed by a Deployment resource difficult. The k8s solution for this is a Service Resource, which depending on its type will provide a stable hostname and virtual IP for other pods to use for communication. The Service can then effectively find out which Pods to talk to via their Selector, and CoreDNS can map its hostname to its virtual IP.  There are 4 Service types in Kubernetes: ClusterIP , NodePort, LoadBalancer (like NodePort, but also requests an external address for the Service; in k3s, ServiceLB provides it by opening the port on every node's LAN IP), and ExternalName. 

ClusterIP services are only reachable from within the cluster and open no ports in the host machine. Its the best choice for an application meant to be used only by your other services in the cluster. NodePort also opens a port in the host machine, making it reachable from outside the cluster. There is one more service which is a slight modification the ClusterIP, and those are headless services, which omit the virtual IP part entirely, and CoreDNS will map the hostname directly to the IPs of all the Ready Pods behind it. When used with a StatefulSet, each Pod also gets its own stable hostname (e.g. `vault-0.vault-internal`). They come in handy for apps that run as a cluster and need to talk to specific instances of themselves (like Vault in my case, whose Pods find each other by these names). LoadBalancer is not implemented by K8s itself. Cloud providers tend to implement them on their own. k3s instead ships **ServiceLB**, which runs a small Pod on every node that claims the Service's ports (here 80 and 443) on the node's LAN IP and forwards the traffic to the Pods.

Within my cluster, there are only ClusterIP and headless services, except for the Traefik service. This deliberately puts a gate in front of every request that wants to reach something within the cluster, forcing it to adhere to rules set by Traefik.

### Traefik and Ingress

k3s comes with Traefik by default, so its not something i manage on my own through ArgoCD. Traffic coming from outside this cluster follow the LoadBalancer Route, while pods inside the cluster skip this and use Traefik's ClusterIP. Processes running as non-root such as Traefik cant bind to ports below 1024, so the service maps the ports 80 and 443 to 8000 and 8443.

A walkthrough of a request reaching a `whoami` Pod after reaching Traefik would demonstrate the usual route a request goes through once it has reached the cluster.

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

1. **Arrival.** The request reaches the `websecure` entrypoint (8443). Traefik terminates TLS using the certificate cert-manager stored in the Secret `whoami-gentoo-lan-tls`.
2. **Routing.** The `Host` header `whoami.gentoo.lan` matches the `whoami` Ingress:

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

3. **Finding the Pod.** The Ingress names the `whoami` Service, but Traefik does not send traffic to the Service's virtual IP. It reads the Service's EndpointSlices, which list the IPs of the Ready Pods matched by the selector `app: whoami`, and picks one. It also translates the Service port (80) to the Pod's `targetPort` (8080).
4. **Crossing nodes.** If the Pod is on the same node as Traefik, the packet goes across the `cni0` bridge. If it is on the other node, Flannel's `host-gw` route sends it over the Wi-Fi to that node.
5. **NetworkPolicy.** The `apps` namespace denies all traffic by default. One policy lets in only Traefik Pods from `kube-system`, only on the Pod's port 8080 (the Service's port 80 never appears at this stage):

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

6. **Response.** `whoami` echoes the request back, and the response returns the same way. The HTTP response leaves through Traefik, which wraps it in TLS again.

Every app behind Traefik follows this pattern. It needs an Ingress for the hostname, a Service for the Pods, and a NetworkPolicy that admits Traefik on the Pod's port. Without that last piece, Traefik matches the route but the connection times out.