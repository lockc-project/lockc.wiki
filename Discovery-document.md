This is the general discovery/research document describing the problem that this project (enclave) wants to address.

# Problem (cloud-native access control)

The goal of enclave is to provide an access control security mechanism for securing container workloads while meeting the following requirements:

* cloud native - which means that:
  * it's designed for containers (non-containerized applications are not the area of interest)
  * it can be managed through Kubernetes
* runtime-agnostic - it should not depend on the particular container runtime (containerd, cri-o, docker, podman)
* unprivileged - should allow to harden rootless containers without root privileges, users running rootless containers should be able to secure them themselves
* Linux distribution-agnostic - it should not depend on any specific Linux distribution, should be easy to install and use on any distribution
* can be modified on demand, possibly from the point of view of Kubernetes operator through Kubernetes API

# Container attack vectors

## Access to the host rootfs

## Devices

## Kernel filesystems

## Kernel modules

## Root access

# Already existing audit control solutions

## AppArmor

### Overview

### Pros

### Cons

* Policies defined through a flat configuration file, by root

## SELinux

### Overview

### Pros

* Addresses many attack vectors
  * Access to the host rootfs

### Cons

* Policies are enabled, disabled, managed by root

## Landlock

### Overview

### Misconceptions / outdated information

There are few presentations about Landlock which predate [the last version (v34) of the initial Landlock patchset which got into linux-next](https://lore.kernel.org/lkml/20210422154123.13086-1-mic@digikod.net/).

The following points are outdated:

* Lanclock **does not** use BPF in any way. That was the initial plan, but it's not a case in the final implementation.

### Pros

* fully unprivileged, regular users can define sandboxes for processes they want to run

### Cons

* limited set of features

# Which of technology above to use

# Design of enclave

## OCI hook
