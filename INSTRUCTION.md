# Instructions

## Deploy

Create the namespace if it does not already exist:

```bash
kubectl create namespace mateapp --dry-run=client -o yaml | kubectl apply -f -
```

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
kubectl create job manual-health-check --from=cronjob/todoapp-health-checker -n mateapp
```

Find the CronJob Pods:

```bash
kubectl get pods -n mateapp
```

Check CronJob logs using the actual Pod name from the previous command:

```bash
kubectl logs -n mateapp NAME_FROM_PREVIOUS_COMMAND
```