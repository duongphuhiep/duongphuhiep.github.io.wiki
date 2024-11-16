```mermaid
flowchart
App["Applications<br>(card-service...)"]
OpenTelemetryCollector["OpenTelemetry<br>Collectors<br>(multiple instances)"]
LogsDb["Logs Database<br>(ElasticSearch,<br>ClickHouse,<br>VictoriaLogs<br>...)"]
TraceDb["Traces Database<br>(ElasticSearch,<br>ClickHouse,<br>VictoriaMetrics<br>...)"]
MetricDb["Metrics Database<br>(ElasticSearch,<br>ClickHouse,<br>Prometheus,<br>VictoriaMetrics<br>...)"]
LogsUi["Logs UI<br>(Kibana,Signoz)"]
TracesUi["Traces UI<br>(Jeager, Signoz, VMUI)"]
MetricUi["Metrics UI<br>(Grafana, Signoz)"]

App --Send Traces, Metric, Logs--> OpenTelemetryCollector
OpenTelemetryCollector --Send Logs---> LogsDb
OpenTelemetryCollector --Send Traces---> TraceDb
OpenTelemetryCollector --Send Metrics---> MetricDb
TracesUi --Query Traces--> TraceDb
MetricUi --Query PromQL, MetricsQL--> MetricDb
LogsUi --Query KQL, LogsQL--> LogsDb
```