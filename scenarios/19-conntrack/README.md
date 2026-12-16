# 19 - kube-proxy conntrack exhaustion

## Overview

Use [the synthetic incident snapshot](incident.txt) to diagnose Service
timeouts on a Linux node using kernel connection tracking. Optional cluster
checks require access to an affected node's host network namespace.

## Symptoms

New connections time out on one node while the same Service remains reachable
from another node and its EndpointSlices still have ready backends. The
affected node logs `nf_conntrack: table full, dropping packet`.

## Root Cause

The kernel's conntrack table has reached its configured limit. The kernel can
drop packets for new flows when it cannot allocate an entry. In a dataplane
using kube-proxy and netfilter, this can interrupt Service traffic even when
the kube-proxy Pod is healthy.

## Diagnosis

Compare the two nodes in the snapshot and identify which one has no spare
entries. In a live incident, find which nodes host the affected clients
using `kubectl get pods -n <namespace> -o wide`. Check the Service's
EndpointSlices and compare these read-only commands on both Linux nodes:

```bash
sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max
sudo journalctl -k --since '15 minutes ago' --grep 'nf_conntrack: table full'
sudo conntrack -S
```

The last command requires conntrack-tools. Compare counter deltas and kernel
timestamps with client timeouts. A single reading below the limit may miss
a brief peak. On a kube-proxy cluster, inspect its active configuration
for `conntrack.maxPerCore` and `conntrack.min`. Self-managed deployments
often store the config in the `kube-proxy` ConfigMap in `kube-system`.

## Resolution

Identify workloads creating excessive short-lived flows and reduce connection
churn through connection reuse or rate limiting. If normal demand exceeds
the limit, evaluate node memory and tune the effective conntrack capacity
through the supported kube-proxy or node configuration. Verify that new
requests succeed, usage has headroom, and new drop signals stop. Check
those three signals in the recovery portion of the snapshot.

## Best Practices

Alert on conntrack utilization and drop rates by node. Establish normal
usage under peak load before setting capacity targets.

## Production Tips

Check which component owns the dataplane and its settings before changing
capacity. Kernel sysctls and kube-proxy settings may be managed by the
cluster platform.

[Linux conntrack sysctls](https://docs.kernel.org/networking/nf_conntrack-sysctl.html) ·
[Kube-proxy configuration](https://kubernetes.io/docs/reference/config-api/kube-proxy-config.v1alpha1/)
