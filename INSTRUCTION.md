# DaemonSet and CronJob for the ToDo app

## Prerequisites
- A running Kubernetes cluster and `kubectl` configured to use it.
- All manifests are in the `mateapp` namespace.

## Deploy
Run the commands from the root of the repository:
```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/todoapp-pod.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl apply -f .infrastructure/daemonset.yml
kubectl apply -f .infrastructure/cronjob.yml
```

Check that everything is created (the todoapp pods need about a minute to become ready):
```bash
kubectl get pods,svc,daemonset,cronjob -n mateapp
```

## How to validate the solution

### DaemonSet
The DaemonSet runs one pod per node. Every 5 seconds the pod calls the `/api/health` endpoint of the todoapp through the ClusterIP service `todoapp-service` using `curl`.
```bash
kubectl get daemonset -n mateapp
kubectl logs -n mateapp -l app=curl-daemonset --tail=10
```
Expected output (a new pair of lines every ~5 seconds):
```text
Tue Dec 22 07:26:19 UTC 2026 - requesting todoapp
HTTP status: 200
```

### CronJob
The CronJob runs every 4 minutes (`*/4 * * * *`) and calls `/api/health` via the same ClusterIP service.
```bash
kubectl get cronjob -n mateapp
kubectl get jobs -n mateapp
kubectl logs -n mateapp job/<job-name>
```
To avoid waiting 4 minutes, you can start a job manually:
```bash
kubectl create job --from=cronjob/curl-cronjob manual-test -n mateapp
kubectl logs -n mateapp job/manual-test
```
Expected output:
```text
Tue Dec 22 07:26:50 UTC 2026 - calling /api/health
Health OK
```

## Configuration notes
- Image: `busyboxplus:curl` (contains `curl` and `/bin/sh`), used by both the DaemonSet and the CronJob.
- Resources: requests `10m` CPU / `16Mi` memory, limits `50m` CPU / `32Mi` memory. The containers only run a tiny `curl`, so small values are enough.
- CronJob: `concurrencyPolicy: Allow`, `successfulJobsHistoryLimit: 10`, `failedJobsHistoryLimit: 5`.
- Both manifests belong to the `mateapp` namespace.
