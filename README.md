# 

<div align="center">

<img src="https://camo.githubusercontent.com/d2689c2c178ad21d7c91c2fd4fe3753643499d34e789d177ece4ed3a2eec2782/68747470733a2f2f692e696d6775722e636f6d2f676476426b4e452e706e67" align="center" width="144px" height="144px"/>

### Zelic.io Home K8s Cluster :octocat:

_... managed with Argo CD & Renovate_ 🤖

</div>

Hello :wave:

Welcome to my Homelab cluster.

## ⛵ Kubernetes

Single-node **K3s** (`v1.37`) running inside an Ubuntu 24.04 ARM64 VM on a Mac Mini via **UTM (Apple `Virtualization.framework`)**, bridged directly onto the home LAN.

### Core Components

- **[cilium/cilium](https://github.com/cilium/cilium):** eBPF CNI (native routing, `kube-proxy` replacement), BGP Control Plane, LoadBalancer IPAM, and Envoy-based Ingress Controller.
- **[argoproj/argo-cd](https://github.com/argoproj/argo-cd):** GitOps continuous delivery for cluster applications.
- **[bitnami-labs/sealed-secrets](https://github.com/bitnami-labs/sealed-secrets):** Encrypted secrets stored safely in Git.
- **[kubernetes-sigs/external-dns](https://github.com/kubernetes-sigs/external-dns):** Automatically manages `zelic.io` and `internal.zelic.io` DNS records in Cloudflare.
- **[cloudflare/cloudflared](https://github.com/cloudflare/cloudflared):** Outbound Cloudflare Tunnel for exposing services without port forwarding.
- **[bojanzelic/cloudflare-zero-trust-operator](https://github.com/bojanzelic/cloudflare-zero-trust-operator):** Manages Cloudflare Zero Trust Access Applications, Groups, and Service Tokens.
- **[kubernetes-csi/csi-driver-smb](https://github.com/kubernetes-csi/csi-driver-smb):** Mounts macOS SMB shares (e.g., scanner/printer drop folder for Papra) into pods.
- **[aws/amazon-eks-pod-identity-webhook](https://github.com/aws/amazon-eks-pod-identity-webhook):** Enables AWS IAM Roles for Service Accounts (IRSA) using an S3-hosted OIDC/JWKS endpoint.

## 🌐 How Networking Works

In plain terms: **every pod and LoadBalancer service gets a real IP address that the home router knows how to reach—without an overlay network (no VXLAN/Geneve encapsulation).**

### 1. Address Spaces

| Network | CIDR / Range | Purpose | Routable on LAN? |
| :--- | :--- | :--- | :--- |
| **Home LAN (`DEFAULT`)** | `192.168.0.0/19` | Physical devices, Mac host, and `zelic-k8s` VM | Yes (native L2) |
| **K8s LoadBalancer Pool** | `192.168.40.10` – `192.168.40.250` (`/24`) | External IPs for `LoadBalancer` services (`cilium-ingress`, etc.) | Yes (via BGP) |
| **K8s Pod CIDR** | `192.168.44.0/22` | Individual pod IPs (`192.168.44.0` – `192.168.47.255`) | Yes (via BGP) |
| **K8s ClusterIP CIDR** | `10.43.0.0/16` | Internal-only virtual IPs for `*.svc.cluster.local` DNS | No (in-cluster eBPF) |

### 2. Bridged VM & BGP Peering (No Overlay)

Because the `zelic-k8s` VM uses **bridged networking** on the Mac's Ethernet interface, it sits directly on the home LAN (`192.168.0.0/19`) just like any other computer.

K3s runs with Flannel disabled (`--flannel-backend=none`), and **Cilium** handles all networking:
- **Native Routing:** Pods talk directly using their `192.168.44.0/22` IPs without wrapping packets inside overlay tunnels.
- **BGP with UniFi:** Cilium (`AS 64513`) opens a BGP session with the UniFi Cloud Gateway Max (`AS 64512`) and automatically advertises:
  1. `192.168.44.0/22` (where all pods live)
  2. `/32` routes for any `LoadBalancer` service IPs in `192.168.40.10–250` (such as `cilium-ingress` at `192.168.40.11`)

```mermaid
flowchart LR
    subgraph LAN["Home LAN (192.168.0.0/19)"]
        GW["UniFi Gateway (AS 64512)<br/>192.168.0.1"]
        Mac["Mac Mini Host<br/>UTM Apple Virtualization (Bridged)"]
    end

    subgraph VM["zelic-k8s VM (K3s + Cilium, AS 64513)"]
        Cilium["Cilium eBPF + Envoy<br/>LoadBalancer: 192.168.40.11"]
        Pods["Pods (Native Routing)<br/>192.168.44.0/22"]
        HA["Home Assistant<br/>(hostNetwork + ClusterFirstWithHostNet)"]
    end

    Mac --> VM
    Cilium <-->|"BGP (TCP 179)<br/>Advertises 192.168.40.0/24 & 192.168.44.0/22"| GW
    Cilium --> Pods
```

> [!NOTE]
> Because `zelic-k8s` shares the `192.168.0.0/19` L2 subnet with other home LAN devices, direct TCP connections from same-subnet hosts to pod/LB IPs can hit asymmetric routing through `192.168.0.1` unless those hosts have a static route for `192.168.40.0/24` and `192.168.44.0/22` pointing to the VM's LAN IP. Devices on other VLANs or VPNs route symmetrically through the UniFi gateway automatically.

### 3. External Access (Cloudflare Tunnel + Cilium Ingress)

Services aren't exposed via router port-forwarding. Instead, `cloudflared` runs inside the cluster, opens an outbound QUIC tunnel to Cloudflare, and forwards `*.zelic.io` traffic to `cilium-ingress.kube-system.svc:80`.

```mermaid
flowchart LR
    User["User / Browser"] -->|"HTTPS (*.zelic.io)"| CF["Cloudflare Edge + Zero Trust Access"]
    CF <-->|"Outbound QUIC Tunnel"| Tunnel["cloudflared Pod"]
    Tunnel -->|"HTTP"| Ingress["Cilium Ingress (Envoy)<br/>cilium-ingress.kube-system.svc:80"]
    Ingress -->|"ArgoCD / Papra / HA / PoolController"| Apps["Backend Pods"]
```

### 4. Local Discovery, Storage & AWS IRSA

- **Home Assistant (`hostNetwork: true` + `dnsPolicy: ClusterFirstWithHostNet`):** Shares the VM's bridged LAN interface so Apple HomeKit (`mDNS` / port `21065`) and local IoT discovery work on the LAN, while still resolving internal cluster DNS (`mosquitto.mqtt.svc.cluster.local`, `nodejs-poolcontroller.home-assistant.svc.cluster.local`).
- **Papra Document Ingestion:** A scanner/printer uploads to a macOS SMB share, which `csi-driver-smb` mounts into Papra's `/app/ingestion` folder, and Papra stores processed documents in S3 using **IRSA** (no static AWS keys in the cluster).

## Hardware

| Component | Details |
| :--- | :--- |
| **Host** | Mac Mini (Apple Silicon) running macOS + UTM (`Virtualization.framework`) |
| **Kubernetes Node** | `zelic-k8s` VM (Ubuntu 24.04 ARM64, 4 vCPU, 6 GB RAM, bridged `en0`) |
| **Router / Gateway** | UniFi Cloud Gateway Max (`UCGMAX`) with BGP enabled |

## DNS & Zero Trust

- **DNS:** Hosted on Cloudflare. `external-dns` watches `Ingress` and `Service` resources and updates `zelic.io` (proxied) and `internal.zelic.io` records automatically.
- **Zero Trust:** [Cloudflare Zero-Trust Operator](https://github.com/bojanzelic/cloudflare-zero-trust-operator) reconciles `CloudflareAccessApplication`, `CloudflareAccessGroup`, and `CloudflareServiceToken` CRDs so every exposed app is protected by Cloudflare Access.
