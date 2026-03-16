# Azure Monitor & Log Analytics Dashboard

This project demonstrates an end-to-end monitoring setup for an Azure Virtual Machine using Azure Monitor, Log Analytics, and KQL queries.

## Technologies Used

* Microsoft Azure
* Azure Monitor
* Log Analytics Workspace
* Kusto Query Language (KQL)

## Infrastructure

The monitoring architecture includes:

* Azure Virtual Machine
* Azure Monitor Agent
* Log Analytics Workspace
* Alert Rules
* Monitoring Dashboard

## Monitoring Workflow

The VM sends telemetry data such as CPU usage, heartbeat signals, and performance metrics to the Log Analytics Workspace.

KQL queries are used to analyze this data and visualize system health.

Azure Monitor alert rules trigger when thresholds are exceeded, simulating production incident detection.

## Example KQL Queries

CPU Monitoring Query:

```
InsightsMetrics
| where Namespace == "Processor"
| summarize avg(Val) by bin(TimeGenerated, 5m)
```

Heartbeat Query:

```
Heartbeat
| summarize LastHeartbeat=max(TimeGenerated) by Computer
```

## Incident Runbook

### Incident Detection

An Azure Monitor alert triggers when CPU utilization exceeds 80%.

### Initial Triage

1. Open the monitoring dashboard.
2. Review CPU utilization graphs.
3. Check Log Analytics queries for spikes.

### Diagnosis

Identify processes consuming excessive resources and review recent workload changes.

### Resolution

Possible remediation actions include restarting services, scaling the VM, or optimizing workloads.

### Post-Incident Review

Document the root cause and update monitoring thresholds if necessary.

## Screenshots

### Log Analytics Workspace

![Workspace](Screenshots/Log_workspace.png)

### VM Monitoring Dashboard

![VM Monitoring](Screenshots/vm-monitoring-dashboard.png)

### CPU KQL Query

![CPU Query](Screenshots/kql-cpu-query.png)

### Alert Rule Configuration

![Alert Rule](Screenshots/cpu-alert-rule.png)
