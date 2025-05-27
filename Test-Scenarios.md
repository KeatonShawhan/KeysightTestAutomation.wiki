# Test Scenarios

Five built-in scenarios target common performance and reliability testing requirements.

## 9 AM Monday Scenario

**Purpose:** Peak-load simulation mimicking Monday morning login surge.

**Features:**
- Wave-based execution (20%, 30%, 50% of runners)
- Staggered timing between waves
- Optional Cypress login simulation
- Random runner selection per wave

**Usage:**
```bash
ansible-playbook -i ~/hosts.yml ansible/run_9am_monday.yml \
  --extra-vars "runners=10 test_plan=/custom/Morning.TapPlan"

# Direct script execution
./test-scripts/9am_monday_hybrid.sh 5 Baseline.TapPlan TOKEN true 3
```

**Outputs:** Progressive load charts, per-wave metrics, login statistics, resource utilization trends.

---

## Active Lab Scenario

**Purpose:** Continuous activity benchmark for sustained load testing.

**Features:**
- Configurable duration (default 300s)
- Random 5-30s intervals between runs
- Parallel independent execution
- Cumulative performance metrics

**Usage:**
```bash
ansible-playbook -i ~/hosts.yml ansible/run_active_lab.yml \
  --extra-vars "simulation_time=600 runners=8"

# Direct script execution
./test-scripts/active_lab.sh 5 120 Baseline.TapPlan TOKEN
```

**Outputs:** Run counts per runner, average execution times, sustained load resource profiles.

---

## Network Outage Scenario

**Purpose:** Network resilience and recovery testing.

**Features:**
- Controlled disruption via process suspension (SIGSTOP/SIGCONT)
- Configurable pre-outage runtime and outage duration
- Recovery performance analysis
- Error rate comparison

**Usage:**
```bash
ansible-playbook -i ~/hosts.yml ansible/run_network_outage.yml \
  --extra-vars "runtime_before_outage=180 outage_duration=30"

# Direct script execution
./test-scripts/network_outage.sh 5 300 60 Baseline.TapPlan TOKEN
```

**Outputs:** Recovery time metrics, error rates, throughput impact analysis.

---

## Noisy Neighbors Scenario

**Purpose:** Resource contention analysis with concurrent runners.

**Features:**
- Two-phase testing (baseline vs concurrent)
- Performance degradation calculation
- Resource utilization comparison
- Statistical analysis (min/max/average)

**Usage:**
```bash
# Script-only execution (minimum 2 runners)
./test-scripts/noisyNeighbors.sh 5 Baseline.TapPlan TOKEN
```

**Outputs:** Baseline vs concurrent performance, slowdown percentages, resource contention metrics.

---

## Cleanup Scenario

**Purpose:** Automated metrics and log cleanup.

**Features:**
- Configurable retention period (default 7 days)
- Parallel execution across all nodes
- Safe deletion of test-generated data only
- Storage reclamation reporting

**Usage:**
```bash
ansible-playbook -i ~/hosts.yml ansible/run_cleanup_metrics.yml \
  --extra-vars "days_old=14"

# Direct script execution
./test-scripts/cleanup_metrics.sh 7
```

---

## Scenario Comparison

| Scenario | Purpose | Duration | Key Metrics |
|----------|---------|----------|-------------|
| 9 AM Monday | Peak load simulation | 5-10 min | Wave performance, login rates |
| Active Lab | Sustained activity | 5-60 min | Continuous load, run counts |
| Network Outage | Resilience testing | 10-15 min | Recovery time, error rates |
| Noisy Neighbors | Resource contention | 10-20 min | Performance degradation |
| Cleanup | Maintenance | <5 min | Storage reclaimed |

## Custom Scenarios

Copy existing scripts and modify execution patterns, timing, and metrics collection as needed. All scenarios use the same infrastructure and metrics collection framework.