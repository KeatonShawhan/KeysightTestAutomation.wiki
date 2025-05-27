# Ansible Automation Guide

Orchestrate test execution across Raspberry Pi clusters with automated inventory management, parallel execution, and metrics aggregation.

## Inventory Management

Generate inventory from Tailscale-tagged nodes:

```bash
./ansible/generate_inventory.sh
# Creates ~/hosts.yml with all farmslug-tagged Pis
```

## Playbook Execution

### 9 AM Monday Scenario
```bash
ansible-playbook -i ~/hosts.yml ansible/run_9am_monday.yml \
  --extra-vars "runners=3 test_plan=Baseline.TapPlan reg_token=YOUR_TOKEN"
```

### Active Lab Scenario
```bash
ansible-playbook -i ~/hosts.yml ansible/run_active_lab.yml \
  --extra-vars "simulation_time=300 runners=3 test_plan=Baseline.TapPlan reg_token=YOUR_TOKEN"
```

### Network Outage Scenario
```bash
ansible-playbook -i ~/hosts.yml ansible/run_network_outage.yml \
  --extra-vars "runtime_before_outage=300 outage_duration=60 runners=3 test_plan=Baseline.TapPlan reg_token=YOUR_TOKEN"
```

### Cleanup
```bash
ansible-playbook -i ~/hosts.yml ansible/run_cleanup_metrics.yml \
  --extra-vars "days_old=7"
```

## Configuration

### Ansible Vault
```bash
ansible-vault create group_vars/all/vault.yml
```

Vault contents:
```yaml
vault_reg_token: "your-registration-token"
```

Reference in playbooks:
```yaml
reg_token: "{{ vault_reg_token }}"
```

### SSH Configuration
```ini
# ~/.ssh/config
Host *.ts.net
    User pi
    IdentityFile ~/.ssh/id_ed25519
    StrictHostKeyChecking no
```

## Execution Workflow

1. **Preparation** - Stash local changes, pull latest code
2. **Deployment** - Launch test scripts on all nodes asynchronously
3. **Monitoring** - Track progress and wait for completion
4. **Collection** - Fetch logs and metrics from every node
5. **Aggregation** - Consolidate data into InfluxDB line protocol

## Troubleshooting

**Test connectivity:**
```bash
ansible all -i ~/hosts.yml -m ping
```

**Verbose execution:**
```bash
ansible-playbook -i ~/hosts.yml playbook.yml -v
```

**Single node testing:**
```bash
ansible-playbook -i ~/hosts.yml playbook.yml --limit pi-node-01
```

## Best Practices

- Verify connectivity before large runs
- Store all secrets in Ansible Vault
- Start with small runner counts for validation
- Monitor system resources during execution
- Rotate registration tokens regularly