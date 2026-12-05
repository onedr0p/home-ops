<div align="center">

<img src="https://github.com/user-attachments/assets/cba21e9d-1275-4c92-ab9b-365f31f35add" align="center" width="175px" height="175px"/>

### <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f680/512.gif" alt="🚀" width="16" height="16"> My Home Operations Repository <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f6a7/512.gif" alt="🚧" width="16" height="16">

_... managed with Flux, Renovate, and GitHub Actions_ <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f916/512.gif" alt="🤖" width="16" height="16">

</div>

<div align="center">

[![Home-Internet](https://kromgo.k13.dev/badges/buddy_ping)](https://status.turbo.ac)&nbsp;&nbsp;
[![Status-Page](https://kromgo.k13.dev/badges/buddy_status_page)](https://status.turbo.ac)&nbsp;&nbsp;
[![Alertmanager](https://kromgo.k13.dev/badges/buddy_heartbeat)](https://status.turbo.ac)

</div>

<div align="center">

[![Discord](https://img.shields.io/discord/673534664354430999?label&logo=discord&logoColor=white&color=blue)](https://discord.gg/home-operations)&nbsp;&nbsp;
[![Talos](https://kromgo.turbo.ac/badges/talos_version)](https://talos.dev)&nbsp;&nbsp;
[![Kubernetes](https://kromgo.turbo.ac/badges/kubernetes_version)](https://kubernetes.io)&nbsp;&nbsp;
[![Flux](https://kromgo.turbo.ac/badges/flux_version)](https://fluxcd.io)&nbsp;&nbsp;
![Renovate](https://img.shields.io/badge/enabled-blue?logo=renovate)

</div>

<div align="center">

[![Age](https://kromgo.turbo.ac/badges/cluster_birth_age)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Uptime](https://kromgo.turbo.ac/badges/cluster_uptime_age)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Nodes](https://kromgo.turbo.ac/badges/cluster_node_count)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Pods](https://kromgo.turbo.ac/badges/cluster_pod_count)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![CPU](https://kromgo.turbo.ac/badges/cluster_cpu_usage)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Memory](https://kromgo.turbo.ac/badges/cluster_memory_usage)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Power](https://kromgo.turbo.ac/badges/cluster_power_usage)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Alerts](https://kromgo.turbo.ac/badges/cluster_alert_count)](https://github.com/home-operations/kromgo)

</div>

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f4a1/512.gif" alt="💡" width="20" height="20"> Overview

This is a mono repository for my home infrastructure and Kubernetes cluster. I try to follow Infrastructure as Code (IaC) and GitOps practices. I use [Talos](https://www.talos.dev), [Kubernetes](https://kubernetes.io/), [Flux](https://github.com/fluxcd/flux2), [Renovate](https://github.com/renovatebot/renovate), and [GitHub Actions](https://github.com/features/actions) as my main tools.

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f331/512.gif" alt="🌱" width="20" height="20"> Kubernetes

I deploy my Kubernetes cluster with [Talos](https://www.talos.dev). This is a semi-hyper-converged cluster: workloads and block storage share the resources of my nodes. A separate server with ZFS provides NFS/SMB shares, bulk file storage and backups.

To try some of the practices I use here, see the template at [onedr0p/cluster-template](https://github.com/onedr0p/cluster-template).

### Core Components

- Networking: [cilium](https://github.com/cilium/cilium) provides eBPF-based networking, and [envoy-gateway](https://github.com/envoyproxy/gateway) routes HTTP traffic to my applications with the Gateway API. [cloudflared](https://github.com/cloudflare/cloudflared) sends public traffic through a Cloudflare tunnel, and [external-dns](https://github.com/kubernetes-sigs/external-dns) keeps DNS records in sync automatically.
- Security and secrets: [cert-manager](https://github.com/cert-manager/cert-manager) manages the SSL/TLS certificates. For secrets, I use [external-secrets](https://github.com/external-secrets/external-secrets) with [1Password Connect](https://github.com/1Password/connect) to inject secrets into Kubernetes.
- Storage and data protection: [rook](https://github.com/rook/rook) provides distributed storage for persistent volumes, and [kopiur](https://github.com/home-operations/kopiur) does the backups and the restores. [spegel](https://github.com/spegel-org/spegel) runs a stateless OCI image mirror inside the cluster.
- Automation and CI/CD: [actions-runner-controller](https://github.com/actions/actions-runner-controller) runs self-hosted GitHub Actions runners in the cluster for continuous integration workflows.

### GitOps

[Flux](https://github.com/fluxcd/flux2) watches my [kubernetes](./kubernetes/) folder (see Directories below) and makes the changes to my cluster based on the state of my Git repository.

Flux searches the `kubernetes/apps` folder recursively. In each directory, it stops at the top-level `kustomization.yaml` and applies all the resources that it lists. That `kustomization.yaml` usually has only a namespace resource and one or more Flux kustomizations (`ks.yaml`). Each Flux kustomization then applies a `HelmRelease` or other resources of the application.

[Renovate](https://github.com/renovatebot/renovate) watches my entire repository for dependency updates. For each update, it creates a PR automatically. After a PR merges, Flux applies the changes to my cluster.

### Directories

This Git repository contains the following directories under [Kubernetes](./kubernetes/).

```sh
📁 kubernetes
├── 📁 apps       # applications
└── 📁 components # re-useable kustomize components
```

### Flux Workflow

This is a high-level look at how Flux deploys my applications with dependencies. A `Kustomization` can depend on other `Kustomization` resources. Flux applies it only after each dependency is healthy. The example below shows that Flux does not deploy `kritika` until its database is ready. The database waits for the CloudNativePG operator, the image catalog and the backup plugin.

```mermaid
graph TD
    A>Kustomization: cloudnative-pg] -->|Creates| B[HelmRelease: cloudnative-pg]
    C>Kustomization: cloudnative-pg-catalog] -->|Depends on| A
    D>Kustomization: cloudnative-pg-plugin] -->|Depends on| A
    E>Kustomization: kritika-database] -->|Depends on| C
    E -->|Depends on| D
    E -->|Creates| F[Cluster: kritika-postgres]
    G>Kustomization: kritika] -->|Depends on| E
    G -->|Creates| H(HelmRelease: kritika)
```

### Networking

<details>
  <summary>Click here to see my high-level network diagram</summary>

  <img src="https://github.com/user-attachments/assets/01c2c51f-2ab1-4ae5-994c-2cd07c1301c4" align="center" width="600px" alt="network" />
</details>

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f636_200d_1f32b_fe0f/512.gif" alt="😶" width="20" height="20"> Cloud Dependencies

Most of my infrastructure and workloads are self-hosted, but I rely on the cloud for some key parts of my setup. This saves me from three problems:

1. Chicken-and-egg scenarios.
2. Services that I need whether my cluster is online or not.
3. The "hit by a bus" factor: critical apps that my family relies on after I am gone, for example email, the password manager and photos.

One alternative for the first two problems is a second Kubernetes cluster in the cloud. Applications like [HCVault](https://www.vaultproject.io/), [Vaultwarden](https://github.com/dani-garcia/vaultwarden), [ntfy](https://ntfy.sh/), and [Gatus](https://gatus.io/) can run there. But a second cluster means more work, and it probably costs the same as the services below or more.

Many options can replace Cloudflare Tunnels. One of them is [Towonel](https://codeberg.org/towonel/towonel).

| Service                                   | Use                                                            | Cost           |
| ----------------------------------------- | -------------------------------------------------------------- | -------------- |
| [1Password](https://1password.com/)       | Secrets with [External Secrets](https://external-secrets.io/)  | ~$65/yr        |
| [Cloudflare](https://www.cloudflare.com/) | Domain and R2 for off-site backups                             | ~$50/yr        |
| [GCP](https://cloud.google.com/)          | Voice interactions with Home Assistant over Google Assistant   | Free           |
| [GitHub](https://github.com/)             | Hosting this repository and continuous integration/deployments | Free           |
| [Migadu](https://migadu.com/)             | Email hosting                                                  | ~$20/yr        |
| [Pushover](https://pushover.net/)         | Kubernetes Alerts and application notifications                | $5 OTP         |
|                                           |                                                                | Total: ~$10/mo |

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f30e/512.gif" alt="🌎" width="20" height="20"> DNS

Two instances of [ExternalDNS](https://github.com/kubernetes-sigs/external-dns) run in my cluster. One syncs private DNS records to my `UDM Pro Max` with the [ExternalDNS webhook provider for UniFi](https://github.com/home-operations/external-dns-unifi-webhook). The other syncs public DNS records to `Cloudflare`. The `HTTPRoute` of an application attaches to one of two gateways: `envoy-internal` or `envoy-external`. The UniFi instance creates a private record for every route. The Cloudflare instance creates a public record only for the routes on `envoy-external`.

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/2699_fe0f/512.gif" alt="⚙" width="20" height="20"> Hardware

### Compute

**ASUS NUC 14 Pro (Core Ultra 5 125H) × 3** · 96 GB RAM · Talos / Kubernetes

- **OS**: 480 GB HPE/Samsung SM863a SATA SSD
- **Local storage**: 1 TB Corsair MP600 Micro NVMe (2242)
- **Rook-Ceph**: 800 GB Micron 7450 MAX NVMe (2280)
- **Out-of-band**: JetKVM with DC extension

### Storage

**45Drives HL15 2.0** · 256 GB RAM · TrueNAS SCALE / ZFS

- **Boot**: 2 × 1 TB WD Blue SN550 NVMe (2280), mirrored
- **Bulk pool**
    - 12 × 22 TB Seagate Exos X22 HDD: 2× 6-wide RAIDZ2
    - 2 × 1.92 TB Samsung PM9A3 NVMe (22110): metadata / SLOG
    - 375 GB Intel Optane DC P4800X: L2ARC
- **Fast pool**
    - 2 × 1 TB Samsung 870 EVO SATA SSD: mirrored

### Networking (UniFi)

- **UDM Pro Max**: router & NVR · 2 × 4 TB WD Red Plus HDD (mirror)
- **USW Enterprise 24 PoE**: 2.5 G PoE+ switch
- **US XG 16**: 10 G SFP+ switch
- **USP PDU Pro**: PDU

### Power

**APC SMT1500RM2U**: 1500 VA rackmount UPS

<details>
  <summary>📸 Expand for eye candy</summary>

  <img src="https://github.com/user-attachments/assets/bff6a21d-a480-473f-8856-81129299656f" width="250" alt="rack" />
</details>

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f64f/512.gif" alt="🙏" width="20" height="20"> Gratitude and Thanks

Thanks to all the people who donate their time to the [Home Operations](https://discord.gg/home-operations) Discord community. See [kubesearch.dev](https://kubesearch.dev/) for ideas on what to deploy and how to deploy it.

---

<div align="center">

[![DeepWiki](https://img.shields.io/badge/deepwiki-purple?label=&logo=deepl&style=for-the-badge&logoColor=white)](https://deepwiki.com/onedr0p/home-ops)

</div>
