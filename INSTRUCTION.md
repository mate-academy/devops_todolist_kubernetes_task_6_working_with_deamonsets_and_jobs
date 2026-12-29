
# Instructions

## Deploy

Apply the DaemonSet:

```bash
kubectl apply -f daemonset.yml
```

Apply the CronJob:

```bash
kubectl apply -f cronjob.yml
```

## Validate DaemonSet

Check DaemonSet status and Pods:

```bash
kubectl get daemonset -n mateapp
kubectl get pods -n mateapp -o wide
```

Check DaemonSet logs:

```bash
kubectl logs -n mateapp -l app=todoapp-checker
```

## Validate CronJob

Check CronJob and Jobs:

```bash
kubectl get cronjob -n mateapp
kubectl get jobs -n mateapp
```

Run a manual test:

```bash
kubectl create job manual-health-check \
  --from=cronjob/todoapp-health-checker \
  -n mateapp
```

Check CronJob logs:

```bash
kubectl logs -n mateapp <POD_NAME>
```
