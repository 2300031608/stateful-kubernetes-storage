

\# CP1 Implementation



\## 1. Kubernetes Environment Setup

\- Installed and configured Minikube.

\- Started the local Kubernetes cluster.

\- Verified the Kubernetes node using kubectl.



\## 2. CSI Driver Setup

Enabled the required Minikube addons:

\- csi-hostpath-driver

\- volumesnapshots

\- metrics-server



Verified the CSI storage driver.



\## 3. Storage Provisioning

\- Created a CSI StorageClass.

\- Created a PersistentVolumeClaim requesting 1Gi.

\- Created a test Pod and mounted the PVC.

\- Verified that the PVC was Bound.



\## 4. Snapshot Creation

\- Created a VolumeSnapshot from the test PVC.

\- Verified that the snapshot reached Ready To Use status.



\## 5. Snapshot Restoration

\- Created a new PVC using the snapshot as its data source.

\- Created a restore Pod.

\- Verified that the original test file was available after restoration.



\## 6. Volume Expansion

\- Created a StorageClass with volume expansion enabled.

\- Created a PVC with an initial request of 1Gi.

\- Updated the requested storage to 2Gi.

\- Verified the PVC capacity reached 2Gi.

\- Verified filesystem resize completion.



\## 7. MySQL Deployment

\- Deployed MySQL 8.4 using Kubernetes Deployment.

\- Connected MySQL to the existing mysql-pvc.

\- Configured the root password using a Kubernetes Secret.

\- Verified the capstone database and student records.



\## 8. Monitoring Setup

\- Installed Prometheus and Grafana using Helm.

\- Enabled Metrics Server.

\- Checked Kubernetes CPU and memory metrics.

\- Explored the Grafana Kubernetes resource dashboard.



\## Conclusion

CP1 establishes the foundation for stateful storage management in Kubernetes through provisioning, snapshot and restore, expansion, and basic monitoring.



