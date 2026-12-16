# 18 - Certificate / TLS expiry

## Overview

Generate an expired serving certificate and an expired client certificate
locally. This exercise requires Bash and OpenSSL. It models both certificate
roles without altering the cluster clock or replacing Kubernetes credentials.
Run from the repository root.

```bash
config="$PWD/scenarios/18-tls-expiry/openssl.cnf"
lab_dir=$(mktemp -d)
cd "$lab_dir"
touch index.txt
printf '1000\n' > serial
openssl req -config "$config" -extensions ca_root -x509 -newkey rsa:2048 -nodes -sha256 -days 365 -subj /CN=KTSLabCA -keyout ca.key -out ca.crt
openssl req -config "$config" -new -newkey rsa:2048 -nodes -subj /CN=lab-server.example -keyout serving.key -out serving.csr
openssl req -config "$config" -new -newkey rsa:2048 -nodes -subj /CN=system:node:lab-worker -keyout client.key -out client.csr
for role in serving client; do
  openssl ca -batch -config "$config" -extensions "$role" \
    -startdate 20200101000000Z -enddate 20200102000000Z \
    -in "$role.csr" -out "$role-expired.crt" -notext
done
```

## Symptoms

```bash
openssl verify -CAfile ca.crt -purpose sslserver -verify_hostname lab-server.example serving-expired.crt
openssl verify -CAfile ca.crt -purpose sslclient client-expired.crt
```

Both checks fail with `certificate has expired`. In a cluster, an expired
serving certificate affects clients connecting to that endpoint. An expired
kubelet client certificate interferes with kubelet authentication to the API
server and can leave the Node unable to renew its lease.

## Root Cause

The certificates have passed their `notAfter` time. The certificate role
determines which peer rejects the connection.

## Diagnosis

```bash
openssl x509 -in serving-expired.crt -noout -subject -issuer -dates -ext extendedKeyUsage,subjectAltName
openssl x509 -in client-expired.crt -noout -subject -issuer -dates -ext extendedKeyUsage
```

For a reachable cluster, inspect `kubectl get csr` and
`kubectl -n kube-node-lease get lease <node>`. On a kubeadm node, inspect
`journalctl -u kubelet` and
`openssl x509 -in /var/lib/kubelet/pki/kubelet-client-current.pem -noout -subject -dates`.
Confirm that the active kubeconfig uses the certificate you inspected and
compare dates with the current UTC time.

## Resolution

Reissue both lab certificates with current validity dates. OpenSSL's CA
database allows the same subject once its expired record is updated.

```bash
openssl ca -config "$config" -updatedb
for role in serving client; do
  openssl ca -batch -config "$config" -extensions "$role" \
    -in "$role.csr" -out "$role-renewed.crt" -notext
done
openssl verify -CAfile ca.crt -purpose sslserver -verify_hostname lab-server.example serving-renewed.crt
openssl verify -CAfile ca.crt -purpose sslclient client-renewed.crt
```

Both checks should return `OK`. Exit the temp directory with `cd -` and
remove the generated lab directory, including its private keys.

For a real serving endpoint, renew through its certificate manager and
verify the certificate actually presented after reload. For a kubelet
client rotation failure, use the cluster provider's recovery workflow or the
kubeadm rotation recovery procedure. Confirm a fresh lease and a Ready node.

## Best Practices

Monitor expiry separately for serving and client certificates. Check node
clock synchronization and kubelet client rotation status.

## Production Tips

`kubeadm certs check-expiration` covers kubeadm-managed control-plane
certificates. Inspect the kubelet's rotating client certificate on the
affected node as a separate check.

[Kubeadm certificate management](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/) Â·
[Kubelet client rotation recovery](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/troubleshooting-kubeadm/#kubelet-client-certificate-rotation-fails)
