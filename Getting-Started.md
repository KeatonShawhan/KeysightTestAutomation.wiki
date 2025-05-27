# Getting Started

This guide covers setup and execution of your first test with the Keysight Test Automation Suite.

## Prerequisites

**Hardware:**
- Raspberry Pi 4 (ARM64 system)
- 8GB+ RAM
- Network connectivity

**Software:**
- Ubuntu/Debian OS with systemd
- curl/wget and sudo access
- SSH connectivity between nodes

**Accounts:**
- Tailscale account with admin rights
- Keysight Test Automation Suite registration token
- GitHub repository access

## Installation

### 1. Clone Repository

```bash
git clone https://github.com/KeatonShawhan/KeysightTestAutomation.git
cd KeysightTestAutomation
```

### 2. Install Dependencies (Control Machine)

```bash
cd ks8500-auth-service
npm install
```

### 3. Bootstrap Raspberry Pi Nodes

Run on each Pi:

```bash
curl -sSL https://raw.githubusercontent.com/KeatonShawhan/KeysightTestAutomation/main/test-scripts/ansible_bootstrap.sh | bash
```

This installs Tailscale, Ansible, .NET runtime, configures SSH keys, and clones the repository.

### 4. Generate Inventory

```bash
./ansible/generate_inventory.sh
```

Creates `~/hosts.yml` with all farmslug-tagged nodes.

### 5. Configure Test Plans

Place `.TapPlan` files in `taprunner/` directory.

## Running Tests

### Basic Execution

```bash
ansible-playbook -i ~/hosts.yml ansible/run_9am_monday.yml \
  --extra-vars "runners=3 reg_token=YOUR_TOKEN"
```

### Available Scenarios

- **9am_monday.yml** - Load testing with wave-based execution
- **active_lab.yml** - Continuous random test execution
- **network_outage.yml** - Network disruption simulation
- **cleanup_metrics.yml** - Clean old test data

### Results

Results stored in `/tmp/metrics_dump/` with timestamped folders containing:
- Resource utilization (CPU, memory, network, disk I/O)
- Per-runner execution times
- System load and connection metrics
- InfluxDB line protocol dumps

## Configuration

### Playbook Variables

```yaml
vars:
  runners: 5
  test_plan: /path/to/plan.TapPlan
  reg_token: "{{ vault_token }}"
```

### Ansible Vault

```bash
ansible-vault create group_vars/all/vault.yml
```

## Troubleshooting

**Tailscale Issues:**
```bash
tailscale status
sudo systemctl restart tailscaled
```

**Connectivity:**
```bash
ansible all -i ~/hosts.yml -m ping
```

**Runner Registration:**
```bash
./tap runner register --url https://test-automation.pw.keysight.com \
                      --registrationToken YOUR_TOKEN
```