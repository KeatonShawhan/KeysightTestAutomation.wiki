<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Test Scenarios</h1>
<p>Five built-in scenarios target common performance and reliability testing requirements.</p>
<h2>9 AM Monday Scenario</h2>
<p><strong>Purpose:</strong> Peak-load simulation mimicking Monday morning login surge.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Wave-based execution (20%, 30%, 50% of runners)</li>
<li>Staggered timing between waves</li>
<li>Optional Cypress login simulation</li>
<li>Random runner selection per wave</li>
</ul>
<p><strong>Usage:</strong></p>
<pre><code class="language-bash">ansible-playbook -i ~/hosts.yml ansible/run_9am_monday.yml \
  --extra-vars "runners=10 test_plan=/custom/Morning.TapPlan"

# Direct script execution
./test-scripts/9am_monday_hybrid.sh 5 Baseline.TapPlan TOKEN true 3
</code></pre>
<p><strong>Outputs:</strong> Progressive load charts, per-wave metrics, login statistics, resource utilization trends.</p>
<hr>
<h2>Active Lab Scenario</h2>
<p><strong>Purpose:</strong> Continuous activity benchmark for sustained load testing.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Configurable duration (default 300s)</li>
<li>Random 5-30s intervals between runs</li>
<li>Parallel independent execution</li>
<li>Cumulative performance metrics</li>
</ul>
<p><strong>Usage:</strong></p>
<pre><code class="language-bash">ansible-playbook -i ~/hosts.yml ansible/run_active_lab.yml \
  --extra-vars "simulation_time=600 runners=8"

# Direct script execution
./test-scripts/active_lab.sh 5 120 Baseline.TapPlan TOKEN
</code></pre>
<p><strong>Outputs:</strong> Run counts per runner, average execution times, sustained load resource profiles.</p>
<hr>
<h2>Network Outage Scenario</h2>
<p><strong>Purpose:</strong> Network resilience and recovery testing.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Controlled disruption via process suspension (SIGSTOP/SIGCONT)</li>
<li>Configurable pre-outage runtime and outage duration</li>
<li>Recovery performance analysis</li>
<li>Error rate comparison</li>
</ul>
<p><strong>Usage:</strong></p>
<pre><code class="language-bash">ansible-playbook -i ~/hosts.yml ansible/run_network_outage.yml \
  --extra-vars "runtime_before_outage=180 outage_duration=30"

# Direct script execution
./test-scripts/network_outage.sh 5 300 60 Baseline.TapPlan TOKEN
</code></pre>
<p><strong>Outputs:</strong> Recovery time metrics, error rates, throughput impact analysis.</p>
<hr>
<h2>Noisy Neighbors Scenario</h2>
<p><strong>Purpose:</strong> Resource contention analysis with concurrent runners.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Two-phase testing (baseline vs concurrent)</li>
<li>Performance degradation calculation</li>
<li>Resource utilization comparison</li>
<li>Statistical analysis (min/max/average)</li>
</ul>
<p><strong>Usage:</strong></p>
<pre><code class="language-bash"># Script-only execution (minimum 2 runners)
./test-scripts/noisyNeighbors.sh 5 Baseline.TapPlan TOKEN
</code></pre>
<p><strong>Outputs:</strong> Baseline vs concurrent performance, slowdown percentages, resource contention metrics.</p>
<hr>
<h2>Cleanup Scenario</h2>
<p><strong>Purpose:</strong> Automated metrics and log cleanup.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Configurable retention period (default 7 days)</li>
<li>Parallel execution across all nodes</li>
<li>Safe deletion of test-generated data only</li>
<li>Storage reclamation reporting</li>
</ul>
<p><strong>Usage:</strong></p>
<pre><code class="language-bash">ansible-playbook -i ~/hosts.yml ansible/run_cleanup_metrics.yml \
  --extra-vars "days_old=14"

# Direct script execution
./test-scripts/cleanup_metrics.sh 7
</code></pre>
<hr>
<h2>Scenario Comparison</h2>

Scenario | Purpose | Duration | Key Metrics
-- | -- | -- | --
9 AM Monday | Peak load simulation | 5-10 min | Wave performance, login rates
Active Lab | Sustained activity | 5-60 min | Continuous load, run counts
Network Outage | Resilience testing | 10-15 min | Recovery time, error rates
Noisy Neighbors | Resource contention | 10-20 min | Performance degradation
Cleanup | Maintenance | <5 min | Storage reclaimed


<h2>Custom Scenarios</h2>
<p>Copy existing scripts and modify execution patterns, timing, and metrics collection as needed. All scenarios use the same infrastructure and metrics collection framework.</p></body></html><!--EndFragment-->
</body>
</html>