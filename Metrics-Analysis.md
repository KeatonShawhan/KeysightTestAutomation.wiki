# Metrics & Analysis

Performance data collection, storage, and analysis for test automation results.

## Collected Metrics

**System Resources:** CPU usage (per-core and aggregate), memory (total/used/available/swap), disk I/O (read/write KB/s), network (RX/TX bytes, connection states), load average

**Test Execution:** Individual test runtimes, throughput, success/failure counts, wave performance

## Data Storage

**Per-node during execution:**
```
~/KeysightTestAutomation/metrics/<scenario>_<timestamp>/
├── resource_usage.log
├── cpu_cores.log
├── memory_detailed.log
├── network_connections.log
└── runner*_metrics.log
```

**Controller after aggregation:**
```
/tmp/metrics_dump/<timestamp>/
├── <hostname>_resource_usage.log
└── influxdump_<timestamp>.lp
```

## Data Formats

**Resource usage (CSV):**
```csv
timestamp,cpu_percent,memory_kb,disk_io_read_kb,disk_io_write_kb,network_rx_bytes,network_tx_bytes,load_avg
1638360000,45.2,2048576,1024,512,1048576,524288,1.25
```

**Runner metrics:**
```
runner_id=1,wave=wave1,start=1638360000.123,end=1638360045.456,runtime=45.333
```

**InfluxDB line protocol:**
```
pi_resources,host=pi-node-01 cpu_percent=45.2,memory_kb=2048576 1638360000000000000
```

## Automatic Analysis

When gnuplot is available, charts are generated automatically:
- CPU usage over time
- Memory utilization trends
- Load average plots
- Network traffic graphs
- CPU core heatmaps

Summary reports include baseline vs concurrent performance, statistical analysis (min/max/average), and system resource statistics.

## Manual Analysis

**CPU average:**
```bash
awk -F',' 'NR>1 {sum+=$2} END {print sum/NR}' resource_usage.log
```

**Peak memory:**
```bash
awk -F',' 'NR>1 {if($3>max) max=$3} END {print max/1024 " MB"}' resource_usage.log
```

**Generate plots:**
```bash
gnuplot -e "set terminal png; set output 'cpu.png'; \
           plot 'resource_usage.log' using 1:2 with lines"
```

## Performance Troubleshooting

| Issue | Solution |
|-------|----------|
| **High CPU** | Check runner count, inspect heavy test steps |
| **Memory pressure** | Monitor swap usage, reduce runner count |
| **Network issues** | Check bandwidth, inspect connection states |
| **Disk I/O waits** | Verify free space, reduce logging volume |