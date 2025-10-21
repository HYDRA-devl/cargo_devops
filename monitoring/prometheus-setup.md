# Prometheus Configuration for Cargo Tracker Monitoring

## Step 1: Install Prometheus using Helm

```bash
# Add Prometheus Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Create monitoring namespace
kubectl create namespace monitoring

# Install Prometheus
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.serviceMonitorSelectorNilUsesHelmValues=false
```

## Step 2: Create ServiceMonitor for Cargo Tracker

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: cargo-tracker-metrics
  namespace: monitoring
  labels:
    app: cargo-tracker
spec:
  selector:
    matchLabels:
      app: cargo-tracker
  endpoints:
  - port: http
    path: /metrics
    interval: 30s
```

## Step 3: Access Prometheus UI

```bash
# Port forward Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090

# Access at: http://localhost:9090
```

## Step 4: Key Metrics to Monitor

### Application Metrics:
- `up{job="cargo-tracker"}` - Application availability
- `jvm_memory_used_bytes` - JVM memory usage
- `jvm_threads_current` - Active threads
- `http_server_requests_seconds_count` - Request count
- `http_server_requests_seconds_sum` - Total response time

### Kubernetes Metrics:
- `container_cpu_usage_seconds_total` - CPU usage
- `container_memory_usage_bytes` - Memory usage
- `kube_pod_status_phase` - Pod status
- `kube_deployment_status_replicas_available` - Available replicas

## Step 5: Sample Prometheus Queries

```promql
# CPU Usage per Pod
rate(container_cpu_usage_seconds_total{namespace="default",pod=~"cargo-tracker.*"}[5m])

# Memory Usage per Pod
container_memory_usage_bytes{namespace="default",pod=~"cargo-tracker.*"}

# Request Rate
rate(http_server_requests_seconds_count{application="cargo-tracker"}[5m])

# Average Response Time
rate(http_server_requests_seconds_sum{application="cargo-tracker"}[5m]) / 
rate(http_server_requests_seconds_count{application="cargo-tracker"}[5m])

# Pod Availability
up{job="cargo-tracker"}
```

## Step 6: Configure Alerts

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: cargo-tracker-alerts
  namespace: monitoring
spec:
  groups:
  - name: cargo-tracker
    interval: 30s
    rules:
    - alert: CargoTrackerDown
      expr: up{job="cargo-tracker"} == 0
      for: 2m
      labels:
        severity: critical
      annotations:
        summary: "Cargo Tracker is down"
        description: "Cargo Tracker has been down for more than 2 minutes"
    
    - alert: HighMemoryUsage
      expr: container_memory_usage_bytes{pod=~"cargo-tracker.*"} / container_spec_memory_limit_bytes{pod=~"cargo-tracker.*"} > 0.9
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "High memory usage"
        description: "Pod {{ $labels.pod }} memory usage is above 90%"
    
    - alert: HighCPUUsage
      expr: rate(container_cpu_usage_seconds_total{pod=~"cargo-tracker.*"}[5m]) > 0.8
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "High CPU usage"
        description: "Pod {{ $labels.pod }} CPU usage is above 80%"
    
    - alert: SlowResponseTime
      expr: |
        rate(http_server_requests_seconds_sum[5m]) / 
        rate(http_server_requests_seconds_count[5m]) > 2
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Slow response time"
        description: "Average response time is above 2 seconds"
```
