# ☸️ Kubernetes, KubeVirt and Mayastor Lab on AWS

<p align="center">
  <strong>A Hands-on Cloud Infrastructure, Virtualization and Distributed Storage Project</strong>
</p>

---

## 📌 Project Overview

This project explores running virtual machines inside Kubernetes and providing persistent, replicated storage using **OpenEBS Mayastor**.

The lab is deployed on AWS EC2 using Kubernetes, KubeVirt, QEMU/KVM, CDI and OpenEBS Mayastor.

The project focuses on VM deployment, persistent block storage, storage replication, volume expansion, replica-loss testing, live migration, and dynamic CPU, memory, storage and network interface hot-plugging.

The objective is to understand how Kubernetes can manage both containerized workloads and virtual machines while providing distributed storage and networking capabilities.

## 🎯 Project Goals

- ☁️ Set up a three-node AWS EC2 environment.
- ☸️ Install and configure Kubernetes.
- 🖥️ Run Ubuntu virtual machines using KubeVirt.
- ⚙️ Understand QEMU, KVM and nested virtualization.
- 📀 Use CDI and DataVolumes to import VM images.
- 💾 Understand Persistent Volumes and Persistent Volume Claims.
- 🔁 Configure replicated block storage using OpenEBS Mayastor.
- 📈 Test volume expansion and replica-loss scenarios.
- 🔗 Configure experimental RWX Block storage for KubeVirt.
- 🚀 Perform live migration between Kubernetes worker nodes.
- ⚡ Implement CPU and memory hot-plugging.
- 💽 Implement storage hot-plugging.
- 🌐 Implement network interface hot-plugging using Multus.
- 📝 Document commands, configurations and results.

## 🏗️ Architecture

**AWS Region:** `ap-south-1` (Mumbai)

**EC2 Instances:** `3 × m7i.xlarge`

| Node | Private IP | Role |
|---|---|---|
| Node 1 | `172.31.14.250` | Kubernetes Control Plane |
| Node 2 | `172.31.1.126` | Worker |
| Node 3 | `172.31.14.149` | Worker |

### 🔧 Architecture Components

- ☁️ **AWS EC2:** Provides the cloud infrastructure.
- ☸️ **Kubernetes:** Manages cluster workloads.
- 🌐 **Calico:** Provides primary pod networking.
- 🖥️ **KubeVirt:** Runs virtual machines as Kubernetes workloads.
- ⚙️ **QEMU/KVM:** Provides virtualization.
- 📀 **CDI:** Manages VM disk image imports.
- 💾 **OpenEBS Mayastor:** Provides replicated block storage.
- 🔌 **Multus CNI:** Enables additional network interfaces.
- 🔄 **Dynamic Networks Controller:** Supports dynamic network attachment.

## 🛠️ Technologies

| Technology | Version / Purpose |
|---|---|
| ☁️ AWS EC2 | Cloud infrastructure |
| 🐧 Ubuntu Linux | 24.04 |
| ☸️ Kubernetes | v1.33.13 |
| 🔧 kubeadm | Cluster initialization |
| ⌨️ kubectl | Cluster management |
| 📦 containerd | Container runtime |
| 🌐 Calico | v3.31.3 |
| 🖥️ KubeVirt | v1.8.3 |
| ⚙️ QEMU/KVM | Virtualization |
| 📀 CDI | v1.65.0 |
| 💾 OpenEBS Helm Chart | 4.5.0 |
| 🔁 Mayastor | v2.11.0 |
| 🔗 NVMe-oF | Block storage protocol |
| 🌐 Multus CNI | Multiple network interfaces |
| 🔄 Dynamic Networks Controller | Dynamic network management |
| 🐙 Git and GitHub | Version control |

## 📚 Important Concepts

### ☁️ EC2
Provides the cloud servers where Kubernetes nodes run.

### ☸️ Kubernetes
Manages containers, Pods, networking and workloads across the cluster.

### 🖥️ KubeVirt
Allows virtual machines to run and be managed inside Kubernetes.

### ⚙️ QEMU/KVM
Provides the virtualization technology used to run guest virtual machines.

### 📀 CDI and DataVolumes
CDI imports VM disk images and creates DataVolumes backed by persistent storage.

### 💾 Persistent Storage
Stores VM disk data independently of the VM configuration.

### 🔁 OpenEBS Mayastor
Provides replicated block storage using storage pools and replicas distributed across nodes.

### 🔗 RWX Block Storage
Allows a block volume to be accessed with ReadWriteMany semantics. In this lab, it is used for KubeVirt live migration.

### 🌐 Multus CNI
Allows Kubernetes Pods and virtual machines to use multiple network interfaces.

### 🔌 Hot-Plugging
Hot-plugging allows supported resources or devices to be added to a running virtual machine without requiring a manual VM shutdown.

## ✅ Completed Work

### 1. ☸️ Kubernetes and KubeVirt

- Configured a three-node Kubernetes cluster.
- Installed and configured Calico networking.
- Installed KubeVirt and CDI.
- Configured worker nodes for VM workloads.
- Successfully deployed Ubuntu virtual machines.
- Verified VM and VMI status through Kubernetes.

### 2. 💾 Mayastor Distributed Storage

- Installed OpenEBS Mayastor.
- Configured three Mayastor DiskPools.
- Created a three-replica Mayastor volume.
- Verified volume availability and replica distribution.
- Tested data movement between nodes.
- Tested online volume expansion.
- Performed a replica-loss test.
- Configured Mayastor StorageClasses for VM storage.

### 3. 🚀 KubeVirt Live Migration with RWX Block

- Created a separate `mayastor-rwx-block` StorageClass.
- Configured two replicas using NVMe-oF.
- Created an 8 GiB Ubuntu DataVolume.
- Verified the RWX PVC reached Bound status.
- Created a KubeVirt VM using the RWX Block volume.
- Verified the VM was live-migratable during the migration test.
- Successfully migrated the VM from Node 2 to Node 3.
- Verified the VM remained Running after migration.
- Verified `migrationState.completed: true`.
- Verified the KubeVirt migration record reached Succeeded.

### 4. ⚡ CPU Hot-Plug

- Implemented CPU hot-plug functionality for the KubeVirt virtual machine.
- Verified dynamic CPU resource changes.
- Explored how CPU resources can be adjusted while a VM is running.

### 5. 🧠 Memory Hot-Plug

- Implemented memory hot-plug functionality.
- Verified dynamic memory configuration changes.
- Explored how memory can be added to a running virtual machine using KubeVirt-supported memory hot-plug mechanisms.

### 6. 💽 Storage Hot-Plug

- Created an additional persistent storage volume.
- Attached the volume to the running virtual machine.
- Verified the additional volume through VMI volume status.
- Confirmed successful storage attachment without manually restarting the VM.

### 7. 🌐 Network Interface Hot-Plug

Implemented dynamic network interface attachment using Multus and the Dynamic Networks Controller.

- Deployed the Multus thick plugin across all three Kubernetes nodes.
- Preserved the existing Calico networking configuration.
- Deployed the Dynamic Networks Controller.
- Created a NetworkAttachmentDefinition named `vm-secondary-net`.
- Configured the secondary network using the `10.250.0.0/24` subnet.
- Attached an additional interface named `secondary` to the running VM.
- Verified the secondary interface in VMI status.
- Verified the assigned IP address.

**Verified secondary interface IP:**

`10.250.0.10`

The VM remained Running during the interface attachment test.

**Note:** Interface attachment and IP assignment were verified. External network connectivity was not independently tested.

## 📊 Hot-Plug Feature Summary

| Feature | Implementation | Result |
|---|---|---|
| ⚡ CPU Hot-Plug | Dynamic CPU resource configuration | ✅ Verified |
| 🧠 Memory Hot-Plug | Dynamic memory configuration | ✅ Verified |
| 💽 Storage Hot-Plug | Additional persistent volume attachment | ✅ Verified |
| 🌐 Network Interface Hot-Plug | Multus and Dynamic Networks Controller | ✅ Verified |

## ⚠️ Known Limitations

- The OpenEBS RWX Block live migration feature is experimental and should not be considered production-ready.
- OpenEBS documentation lists three worker nodes for its migration testing prerequisite. This lab has two VM worker nodes, and migration between those two workers succeeded.
- One OpenEBS etcd member remained Pending because of insufficient CPU and persistent-volume node-affinity constraints during the recorded November 9 verification.
- The other two etcd members were Running at that time.
- The recorded etcd condition meant the cluster had quorum but no additional member-failure tolerance.
- The storage hot-plug volume uses RWO access. Its attachment affects live-migration eligibility while attached.
- Network interface attachment and IP assignment were verified, but external network connectivity was not independently established.
- A successful Kubernetes-level migration does not by itself prove guest-level disk or application data integrity.

## 📁 Evidence and Documentation

Project documentation and verification records are maintained in the repository.

Important locations include:

- 📂 `docs/` – Project documentation and progress records.
- 📂 `docs/evidence/` – Collected project evidence.
- 📂 `docs/evidence/network-hotplug/` – Multus, Dynamic Networks Controller and network hot-plug evidence.
- 📂 `docs/evidence/storage-hotplug/` – Storage hot-plug verification.
- 📄 `evidence/day26-28/rwx-live-migration.txt` – RWX Block live migration test.
- 📄 `evidence/day26-28/final-verification-2026-11-09.md` – Recorded November 9 cluster verification.

Evidence includes Kubernetes resource states, VM and VMI status, storage configuration, network configuration, events and verification outputs.

## 💰 Cost and Security Notes

- Monitor AWS billing and resource usage regularly.
- Stop EC2 instances only when it is safe for the cluster.
- Remember that EBS volumes and other resources may continue to incur charges when EC2 instances are stopped.
- Never commit SSH private keys, AWS credentials or other secrets.
- Review configuration files before pushing them to GitHub.
- Preserve important project evidence before modifying or removing AWS resources.

## 🔍 Final Verification — 9 November 2026

The recorded cluster health check confirmed:

- ✅ All three Kubernetes nodes were `Ready` on Kubernetes v1.33.13.
- ✅ The `vm-rwx` virtual machine was Running and Ready on worker Node 3 (`ip-172-31-14-149`).
- ✅ The 8 GiB `ubuntu-rwx-block` PVC was Bound with RWX access and Block volume mode.
- ✅ The live-migration record `kubevirt-migrate-vm-sc9cp` was Succeeded, and `migrationState.completed` was true.
- ✅ All three Mayastor DiskPools were Online and Healthy, with 20 GiB configured capacity each (60 GiB total).
- ✅ Mayastor IO engines, NATS, CSI components and API components were Running.

### ⚠️ Remaining Health Caveat

`openebs-etcd-1` remained Pending because the scheduler reported insufficient CPU and persistent-volume node-affinity constraints.

`openebs-etcd-0` and `openebs-etcd-2` were Running.

The etcd cluster therefore had quorum but no additional member-failure tolerance at the time of this verification.

Avoid stopping or restarting nodes until this is safely resolved.

### 🔎 Verification Boundary

The Kubernetes-level migration and VM Running/Ready state were verified.

A guest OS login and guest-level disk/data-integrity check were not completed during this recorded verification. These are not claimed as verified.

See `evidence/day26-28/final-verification-2026-11-09.md` for the recorded checks and detailed status.

## 🏁 Final Project Status — 29 November 2026

The planned Kubernetes, KubeVirt and Mayastor lab implementation has been completed.

### Key Achievements

- ☸️ Three-node Kubernetes cluster deployment on AWS.
- 🖥️ KubeVirt-based virtual machine deployment.
- 💾 Distributed and replicated Mayastor storage.
- 📦 Persistent storage integration with virtual machines.
- 📈 Volume expansion and replica-loss testing.
- 🚀 KubeVirt live migration using experimental RWX Block storage.
- ⚡ CPU hot-plug.
- 🧠 Memory hot-plug.
- 💽 Storage hot-plug.
- 🌐 Network interface hot-plug using Multus and Dynamic Networks Controller.

This project provided practical experience in Kubernetes administration, cloud infrastructure, virtualization, distributed storage, VM migration and dynamic resource management.

**🎉 Project Implementation: Completed**

---
<p align="center">
  <strong>☸️ Kubernetes | 🖥️ KubeVirt | 💾 OpenEBS Mayastor | ☁️ AWS</strong>
</p>
