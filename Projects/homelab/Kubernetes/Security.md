# Security

Whenever something you and others value is exposed to third parties in any way, it carries a risk of that thing being compromised or stolen in some way. Responding to this risk and all the ways it may manifest can take different shapes. There are preventative measures, which will stop certain actions that could expose you to further risk. There are detective measures, which can alert you whenever an incident may have occurred. And there are corrective measures, which aim for fixing whatever got broken due to an incident. Within my cluster i have laid infrastructure in order to prevent and detect risks automatically, corrective measures on the other hand are more manual. All of these measures look to improve different layers of the cluster, such as what is allowed to be deployed and by who, what permissions and limits the things being deployed are allowed to have, what is allowed to talk to what, and a way to tell if something suspicious is going on.


AppProjects were discussed in the GitOps section, but they make a return here since they are responsible for controlling what is allowed to be deployed and where, and therefore fall under the preventative measures i have taken. We have already seen the AppProject called `frontends`, which deals with the actual apps that i expose to the internet. Here we will also look at the `infra` AppProject in the parts that matter:

`clusters/gentoo/apps/projects.yaml`
![[Pasted image 20261208222619.png]]

The above section creates an AppProject named `infra` in the `argocd` namespace.  `argocd.argoproj.io/sync-wave: "-100"` makes this resource sync by ArgoCD before any other resource. Every Application that deals with infrastructure is part of this AppProject, and all of them have a strict list of `sourceRepos` they may pull images from, which limits the possibility of something that has no been audited to some level from being pulled accidentally by a Helm Chart. `destinations` lists the namespaces `infra` apps are allowed to deploy to.

![[Pasted image 20261208223303.png]]

The above are two whitelists: `clusterResourceWhiteList` and `namespaceResourceWhiteList`. The former limits what kind of cluster resources (like a ClusterRole, a role that exists in the entire cluster as opposed to within a namespace) can exist in apps belonging to the `infra` AppProject. The latter limits what resources are allowed to exist in which namespaces. Much like `sourceRepos`, these also limit Applications in what they can do so a Helm Chart (or anyone really, its just easier to mess up with a prebuilt bundle of resources like a helm chart) cannot create resources they shouldn't.

Next there is admission control. Pods must have restrictions forced on them such that rouge processes in containers wont escape or run actions that may cause harm, but these restrictions may not always be set properly by Applications or Helm Charts due to human error. As a result a mechanism was put in place to enforce certain rules before a resource is ever created in order to intercept possible risk. The mechanism in my case is Kyverno. Every create or update request which changes the state of the cluster must go to the Kubernetes API.  Kubernetes lets external services to hook into this process as admission webhooks and Kyverno is one of them. 

With Kyverno i can write ClusterPolicy objects which depending on the setup can enforce and stop dangerous pods from ever being created. The rules can either:
- Validate an object, with a validation either rejecting the object entirely or just warning that it doesnt hold to the rule.
- Mutate an object, which changes its definition before its created
- Background scan them, rechecking for violations.