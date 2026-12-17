# Deploy and verify the Todoapp checks

Run the commands from the repository root. You need `kubectl`, access to a Kubernetes cluster running v1.21 or later with working cluster DNS, permissions to create the resources below and read Pod logs, and nodes that can pull the images from Docker Hub. If your cluster restricts Pod traffic, allow DNS and HTTP from `mateapp` to the Todoapp Service in `todoapp`.

## Prepare Todoapp and the namespace

If Todoapp is already running, reuse its Deployment and ClusterIP Service. To install them on a clean cluster, run the following commands.

```sh
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/deployment.yml -f .infrastructure/clusterIp.yml
```

Check that the Deployment is ready and that `todoapp-service` has an endpoint. The checks resolve `todoapp-service.todoapp.svc` from `mateapp` and use the Service's HTTP port 80.

```sh
kubectl -n todoapp rollout status deployment/todoapp --timeout=180s
kubectl -n todoapp get service todoapp-service
kubectl -n todoapp get endpointslices -l kubernetes.io/service-name=todoapp-service
kubectl create namespace mateapp --dry-run=client -o yaml | kubectl apply -f -
```

## Validate and deploy the checks

```sh
kubectl apply --dry-run=server --validate=true -f daemonset.yml -f cronjob.yml
kubectl apply -f daemonset.yml -f cronjob.yml
```

## Check the DaemonSet and its Pods

```sh
kubectl -n mateapp rollout status daemonset/todoapp-http-check --timeout=120s
kubectl -n mateapp get daemonset todoapp-http-check
kubectl -n mateapp get pods -l app=todoapp-http-check -o wide
kubectl -n mateapp logs -l app=todoapp-http-check --prefix --timestamps --tail=10
```

The DaemonSet runs one Pod per eligible node. Each Pod starts a request every five seconds and logs `OK` for a 2xx response or `ERROR` with the HTTP status or curl exit code. Add `--follow` to the logs command to watch new entries.

## Check the CronJob, its Jobs and their Pods

```sh
kubectl -n mateapp get cronjob todoapp-health-check
kubectl -n mateapp describe cronjob todoapp-health-check
kubectl -n mateapp get jobs --sort-by=.metadata.creationTimestamp
```

The CronJob starts at minute 0, 4, 8 and so on. To check it immediately, create a Job from its template. Use a fresh name for each manual run.

```sh
kubectl -n mateapp create job todoapp-health-check-manual --from=cronjob/todoapp-health-check
kubectl -n mateapp wait --for=condition=complete job/todoapp-health-check-manual --timeout=90s
kubectl -n mateapp get job todoapp-health-check-manual
kubectl -n mateapp get pods -l job-name=todoapp-health-check-manual
kubectl -n mateapp logs job/todoapp-health-check-manual --timestamps
```

For a scheduled run, use the Job name from `kubectl get jobs` in the same status and log commands. A 2xx response logs `OK` and completes the Job. An HTTP or transport error logs `ERROR` and fails the Job after one attempt. If the wait times out or the Pod has no logs, inspect the Job and Pod events.

```sh
kubectl -n mateapp describe job todoapp-health-check-manual
kubectl -n mateapp describe pods -l job-name=todoapp-health-check-manual
```
