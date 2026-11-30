

\# CP1 Implementation Test Results



\## 1. Persistent Storage Provisioning

\- Created a PersistentVolumeClaim named `csi-test-pvc`.

\- Verified that the PVC was successfully bound.

\- Created a test Pod named `csi-test-app`.

\- Verified that the Pod could access the mounted storage.



\*\*Result:\*\* Passed



\## 2. Volume Snapshot

\- Created a snapshot named `csi-test-snapshot`.

\- Checked the snapshot status.

\- Verified that Ready To Use was true.



\*\*Result:\*\* Passed



\## 3. Snapshot Restore

\- Created a new PVC named `csi-restore-pvc` using the snapshot.

\- Created a restore Pod named `csi-restore-app`.

\- Read the restored file `/data/test.txt`.



Verified output:

`This is my Kubernetes storage backup test data`



\*\*Result:\*\* Passed



\## 4. Volume Expansion

\- Created `expand-test-pvc` with an initial request of 1Gi.

\- Updated the requested capacity to 2Gi.

\- Verified the PVC capacity reached 2Gi.

\- Verified filesystem resize completion after mounting it in a Pod.



\*\*Result:\*\* Passed



\## 5. MySQL Deployment

\- Deployed MySQL 8.4 in Kubernetes.

\- Used a PersistentVolumeClaim for MySQL data.

\- Configured the password through a Kubernetes Secret.

\- Verified access to the `capstone` database.

\- Verified the existing three student records after the Deployment update.



\*\*Result:\*\* Passed



\## 6. Monitoring

\- Installed Prometheus and Grafana using Helm.

\- Enabled Metrics Server.

\- Verified Kubernetes resource metrics.

\- Opened the Grafana Kubernetes resource dashboard.



\*\*Result:\*\* Basic monitoring verified; custom storage dashboard is in progress.



