# Troubleshooting

Common issues and solutions for the Keysight Test Automation Suite.

## Connection Issues

**Ansible connectivity problems:**
```bash
# Test connectivity
ansible all -i ~/hosts.yml -m ping
ping pi-node-01.yourtailnet.ts.net

# Check Tailscale
tailscale status
sudo systemctl restart tailscaled

# Regenerate inventory
./ansible/generate_inventory.sh
```

## Test Execution Issues

**Runner registration fails:**
```bash
# Manual registration
cd ~/runner_1
./tap runner register --url https://test-automation.pw.keysight.com \
                      --registrationToken "$REG_TOKEN"

# Check connectivity
curl -I https://test-automation.pw.keysight.com
```

**Tests don't start:**
```bash
# Check processes and logs
pgrep -f tap
tail -f ~/runner_1/runner.log
ls -la ~/runner_*
```

**Port conflicts:**
```bash
# Find port usage
ss -tulpn | grep 201

# Clean up
./test-scripts/runnerScript.sh stop
pkill -f OPENTAP_RUNNER_SERVER_PORT
```

## Performance Issues

**High resource usage:**
```bash
# Monitor resources
top -u pi
free -h
df -h

# Reduce runner count or clean up
ansible-playbook -i ~/hosts.yml ansible/run_cleanup_metrics.yml \
  --extra-vars "days_old=3"
```

## Git Issues

**Repository sync problems:**
```bash
cd ~/KeysightTestAutomation
git stash
git reset --hard HEAD
git pull
```

## Network Issues

**Tailscale problems:**
```bash
tailscale status
sudo systemctl restart tailscaled
sudo tailscale up --authkey YOUR_AUTH_KEY
```

**Firewall blocking:**
```bash
sudo ufw allow 20110:20220/tcp
```

## Authentication Issues

**Vault problems:**
```bash
ansible-vault view group_vars/all/vault.yml
echo "vault_password" > ~/.vault_pass
chmod 600 ~/.vault_pass
```

**SSH key issues:**
```bash
ssh-add ~/.ssh/id_ed25519
ssh -v pi@pi-node-01.yourtailnet.ts.net
```

## Debug Commands

**System status:**
```bash
systemctl status tailscaled
df -h && free -h
pgrep -f tap
```

**Verbose Ansible:**
```bash
ansible-playbook -i ~/hosts.yml playbook.yml -vvv
```

## Emergency Recovery

**Complete reset:**
```bash
./test-scripts/runnerScript.sh stop
rm -rf ~/runner_* ~/KeysightTestAutomation/metrics/*
curl -sSL https://raw.githubusercontent.com/KeatonShawhan/KeysightTestAutomation/main/test-scripts/ansible_bootstrap.sh | bash
```