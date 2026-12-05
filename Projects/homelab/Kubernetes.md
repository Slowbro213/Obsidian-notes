>[Kubernetes, also known as K8s, is an open source system for automating deployment, scaling, and management of containerized applications.](https://kubernetes.io/#:~:text=Kubernetes%2C%20also%20known%20as%20K8s%2C%20is%20an%20open%20source%20system%20for%20automating%20deployment%2C%20scaling%2C%20and%20management%20of%20containerized%20applications)

Kubernetes manages all of my app-level workloads, everything that actually makes this setup useful to begin with. Although running a k8s cluster for my simple web apps is surely overkill, since just exposing them as systemd services within NixOS itself would more than suffice, this has been and continues to be an amazing learning opportunity on how production systems with real scale are built, monitored and operated.

The part of Kubernetes that I have come to love the most so far is its self-healing capabilities. With my project being a homelab cluster that I frequently experiment with and run on relatively old hardware, I'm constantly at risk of something somewhere failing, usually resulting in some kind of node connectivity issue or a whole node going down. Normally, in traditional setups, this would mean that whatever was running there would go down with the node itself (or would require some complicated setup to ensure self-healing). But Kubernetes handles all of that itself through its ReplicaSet Controller, and it's made uptime for my apps a lot easier to ensure.

Kubernetes itself comes with a lot of Resources, as they are called, things managed by Controllers, which serve different purposes, like a Pod, for example, which holds the smallest runnable instance of your app, or a Deployment Resource, which specifies how to handle a ReplicaSet, which in turn specifies how to handle and manage Pods. The state of your cluster (not accounting for the nodes themselves and the control plane here) is largely controlled by your Resources, which in turn are controlled manually by you. You may edit the state of your cluster by running commands through `kubectl`, or by writing configs by hand in `.yaml` files and then applying them manually. I've come to find out that this approach has several problems, such as:

- It's prone to errors like anything else, and undoing something you did can be complex.
- Gradually you may forget what your cluster is actually like and what's running in there. Although tools like `kubectl` can tell you about your cluster, having to run it every time you don't remember something and decoding its contents can be cumbersome.
- If you wish to show it to a teammate, or in my case, someone reading about my projects, the above-stated reasons can make that a futile endeavor.

You may have noticed that many of these problems arise when trying to manage servers too, problems that NixOS fixes for us. And as it turns out, the solution is almost identical. We can fix these issues through a declarative approach, where, similarly to Nix and NixOS, we declare the state of our cluster within a Git-managed repository, and use a tool in order to reconcile the actual state with the desired state. Many tools exist for this, but as the Project Layout section has already stated, I've chosen to use [Argo CD](https://argo-cd.readthedocs.io/en/stable/) (it has a GUI!).

Everything I have running on Kubernetes is managed by Argo CD, from apps exposed to the internet to monitoring tools and databases. This section will be more about what I am using Kubernetes and Argo CD for, rather than how they themselves work (unlike the NixOS section), so expect higher-level explanations.

## Chapters

1. [[Projects/homelab/Kubernetes/GitOps|GitOps]]

---

← Previous: [[Projects/homelab/NixOS/Hosts|Hosts]] | Next: [[Projects/homelab/Kubernetes/GitOps|GitOps]] →
