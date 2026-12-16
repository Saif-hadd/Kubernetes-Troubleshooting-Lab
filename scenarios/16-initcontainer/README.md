# 16 - InitContainer failure

## Overview

A regular init container must complete successfully before the kubelet can
start the application container. This exercise requires a Kubernetes cluster.

```bash
kubectl create namespace ktslab-16
kubectl apply -f scenarios/16-initcontainer/deployment.yaml
kubectl get pods -n ktslab-16 -w
```

## Symptoms

After repeated failures, the Pod shows `Init:CrashLoopBackOff`. The app
container waits with reason `PodInitializing`.

## Root Cause

The `check-config` init container exits with code 1 because
`CONFIG_READY` is missing.

## Diagnosis

```bash
kubectl describe pods -n ktslab-16 -l app=startup-check
kubectl logs -n ktslab-16 deploy/startup-check -c check-config --previous
```

Read `Init Containers` for the exit code and use the init container name
when fetching logs. If a previous instance is unavailable, retry without
`--previous`. An application crash loop instead appears under `Containers`
after initialization and uses the application's container name for logs.

## Resolution

```bash
kubectl set env -n ktslab-16 deployment/startup-check --containers=check-config CONFIG_READY=true
kubectl rollout status -n ktslab-16 deployment/startup-check --timeout=120s
kubectl get pods -n ktslab-16 -l app=startup-check
```

The new Pod should reach `1/1 Running`. Use `kubectl delete namespace ktslab-16`
to clean up the lab.

## Best Practices

Keep init tasks idempotent and give dependency checks bounded timeouts and
specific error messages.

## Production Tips

Check the status of each init container in order. A later init container
can be waiting because an earlier one failed.

[Kubernetes init container debugging](https://kubernetes.io/docs/tasks/debug/debug-application/debug-init-containers/)
