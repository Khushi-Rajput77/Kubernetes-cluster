# Kubernetes, KubeVirt and Mayastor Project Evidence

## Completed Hot-plug Features

All four hot-plug features have been tested and verified.

### 1. CPU Hot-plug
CPU resources were hot-plugged on the KubeVirt VM.

### 2. Memory Hot-plug
Guest memory was hot-plugged on the KubeVirt VM.

### 3. Storage Hot-plug
The hot-plugged volume `hb-vol` was successfully attached to `vm-rwx`.

Verified status:
- Phase: Ready
- Target: sda

### 4. Network Interface Hot-plug
Multus thick plugin and Multus Dynamic Networks Controller were installed.

A secondary NetworkAttachmentDefinition named `vm-secondary-net`
was created and attached to the running VM.

Verified secondary interface:
- Name: secondary
- IP: 10.250.0.10

## Other Project Components

- Three-node Kubernetes cluster
- KubeVirt virtual machine
- OpenEBS Mayastor storage
- Mayastor DiskPools and replicated volumes
- Storage classes and persistent volumes
- VM live migration testing

## Evidence

The accompanying files contain Kubernetes resource configurations,
VM/VMI status, network configuration, storage status, and cluster events.

Note: Current resource snapshots document the cluster state at
collection time. Historical test results are based on the completed
and verified project tests.
