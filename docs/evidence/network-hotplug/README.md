# KubeVirt Network Interface Hot-plug Evidence

## Objective
Demonstrate live network-interface hot-plug on a running KubeVirt VM.

## Components
- Kubernetes
- KubeVirt
- Multus CNI (thick plugin)
- Multus Dynamic Networks Controller
- NetworkAttachmentDefinition

## Secondary Network
- Network name: vm-secondary-net
- Subnet: 10.250.0.0/24

## Hot-plug Result
The secondary interface was successfully added to the running VM `vm-rwx`.

Observed interfaces:
- default: 192.168.57.172
- secondary: 10.250.0.10

Kubernetes recorded the AddedInterface event.

## Result
SUCCESS: Secondary interface is present in VMI status.

The evidence files and timestamped archive are stored in this directory.
