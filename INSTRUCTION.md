# DaemonSet and CronJob for the ToDo app

## Prerequisites
- A running cluster (e.g. `minikube start --driver=docker`) and `kubectl` configured.
- The `mateapp` namespace, the todoapp pod and the ClusterIP service must exist.

## Deploy
```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/todoapp-pod.yml
kubectl apply -f .infrastructure/clusterlp.yml
kubectl apply -f .infrastructure/daemonset.yml
kubectl apply -f .infrastructure/cronjob.yml
```

Check that everything is created:
```bash
kubectl get pods,svc,daemonset,cronjob -n mateapp
```

## How to validate the solution

### DaemonSet
The DaemonSet runs one pod per node. Every 5 seconds it calls the todoapp ClusterIP service with `curl`.
```bash
kubectl get daemonset -n mateapp
kubectl logs -n mateapp -l app=curl-daemonset --tail=20
```
Expected: a new line every ~5 seconds and `HTTP status: 200`.

### CronJob
The CronJob runs every 4 minutes (`*/4 * * * *`) and calls `/api/health` via the ClusterIP service.
```bash
kubectl get cronjob -n mateapp
kubectl get jobs -n mateapp
kubectl logs -n mateapp job/<job-name>
```
To avoid waiting 4 minutes, run it manually:
```bash
kubectl create job --from=cronjob/curl-cronjob manual-test -n mateapp
kubectl logs -n mateapp job/manual-test
```
Expected: the response of the `/api/health` endpoint and the job status `Complete`.

## Configuration notes
- Image: `curlimages/curl:8.11.1`. The task suggests `busyboxplus:curl`, but that image is published in the legacy Docker manifest v1 format, which containerd 2.1+ no longer supports, so pods end up in `ErrImagePull`. `curlimages/curl` provides the same `curl` and `/bin/sh`.
- Resources: requests `10m` CPU / `16Mi` memory, limits `50m` CPU / `32Mi` memory. The containers only run a tiny `curl`, so small values are enough.
- CronJob: `concurrencyPolicy: Allow`, `successfulJobsHistoryLimit: 10`, `failedJobsHistoryLimit: 5`.
- Both manifests belong to the `mateapp` namespace.
