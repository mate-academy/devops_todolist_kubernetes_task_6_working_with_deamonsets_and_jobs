# Deploy and validate the DaemonSet and CronJob

Run these commands from the repository root with `kubectl` configured for a
running Kubernetes cluster (version 1.21 or later). Nodes must be able to pull
the images from Docker Hub. The cluster must provide DNS and allow traffic from
`mateapp` to the ToDo service in `todoapp` on port 80.

## Deploy the ToDo app and ClusterIP Service

The existing manifests deploy the app and service into `todoapp`. The new
DaemonSet and CronJob run in `mateapp` and reach that service using
`http://todoapp-service.todoapp.svc.cluster.local` (port 80 forwards to app port
8080). Both use the task-required image reference `busyboxplus:curl`.

```sh
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl -n todoapp rollout status deployment/todoapp --timeout=180s
kubectl -n todoapp get service todoapp-service
kubectl -n todoapp get endpointslices -l kubernetes.io/service-name=todoapp-service
```

The service should have type `ClusterIP` and ready backend addresses. If the
app and service are already deployed, applying these manifests updates them.

## Deploy the new workloads

```sh
kubectl create namespace mateapp --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f .infrastructure/daemonset.yml
kubectl apply -f .infrastructure/cronjob.yml
kubectl -n mateapp rollout status daemonset/todoapp-curl --timeout=180s
```

## Validate the DaemonSet

```sh
kubectl -n mateapp get daemonset todoapp-curl
kubectl -n mateapp get pods -l app=todoapp-curl -o wide
kubectl -n mateapp logs -l app=todoapp-curl --all-containers=true --prefix=true --tail=30
```

The desired, current and ready counts should match, with one Pod per eligible
node. Nodes with untolerated taints (such as dedicated control-plane nodes) do
not run these Pods. The container starts requests on a five-second cadence,
logs the response and curl exit code, and sleeps only for the time remaining
until the next deadline. Request duration therefore does not accumulate in the
interval. A failed request is logged and the loop continues. Each request has
a four-second timeout so an unavailable service cannot stall the loop
indefinitely. If the process is delayed past a deadline, it skips missed slots
and resumes on the next five-second slot. Compare consecutive request timestamps
in the logs to verify the cadence; operating-system scheduling may add jitter.

Expected successful log excerpt (illustrative; collect actual logs with the
command above):

```text
<UTC date> Requesting ToDo app
<!DOCTYPE html>
...ToDo app HTML response...
curl exit code: 0
<UTC date about five seconds later> Requesting ToDo app
```

## Validate the CronJob

```sh
kubectl -n mateapp get cronjob todoapp-health
kubectl -n mateapp get cronjob todoapp-health -o yaml
```

Verify `schedule: '*/4 * * * *'`, `concurrencyPolicy: Allow`,
`successfulJobsHistoryLimit: 10` and `failedJobsHistoryLimit: 5`.
The schedule runs at minutes 0, 4, 8, and so on in the controller's time zone.
The history limits retain finished Jobs; they do not create runs immediately.

Trigger an immediate run without waiting for the next scheduled time:

```sh
JOB_NAME="todoapp-health-manual-$(date +%s)"
kubectl -n mateapp create job "$JOB_NAME" --from=cronjob/todoapp-health
kubectl -n mateapp wait --for=condition=complete "job/$JOB_NAME" --timeout=120s
kubectl -n mateapp logs "job/$JOB_NAME"
kubectl -n mateapp get jobs --sort-by=.metadata.creationTimestamp
```

Expected successful log excerpt (illustrative):

```text
<UTC date> Checking ToDo app health
Health OK
curl exit code: 0
```

For scheduled runs, find the Job name in `kubectl -n mateapp get jobs` and use
`kubectl -n mateapp logs job/<job-name>`. An HTTP error or connection failure
produces a nonzero curl exit code and a failed Pod; the Job retries up to twice
before being marked failed. To inspect failures:

```sh
kubectl -n mateapp get pods -l app=todoapp-health
kubectl -n mateapp logs -l app=todoapp-health --all-containers=true --prefix=true --tail=30
kubectl -n mateapp describe job "$JOB_NAME"
```

If requests fail, check service endpoints, app readiness, cluster DNS and any
NetworkPolicies between the namespaces. Both workloads declare CPU and memory
requests and limits in their manifests.

## Remove the validation run and new workloads

```sh
kubectl -n mateapp delete job "$JOB_NAME"
kubectl delete -f .infrastructure/cronjob.yml -f .infrastructure/daemonset.yml
```
