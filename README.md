# Monitoring & Logging Stack

> 🚧 **Project Under Development** | Complete observability solution with Prometheus, Grafana, and ELK Stack

## Overview

Production-ready monitoring and logging infrastructure that provides complete observability for modern applications and microservices. Features metrics collection, log aggregation, distributed tracing, and customizable alerting with beautiful dashboards.

## Stack Components

### 📊 Metrics & Monitoring
- **Prometheus** - Time-series metrics database and alerting
- **Grafana** - Visualization and dashboarding platform
- **AlertManager** - Alert routing and grouping
- **Node Exporter** - Hardware and OS metrics
- **cAdvisor** - Container metrics
- **Blackbox Exporter** - Endpoint monitoring and probes
- **Thanos** - Long-term storage and multi-cluster aggregation

### 📝 Logging
- **Elasticsearch** - Distributed search and analytics engine
- **Logstash** - Log processing pipeline
- **Kibana** - Log visualization and exploration
- **Filebeat** - Lightweight log shipper
- **Fluentd/Fluent Bit** - Unified logging layer
- **Loki** - Lightweight log aggregation (alternative to ELK)

### 🔍 Distributed Tracing
- **Jaeger** - End-to-end distributed tracing
- **Tempo** - High-scale distributed tracing backend
- **OpenTelemetry** - Vendor-neutral instrumentation
- **Zipkin** - Distributed tracing system (alternative)

### 🔔 Alerting & Notification
- **AlertManager** - Alert deduplication and routing
- **Slack Integration** - Real-time notifications
- **PagerDuty** - Incident management
- **Email Alerts** - SMTP notifications
- **Webhook Handlers** - Custom integrations

### 📈 Application Performance Monitoring (APM)
- **Grafana APM** - Application traces and metrics correlation
- **Custom Metrics** - Application-specific instrumentation
- **SLO/SLI Tracking** - Service level objectives monitoring
- **Error Tracking** - Exception and error aggregation

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Applications Layer                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │  App 1   │  │  App 2   │  │  App 3   │                  │
│  │ (Metrics)│  │  (Logs)  │  │ (Traces) │                  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘                  │
└───────┼─────────────┼─────────────┼────────────────────────┘
        │             │             │
        ▼             ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│                  Collection Layer                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │Prometheus│  │ Filebeat │  │ Jaeger   │                  │
│  │ Scraper  │  │/Fluentd  │  │ Agent    │                  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘                  │
└───────┼─────────────┼─────────────┼────────────────────────┘
        │             │             │
        ▼             ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│                   Storage Layer                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                  │
│  │Prometheus│  │Elasticsearch│ │ Jaeger   │                │
│  │  TSDB    │  │   Index   │  │ Backend  │                 │
│  │ (Thanos) │  │           │  │ (Cassandra)│               │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘                  │
└───────┼─────────────┼─────────────┼────────────────────────┘
        │             │             │
        ▼             ▼             ▼
┌─────────────────────────────────────────────────────────────┐
│               Visualization Layer                            │
│  ┌──────────────────────────────────────────┐               │
│  │           Grafana Unified UI              │               │
│  │  • Metrics Dashboards                     │               │
│  │  • Log Exploration (via Elasticsearch)    │               │
│  │  • Trace Visualization (via Jaeger)       │               │
│  │  • Alerts & Notifications                 │               │
│  └──────────────────────────────────────────┘               │
│  ┌──────────┐                                                │
│  │  Kibana  │ (Alternative for Logs)                        │
│  └──────────┘                                                │
└─────────────────────────────────────────────────────────────┘
```

## Repository Structure

```
monitoring-logging-stack/
├── docker-compose/
│   ├── docker-compose.yml          # Complete stack
│   ├── prometheus.yml              # Prometheus only
│   ├── elk.yml                     # ELK stack only
│   └── jaeger.yml                  # Tracing only
├── kubernetes/
│   ├── prometheus/
│   │   ├── prometheus-deployment.yaml
│   │   ├── prometheus-config.yaml
│   │   └── alerting-rules.yaml
│   ├── grafana/
│   │   ├── grafana-deployment.yaml
│   │   └── dashboards/
│   ├── elasticsearch/
│   │   ├── statefulset.yaml
│   │   └── service.yaml
│   ├── logstash/
│   │   └── configmap.yaml
│   ├── kibana/
│   │   └── deployment.yaml
│   └── jaeger/
│       └── all-in-one.yaml
├── prometheus/
│   ├── prometheus.yml              # Main config
│   ├── alerts/
│   │   ├── system-alerts.yml
│   │   ├── application-alerts.yml
│   │   └── custom-alerts.yml
│   └── rules/
│       └── recording-rules.yml
├── grafana/
│   ├── dashboards/
│   │   ├── system-overview.json
│   │   ├── application-metrics.json
│   │   ├── kubernetes-cluster.json
│   │   ├── nginx-ingress.json
│   │   └── database-monitoring.json
│   ├── datasources/
│   │   ├── prometheus.yaml
│   │   ├── elasticsearch.yaml
│   │   └── jaeger.yaml
│   └── provisioning/
├── logstash/
│   ├── pipeline/
│   │   ├── nginx-logs.conf
│   │   ├── application-logs.conf
│   │   └── json-logs.conf
│   └── patterns/
├── filebeat/
│   ├── filebeat.yml
│   └── modules/
├── alertmanager/
│   ├── alertmanager.yml
│   └── templates/
│       ├── slack.tmpl
│       └── email.tmpl
├── scripts/
│   ├── install-stack.sh
│   ├── backup.sh
│   ├── restore.sh
│   └── test-alerts.sh
└── docs/
    ├── quick-start.md
    ├── configuration.md
    ├── dashboards-guide.md
    └── troubleshooting.md
```

## Quick Start

### Docker Compose (Fastest Way)

```bash
# Clone repository
git clone https://github.com/cezarfuhr/monitoring-logging-stack.git
cd monitoring-logging-stack

# Start complete stack
docker-compose up -d

# Access services
# Grafana:       http://localhost:3000 (admin/admin)
# Prometheus:    http://localhost:9090
# Kibana:        http://localhost:5601
# Jaeger UI:     http://localhost:16686
# AlertManager:  http://localhost:9093
```

### Kubernetes Deployment

```bash
# Deploy Prometheus stack
kubectl apply -f kubernetes/prometheus/

# Deploy Grafana
kubectl apply -f kubernetes/grafana/

# Deploy ELK stack
kubectl apply -f kubernetes/elasticsearch/
kubectl apply -f kubernetes/logstash/
kubectl apply -f kubernetes/kibana/

# Deploy Jaeger
kubectl apply -f kubernetes/jaeger/

# Access via port-forward
kubectl port-forward -n monitoring svc/grafana 3000:3000
```

### Helm Installation (Recommended for Production)

```bash
# Add Helm repositories
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add elastic https://helm.elastic.co
helm repo update

# Install Prometheus + Grafana
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  -f values/prometheus-values.yaml

# Install ELK Stack
helm install elasticsearch elastic/elasticsearch -n logging --create-namespace
helm install kibana elastic/kibana -n logging
helm install filebeat elastic/filebeat -n logging

# Install Jaeger
helm install jaeger jaegertracing/jaeger -n tracing --create-namespace
```

## Pre-configured Dashboards

### System Monitoring
- **Node Exporter Full** - Complete system metrics
- **Docker Container Metrics** - Container resource usage
- **Kubernetes Cluster Monitoring** - K8s overview
- **Disk I/O** - Disk performance metrics

### Application Monitoring
- **Application Overview** - Request rates, latency, errors
- **JVM Metrics** - Java application monitoring
- **Node.js Application Metrics** - V8 engine metrics
- **Python Application Metrics** - Process and runtime stats

### Infrastructure
- **NGINX Ingress** - HTTP request metrics and errors
- **PostgreSQL** - Database performance
- **MongoDB** - NoSQL database metrics
- **Redis** - Cache performance
- **RabbitMQ** - Message queue monitoring

### Business Metrics
- **API Performance** - Endpoint-level metrics
- **User Activity** - Custom business metrics
- **SLO/SLI Dashboard** - Service level objectives

## Alert Rules

### System Alerts
- High CPU usage (>80% for 5 minutes)
- High memory usage (>90% for 5 minutes)
- Disk space low (<10% free)
- Node down
- High network traffic

### Application Alerts
- High error rate (>5% for 5 minutes)
- High response time (>1s p95 for 5 minutes)
- Application down/unreachable
- Database connection failures
- Queue backlog growing

### Custom Alerts
```yaml
# Example: High API Error Rate
- alert: HighAPIErrorRate
  expr: rate(http_requests_total{status=~"5.."}[5m]) > 0.05
  for: 5m
  labels:
    severity: critical
  annotations:
    summary: "High error rate on {{ $labels.instance }}"
    description: "Error rate is {{ $value }}% for 5 minutes"
```

## Instrumentation Examples

### Prometheus Metrics (Node.js)

```javascript
const prometheus = require('prom-client');

// Create metrics
const httpRequestDuration = new prometheus.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code']
});

// Instrument Express app
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = (Date.now() - start) / 1000;
    httpRequestDuration.labels(req.method, req.route?.path, res.statusCode).observe(duration);
  });
  next();
});

// Expose metrics endpoint
app.get('/metrics', async (req, res) => {
  res.set('Content-Type', prometheus.register.contentType);
  res.end(await prometheus.register.metrics());
});
```

### Structured Logging (Python)

```python
import structlog

logger = structlog.get_logger()

# Log with context
logger.info(
    "user_login",
    user_id=user.id,
    ip_address=request.remote_addr,
    duration_ms=elapsed_time
)
```

### Distributed Tracing (Go)

```go
import "go.opentelemetry.io/otel"

// Start a span
ctx, span := tracer.Start(ctx, "process-order")
defer span.End()

// Add attributes
span.SetAttributes(
    attribute.String("order.id", orderID),
    attribute.Int64("order.amount", amount),
)
```

## Configuration Examples

### Prometheus Scrape Config

```yaml
scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'application'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
```

### Grafana Data Sources

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true

  - name: Elasticsearch
    type: elasticsearch
    access: proxy
    url: http://elasticsearch:9200
    database: "logs-*"

  - name: Jaeger
    type: jaeger
    access: proxy
    url: http://jaeger-query:16686
```

## Technology Stack

### Metrics
- **Prometheus**: 2.45+
- **Grafana**: 10.0+
- **Thanos**: 0.31+
- **AlertManager**: 0.26+

### Logging
- **Elasticsearch**: 8.9+
- **Logstash**: 8.9+
- **Kibana**: 8.9+
- **Filebeat**: 8.9+

### Tracing
- **Jaeger**: 1.48+
- **Tempo**: 2.2+
- **OpenTelemetry**: 1.19+

### Storage
- **Long-term metrics**: Thanos / Cortex
- **Log retention**: 30 days (configurable)
- **Trace retention**: 7 days (configurable)

## Best Practices

### Metrics
- Use histograms for timing data
- Keep cardinality low (avoid user IDs in labels)
- Use recording rules for expensive queries
- Set appropriate scrape intervals (10s-60s)
- Use service discovery for dynamic targets

### Logging
- Use structured logging (JSON)
- Include correlation IDs for tracing
- Set appropriate log levels
- Implement log sampling for high-volume logs
- Use log rotation and retention policies

### Alerting
- Alert on symptoms, not causes
- Group related alerts
- Set appropriate thresholds
- Avoid alert fatigue
- Document runbooks for each alert

### Performance
- Index lifecycle management for Elasticsearch
- Enable Prometheus remote write for scaling
- Use caching in Grafana
- Implement downsampling for old metrics
- Regular cleanup of old data

## Development Roadmap

### Phase 1: Core Stack (Q2 2024)
- [x] Docker Compose setup
- [ ] Kubernetes manifests
- [ ] Pre-configured dashboards
- [ ] Basic alert rules
- [ ] Documentation

### Phase 2: Advanced Features (Q3 2024)
- [ ] Thanos for long-term storage
- [ ] Loki integration (alternative to ELK)
- [ ] Tempo for distributed tracing
- [ ] Service mesh integration (Istio)
- [ ] Multi-cluster monitoring

### Phase 3: Automation (Q4 2024)
- [ ] Auto-discovery of services
- [ ] Dynamic dashboard generation
- [ ] ML-based anomaly detection
- [ ] Automated capacity planning
- [ ] Cost optimization insights

### Phase 4: Enterprise Features (2025)
- [ ] Multi-tenancy support
- [ ] Advanced RBAC
- [ ] Compliance reporting
- [ ] SLA monitoring
- [ ] Custom plugins development

## Monitoring Patterns

### Golden Signals (SRE)
1. **Latency** - Time to service requests
2. **Traffic** - Demand on the system
3. **Errors** - Rate of failed requests
4. **Saturation** - Resource utilization

### RED Method (for services)
- **Rate** - Requests per second
- **Errors** - Failed requests per second
- **Duration** - Request latency

### USE Method (for resources)
- **Utilization** - % time resource is busy
- **Saturation** - Queue depth
- **Errors** - Error count

## Troubleshooting

### Prometheus Not Scraping Targets
```bash
# Check Prometheus targets
curl http://localhost:9090/api/v1/targets

# Check service discovery
curl http://localhost:9090/api/v1/targets/metadata
```

### High Elasticsearch Disk Usage
```bash
# Check index sizes
curl -X GET "localhost:9200/_cat/indices?v&s=store.size:desc"

# Delete old indices
curl -X DELETE "localhost:9200/logs-2024.01.*"
```

### Grafana Dashboard Not Loading
```bash
# Check datasource connectivity
curl http://localhost:3000/api/datasources

# Check Grafana logs
docker logs grafana
```

## Resources

- [Prometheus Best Practices](https://prometheus.io/docs/practices/)
- [Grafana Tutorials](https://grafana.com/tutorials/)
- [ELK Stack Guide](https://www.elastic.co/guide/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Site Reliability Engineering (SRE) Book](https://sre.google/books/)

## License

MIT License - See LICENSE file for details

## Contact

**Cezar Fuhr**
- Portfolio: [primoia.dev](https://www.primoia.dev)
- GitHub: [@cezarfuhr](https://github.com/cezarfuhr)
- Email: primoia.dev@gmail.com

---

⭐ Star this repo if you find it useful for your observability needs!