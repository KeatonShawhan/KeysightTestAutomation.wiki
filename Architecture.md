# System Architecture

Three-tier distributed test automation platform with Ansible orchestration and Tailscale mesh networking.

## Architecture Overview

| Tier | Components | Responsibilities |
|------|------------|------------------|
| **Control** | Ansible controller, dynamic inventory, metrics aggregator | Orchestration, discovery, reporting |
| **Execution** | Raspberry Pi cluster, OpenTAP runners, resource monitors | Distributed test execution, telemetry |
| **Data** | Local metrics stores, central aggregator, export pipelines | Data persistence, consolidation, visualization |

## Core Components

### Ansible Controller
- Central orchestration hub
- Executes playbooks and manages secrets
- Aggregates metrics from all nodes

### Raspberry Pi Nodes
- **Hardware:** Pi 4 (8GB+ recommended)
- **OS:** Ubuntu/Debian aarch64
- **Networking:** Tailscale mesh with MagicDNS
- **Services:** OpenTAP runners, resource monitors, SSH

### OpenTAP Runners
- **Ports:** 20110-20220 (unique per runner)
- **Isolation:** Separate working directories and configurations
- **Lifecycle:** Template-driven deployment with auto-registration
- **Metrics:** Per-runner performance and resource tracking

## Network Architecture

### Tailscale Mesh
- Zero-config encrypted overlay network
- MagicDNS resolution (`<hostname>.ts.net`)
- Tag-based grouping (`tag:farmslug`)

### Port Allocation
| Service | Port(s) | Purpose |
|---------|---------|---------|
| OpenTAP Runner | 20110-20220 | Test execution endpoints |
| SSH | 22 | Ansible connectivity |
| Tailscale WireGuard | 41641 | Mesh traffic |

## Data Flow

### Test Execution Sequence
1. **Initiate** - Controller starts playbook
2. **Prepare** - Nodes stop existing runners, pull latest code
3. **Deploy** - Spawn and register new runners
4. **Execute** - Scenario logic drives test execution
5. **Collect** - Stream metrics locally on each node
6. **Aggregate** - Controller gathers all performance data
7. **Report** - Generate consolidated summaries and visualizations

### Metrics Architecture
```
Pi Node 1          Pi Node 2          Pi Node N
├─ Runner Metrics  ├─ Runner Metrics  ├─ Runner Metrics
└─ System Metrics  └─ System Metrics  └─ System Metrics
         │                   │                   │
         └─────────────┬─────────────┬───────────┘
                       ▼
                Ansible Controller
                ├─ Aggregated Metrics
                └─ InfluxDB Export
```

## Security

| Component | Implementation |
|-----------|----------------|
| **Authentication** | Ed25519 SSH keys, distributed by bootstrap |
| **Secrets** | Ansible Vault for tokens and API keys |
| **Network** | Tailscale ACLs, device auth, end-to-end encryption |
| **Isolation** | Port scoping, per-runner process separation |

## Monitoring

### System Metrics
- CPU (per-core and aggregate)
- Memory usage and pressure
- Disk I/O rates
- Network RX/TX

### Application Metrics
- Test execution times and status
- Runner health and availability
- Queue depths and failure counts

### Visualization
- Real-time dashboards via Grafana
- Historical analysis for capacity planning
- Automated chart generation with gnuplot

## Deployment Patterns

- **Standard:** Single controller with multiple Pi nodes
- **High Availability:** Multiple controllers sharing inventory
- **Hybrid:** Mix of on-premises and cloud runners

## Scalability

- **Horizontal scaling:** Add nodes → automatic inventory updates
- **Resource limits:** Bounded by per-node RAM/CPU capacity
- **Cleanup:** Automated removal of old metrics and logs

## Failure Recovery

| Category | Examples | Recovery |
|----------|----------|----------|
| **Network** | Partition, DNS failure | Auto-reconnect, manual intervention |
| **Resource** | OOM, disk full | Auto-cleanup, horizontal scaling |
| **Service** | Runner crash, token expiry | Process restart, re-registration |