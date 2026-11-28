# KubeVirt Storage Hot-plug Evidence

VM: vm-rwx
Hot-plugged volume: hb-vol

Result:
The hot-plugged volume was successfully attached to the running VM.

Observed status:
Phase: Ready
Target: sda

Kubernetes reported:
Successfully attach hotplugged volume hb-vol to VM.

Note:
The volume uses ReadWriteOnce (RWO), so live migration is
not supported while this volume is attached.
