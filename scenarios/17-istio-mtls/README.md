# 17 - Service mesh (Istio) misconfiguration

## Overview

This lab requires Istio in sidecar mode with automatic mTLS and the
`security.istio.io/v1` API. It assumes a default injector. For a
revision-based installation, label the namespace `istio.io/rev=<revision>`
in place of the `istio-injection` label.

```bash
kubectl create namespace ktslab-17
kubectl label namespace ktslab-17 istio-injection=enabled
kubectl apply -f scenarios/17-istio-mtls/
kubectl rollout status -n ktslab-17 deploy/server --timeout=120s
kubectl rollout status -n ktslab-17 deploy/client --timeout=120s
kubectl exec -n ktslab-17 deploy/client -c curl -- curl --fail -sS --max-time 5 http://server/
```

## Symptoms

The client and server are Running, but the request fails after Istio applies
the policy. A reset or an empty response can occur depending on the proxy.

## Root Cause

The client Pod template explicitly disables injection. Its plaintext traffic
reaches a server proxy that requires mutual TLS.

## Diagnosis

```bash
kubectl get pods -n ktslab-17 -o custom-columns='POD:.metadata.name,CONTAINERS:.spec.containers[*].name,INIT:.spec.initContainers[*].name'
kubectl get endpointslice -n ktslab-17 -l kubernetes.io/service-name=server
kubectl get peerauthentication -n ktslab-17 -o yaml
istioctl proxy-status
```

Look for `istio-proxy` in the server Pod and check the client for its absence.
On installations using native sidecars, it appears under init containers.
A ready endpoint narrows the diagnosis to mesh policy and traffic handling.

## Resolution

Change `sidecar.istio.io/inject` to `"true"` under the client Pod template
in `deployment.yaml`, then apply the file again. The template change
creates a new Pod.

```bash
kubectl apply -f scenarios/17-istio-mtls/deployment.yaml
kubectl rollout status -n ktslab-17 deploy/client --timeout=120s
kubectl exec -n ktslab-17 deploy/client -c curl -- curl --fail -sS --max-time 5 http://server/
```

Verify both Pods have proxies and the request returns the NGINX welcome page.
The client uses HTTP locally and the proxies negotiate mTLS between workloads.
Clean up with `kubectl delete namespace ktslab-17`.

## Best Practices

Roll workloads after changing namespace injection labels and verify the
resulting Pod specs before enforcing a stricter policy.

## Production Tips

Check `DestinationRule` TLS settings alongside `PeerAuthentication` when
both proxies are present. Explicit outbound TLS settings can override
automatic mTLS behavior.

[Istio sidecar injection](https://istio.io/latest/docs/setup/additional-setup/sidecar-injection/) ·
[Istio authentication policy](https://istio.io/latest/docs/tasks/security/authentication/authn-policy/) ·
[Istio TLS configuration](https://istio.io/latest/docs/ops/configuration/traffic-management/tls-configuration/)
