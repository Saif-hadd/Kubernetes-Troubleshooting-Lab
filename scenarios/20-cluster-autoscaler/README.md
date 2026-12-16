# 20 - Cluster Autoscaler stuck

## Overview

Use a disposable cluster with a working Cluster Autoscaler and a dedicated
node group. Configure the group through your provider or IaC with one Ready
node and a maximum size of one. Set `ktslab-pool=autoscaler` in the group's
node template so that existing and future nodes advertise it. Use untainted
nodes or configure appropriate tolerations. Verify that exactly one
schedulable worker carries the label.

```bash
kubectl get nodes -l ktslab-pool=autoscaler
kubectl create namespace ktslab-20
kubectl apply -f scenarios/20-cluster-autoscaler/deployment.yaml
kubectl get pods -n ktslab-20 -o wide
```

## Symptoms

One replica runs and the other remains Pending. Scheduler events report
affinity or selector constraints. Autoscaler logs or Pod events can report
that the maximum node group size has been reached.

## Root Cause

Required Pod anti-affinity puts the replicas on distinct nodes. Only the
dedicated group can host them, and it has already reached its configured
maximum.

## Diagnosis

```bash
kubectl describe pods -n ktslab-20 -l app=capacity-check
kubectl get configmap -n kube-system cluster-autoscaler-status -o yaml
kubectl logs -n kube-system deploy/cluster-autoscaler --tail=200
```

Adjust the namespace and Deployment name for your installation. The status
ConfigMap is available when enabled. Check its freshness and compare the
group's target size with the provider's configured maximum. Look for
`NotTriggerScaleUp` or a max-size message. If the group has headroom, check
node template compatibility, global autoscaler limits, provider quota,
capacity and recent scale-up backoff.

## Resolution

Raise the dedicated group maximum to two through the provider or IaC.
Leave the group's desired size under autoscaler control. Scaling can
provision a billable node on a cloud provider.

```bash
kubectl get nodes -l ktslab-pool=autoscaler -w
# After the new node becomes Ready, stop the watch and verify the rollout.
kubectl rollout status -n ktslab-20 deploy/capacity-check --timeout=10m
kubectl get pods -n ktslab-20 -o wide
```

Both replicas should be Ready on distinct nodes. Remove the workload with
`kubectl delete namespace ktslab-20`. When the extra node has scaled down,
restore the original maximum through the same configuration source.

## Best Practices

Track unschedulable Pods alongside per-group headroom and provider quota.
Keep node group limits and labels in the same configuration source.

## Production Tips

A raised maximum only helps when the autoscaler can simulate a fit on a
new node. Compare Pod requests, selectors, affinity, tolerations and
DaemonSet overhead with the group's node template.

[Cluster Autoscaler FAQ](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md)
