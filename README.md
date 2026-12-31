# List of awesome VMware alternatives 

> A list of virtualization software and solutions as a starting point for replacing VMware products.

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![GitHub License](https://img.shields.io/github/license/alexgoesgit/awesome-vmware)](https://github.com/alexgoesgit/awesome-vmware/blob/main/LICENSE)
[![GitHub last commit](https://img.shields.io/github/last-commit/alexgoesgit/awesome-vmware)](https://github.com/alexgoesgit/awesome-vmware/commits/main)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat-square&logo=github)](https://github.com/alexgoesgit/awesome-vmware/issues)
[![Stars](https://img.shields.io/github/stars/alexgoesgit/awesome-vmware?style=flat-square&logo=github)](https://github.com/alexgoesgit/awesome-vmware)

The solutions listed here offer similar functions to VMware virtualization products. Whether they are really suitable as an alternative depends heavily on individual requirements.

# Contents

* [Workstation](#workstation)
  * [VMware on Desktops](#vmware-on-desktops)
  * [Desktop Alternatives](#desktop-alternatives)
  * [CLI-based](#cli-based)
* [Server](#server)
  * [VMware](#vmware-for-servers)
  * [KVM-based Hypervisors](#kvm-based)
  * [Xen Hypervisors](#xen-hypervisors)
  * [Other Hypervisors](#other-hypervisors)
* [Orchestration and Cloud Management solutions](#orchestration-and-cloud-management-solutions)
  * [VMware vCenter](#vmware-vcenter)
  * [Cloud Management Alternatives](#cloud-management-alternatives)
* [Migration](#migration)
* [VDI](#vdi) 
* [Cloud](#cloud)
  * [Managed VMware by Cloud Providers](#managed-vmware-by-cloud-providers)
* [On-premises private cloud](#on-premises-private-cloud) 
* [Contributing](#contributing)
* [License](#license)
  
# Workstation

## VMware on Desktops

- [VMware Workstation Pro](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) - Build and run Windows, Linux and BSD virtual machines on a Windows or Linux desktop. [[docs](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/workstation-pro/26H1.html)]
- [VMware Fusion Pro](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) - Run Windows, Linux, containers, Kubernetes and more in virtual machines (VMs) on MacOS. [[docs](https://techdocs.broadcom.com/us/en/vmware-cis/desktop-hypervisors/fusion-pro/26H1.html)]


## Desktop Alternatives

- [BoxCraft](https://github.com/storytold/boxcraft) - A Rust virtual machine manager with a Craft interface, guided OS setup and native virtualization.
- [Flint](https://github.com/ccheshirecat/flint) - A modern, self-contained KVM management tool built for developers, sysadmins, and home labs who want zero bloat and maximum efficiency.
- [GNOME Boxes](https://github.com/ubuntu/gnome-boxes) - Application of the GNOME Desktop Environment, used to access virtual systems. Boxes uses the QEMU, KVM, and libvirt virtualization technologies.
- [Parallels Desktop for Mac (Standard/Pro/Business Edition)](https://www.parallels.com/products/desktop/) - Run Windows, Linux, or macOS in virtual machines on a Mac.
- [Microsoft Hyper-V](https://learn.microsoft.com/en-us/virtualization/hyper-v-on-windows/about/) - Lets you run multiple operating systems as virtual machines on Windows 10/11.
- [Oracle VM VirtualBox (Enterprise)](https://www.oracle.com/virtualization/virtualbox/) - Popular open source, cross-platform, virtualization software.
- [OSMates](https://osmates.com/) - Run Windows, Linux and macOS virtual machines on your Mac. Let an AI agent drive them.
- [OrbStack](https://orbstack.dev/) - Fast Docker and Linux VM host for macOS, aimed at developers on Apple Silicon.
- [UTM](https://mac.getutm.app/) - UTM is a full featured system emulator and virtual machine host for iOS and macOS. [[docs](https://docs.getutm.app/)]
- [UVM](https://utmvm.com/) - A paid Mac virtual machine app based on UTM, with guided Windows 11 ARM64 installation on Apple Silicon. [[guide](https://utmvm.com/blog/install-windows-11-on-mac-uvm/)]
- [virt-manager](https://virt-manager.org/) - Desktop GUI for managing KVM and QEMU virtual machines through libvirt.
- [Virtualbox](https://www.virtualbox.org/) - General-purpose full virtualizer for x86 hardware, targeted at server, desktop and embedded use.
- [Virtualbox with KVM Backend](https://github.com/cyberus-technology/virtualbox-kvm) - KVM Backend for VirtualBox (has to be build from source).
- [VirtualProg](https://makeprog.com/main/Products/VirtualProg/VirtualProg.aspx) - VirtualProg is a modern and easy-to-use virtual machine manager built exclusively for macOS using Apple’s Virtualization Framework.
- [VirtualBuddy](https://github.com/insidegui/VirtualBuddy) - Virtualize macOS 12 and later on Apple Silicon, VirtualBuddy is a virtual machine GUI for macOS M1, M2, M3, M4.
- [VMPal](https://vmpal.com/) - Fast macOS, Windows and Linux Virtual Machines for Apple Silicon.
- [VMTek](https://www.getvmtek.com/) - Mac virtualization platform. Run multiple instances and versions of macOS, Linux and other operating systems side-by-side on a Mac.

## CLI-based

- [libvirt](https://libvirt.org/) - Toolkit and API for managing KVM, QEMU, Xen and other hypervisors.
- [Lima: Linux Machines](https://lima-vm.io/) - Lima launches Linux virtual machines with automatic file sharing and port forwarding (similar to WSL2).
- [Multipass](https://canonical.com/multipass) - Multipass is a tool to generate cloud-style Ubuntu VMs quickly on Linux, macOS and Windows.
- [QEMU](https://www.qemu.org/) - Generic machine emulator and virtualizer. KVM, Proxmox VE, and many other platforms are built on it.
- [Quickemu](https://github.com/quickemu-project/quickemu) - Quickly create and run optimised Windows, macOS and Linux virtual machines.
- [Tart](https://tart.run/) - A virtualization toolset to build, run and manage macOS and Linux virtual machines (VMs) on Apple Silicon.
   
# Server

## VMware for Servers

- [VMware vSphere](https://docs.vmware.com/en/VMware-vSphere/index.html) - VMwares virtualization platform.
  - [VMware Cloud Foundation](https://www.vmware.com/products/cloud-foundation.html) - vSphere Enterprise Plus, vSAN Enterprise, NSX Ent Plus (Network only), Aria Suite Term Enterprise, Aria Ops for Networks ENT, HCX Enterprise, SDDC Manager, Tanzu Kubernetes Grid and vCenter Server Standard.
  - [VMware vSphere Foundation](https://www.vmware.com/products/vsphere-foundation.html) - vSphere Enterprise Plus, vCenter Standard, Tanzu Kubernetes Grid and Aria Suite Standard. 
  - [VMware vSphere Essentials Plus](https://www.vmware.com) - Server virtualization solution for data center consolidation and enhanced application availability (vSphere Hypervisor (ESXi) and vCenter Standard). [LEGACY]
  - [VMware vSphere Standard](https://www.vmware.com/products/cloud-infrastructure/vsphere) - All-in-one solution for small businesses (vSphere Essentials Plus and vCenter Essentials). [LEGACY] 
  - [VMware vSphere Enterprise Plus](https://www.vmware.com/products/cloud-infrastructure/vsphere) - ESX Enterprise Plus with vCenter Standard (basically without VSAN, Kubernetes and VCF Operations). [LEGACY]
  - [VMware vSphere Express](https://www.vmware.com/products/cloud-infrastructure/vsphere) - Essential Virtualization for customers with 128 cores across all environments.

## KVM-based

- [Arcfra Virtualization Engine](https://www.arcfra.com/virtualization-engine/) - KVM-based virtualization for production environments, equipped with complete compute virtualization and VM life cycle management functionalities.
- [Cyberus Hypervisor](https://cyberus-technology.de/en/products/hypervisor) - Open-Source Hypervisor based on _Linux/KVM_ and _Cloud Hypervisor_, suitable for cloud and edge appliances. All developments are upstreamed.
- [euroNAS Enterprise Virtualization OS (eEVOS)](https://www.euronas.com/eevos/) - Enterprise level OS for Server virtualization. Creation, backup and management of the virtual machines have never been more easy.
- [Harvester](https://harvesterhci.io/) - Hyperconverged infrastructure (HCI) solution built for bare metal servers usingopen-source technologies including Linux, KVM, Kubernetes, KubeVirt, and Longhorn. [[docs](https://docs.harvesterhci.io/)]
- [HPE VME hypervisor](https://www.hpe.com/emea_europe/en/hpe-vm-essentials.html) - KVM-based Hypervisor from HPE.
- [Incus](https://linuxcontainers.org/incus/introduction/) - Incus is a container and virtual-machine manager. Based on LXC for containers and QEMU for virtual machines. [[docs](https://linuxcontainers.org/incus/docs/main/)]
- [Kubermatic Virtualization](https://www.kubermatic.com/products/kubermatic-virtualization/) - Provides a unified platform that enables organizations to seamlessly orchestrate and manage both traditional virtual machines (VMs) and modern containerized applications. [[docs](https://docs.kubermatic.com/kubermatic-virtualization/main/)]
- [Oracle Linux Virtualization Manager](https://www.oracle.com/uk/virtualization/#oracle-linux-kvm) - Open source KVM environment and oVirt-based management with support from Oracle. [[docs](https://docs.oracle.com/en/virtualization/oracle-linux-virtualization-manager/)]
- [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment/overview) - Open-source virtualisation management platform that handles virtualisation, SDN and storage. Both the enterprise version with round-the-clock support and the fully functional free version are available. It integrates the KVM hypervisor and Linux Containers (LXC).
 [[docs](https://pve.proxmox.com/pve-docs/), [forum](https://forum.proxmox.com/), [Release & support timeline](https://endoflife.date/proxmox-ve)]
- [Nutanix AHV](https://www.nutanix.com/products/ahv) - HCI-optimized Hypervisor included with every Nutanix node [[docs](https://portal.nutanix.com/page/documents/list?type=software&filterKey=software&filterVal=AHV)]
- [Nutanix Community Edition](https://www.nutanix.com/products/community-edition) - Free version of Nutanix AOS intended for internal business operations and non-production use only.
- [Sangfor aSV](https://www.sangfor.com/cloud-and-infrastructure/products/asv-hypervisor-server-virtualization) - A next-generation hypervisor purpose-built for modern IT infrastructure. As the core virtualization engine powering Sangfor HCI, VDI, and Sangfor Cloud, aSV delivers a secure, high-performance, and reliable foundation for compute virtualization.
- [Scale Computing HyperCore](https://www.scalecomputing.com/sc-hypercore) - Type 1 (bare metal) hypervisor
- [Softiron HyperCloud](https://softiron.com/hypercloud/) - Delivers a on-premises or private cloud by supplying the entire stack from hardware provisioning to tenancy management
- [StorMagic SvHCI](https://stormagic.com/svhci/) - Based on open-source Linux KVM/QEMU technology and Open vSwitch, with storage virtualization provided by SvSAN. [[docs](https://support.stormagic.com/hc/en-gb/sections/18777732563997-StorMagic-SvHCI)]
- [Talos Hypervisor](https://www.siderolabs.com/talos-hypervisor) - Native, lightweight virtualization extension for Talos Linux that runs virtual machines directly on a minimal, immutable host.
- [Thinware SimpleVM](http://simplevm.com/) - Streamlined KVM hypervisor with a fast guided install, a browser‑based management console, clustering support, and no licensing restrictions.
- [Ubuntu LXD](https://canonical.com/lxd) - Open-source solution for managing virtual machines and system containers. LXD provides both KVM-based VMs and system containers based on LXC.
- [VergeOS](https://www.verge.io/) - VergeOS is an ultraconverged infrastructure (UCI) solution that integrates virtualization, storage, and networking into a single data center operating system. [[docs](https://wiki.verge.io/), [download](https://wiki.verge.io/public/implementation/2-3)]
- [virtax](https://virtax.dev) - Source-available virtualization platform that runs KVM microVMs across your own servers, with storage, networking and live migration under one API. [[docs](https://docs.virtax.dev/), [source](https://github.com/boxd-sh/virtax)]
- [Virtuozzo Hybrid Server](https://www.virtuozzo.com/hybrid-server/) - Bare-metal virtualization solution that includes container virtualization, KVM-based virtual machines, software-defined storage. It runs on top of VzLinux, a RHEL-based Linux distribution. [[docs](https://docs.virtuozzo.com/master/index.html)]
- [ZStack ZSphere](https://www.zstack-cloud.com/product/private-cloud-platform/product-zsphere/) - Next-generation server virtualization software based on high performance, high security, high stability, and a strong focus on in-house development.
- [ZSvirt](https://github.com/zsvirt/zsvirt) - Open-source virtualization platform built on ZStack's ZSphere virtualization engine. [[GitHub](https://github.com/zsvirt/zsvirt), [docs](https://zsvirt.io/docs)]

## Xen Hypervisors

- [Citrix Hypervisor](https://www.citrix.com/platform/citrix-app-and-desktop-virtualization/) - High-performance hypervisor optimized for virtual app and desktop workloads and based on the Xen Project hypervisor [deprecated]
- [Vates Virtualization Stack](https://vates.tech/xcp-ng/) - Complete and fully open source virtualization stack.
- [XCP-ng](https://xcp-ng.org/) - User-friendly, high-performance virtualization solution, developed collaboratively for unrestricted features and open-source accessibility. [[docs](https://docs.xcp-ng.org/), [forum](https://xcp-ng.org/forum/), [endoflife.date](https://endoflife.date/xcp-ng)]
- [XenServer (formerly Citrix Hypervisor)](https://www.xenserver.com/) - Server virtualization platform, with all the capabilities required to create and manage a virtual infrastructure. XenServer is optimized for both Windows and Linux virtual servers. [[docs]](https://docs.xenserver.com/en-us/xenserver/8)

## Other Hypervisors

- [BSD bhyve](https://bhyve.org/) - hypervisor/virtual machine manager available on FreeBSD and illumos. [[docs](https://wiki.freebsd.org/bhyve)]
- [Canonical MicroCloud](https://canonical.com/microcloud) - Small-scale clouds optimised for repeatable and reliable remote deployments. [[docs](https://canonical-microcloud.readthedocs-hosted.com/en/latest/)]
- [Karios Core](https://karios.ai/karios-core/) - Karios Core reimagines the infrastructure stack by fusing the best features of FreeBSD, Bhyve, and ZFS into a single, integrated hyperconverged platform designed for contemporary performance, security, and ease of use.
- [Microsoft Windows Server Hyper-V](https://www.microsoft.com/en-us/windows-server) - The Hyper-V role in Windows Server lets you create a virtualized computing environment where you can create and manage virtual machine. [[docs](https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/hyper-v-technology-overview)]
- [Triton SmartOS](https://www.tritondatacenter.com/smartos) - Converged Container and Virtual Machine Hypervisor [[downloads](https://docs.smartos.org/download-smartos/), [docs](https://docs.smartos.org/)]

## MicroVMs

- [Cloud Hypervisor](https://www.cloudhypervisor.org/) - Rust VMM for modern cloud virtual machines, built on virtio and KVM or Microsoft Hypervisor.
- [Firecracker](https://github.com/firecracker-microvm/firecracker) - Secure and fast microVMs for serverless and multi-tenant workloads, originally from AWS.

## Orchestration and Cloud Management solutions

## VMware vCenter

- [VMware vCenter](https://www.vmware.com/products/vcenter.html) - Server management software that provides a centralized platform for controlling vSphere environments (part of VMware Cloud Foundation and VMware vSphere Foundation).

## Cloud Management Alternatives

- [Apache CloudStack](https://cloudstack.apache.org/) - Open-source software system designed to deploy and manage large networks of virtual machines, as a highly available, highly scalable Infrastructure as a Service (IaaS) cloud computing platform. [[docs](http://docs.cloudstack.apache.org/en/latest/), [downloads](https://cloudstack.apache.org/downloads)]
- [Arcfra Enterprise Cloud Platform](https://www.arcfra.com/enterprise-cloud-platform/) - A software stack designed to help enterprises build modern infrastructure at any location and scale they prefer.
- [c12n.cloud](https://cloudification.io/c12n-private-cloud/) - Fully automated, enterprise-ready open-source cloud platform built on OpenStack, Kubernetes, Ceph, and ArgoCD for sovereign IaaS.
- [Cloudmox](https://www.cloudmox.eu/) - A Proxmox add on that is a Web based multi-tenant control panel. Proxmox manages the clusters (settings like HA, DRS, Storage, networking), Cloudmox manages all the access, limits, white labelling, billing, tenants, users and security. It allows tenants, users and user groups to create and control VMs and prevent misconfigurations. 
- [Cycle.io](https://cycle.io) - Private-cloud platform that orchestrates containers and VMs across bare metal and multi-cloud, with L2/L3 networking. [[docs](https://cycle.io/docs/platform/introduction-to-virtual-machines)]
- [ManageIQ](https://www.manageiq.org/) - Open source management platform for Hybrid IT. It can manage small and large environments, and supports multiple technologies such as virtual machines, public clouds and containers. [[docs](https://www.manageiq.org/docs/), [downloads](https://www.manageiq.org/download/)]
- [HPE VM Essentials](https://www.hpe.com/emea_europe/en/hpe-vm-essentials.html) - Virtualization management solutiion for HPE VME Hypervisor hosts and vCenter integration.
- [OpenNebula](https://opennebula.io/) - Open Source Cloud Computing Platform to build and manage Enterprise Clouds. It supports multiple virtualization technologies, e.g. VMware, KVM and also LXC and Firecracker. [[docs](https://docs.opennebula.io/), [downloads](https://opennebula.io/use/#download_opennebula), [forum](https://forum.opennebula.io/)]
- [OpenStack](https://www.openstack.org/) - Cloud operating system that controls large pools of compute, storage, and networking resources throughout a datacenter, all managed and provisioned through APIs with common authentication mechanisms.
  - [OpenStack Marketplace](https://www.openstack.org/marketplace/distros/) - List of several openstack distros & appliances
- [Platform9 Private Cloud Director](https://platform9.com/private-cloud-director/) - Offers virtualization administrators a familiar private cloud experience with enterprise-grade features.
- [Platform9 Private Cloud Director Community Edition](https://platform9.com/docs/private-cloud-director/private-cloud-director/getting-started-with-community-edition) - Free, community-supported, and full-featured version of Private Cloud Director
- [Spinifex](https://github.com/mulgadc/spinifex) - Open-source, AWS-compatible cloud for bare-metal, edge and on-premises deployments, running EC2, EBS, S3, VPC and IAM on KVM and working with the AWS CLI, SDKs and Terraform. [[docs](https://docs.mulgadc.com), [website](https://mulgadc.com)]
- [Talos Director](https://www.siderolabs.com/talos-director) - Built on Talos Kubernetes and Talos Hypervisor, Talos Director is an alternative to VMware and similar products: one immutable operating system and one comprehensive management platform for virtual machines, Kubernetes clusters, storage and networking.
- [Triton DataCenter](https://www.tritondatacenter.com/) - Open source platform that offers unified management of containers and virtualization. [[docs](https://www.tritondatacenter.com/documentation), [downloads](https://www.tritondatacenter.com/downloads)]
- [Virtualizor](https://www.virtualizor.com/) - Web based VPS Control Panel which a user can deploy and manage VPS on servers with a single click. Virtualizor supports KVM, Xen, OpenVZ, Proxmox, Virtuozzo, LXC, etc with an inbuilt hourly billing system. [[docs](https://www.virtualizor.com/docs/)]
- [VMmanager](https://www.ispsystem.com/vmmanager) - Platform for virtualization management. The platform allows to manage multiple clusters, create virtual machines, install OS, and run scripts. [[docs](https://docs.ispsystem.com/vmmanager-admin)]
- [Xen Orchestra](https://xen-orchestra.com/) - Management interface for XenServer/XCP-ng [[docs](https://xen-orchestra.com/docs/)]

# Migration

- [clont](https://github.com/clont-app/clont) - Open-source read-only agent that shows what each VM costs and which ones sit unused, on vSphere before a move and on Proxmox VE after it.
- [EnvMap](https://github.com/ammar-hassoun/envmap) - Open-source self-hosted control plane that moves VMs from VMware ESXi to Proxmox VE (preview).
- [Migrate to Proxmox VE](https://pve.proxmox.com/wiki/Migrate_to_Proxmox_VE) - Official guide for moving VMs to Proxmox VE, including the built-in ESXi import wizard.
- [Migration Toolkit for Virtualization](https://docs.redhat.com/en/documentation/migration_toolkit_for_virtualization) - Orchestrated migration from vSphere, oVirt, OpenStack, Hyper-V and OVA to OpenShift Virtualization.
- [NetApp Shift Toolkit](https://docs.netapp.com/us-en/netapp-solutions-virtualization/migration/shift-toolkit-overview.html) - Standalone product designed to simplify and accelerate VM migrations across hypervisors, such as VMware ESXi, Microsoft Hyper-V, Oracle Linux Virtualization Manager, Redhat OpenShift, Proxmox VE and others.
- [Nutanix Move](https://www.nutanix.com/products/move) - Official warm migration from VMware ESXi (and Hyper-V, AWS, Azure) to Nutanix AHV.
- [OpenVDDK](https://openvddk.com/) - Independent drop-in for libvixDiskLib.so.8.0.3, the disk library that VMware backup and migration tools load to read virtual disks. It was written from scratch, using only public documentation and black-box testing, and contains no VMware code.
- [OVF Tool](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere-sdks-tools/9-0/ovf-tool-user-s-guide.html) - Official CLI to import and export OVF, OVA and vSphere virtual machines.
- [StarWind V2V Converter](https://www.starwindsoftware.com/starwind-v2v-converter) - Free GUI and CLI converter across ESXi, Hyper-V, Proxmox, oVirt and VirtualBox.
- [virt-v2v](https://www.libguestfs.org/virt-v2v.1.html) - Convert virtual machines from VMware, Xen and Hyper-V to run on KVM, including VirtIO driver injection.
- [virtio-win](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/) - Windows VirtIO drivers required for disk, network and balloon devices after a VMware-to-KVM conversion.
- [Xen Orchestra V2V](https://docs.xen-orchestra.com/xo5/v2v-migration-guide) - Warm migration from VMware ESXi to XCP-ng and the Vates stack.
- [ZeroLog Migrate](https://github.com/ZerologCH/zerolog-migrate) - Open-source (MIT) offline WebAssembly planner and Rust CLI runner for cold and CBT warm VM migrations from VMware ESXi to Proxmox VE without VDDK.

# VDI

- [abcdesktop.io](https://www.abcdesktop.io) - Free, open-source, Kubernetes-native VDI delivering remote browser and application isolation, accessible from any HTML5 browser.
- [Azure Virtual Desktop](https://azure.microsoft.com/en-us/products/virtual-desktop) - Microsoft’s cloud VDI and remote app service.
- [Citrix DaaS](https://www.citrix.com/products/citrix-daas/) - Virtual apps and desktops, on-premises or as a service.
- [Kasm Workspaces](https://www.kasmweb.com/) - Browser-based streaming of desktops and apps, including Proxmox VE as an autoscale provider.
- [Omnissa Horizon](https://www.omnissa.com/) - Former VMware Horizon, now independent. Virtual desktops and apps for vSphere and other platforms.

# Cloud

## Managed VMware by Cloud Providers

- [Google Cloud VMware Engine](https://cloud.google.com/vmware-engine) - VMware Engine is a fully managed service that lets you run the VMware platform in Google Cloud.
- [VMware Cloud on AWS](https://aws.amazon.com/vmware/) - Managed VMware by Amazon.
- [VMware on Azure](https://azure.microsoft.com/en-us/products/azure-vmware) - Managed VMware by Microsoft.
- [Oracle Cloud VMware Solution](https://www.oracle.com/cloud/compute/vmware/) - VMware cloud environment based on VMware Cloud Foundation (VCF).

## On-premises private cloud

- [AWS Outposts](https://aws.amazon.com/outposts/) - AWS compute, storage, and services on hardware in your datacenter or colocation site.
- [Azure Local](https://azure.microsoft.com/en-us/products/azure-stack/hci) - Azure Local (former name Azure Stack HCI) is a hyperconverged infrastructure solution that VMs or containers and their storage. [[docs](https://learn.microsoft.com/en-us/azure-stack/hci/)]
- [HPE GreenLake](https://www.hpe.com/us/en/greenlake.html) - Consumption-based private cloud and infrastructure in your datacenter.
- [Lenovo TruScale](https://www.lenovo.com/us/en/servers-storage/truscale/) - Pay-as-you-go on-premises infrastructure and private cloud.
- [OVHcloud Hosted Private Cloud](https://www.ovhcloud.com/en/hosted-private-cloud/) - Dedicated private cloud, including on-premises deployments (Nutanix-based).

# Contributing

Contributing guidelines can be found [here](https://github.com/alexgoesgit/awesome-vmware/blob/main/contributing.md).

# License

This list is under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).
