<h1 align="center">☁️ Locavia Cloud Infrastructure</h1>

<p align="center">
  <b>Private cloud on OpenStack · Infrastructure as Code with Heat · Ansible-automated Kubernetes · Prometheus & Grafana monitoring</b>
</p>

<p align="center">
  <a href="https://www.linkedin.com/feed/update/urn:li:activity:7423322782584832000/"><img src="https://img.shields.io/badge/▶%20Watch%20the%20demo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Watch the demo on LinkedIn"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white" alt="OpenStack"/>
  <img src="https://img.shields.io/badge/Heat%20(IaC)-ED1944?style=flat-square&logo=openstack&logoColor=white" alt="Heat"/>
  <img src="https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white" alt="Ansible"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"/>
  <img src="https://img.shields.io/badge/KVM-333333?style=flat-square&logo=linux&logoColor=white" alt="KVM"/>
  <img src="https://img.shields.io/badge/Open%20vSwitch-4A90D9?style=flat-square&logo=linuxfoundation&logoColor=white" alt="Open vSwitch"/>
  <img src="https://img.shields.io/badge/Ubuntu%20Server-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu Server"/>
</p>

---

## 📌 Overview

**Locavia** is a student-housing platform that brings housing search, roommate matching, contracts, payments and services into one system. It was developed as a team project at ESPRIT.

**I designed and built the entire cloud infrastructure** that hosts it:

- a **private OpenStack cloud** with compute, networking, image, block and object storage
- **Infrastructure as Code** with OpenStack **Heat** templates
- **Ansible** playbooks that configure the nodes and deploy the **Kubernetes** cluster
- a **Prometheus + Grafana** monitoring stack for infrastructure and cluster health

## 🏗️ Architecture

### Logical architecture

The platform is built in layers, from the OpenStack infrastructure up to the application:

![Logical architecture](docs/architecture-logical.png)

| Layer | Technology | Role |
|---|---|---|
| Application | Backend API · Web app · AI service | Locavia services, reached over HTTPS |
| Automation | **Ansible** | Deployment and configuration of nodes and services |
| Monitoring | **Prometheus + Grafana** | Metrics scraping and dashboards for the cluster and the VMs |
| Containerization & orchestration | **Kubernetes + Docker** | Master (API server, scheduler, controller manager, etcd) and worker nodes (kubelet, kube-proxy) |
| Infrastructure automation | **Heat** | Infrastructure as Code: provisions the VMs, networks and volumes |
| OpenStack infrastructure | Keystone · Nova · Neutron · Glance · Cinder · Swift · Horizon | Private IaaS over compute, networking and storage nodes |

### Physical architecture

![Physical architecture](docs/architecture-physical.png)

- **Edge network:** router providing NAT, DHCP and firewalling, connecting the cloud to the external network
- **Virtualization layer:** **KVM** hypervisor on the compute nodes, **Open vSwitch** for virtual switching on every node
- **Controller node:** runs the OpenStack control plane (Keystone, Nova API, Neutron, Glance, Heat, Horizon)
- **Compute nodes:** run the virtual machines with KVM, scalable from 1 to N
- **Storage nodes:** provide **Cinder** block storage and **Swift** object storage
- All nodes run **Ubuntu Server**

## ⚙️ What I built

### 1. OpenStack private cloud
| Service | Role in the platform |
|---|---|
| **Keystone** | Identity and authentication for all services |
| **Nova** | Compute: creates and runs the virtual machines |
| **Neutron** | Virtual networks, subnets, router, floating IPs, security groups |
| **Glance** | VM images (Ubuntu cloud images) |
| **Cinder** | Persistent block storage volumes attached to instances |
| **Swift** | Object storage |
| **Heat** | Infrastructure as Code: networks, instances and volumes from templates |
| **Horizon** | Web dashboard for managing the cloud |

**Validated the full instance lifecycle:** boot from image → attach a Cinder volume → assign a floating IP → SSH access ✅

### 2. Networking & security
- **Open vSwitch** virtual switches on each node, managed by Neutron
- Private tenant network and subnet connected to the external network through a Neutron router
- **Floating IPs** to expose selected instances
- **Security groups** allowing only the required ports (SSH, HTTP/HTTPS, Kubernetes API)
- **WAF** in front of the application to filter malicious HTTP traffic

### 3. Infrastructure as Code with Heat
Heat templates describe the network, security groups, instances, volumes and floating IPs, so the whole environment can be recreated with one `openstack stack create` command instead of manual clicks.

### 4. Automation with Ansible
Ansible playbooks handle:
- system prerequisites (packages, swap off, kernel modules, container runtime)
- Kubernetes installation and cluster initialization
- joining the worker nodes
- end-to-end orchestration of the setup, so every node is configured the same way

### 5. Kubernetes & application deployment
- Multi-node Kubernetes cluster running on OpenStack instances
- Locavia services containerized with **Docker** and deployed as Kubernetes workloads
- Services for internal networking and exposure, with resource requests/limits for scaling

### 6. Monitoring & observability
- **Prometheus** collects infrastructure, node and cluster metrics
- **Grafana** dashboards show CPU, memory, disk and network usage across nodes and services, to spot problems early

<!-- Screenshots and Challenges sections will be added here later -->

## 📚 What I learned

- How the core OpenStack services work together to deliver IaaS
- Designing tenant networking and securing it with security groups, floating IPs and a WAF
- Treating infrastructure as code (Heat) and configuration as code (Ansible) for repeatable deployments
- Running and monitoring a multi-node Kubernetes cluster on a private cloud
- Troubleshooting distributed systems across the network, compute and storage layers

## 👩‍💻 Author

**Maram Rabeh**, Cloud · DevOps · DevSecOps engineering student at ESPRIT
[GitHub](https://github.com/MARAM-create) · [LinkedIn](https://www.linkedin.com/in/YOUR-LINKEDIN/)

> Thanks to our mentors at ESPRIT for their guidance throughout the project.
