

\# Project Overview



\## Project Title

Stateful Kubernetes Storage Provisioning, Lifecycle and Observability



\## Problem Statement

Applications running in Kubernetes need persistent storage to preserve data even when Pods are restarted or recreated. Managing storage provisioning, backups, expansion, and monitoring is important for stateful applications.



\## Proposed Solution

This project uses Kubernetes CSI-based storage to demonstrate persistent storage provisioning, volume snapshots, restoration, and storage expansion. Prometheus and Grafana are used for monitoring Kubernetes resources.



\## Architecture

1\. Minikube provides the local Kubernetes environment.

2\. CSI HostPath Driver handles test storage provisioning.

3\. StorageClasses define storage provisioning settings.

4\. PVCs request persistent storage.

5\. Pods use the PVCs to store application data.

6\. VolumeSnapshots support backup and restoration.

7\. Prometheus collects monitoring metrics.

8\. Grafana displays monitoring dashboards.

9\. MySQL demonstrates a stateful application using persistent storage.



\## CP1 Scope

\- Kubernetes storage provisioning.

\- Persistent Volume and Persistent Volume Claim management.

\- Snapshot creation and restoration.

\- Persistent volume expansion.

\- MySQL deployment with persistent storage.

\- Basic monitoring using Prometheus and Grafana.



\## CP2 Scope

\- Integration with an additional storage backend.

\- Advanced storage lifecycle operations.

\- Storage-specific observability.

\- Failure handling and recovery.



