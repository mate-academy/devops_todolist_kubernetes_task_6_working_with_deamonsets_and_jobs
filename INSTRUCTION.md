# ToDo App DaemonSet and CronJob

## Prerequisites
- Kubernetes cluster (Kind, minikube, Docker Desktop, etc.)
- `kubectl` configured
- ToDo app ClusterIP Service `todoapp` deployed in namespace `mateapp` (port 8000)

## Apply Manifests

```bash
kubectl apply -f .infrastructure/daemonset.yml
kubectl apply -f .infrastructure/cronjob.yml
```

## Verify DaemonSet

Check that the DaemonSet is running one pod per node:

```bash
kubectl get daemonset -n mateapp
kubectl get pods -n mateapp -l app=todoapp-daemonset
```

## Validate DaemonSet Logs

View logs of the DaemonSet pods to confirm curl requests are executed every 5 seconds:

```bash
kubectl logs -n mateapp -l app=todoapp-daemonset --tail=20
```

You should see periodic curl output (or empty responses if `-s` is used) every 5 seconds.

## Verify CronJob

Check the CronJob and its scheduled jobs:

```bash
kubectl get cronjob -n mateapp
kubectl get jobs -n mateapp -l app=todoapp-cronjob
```

## Validate CronJob Logs

View logs of the most recent CronJob pod:

```bash
kubectl get pods -n mateapp -l app=todoapp-cronjob
kubectl logs -n mateapp <cronjob-pod-name>
```

Alternatively, describe the CronJob to see recent events:

```bash
kubectl describe cronjob -n mateapp todoapp-cronjob
```

## Notes

- The DaemonSet runs a curl request to the `todoapp` ClusterIP Service every 5 seconds on every node.
- The CronJob runs every 4 minutes (`*/4 * * * *`), calls `/api/health` on the `todoapp` Service, keeps 10 successful and 5 failed runs in history, and allows concurrent runs (`concurrencyPolicy: Allow`).
