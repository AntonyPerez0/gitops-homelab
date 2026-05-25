# GitOps Homelab Infrastructure

A production grade, high availability home laboratory environment deployed on bare metal hardware. This ecosystem is entirely managed via GitOps principles using FluxCD and Kubernetes, delivering automated synchronization, declarative configuration, and self healing application runtimes.

## 🏗️ Architecture Overview

The cluster utilizes a modular, decoupled directory layout to separate cluster wide infrastructure components from user facing application platforms:

* **GitOps Core:** Managed by FluxCD to continually reconcile the state of the GitHub repository with the live cluster state.
* **Database Infrastructure:** Powered by CloudNativePG (CNPG) to deliver cloud native, highly available PostgreSQL database clusters with automatic replication and failover processing.
* **Storage Layer:** Utilizing local path provisioners mapped to dedicated physical storage arrays to support resilient persistent volume claims (PVCs).

## 🚀 Deployed Ecosystem

The infrastructure is segmented into structured application layers:

### 1. Core Infrastructure & Monitoring
* **Dashboard Portal (Homepage):** A highly customized, scannable central navigation layout delivering live service routing mappings.
* **pgAdmin Platform:** A secure web console deployed with custom file system security groups to manage and audit active database clusters.
* **Uptime Kuma:** An internal sentinel testing endpoints and service mesh availability behind the scenes.
* **Grafana Engine:** A dedicated visualization platform tracking operational database metrics and resource trends.

### 2. Development & Automation
* **Forgejo Forge:** A completely private, localized source control machine insulated from public AI scraping tools.
* **n8n Automation Brain:** An internal workflow engine coordinating tasks, API hooks, and event pipelines across cluster boundaries.

### 3. Knowledge, Media, & Productivity
* **Paperless-ngx:** A document indexing platform processing optical character recognition tasks with a dedicated Redis background broker.
* **Linkding Vault:** A highly efficient technical bookmarking manager backed by high availability database replicas.
* **Miniflux Stream:** A minimalist RSS collection engine tracking engineering release notes and documentation updates.
* **Audiobookshelf & Calibre:** Localized digital libraries coordinating asset management and streaming APIs.
* **Wallabag Repository:** A personal read later engine integrated directly into the core PostgreSQL database tier.

## 🛠️ Deployment Philosophy

Every application manifest inside the `apps/` directory is written to enforce modern infrastructure practices:
1. **Immutable Declarations:** Strict use of specific version tags instead of volatile `latest` indicators.
2. **Security Contexts:** Precise implementation of `fsGroup` constraints allowing non root containers to safely write to physical disks without violating access rules.
3. **Configuration Injection:** Decoupling configurations using native ConfigMaps to prevent deployment file locking bugs.
