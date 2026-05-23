# CoreX-Lite

> **Linux Infrastructure Monitoring Lab**
> Junior DevOps / AI Infrastructure interview project

CoreX-Lite is a local Linux infrastructure monitoring lab built as a Junior DevOps / AI Infrastructure interview project.

The project creates a small but real infrastructure environment on a local machine. It uses Vagrant and VirtualBox to create Ubuntu VMs, Ansible to configure them, Docker Compose to run the monitoring stack, Prometheus to collect metrics, Grafana to visualize them, and UFW to apply basic firewall rules.

> **Note:** The goal of this project is not to pretend to be a production AI/HPC platform.
> The goal is to demonstrate solid infrastructure fundamentals: Linux, networking, automation, containers, monitoring, firewalling, troubleshooting, Git workflow, and CI validation.

---

## Table of contents

- [What this project builds](#what-this-project-builds)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Running the lab](#running-the-lab)
- [Accessing the services](#accessing-the-services)
- [Validation](#validation)
- [Firewall](#firewall)
- [CI](#ci)
- [Troubleshooting notes](#troubleshooting-notes)
- [What was intentionally not implemented](#what-was-intentionally-not-implemented)
- [Future improvements](#future-improvements)
- [Interview summary](#interview-summary)

---

## What this project builds

CoreX-Lite creates three Ubuntu 24.04 virtual machines:

| VM           | Role                                            | IP              |
| ------------ | ----------------------------------------------- | --------------- |
| `monitoring` | Prometheus, Grafana, Node Exporter, Docker, UFW | `192.168.56.10` |
| `worker1`    | Node Exporter, Docker, UFW                      | `192.168.56.11` |
| `worker2`    | Node Exporter, Docker, UFW                      | `192.168.56.12` |

The worker VMs run Node Exporter, Docker, and UFW.

Prometheus runs on the monitoring VM and scrapes Node Exporter metrics from all three VMs. Grafana connects to Prometheus and displays CPU, memory, and disk usage in a provisioned dashboard.

---

## Architecture

![CoreX-Lite Architecture](docs/images/architecture-diagram.png)

Detailed architecture documentation is available here: [docs/architecture.md](docs/architecture.md)

**High-level flow:**

````text
Vagrant creates 3 Ubuntu VMs
        │
        ▼
Ansible connects to the VMs over SSH
        │
        ▼
Ansible installs Docker and Node Exporter
        │
        ▼
Ansible deploys Prometheus and Grafana on the monitoring VM
        │
        ▼
Prometheus scrapes metrics from all VMs
        │
        ▼
Grafana displays the metrics in a dashboard
```text

---

## Technology stack

| Tool | Purpose |
|---|---|
| Vagrant | Creates and manages the local VMs |
| VirtualBox | Runs the VMs |
| Ubuntu 24.04 | Linux server OS |
| WSL Ubuntu | Ansible control machine |
| Ansible | Automates server configuration |
| Docker | Container runtime |
| Docker Compose | Runs Prometheus and Grafana |
| Prometheus | Collects metrics |
| Grafana | Displays dashboards |
| Node Exporter | Exposes Linux host metrics |
| UFW | Host firewall |
| GitHub Actions | CI validation |

---

## Repository structure

```text
corex-lite/
├── Vagrantfile
├── inventory.ini
├── ansible/
│   ├── playbook.yml
│   └── roles/
│       ├── docker/
│       ├── node_exporter/
│       ├── monitoring_stack/
│       └── ufw_firewall/
├── monitoring/
│   ├── docker-compose.yml
│   ├── prometheus/
│   │   └── prometheus.yml
│   └── grafana/
│       ├── provisioning/
│       └── dashboards/
├── docs/
│   └── architecture.md
├── .github/
│   └── workflows/
│       └── ci.yml
└── README.md
```text

---

## Prerequisites

This project was built on a Windows host with:

- VirtualBox
- Vagrant
- Git
- WSL Ubuntu

Ansible is executed from WSL Ubuntu.

---

## Running the lab

**From PowerShell:**

```powershell
cd "$env:USERPROFILE\Desktop\corex-lite"
vagrant up
vagrant status
```text

Expected result:

```text
monitoring   running
worker1      running
worker2      running
```text

**Enter WSL:**

```bash
wsl
cd /mnt/c/Users/akalo-akalo/Desktop/corex-lite
```text

**Verify Ansible connectivity:**

```bash
ansible all -i inventory.ini -m ping
```text

**Apply the Ansible configuration:**

```bash
ansible-playbook -i inventory.ini ansible/playbook.yml
```text

---

## Accessing the services

| Service | URL |
|---|---|
| Prometheus | http://192.168.56.10:9090 |
| Prometheus targets | http://192.168.56.10:9090/targets |
| Grafana | http://192.168.56.10:3000 |

**Default Grafana login:**

```text
Username: admin
Password: admin
```text

**Provisioned dashboard:**

```text
CoreX Lite - Linux Nodes Overview
```text

---

## Validation

The following checks were used to verify the project.

**Check Ansible connectivity:**

```bash
ansible all -i inventory.ini -m ping
```text

**Check Docker:**

```bash
ansible all -i inventory.ini -m shell -a "docker --version && docker compose version && systemctl is-active docker"
```text

**Check Node Exporter:**

```bash
ansible all -i inventory.ini -m shell -a "systemctl is-active node_exporter && ss -tuln | grep 9100"
```text

**Check Prometheus targets:**

```bash
ansible monitoring -i inventory.ini -m shell -a "curl -s http://localhost:9090/api/v1/targets | grep -o '\"health\":\"[^\"]*\"' | sort | uniq -c"
```text

Expected result:

```text
3 "health":"up"
```text

**Check Grafana dashboard provisioning:**

```bash
ansible monitoring -i inventory.ini -m shell -a "curl -s -u admin:admin http://localhost:3000/api/search | grep -o 'CoreX Lite - Linux Nodes Overview'"
```text

---

## Firewall

UFW is enabled on all VMs.

**Monitoring VM allows:**

| Port | Service |
|---|---|
| `22/tcp` | SSH |
| `3000/tcp` | Grafana |
| `9090/tcp` | Prometheus |
| `9100/tcp` | Node Exporter |

**Worker VMs allow:**

| Port | Service | Restriction |
|---|---|---|
| `22/tcp` | SSH | Any source |
| `9100/tcp` | Node Exporter | Only from `192.168.56.10` |

This means Prometheus can scrape metrics from the workers, while other incoming traffic is denied by default.

**Check firewall status:**

```bash
ansible all -i inventory.ini -m shell -a "sudo ufw status verbose"
```text

---

## CI

GitHub Actions validates the repository on push and pull request.

**The CI workflow checks:**

- YAML syntax
- Ansible playbook syntax
- Docker Compose configuration

> The CI pipeline does **not** deploy to the VMs. It only validates the configuration stored in the repository.

---

## Troubleshooting notes

### Ansible SSH key permissions from WSL

When running Ansible from WSL, private keys stored under `/mnt/c/...` may appear with overly open permissions.

SSH rejects private keys that are too open.

**The fix used in this project:**

1. Copy the Vagrant private keys into the WSL home directory
2. Set permissions to `600`
3. Point `inventory.ini` to the WSL key paths

### Monitoring VM unreachable

If the monitoring VM is running but unreachable from Ansible, reload it:

```bash
vagrant reload monitoring
```text

Then verify connectivity again:

```bash
ping -c 5 192.168.56.10
ansible monitoring -i inventory.ini -m ping
```text

### Prometheus target is DOWN

Useful checks:

```bash
systemctl is-active node_exporter
ss -tuln | grep 9100
curl http://localhost:9100/metrics
curl http://192.168.56.11:9100/metrics
sudo ufw status verbose
```text

---

## What was intentionally not implemented

**Terraform** was not implemented because this is a local VirtualBox lab managed by Vagrant.
In a cloud or production environment, Terraform would be used to provision infrastructure resources, while Ansible would configure the servers and deploy the monitoring stack.

**Kubernetes** was not implemented in the main scope to keep the project focused and reliable.

**GPU monitoring** was not implemented because this lab does not include real NVIDIA GPUs.

---

## Future improvements

Possible future improvements:

- Add Alertmanager for alert routing
- Add Terraform for cloud or production infrastructure provisioning
- Run Prometheus and Grafana on Kubernetes
- Add NVIDIA DCGM Exporter for real GPU metrics
- Add centralized logging
- Add real AI/HPC monitoring concepts such as RDMA, RoCEv2, NCCL, and NVLink

---

## Interview summary

CoreX-Lite is a local infrastructure monitoring lab.

It uses Vagrant and VirtualBox to create three Ubuntu VMs. Ansible configures the servers over SSH. Docker Compose runs Prometheus and Grafana on the monitoring VM. Node Exporter exposes Linux metrics on all VMs. Prometheus scrapes those metrics, and Grafana displays CPU, memory, and disk usage in a provisioned dashboard.

The project focuses on practical DevOps fundamentals: Linux, networking, automation, containers, monitoring, firewalling, troubleshooting, Git workflow, and CI validation.
````
