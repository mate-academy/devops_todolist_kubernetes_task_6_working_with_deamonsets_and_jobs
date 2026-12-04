# Deployment Instructions

## Prerequisites

- [kind](https://kind.sigs.k8s.io/) installed
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed
- Docker running

## Deploy to Kubernetes

1. Create the cluster:
```bash
kind create cluster --config cluster.yml
```

2. Install metrics-server and wait until it is ready:
```bash
kubectl apply -f .infrastructure/metricsServer.yml
kubectl wait --for=condition=ready pod -l k8s-app=metrics-server -n kube-system --timeout=90s
kubectl top nodes
```

3. Apply manifests in order:
```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/deployment.yml
kubectl apply -f .infrastructure/clusterIp.yml
kubectl apply -f .infrastructure/nodeport.yml
kubectl apply -f .infrastructure/hpa.yml
kubectl apply -f .infrastructure/daemonset.yml
kubectl apply -f .infrastructure/cronjob.yml
```

4. Verify everything is running:
```bash
kubectl get pods -n mateapp
kubectl get daemonset -n mateapp
kubectl get cronjob -n mateapp
```

## Access the App

```bash
kubectl port-forward -n mateapp service/todoapp-service 8080:80
```

Then open: http://localhost:8080

## Validate DaemonSet

Check that a DaemonSet pod is running on each node:
```bash
kubectl get pods -n mateapp -o wide | grep daemon
```

View DaemonSet logs (curl requests every 5 seconds):
```bash
kubectl logs -n mateapp daemonset/daemon-todoapp
```

Expected output: HTML or JSON response from the todoapp ClusterIP service.

## Validate CronJob

Check CronJob status:
```bash
kubectl get cronjob -n mateapp
```

After 4 minutes, a Job will be triggered. Check created jobs and their pods:
```bash
kubectl get jobs -n mateapp
kubectl get pods -n mateapp | grep cronjob
```

View CronJob logs:
```bash
# Get the job name first
kubectl get jobs -n mateapp

# Then view logs using the job name from the output above
kubectl logs -n mateapp -l job-name=todoapp-cronejob-<hash>
```

Expected output: HTTP response from `/api/health` endpoint of the todoapp.
