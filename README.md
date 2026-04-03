# Nebula Mesh VPN — Kubernetes DaemonSet (Helm Chart)

Joins every node in a Kubernetes/OpenShift cluster to a [Nebula](https://github.com/slackhq/nebula) overlay mesh network. Deployed as a DaemonSet with `hostNetwork: true`, giving every pod on every node transparent routing to the Nebula mesh — no sidecars, no proxies, no NodePorts.

## How It Works

1. **Init container** downloads the Nebula binary, signs a node certificate from the CA Secret, and templates the config
2. **Main container** runs Nebula with the signed cert, creating a `neb0` TUN device on the host
3. Every pod on the node can reach Nebula mesh IPs through the host's routing table

## Architecture

```
┌─────────────────────────────────────────────────┐
│  Kubernetes Cluster                             │
│                                                 │
│  DaemonSet (one per node, hostNetwork: true)    │
│  ┌─────────────┐  ┌─────────────┐              │
│  │ init         │  │ nebula       │              │
│  │ - downloads  │→ │ - runs neb0  │              │
│  │ - signs cert │  │ - mesh route │              │
│  └─────────────┘  └──────┬──────┘              │
│                           │                     │
│  Any pod on the node:     │                     │
│  curl 10.88.0.1:9090  ───┘                     │
│  (routes via host neb0)                         │
└─────────────────────────────────────────────────┘
          │
          │ Nebula encrypted tunnel (UDP 4242)
          ▼
┌─────────────────────┐
│  Nebula Lighthouse  │
│  (external VM)      │
│  10.88.0.1          │
└─────────────────────┘
```

## Prerequisites

1. A running Nebula lighthouse (deployed via [Nebula-Ansible-Role](https://github.com/sardonicsloth/Nebula-Ansible-Role) or manually)
2. A Kubernetes Secret containing the Nebula CA cert + key:
   ```bash
   kubectl create secret generic nebula-ca -n nebula \
     --from-file=ca.crt=/path/to/ca.crt \
     --from-file=ca.key=/path/to/ca.key
   ```
3. A ConfigMap with lighthouse connection info:
   ```bash
   kubectl create configmap nebula-config -n nebula \
     --from-literal=lighthouse_public_addr=1.2.3.4:4242 \
     --from-literal=lighthouse_nebula_ip=10.88.0.1 \
     --from-literal=network_cidr=16 \
     --from-literal=ip_base=10.88.10 \
     --from-literal=ip_start=1
   ```

## Install

```bash
helm install nebula . -n nebula --create-namespace
```

Or with ArgoCD — point an Application at this chart.

## Values

| Key | Default | Description |
|-----|---------|-------------|
| `namespace` | `nebula` | Namespace for all resources |
| `openshift` | `true` | Set to `false` for vanilla k8s/k3s (skips SCC resources) |
| `nebula.version` | `1.9.5` | Nebula binary version to download |
| `nebula.image` | `debian:bookworm-slim` | Base image for init + main containers |
| `nebula.caSecret` | `nebula-ca` | Name of Secret containing `ca.crt` and `ca.key` |
| `nebula.configMap` | `nebula-config` | Name of ConfigMap with lighthouse addr and network config |
| `nebula.firewall.inbound` | allow all | Nebula firewall inbound rules |
| `nebula.firewall.outbound` | allow all | Nebula firewall outbound rules |
| `nebula.resources` | 10m/32Mi req, 100m/64Mi lim | Container resource limits |

## IP Assignment

Each node gets a deterministic Nebula IP derived from a hash of its node name, mapped to the `ip_base.X` range. The init container handles this automatically — no static IP assignment needed.

## Platform Support

**OpenShift** (default, `openshift: true`): Creates an SCC ClusterRole/ClusterRoleBinding for the `privileged` SCC, required for `hostNetwork: true` and the TUN device.

**Vanilla Kubernetes / k3s** (`openshift: false`): The SCC resources are skipped. The DaemonSet uses `privileged: true` in the security context, which k3s allows by default. For k8s clusters with PodSecurity admission, the namespace needs the `privileged` label:

```bash
kubectl label namespace nebula pod-security.kubernetes.io/enforce=privileged
```

## Tested On

- OpenShift 4.17 (ROKS on IBM Cloud) — 12 nodes, full mesh to 3 external VMs
- Should work on any Kubernetes 1.25+ or k3s (untested, contributions welcome)

## Related

- [Nebula](https://github.com/slackhq/nebula) — the mesh VPN
- [Nebula-Ansible-Role](https://github.com/sardonicsloth/Nebula-Ansible-Role) — deploy Nebula on VMs via Ansible
