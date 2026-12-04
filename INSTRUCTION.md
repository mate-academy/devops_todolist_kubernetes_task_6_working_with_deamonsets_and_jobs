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
kubectl apply -f .infrastructure/cronejob.yml
```

4. Verify everything is running:
```bash
kubectl get pods -n todoapp
kubectl get daemonset -n todoapp
kubectl get cronjob -n todoapp
```

## Access the App

```bash
kubectl port-forward -n todoapp service/todoapp-service 8080:80
```

Then open: http://localhost:8080

## Validate DaemonSet

Check that a DaemonSet pod is running on each node:
```bash
kubectl get pods -n todoapp -o wide | grep daemon
```

View DaemonSet logs (curl requests every 5 seconds):
```bash
kubectl logs -n todoapp -l app=todoapp-server
```

Expected output: HTML or JSON response from the todoapp ClusterIP service.

## Validate CronJob

Check CronJob status:
```bash
kubectl get cronjob -n todoapp
```

After 4 minutes, a Job will be triggered. Check created jobs and their pods:
```bash
kubectl get jobs -n todoapp
kubectl get pods -n todoapp | grep cronejob
```

View CronJob logs:
```bash
kubectl logs -n todoapp -l job-name=<job-name>
```

Expected output: HTTP response from `/api/health` endpoint of the todoapp.
