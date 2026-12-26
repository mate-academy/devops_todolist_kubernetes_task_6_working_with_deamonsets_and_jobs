# DaemonSet and CronJob for the ToDo app

## 1. Prerequisites

Deploy the ToDo app and its ClusterIP service:

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/clusterIp.yml
```

Wait until the app is ready:

```bash
kubectl rollout status deployment/todoapp -n todoapp
```

Create the `mateapp` namespace if it does not exist:

```bash
kubectl create namespace mateapp
```


## 2. Deploy

```bash
kubectl apply -f .infrastructure/daemonset.yml
kubectl apply -f .infrastructure/cronjob.yml
```

- **DaemonSet** runs one pod on each node. The pod calls the ClusterIP service with `curl` every 5 seconds.
- **CronJob** calls `/api/health` through the ClusterIP service every 4 minutes. It keeps 10 successful and 5 failed runs.

## 3. Validate the DaemonSet

```bash
kubectl get daemonset,pods -n mateapp
kubectl logs daemonset/mate-server -n mateapp --tail=20
```

The logs contain the HTML of the app (end of the output):

```
</section>

  </div>
</body>

</html>
```

## 4. Validate the CronJob

```bash
kubectl get cronjob,jobs -n mateapp
```

To avoid waiting for the schedule, start a job manually:

```bash
kubectl create job test-run --from=cronjob/hello-cronjob -n mateapp
kubectl wait --for=condition=complete job/test-run -n mateapp --timeout=60s
kubectl logs job/test-run -n mateapp
```

The job has `1/1` completions, and the log ends with:

```
Health OK
```

Clean up:

```bash
kubectl delete job test-run -n mateapp
```