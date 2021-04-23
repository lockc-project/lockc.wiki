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

## SELinux

## Landlock

### Misconceptions / outdated information

# Which of technology above to use

# Design of enclave

## OCI hook
