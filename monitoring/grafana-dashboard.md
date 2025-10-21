# Grafana Dashboard Configuration for Cargo Tracker

## Step 1: Access Grafana

```bash
# Get Grafana admin password
kubectl get secret -n monitoring prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo

# Port forward Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80

# Access at: http://localhost:3000
# Username: admin
# Password: (from the command above)
```

## Step 2: Add Prometheus Data Source

1. Go to Configuration → Data Sources
2. Click "Add data source"
3. Select Prometheus
4. URL: `http://prometheus-kube-prometheus-prometheus.monitoring:9090`
5. Click "Save & Test"

## Step 3: Create Cargo Tracker Dashboard

### Dashboard JSON Configuration

```json
{
  "dashboard": {
    "title": "Cargo Tracker Monitoring",
    "tags": ["cargo-tracker", "jee", "kubernetes"],
    "timezone": "browser",
    "panels": [
      {
        "title": "Pod Status",
        "type": "stat",
        "targets": [
          {
            "expr": "sum(up{job=\"cargo-tracker\"})"
          }
        ],
        "gridPos": {"h": 8, "w": 6, "x": 0, "y": 0}
      },
      {
        "title": "CPU Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(container_cpu_usage_seconds_total{namespace=\"default\",pod=~\"cargo-tracker.*\"}[5m])"
          }
        ],
        "gridPos": {"h": 8, "w": 9, "x": 6, "y": 0}
      },
      {
        "title": "Memory Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "container_memory_usage_bytes{namespace=\"default\",pod=~\"cargo-tracker.*\"}"
          }
        ],
        "gridPos": {"h": 8, "w": 9, "x": 15, "y": 0}
      },
      {
        "title": "Request Rate",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_requests_seconds_count{application=\"cargo-tracker\"}[5m])"
          }
        ],
        "gridPos": {"h": 8, "w": 12, "x": 0, "y": 8}
      },
      {
        "title": "Average Response Time",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(http_server_requests_seconds_sum{application=\"cargo-tracker\"}[5m]) / rate(http_server_requests_seconds_count{application=\"cargo-tracker\"}[5m])"
          }
        ],
        "gridPos": {"h": 8, "w": 12, "x": 12, "y": 8}
      }
    ]
  }
}
```

## Step 4: Key Panels to Create

### Panel 1: Application Availability
- **Type:** Stat
- **Query:** `up{job="cargo-tracker"}`
- **Description:** Shows if the application is up (1) or down (0)

### Panel 2: CPU Usage per Pod
- **Type:** Time series graph
- **Query:** 
  ```promql
  rate(container_cpu_usage_seconds_total{namespace="default",pod=~"cargo-tracker.*"}[5m]) * 100
  ```
- **Unit:** Percent (0-100)
- **Description:** CPU usage percentage for each pod

### Panel 3: Memory Usage per Pod
- **Type:** Time series graph
- **Query:** 
  ```promql
  container_memory_usage_bytes{namespace="default",pod=~"cargo-tracker.*"} / 1024 / 1024
  ```
- **Unit:** Megabytes
- **Description:** Memory consumption in MB

### Panel 4: Pod Count
- **Type:** Stat
- **Query:** 
  ```promql
  count(kube_pod_status_phase{namespace="default",pod=~"cargo-tracker.*",phase="Running"})
  ```
- **Description:** Number of running pods

### Panel 5: HTTP Request Rate
- **Type:** Graph
- **Query:** 
  ```promql
  rate(http_server_requests_seconds_count{application="cargo-tracker"}[5m])
  ```
- **Unit:** requests/sec
- **Description:** Incoming HTTP requests per second

### Panel 6: Average Response Time
- **Type:** Graph
- **Query:** 
  ```promql
  rate(http_server_requests_seconds_sum{application="cargo-tracker"}[5m]) / 
  rate(http_server_requests_seconds_count{application="cargo-tracker"}[5m])
  ```
- **Unit:** seconds
- **Description:** Average HTTP response time
- **Alert:** Set alert when > 2 seconds

### Panel 7: JVM Memory Usage
- **Type:** Graph
- **Query:** 
  ```promql
  jvm_memory_used_bytes{application="cargo-tracker"}
  ```
- **Unit:** Bytes
- **Description:** JVM heap and non-heap memory usage

### Panel 8: Active Threads
- **Type:** Stat
- **Query:** 
  ```promql
  jvm_threads_current{application="cargo-tracker"}
  ```
- **Description:** Number of active JVM threads

### Panel 9: Database Connections
- **Type:** Graph
- **Query:** 
  ```promql
  hikaricp_connections_active{application="cargo-tracker"}
  ```
- **Description:** Active database connections

### Panel 10: Error Rate
- **Type:** Graph
- **Query:** 
  ```promql
  rate(http_server_requests_seconds_count{application="cargo-tracker",status=~"5.."}[5m])
  ```
- **Description:** HTTP 5xx errors per second

## Step 5: KPI Recommendations

### Primary KPI: **Application Availability**
- **Metric:** `up{job="cargo-tracker"}`
- **Target:** 99.9% uptime
- **Why:** This is the most critical metric as it shows if the service is accessible

### Secondary KPIs:

1. **Average Response Time**
   - Target: < 500ms
   - Alert: > 2 seconds

2. **Memory Usage**
   - Target: < 80% of limit
   - Alert: > 90%

3. **CPU Usage**
   - Target: < 70%
   - Alert: > 85%

4. **Error Rate**
   - Target: < 0.1%
   - Alert: > 1%

5. **Request Rate**
   - Monitor for unusual spikes or drops

## Step 6: Alert Configuration

### Critical Alerts:
1. Application down for > 2 minutes
2. Memory usage > 95%
3. Error rate > 5%

### Warning Alerts:
1. Response time > 2 seconds for 5 minutes
2. CPU usage > 80% for 10 minutes
3. Memory usage > 85% for 5 minutes

## Step 7: Dashboard Export

Save this dashboard and export it as JSON for your report:
1. Click the dashboard settings (gear icon)
2. Click "JSON Model"
3. Copy the JSON
4. Save to file: `grafana-dashboard-cargo-tracker.json`

## Step 8: Screenshots for Report

Capture screenshots showing:
1. Overall dashboard view
2. CPU usage panel during load
3. Memory usage trends
4. Request rate during peak hours
5. Alert configuration
6. Response time metrics
