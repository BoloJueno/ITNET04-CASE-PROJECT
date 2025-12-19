---

# **AITC Multi-Site Network Design – ITNET04 Case Project**

This project implements a complete multi-site enterprise network for the Alonzo IT Training Center (AITC) as specified in the ITNET04 Case Project requirements (SY 2023–2024). The network extends the previous ITNET03 design into three connected geographic sites, integrating secure Internet access, WAN connectivity, centralized management, wireless networking, and layered security controls.

---

## **📍 Project Objectives**

* Design and implement a scalable and secure multi-site enterprise network
* Apply subnetting, VLAN segmentation, routing protocols, and access policies
* Implement WAN and site-to-site VPN communication between campuses
* Configure centralized management and logging services
* Demonstrate redundancy and performance optimization techniques
* Produce supporting documentation and a logical network simulation prototype

---

## **🏢 Network Scope**

The enterprise network covers three AITC locations:

* **Manila – Building 1 (Main Campus)**
* **Manila – Building 2**
* **Singapore Campus**

Each site includes:

* Dedicated subnetting using **192.168.0.0/20**
* VLAN-based segmentation for user groups: IT, Operations, Students, Instructors, Guests, Management, and Services
* DHCP for automated host addressing

---

## **🌐 WAN + Internet Connectivity**

* Manila Building 1 – dual ISP uplinks

  * 200 Mbps
  * 150 Mbps
* Manila Building 2 – single ISP uplink (150 Mbps)
* Singapore – single ISP uplink (200 Mbps)
* ISP-assigned public IP addressing
* Public servers hosted for web and mail access

---

## **🔗 Routing & Inter-Site Connectivity**

### Phase 1

* WAN implementation for secure Internet access across all sites

### Phase 2

Site-to-site VPN deployment:

* Manila ↔ Singapore
* Manila ↔ Building 2

Routing:

* OSPF enabled for dynamic routing
* Route summarization to reduce advertisements

---

## **🔒 Security & Access Policies**

* VLAN isolation enforced between groups
* ACL-based user and subnet access restrictions
* Secure wireless authentication mapped to VLANs
* Secure administration via SSH + SNMP
* Strong password enforcement
* Suppression of unused/ insecure services

---

## **⚙ Network Management**

* Centralized logging servers per site
* Proper timestamping of logs
* Remote device administration
* High availability + redundancy at Manila Building 1

---

## **📡 Wireless Connectivity**

* Wireless controllers and access points per site
* Guest / student / instructor / operations VLAN mapping
* Consistent policy for wired + wireless access

---

## **📁 Deliverables**

### ✔ Documentation

* IP addressing plans and subnet tables
* VLAN + subnet summaries
* Logical topology diagram
* Device password summary
* Design justification and architecture description

### ✔ Packet Tracer Simulation

* Core routers, switches, servers, printers
* One representative device per user group
* Working implementation of Phase 1 + Phase 2

### ✔ Security Validation

* ACL access control matrix
* Rule testing and verification

---

## **🛠 Technologies + Tools**

* Cisco Packet Tracer
* OSPF Routing + Summarization
* VLANs + VTP
* DHCP
* SSH + SNMP
* Site-to-Site VPN
* ACL-based network policies

---
