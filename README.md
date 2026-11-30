

\# Stateful Kubernetes Storage Provisioning, Lifecycle and Observability



\## Project Overview

This project focuses on managing persistent storage in Kubernetes. It demonstrates storage provisioning, volume snapshots, data restoration, volume expansion, and monitoring of Kubernetes resources.



\## CP1 Objectives

\- Understand Kubernetes Persistent Volumes (PV) and Persistent Volume Claims (PVC).

\- Provision persistent storage using the CSI HostPath driver.

\- Create volume snapshots and restore data.

\- Demonstrate persistent volume expansion.

\- Monitor Kubernetes resources using Prometheus and Grafana.



\## Technologies Used

\- Kubernetes

\- Minikube

\- Docker

\- CSI HostPath Driver

\- MySQL 8.4

\- Prometheus

\- Grafana

\- Helm

\- kubectl



\## CP1 Implementation



\### 1. Storage Provisioning

Created StorageClasses, Persistent Volumes, and Persistent Volume Claims to provision storage for Kubernetes applications.



\### 2. Snapshot and Restore

Created a volume snapshot of a test PVC and restored the stored test data into a new PVC.



\### 3. Volume Expansion

Created a StorageClass that supports volume expansion and increased a test PVC request from 1Gi to 2Gi.



\### 4. MySQL Deployment

Deployed MySQL in Kubernetes using a Persistent Volume Claim. Configured the root password through a Kubernetes Secret.



\### 5. Monitoring

Installed Prometheus and Grafana and explored Kubernetes resource monitoring dashboards.



\## Testing and Verification

\- Verified PVC provisioning and binding.

\- Verified snapshot readiness.

\- Restored test data from a snapshot.

\- Verified the PVC capacity change from 1Gi to 2Gi.

\- Verified MySQL database connectivity and existing records.

\- Verified Kubernetes monitoring through Grafana.



\## Project Structure

\- `kubernetes/` - Kubernetes deployment and storage configuration files.

\- `screenshots/` - Implementation screenshots.

\- `testing/` - Test cases and results.

\- `evidence/` - Project implementation evidence.

\- `scripts/` - Supporting scripts.



\## Current Status

CP1 implementation covers CSI-based storage provisioning, snapshot and restore, volume expansion, MySQL deployment, and basic Kubernetes monitoring.



A custom storage observability dashboard and advanced storage lifecycle features are planned for further development.



\## Future Scope (CP2)

\- Explore integration with an additional CSI storage backend.

\- Implement advanced storage lifecycle management.

\- Improve storage capacity and performance observability.

\- Explore storage failure handling and recovery.

\- Compare storage backend capabilities.



