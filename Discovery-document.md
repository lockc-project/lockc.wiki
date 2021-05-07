This is the general discovery/research document describing the problem that this project (enclave) wants to address.

# Problem (cloud-native access control)

Currently, **container runtimes** don't have any RBAC systems. Especially docker and containerd, where if you have an access to their UNIX socket, you can do pretty much everything.

RBAC or access control in general are attempted on **cluster level**, in Kubernetes, in form of (now depretated) Pod Seucurity Policies or (yet to be designed) 3-tier policies - more about them later.

So the high-level, cluster-level API is secure, but the runtimes which actually interact with the node and with the kernel are **not secure** as much as we would like to.

The goal of enclave is to provide an access control security mechanism for securing **container workloads** on **container runtime** while meeting the following requirements:

* cloud native - which means that:
  * it's designed for containers (non-containerized applications are not the area of interest)
  * it can be managed through Kubernetes
* runtime-agnostic - it should not depend on the particular container runtime (containerd, cri-o, docker, podman)
* (at least partially) unprivileged - should allow to harden rootless containers without root privileges, users running rootless containers should be able to define their own rules for their containers/applications
* Linux distribution-agnostic - it should not depend on any specific Linux distribution, should be easy to install and use on any distribution

# Container attack vectors

## Access to the host rootfs

Without any LSM or additional security layer, it's possible to run a container having simple access to the host filesystem. It doesn't even have to be privileged.

```
❯ docker run --rm -v /:/rootfs -ti opensuse/tumbleweed:latest bash
cf12e176e521:/ # chroot /rootfs
sh-5.1# echo "pwned" > pwned
sh-5.1# cat pwned 
pwned
sh-5.1# ps aux
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.3  0.0 168976 13616 ?        Ss   15:23   0:01 /usr/lib/systemd/systemd --switched-root --system --deserialize 30
root         2  0.0  0.0      0     0 ?        S    15:23   0:00 [kthreadd]
root         3  0.0  0.0      0     0 ?        I<   15:23   0:00 [rcu_gp]
root         4  0.0  0.0      0     0 ?        I<   15:23   0:00 [rcu_par_gp]
root         6  0.0  0.0      0     0 ?        I<   15:23   0:00 [kworker/0:0H-events_highpri]
root         7  0.0  0.0      0     0 ?        I    15:23   0:00 [kworker/0:1-events]
root         8  0.0  0.0      0     0 ?        I    15:23   0:00 [kworker/u32:0-kcryptd/254:0]
[...]
```

Access to the whole rootfs is not the only threat. Mounting other directories like `/dev`, `/var` might lead to some kind of "container breakouts" as well.

## sysfs

Kernel filesystems (`/sys`, `/sys/fs`, `/proc/sys`) are usually not namespaced and they expose all the information to the container. Let's take an example of btrfs:

```
❯ ls /sys/fs/btrfs/
daa01c76-306f-4f1b-a0cc-a31e557be908  features
❯ cat /sys/fs/btrfs/daa01c76-306f-4f1b-a0cc-a31e557be908/devices/dm-0/dev
254:0
❯ podman run --rm -ti opensuse/tumbleweed:latest bash
c73ddac2c88d:/ # ls /sys/fs/btrfs/
daa01c76-306f-4f1b-a0cc-a31e557be908  features
c73ddac2c88d:/ # cat /sys/fs/btrfs/daa01c76-306f-4f1b-a0cc-a31e557be908/devices/dm-0/dev
254:0
```

There are most likely more cases like that, related to other kernel subsystems. Which proves that to achieve security, it's better to whilelist a set of directories which we're comfortable with mounting to containers, rather to rely only on namespaces.

## Summary

The most of potential (known here) attack vectors are due to the fact, that:

* not everything is namespaced
* container runtimes, Kubernetes (without Pod Security Policies) allow to mount literally everything from the host, for everyone

# Already existing audit control solutions

## AppArmor

### Overview

### Pros

* There is already Kubernetes integration (in alpha state) - it allows to load policies by `container.apparmor.security.beta.kubernetes.io/<container_name>` annotation, there is also a PoC of loading policies to nodes
* Trusted by Ubuntu and (open)SUSE users

### Cons

* Policies defined through a flat configuration file, by root
* No unprivileged policies

## SELinux

### Overview

### Pros

* Audit and MAC
* Restricts mounting from the filesystem (which helps with the most of mentioned attack vectors)
* Kubernetes can [set SELinux labels to containers](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/#assign-selinux-labels-to-a-container)
* Trusted by Red Hat and Fedora users

### Cons

* Policies are enabled, disabled, managed by root, no unprivileged policies
* Considered to be difficult to use

## KRSI (Kernel runtime security instrumentation)

### Overview

KRSI's goal is to provide a unified API to flexibly configure auditing and (mitigation based on the audited data). It allows to write BPF programs attached to LSM hooks. The full list of LSM hooks can be looked up [in the kernel headers](https://github.com/torvalds/linux/blob/master/include/linux/lsm_hooks.h).

### Pros

* Focused on audit and MAC, on system-wide event analysis

### Cons

* LSM hooks are not a stable API/API. Although KRSI might put some pressure on LSM developers to keep them stable, there is no promise. LSM hooks also might depend on kernel version.
* No unprivileged policies.

## Landlock

### Overview

Landlock is an unprivileged access control system which allows to restrict ambient rights by an user to a process and all its children. It defines its own sets of rules, its own abstraction which is defined by the Linux kernel and can be leveraged by the userspace through a library (currently in C and Rust) or through a process wrapper (a tool in C or Rust which sets Landlock rules and then executes the desired process as its child).

It's supposed to provide a stable API for unprivileged users to harden their applications. It's a simple DAC system.

### Misconceptions / outdated information

There are few presentations about Landlock which predate [the last version (v34) of the initial Landlock patchset which got into linux-next](https://lore.kernel.org/lkml/20210422154123.13086-1-mic@digikod.net/).

The following points are outdated:

* Landlock **does not** use BPF in any way. That was the initial plan, but it's not a case in the final implementation. The last patchset version which tried to use eBPF is [v13](https://lore.kernel.org/lkml/20191104172146.30797-1-mic@digikod.net/), the first patchset dropping its usage is [v14](https://lore.kernel.org/lkml/20200224160215.4136-1-mic@digikod.net/). Reasons behind that decision are:
  * Landlock is unpriviliged, so it would require the feature of unprivileged eBPF, which didn't end up being an approved idea
  * lack of agreement between Landlock and KRSI, they ended up as separate subprojects
    * KRSI allows to write eBPF programs attached to LSM hooks, it's an exposure of LSM hooks, while Landlock provides its own abstraction and might i.e. leverage multiple LSM hooks per Landlock hook

### Pros

* fully unprivileged, regular users can define sandboxes for processes they want to run
* has a library (experimental) which allows to write programs which sandbox themselves - https://github.com/landlock-lsm/rust-landlock
* contrary to the other LSMs, does not leak more information than the loader process can legitimately have access to (metadata inference is minimized)

### Cons

* limited set of features
  * nowadays it supports only filesystem sandboxing
* it's only DAC, it's focused only on defining the sandbox by the user running the process
  * it doesn't allow to restrict that user's decisions
  * it doesn't handle MAC or audit
  * it doesn't handle system-wide policies (unless systemd adpots it somehow)

### What would have to be improved (to be useful for enclave)

* covering more LSM hooks and use cases

# Which of technology above to use

In my opinion we should try to leverage the two new LSM-related technologies - KRSI and Landlock. They seem to be kinda competitive, but in fact they cover different use cases.

KRSI seems like a good solution for audit and MAC - global set of rules which ensure that users running applications on the given node are not doing anything malicious, general analysis what's happening in the system. Mostly against the cases which **user running a container didn't think about**.

Landlock is good for unprivileged DAC - defining some basic rules before running container and optionally letting users to define per-application rules. Mostly against the cases which **user running a container is well aware of**.

# Questions (about how we want to do LSM/security)

* Do and how much we care about MAC, audit and **detecting** new potential threats in comparison to simple DAC (our assumptions what's secure)?
* Are there any particular SELinux features I missed and are needed?

# Kubernetes and audit/security

Currently, Kubernetes provides [Pod Security Policies](https://kubernetes.io/docs/concepts/policy/pod-security-policy/) which are being deprecated due to being too complex and inconsistent.

There is [a proposal of 3-tier policies](https://github.com/kubernetes/enhancements/pull/2582) with [a design document](https://docs.google.com/document/d/1dpfDF3Dk4HhbQe74AyCpzUYMjp4ZhiEgGXSMpVWLlqQ), which for today could be summarized with the following points:

* there will be 3 types of control:
  * enforce
    * `pod-security.kubernetes.io/enforce: <policy level>`
    * `pod-security.kubernetes.io/enforce-version: <policy version>`
  * audit
    * `pod-security.kubernetes.io/audit: <policy level>`
    * `pod-security.kubernetes.io/audit-version: <policy version>`
  * warn
    * `pod-security.kubernetes.io/warn: <policy level>`
    * `pod-security.kubernetes.io/warn-version: <policy version>`
* there will be 3 policy levels:
  * `privileged`
  * `baseline`
  * `restricted`

The idea would be to stick to exactly those levels (and to whatever Kubernetes community decides to go with).

# Design of enclave

Enclave is supposed to be a set of tools for hardening containers.

They would be split mostly in those two categories:

* unprivileged DAC
* privileged audit and MAC

## OCI hook

OCI hooks allow to run programs which run before running the container (`prestart`) and after it stopped (`poststop`).

That mechanism could be used to create the *enclave-oci-hook* program which uses Landlock to apply rules for the containerized processes:

* basic pre-defined rules
* rules defined by the user

That would leverage only unprivileged DAC.

### Cons

* OCI hooks don't work with containerd.

## runc wrapper

Due to containerd limitation of not supporting OCI hooks, the way of providing Landlock-based DAC would be providing a runc wrapper.

## Audit & MAC daemon

To leverage powers of KRSI focused on the system-wide audit and MAC, we could create the *enclave-agent* daemon. That daemon could expose an API for system operators wanting to define node-wide (or even Kubernetes cluster-wide) policies.

# TODO

* Figure out what LSM hooks we are interested in, what LSM hooks are triggered by events related to containers, namespaces, cgroups
* Figure out how to map pods to namespaces or any kind of context which BPF programs receive

* Be able to push and pull policies in a “cloud native” way. distribute policies as OCI artifacts and some component is pulling it and loading it from host.
* SELinux and app armor - there are operators to policies on the host.
* Does that mean a CRD for policies?
  * idk. whats the most secure separation? how much trust do we put in k8s?
  * really like the approach of kubewarden.
  * maybe the policy itself IS NOT in k8s, but “what policy to use” is in k8s and k8s fully manages distribution of policy.
* what we see today for policies is simple:
  * restricted
  * unrestricted
  * trusted
* so these broad buckets met a lot of use cases.
* new system/effort being put into 1.22 to replace PSPs. maybe we start there or somehow leverage that? maybe take what the new psp framework policy and do a runtime enforcement of it. is that a decent baseline for the definition of our policy? TODO: michal to get more familiar with this effort. MIGHT BE a terrible idea
* on question is how KRSI (or whatever)  can do different policy enforcement for different pods .
* The whole model needs to be that we assign policies to pods. maybe the LSM hook has enough “context” info to do this?