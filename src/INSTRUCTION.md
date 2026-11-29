## Deployment
```
kubectl apply -f daemonset.yml
kubectl apply -f cronjob.yml
```

## Validation
DaemonSet:
```
kubectl get daemonsets -n mateapp
kubectl get pods -n mateapp -o wide
kubectl logs -n mateapp daemonset/kube2py
```
CronJob:
```
kubectl get cronjobs -n mateapp
kubectl get jobs -n mateapp
kubectl logs -n mateapp job/<job-name>
```