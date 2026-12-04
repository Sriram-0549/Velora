# Velora Monitoring

Monitoring setup for the Velora e-commerce application.

## Tools

- Prometheus
- Grafana
- Kubernetes kube-state-metrics
- Node Exporter
- Helm

## Architecture

Velora Frontend, Backend and PostgreSQL
             |
             v
         Prometheus
             |
             v
          Grafana

## Installation

Prometheus:

helm install prometheus prometheus-community/prometheus \
  --namespace monitoring

Grafana:

helm upgrade --install grafana grafana/grafana \
  --namespace monitoring

## Access

Prometheus:
http://localhost:9090

Grafana:
http://localhost:3000

## Grafana Data Source

http://prometheus-server.monitoring.svc.cluster.local

## Monitoring

- Kubernetes pod status
- Container readiness
- Pod restarts
- Node CPU usage
- Velora frontend
- Velora backend
- PostgreSQL

## Testing

Deleted the backend pod to verify Kubernetes
self-healing and observed the pod status
through Prometheus and Grafana.
