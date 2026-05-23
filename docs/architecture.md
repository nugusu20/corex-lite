# CoreX-Lite Architecture

## Overview

CoreX-Lite is a local Linux infrastructure monitoring lab built for Junior DevOps practice.

The project demonstrates a small but real infrastructure workflow: local VM provisioning, Linux configuration, SSH-based automation, containerized monitoring, firewall rules, and CI validation.

The lab runs on a Windows host using Vagrant and VirtualBox. Ansible is executed from WSL Ubuntu and connects to the VMs over SSH.

---

## High-Level Architecture

## Architecture Diagram

![CoreX-Lite Architecture - Part 1](images/architecture-diagram.png)

![CoreX-Lite Architecture - Part 2](images/architecture-diagram-1.png)

<pre>
Windows Host
|
|-- Git Repository: corex-lite
|   |-- Vagrantfile
|   |-- inventory.ini
|   |-- ansible/
|   |-- monitoring/
|   |-- docs/
|   `-- .github/workflows/ci.yml
|
|-- Vagrant + VirtualBox
|   `-- Creates and runs 3 Ubuntu 24.04 VMs
|
`-- WSL Ubuntu
    `-- Runs Ansible
</pre>

---

## Virtual Machines

| VM         | IP Address    | Role              | Services                                        |
| ---------- | ------------- | ----------------- | ----------------------------------------------- |
| monitoring | 192.168.56.10 | Monitoring server | Docker, Prometheus, Grafana, Node Exporter, UFW |
| worker1    | 192.168.56.11 | Worker node       | Docker, Node Exporter, UFW                      |
| worker2    | 192.168.56.12 | Worker node       | Docker, Node Exporter, UFW                      |

---

## Service Map

<pre>
monitoring VM - 192.168.56.10
|
|-- Prometheus    :9090
|-- Grafana       :3000
|-- Node Exporter :9100
|-- Docker
`-- UFW

worker1 VM - 192.168.56.11
|
|-- Node Exporter :9100
|-- Docker
`-- UFW

worker2 VM - 192.168.56.12
|
|-- Node Exporter :9100
|-- Docker
`-- UFW
</pre>

---

## Data Flow

<pre>
Browser
  |
  |---> Grafana :3000 on monitoring
            |
            |---> Prometheus :9090 on monitoring
                        |
                        |-- scrape ---> monitoring :9100
                        |-- scrape ---> worker1    :9100
                        `-- scrape ---> worker2    :9100
</pre>

Grafana does not collect metrics directly. Grafana queries Prometheus.

Prometheus scrapes Node Exporter metrics from all three VMs on port 9100.

---

## Automation Flow

<pre>
Vagrant creates the VMs
        |
        v
Ansible connects over SSH
        |
        v
Ansible installs Docker
        |
        v
Ansible installs Node Exporter
        |
        v
Ansible deploys Prometheus and Grafana with Docker Compose
        |
        v
Grafana loads the Prometheus datasource and dashboard automatically
        |
        v
UFW firewall rules restrict access to required ports
</pre>

---

## Network and Ports

| Service       | Host       | Port | Purpose                    |
| ------------- | ---------- | ---: | -------------------------- |
| SSH           | all VMs    |   22 | Ansible and administration |
| Prometheus    | monitoring | 9090 | Prometheus UI and API      |
| Grafana       | monitoring | 3000 | Dashboard UI               |
| Node Exporter | all VMs    | 9100 | Linux metrics endpoint     |

---

## Firewall Rules

### monitoring

Allowed incoming traffic:

|     Port | Source   | Purpose               |
| -------: | -------- | --------------------- |
|   22/tcp | Anywhere | SSH                   |
| 3000/tcp | Anywhere | Grafana UI            |
| 9090/tcp | Anywhere | Prometheus UI/API     |
| 9100/tcp | Anywhere | Node Exporter metrics |

Default policy:

- Deny incoming
- Allow outgoing

### worker1 and worker2

Allowed incoming traffic:

|     Port | Source        | Purpose                                        |
| -------: | ------------- | ---------------------------------------------- |
|   22/tcp | Anywhere      | SSH                                            |
| 9100/tcp | 192.168.56.10 | Node Exporter metrics, only from monitoring VM |

Default policy:

- Deny incoming
- Allow outgoing

This means Prometheus on the monitoring VM can scrape worker metrics, but other incoming traffic is blocked by default.

---

## Ansible Structure

| Path                           | Purpose                                   |
| ------------------------------ | ----------------------------------------- |
| inventory.ini                  | Defines VM IPs, SSH user, and SSH keys    |
| ansible/playbook.yml           | Main Ansible playbook                     |
| ansible/roles/docker           | Installs Docker and Docker Compose plugin |
| ansible/roles/node_exporter    | Installs and runs Node Exporter           |
| ansible/roles/monitoring_stack | Deploys Prometheus and Grafana            |
| ansible/roles/ufw_firewall     | Configures UFW firewall rules             |

---

## Monitoring Stack

Prometheus and Grafana run on the monitoring VM using Docker Compose.

| Component     | Role                                                 |
| ------------- | ---------------------------------------------------- |
| Prometheus    | Scrapes metrics from Node Exporter targets           |
| Grafana       | Displays dashboards based on Prometheus data         |
| Node Exporter | Exposes Linux CPU, memory, disk, and network metrics |

Prometheus scrape targets:

| Target             | Description              |
| ------------------ | ------------------------ |
| 192.168.56.10:9100 | monitoring Node Exporter |
| 192.168.56.11:9100 | worker1 Node Exporter    |
| 192.168.56.12:9100 | worker2 Node Exporter    |

---

## Grafana Provisioning

Grafana is provisioned automatically.

| File                                                       | Purpose                                     |
| ---------------------------------------------------------- | ------------------------------------------- |
| monitoring/grafana/provisioning/datasources/prometheus.yml | Adds Prometheus as a Grafana datasource     |
| monitoring/grafana/provisioning/dashboards/dashboard.yml   | Tells Grafana where to load dashboards from |
| monitoring/grafana/dashboards/node-dashboard.json          | Dashboard for CPU, memory, and disk usage   |

Dashboard name:

CoreX Lite - Linux Nodes Overview

---

## CI Validation

GitHub Actions runs validation checks on push and pull request.

Checks:

- YAML validation
- Ansible playbook syntax check
- Docker Compose config validation

The CI pipeline validates configuration only. It does not deploy to the VMs.

---

## Implemented Scope

Implemented in this lab:

- Vagrant VM lifecycle
- Three Ubuntu 24.04 VMs
- Ansible inventory and roles
- Docker installation
- Node Exporter installation
- Prometheus and Grafana deployment
- Grafana datasource provisioning
- Grafana dashboard provisioning
- UFW firewall rules
- GitHub Actions CI validation
- Git workflow with feature branches and main branch stability

---

## Future Improvements

Possible future improvements:

- Add Alertmanager for alert routing
- Add Terraform for cloud or production infrastructure provisioning
- Run Prometheus and Grafana on Kubernetes
- Add NVIDIA DCGM Exporter for real GPU metrics
- Add centralized logging
- Add real AI/HPC monitoring concepts such as RDMA, RoCEv2, NCCL, and NVLink

This lab does not implement a real GPU cluster. It focuses on core infrastructure fundamentals: Linux, automation, networking, containers, monitoring, firewalling, and CI validation.
