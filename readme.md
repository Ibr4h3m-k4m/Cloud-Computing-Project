# Virtualization Mini-Project Reports

This repository contains two detailed laboratory reports documenting the realization of a virtualization project for the **Cloud and Fog Computing** module at **École Supérieure en Informatique (ESI-SBA)**.

## 📄 Project Overview

The primary objective of this mini-project was to study, manipulate, and compare two distinct virtualization tools: **VMware Workstation** and **Oracle VM VirtualBox**.

The project involved a series of practical tasks designed to explore virtual machine (VM) management and complex virtual networking configurations.

### 🛠️ Technologies Used
* **Hypervisors:** VMware Workstation, Oracle VM VirtualBox
* **Guest OS:** Windows 7/10, Ubuntu 20

## 📋 Key Implementation Tasks

As detailed in the project specifications, the following scenarios were implemented and tested on both hypervisors:

1.  **VM Creation & Configuration:**
    * Setting up Windows and Ubuntu VMs with specific vCPU and RAM parameters.
2.  **Advanced Management:**
    * Creating full replication clones.
    * Configuring file sharing and peripheral sharing between Guest and Host.
    * Managing Snapshots (creation and restoration).
3.  **Network Configuration & Testing:**
    * **Host-Only Mode:** Configuring private networks and testing internal DHCP.
    * **NAT Mode:** Configuring internet access for VMs and implementing Port Forwarding rules.
    * **Bridged Mode:** Connecting VMs directly to the external physical network.
    * **Mixed Modes:** Establishing communication between VMs on different network modes (Host-Only vs. NAT) using static addressing.

## 📂 Repository Contents

* **`Rapport-CC-Oracle-Virtual-Box-Kamraoui-Ghaffour.pdf`**: Report detailing the implementation steps and results using Oracle VM VirtualBox.
* **`Rapport-CC-Workstation-Kamraoui-Ghaffour.pdf`**: Report detailing the implementation steps and results using VMware Workstation.

---
*Academic Year: 2024/2025*