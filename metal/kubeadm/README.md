# kubeadm

This directory creates the Kubernetes cluster on nodes that run the image from `metal/bootc/`. Every node is a control plane node.

## Layout

| Path                    | Purpose                                           |
| ----------------------- | ------------------------------------------------- |
| `init.yaml.j2`          | The kubeadm configuration for the first node      |
| `join.yaml.j2`          | The kubeadm configuration for the other nodes     |
| `upgrade.yaml.j2`       | The kubeadm configuration for upgrades            |
| `scheduler-config.yaml` | The scheduler profile                             |
| `kube-apiservers.cfg`   | The API servers for HAProxy on each node          |
| `upsmon.conf`           | The UPS monitor configuration for each node       |
| `sysext/`               | The system extension with the Kubernetes binaries |
| `mise.toml`             | Tasks (`mise run //metal/kubeadm:...`)            |

## Kubernetes binaries

The node image does not contain `kubelet`, `kubeadm`, `kubectl` and `crictl`. A systemd system extension adds them to `/usr` on each node. A system extension is a disk image that systemd lays over `/usr` at boot.

`mise run //metal/kubeadm:sysext` builds the extension for `KUBERNETES_VERSION` in `sysext/Containerfile`. The build checks the SHA-256 sum of each download.
The `Metal` workflow in `.github/workflows/metal.yaml` runs this build for each pull request that changes `sysext/`.
On a node, each version is in `/var/lib/kubernetes/sysext`. The link `/var/lib/extensions/kubernetes.raw` selects the active version. bootc does not change `/var`, so an OS upgrade keeps the Kubernetes version.

## PKI

`mise run //metal/kubeadm:gen-pki` makes the cluster CAs, the service account key and the key that encrypts Secrets in etcd.
The task stores them in 1Password, as the `kubeadm` document in the `kubernetes` vault. If the document exists, the task stops.

Each node gets the same CAs. kubeadm then makes the certificates of the node from these CAs. Thus, a join needs no certificate key and no long-lived token.

## Bootstrap

Install each node from the ISO first. See `metal/bootc/README.md`. Then run these tasks:

1. Run `mise run //metal/kubeadm:prepare-node <node>` for each node. The task sets the hostname. It copies the CAs, the scheduler profile, the API server list and the system extension. It also writes `/etc/ups/upsmon.conf` with the UPS password from 1Password and starts `nut-monitor.service`. When the UPS battery is low, this service powers off the node.
2. Run `mise run //metal/kubeadm:init k8s-0`.
3. Run `mise run //metal/kubeadm:join k8s-1`, then `mise run //metal/kubeadm:join k8s-2`. The nodes stay `NotReady` until Cilium runs.
4. Run `mise run //metal/kubeadm:kubeconfig k8s-0 --direct`.
5. Apply the base manifests and the apps of `bootstrap/`, as the `base` and `apps` stages of `bootstrap/mise.toml` do. Cilium runs two operator pods on different nodes, so this step needs more than one node.
6. Run `mise run //metal/kubeadm:kubeconfig`. The kubeconfig then uses `k8s.internal`, which resolves to the address that Cilium announces over BGP.

## Upgrade Kubernetes

Renovate changes `KUBERNETES_VERSION` and `CRI_TOOLS_VERSION` in `sysext/Containerfile`. A merge does not change a node. A Kubernetes upgrade does not reboot a node.

kubeadm upgrades one minor version at a time. For example, it cannot go from v1.36 to v1.38 in one step. kubeadm also cannot downgrade the control plane.

After the merge, do these steps on your workstation:

1. Run `kubectl get nodes`. Make sure that all nodes are `Ready`.
2. Run `mise run //metal/kubeadm:upgrade k8s-0 k8s-1 k8s-2`.
3. Run `kubectl get nodes`. Make sure that each node shows the new version.
4. Run `mise run //metal/kubeadm:kubeconfig`. The section "Certificates" gives the reason.

The task builds the extension and copies it to each node in the given order. The first node runs `kubeadm upgrade apply`, and the other nodes run `kubeadm upgrade node`.
kubeadm does not upgrade CoreDNS or kube-proxy, because Helm manages CoreDNS and Cilium replaces kube-proxy.
Then the task restarts the kubelet on each node. A kubelet must not be newer than an API server, so the kubelets restart last.

The task does not drain the nodes. The Kubernetes documentation requires a drain of each node before a minor version upgrade of its kubelet.

The extension also contains `crictl` at `CRI_TOOLS_VERSION`. A change to only this version reaches the nodes with the next Kubernetes upgrade.

If a kubelet fails before `kubeadm upgrade apply`, point `/var/lib/extensions/kubernetes.raw` at the earlier version. Then run `systemd-sysext refresh` and restart the kubelet.

## Certificates

The certificates that kubeadm makes on each node are valid for one year. The CAs from `gen-pki` are valid for ten years.

`kubeadm upgrade` renews the certificates on each node. If you upgrade Kubernetes at least one time each year, the certificates do not expire. The kubelet renews its own certificate.

Your kubeconfig has a copy of the admin certificate. When kubeadm renews the certificate on the node, the copy keeps its end date. For this reason, run `mise run //metal/kubeadm:kubeconfig` after each Kubernetes upgrade.

To see the end dates, run `ssh core@<node> sudo kubeadm certs check-expiration`.

If the certificates get near their end date and you plan no upgrade, renew them by hand:

1. Run `ssh core@<node> sudo kubeadm certs renew all` for each node.
2. Restart the control plane pods on each node. The Kubernetes page "Certificate Management with kubeadm" gives the steps for static pods.
3. Run `mise run //metal/kubeadm:kubeconfig`.

## Add a control plane node

1. Make sure that `KUBERNETES_VERSION` in `sysext/Containerfile` is the version of the cluster. The new node gets the extension for this version.
2. Install the node from the ISO. See `metal/bootc/README.md`.
3. Add the node to `kube-apiservers.cfg`.
4. Run `mise run //metal/kubeadm:haproxy <node>` for each node that is in the cluster.
5. Run `mise run //metal/kubeadm:prepare-node <node>` for the new node.
6. Run `mise run //metal/kubeadm:join <node>` for the new node.

The join task gets its token from `k8s-0`. If `k8s-0` is not available, give another control plane node as the second argument.

## Remove a control plane node

Do not remove a node while another node is down. etcd needs two of its three members.

1. Run `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`.
2. Run `ssh core@<node> sudo kubeadm reset --force`. The command removes the etcd member of the node and the Kubernetes files on the node.
3. Run `kubectl delete node <node>`.
4. Remove the node from `kube-apiservers.cfg`.
5. Run `mise run //metal/kubeadm:haproxy <node>` for each node that stays in the cluster.

A dead node cannot run `kubeadm reset`. In that case, remove its etcd member from another node with `etcdctl member remove`. Then continue at step 3.

To replace a node, remove it and then add it again.

## Change the configuration

kubeadm reads `init.yaml.j2` one time, at `kubeadm init`. kubeadm then keeps the cluster configuration in the `kubeadm-config` ConfigMap in the `kube-system` namespace. The `upgrade` task reads that ConfigMap and not `init.yaml.j2`. Thus, a change to `init.yaml.j2` does not reach a cluster that runs.

To change a cluster that runs, follow the Kubernetes page "Reconfiguring a kubeadm cluster". Make the same change in `init.yaml.j2`, so that a new cluster gets it too.

The kubelet configuration is in the node image and not in kubeadm. To change it, change `metal/bootc/rootfs/usr/lib/kubelet/config.d/10-home-ops.conf`. Then upgrade the nodes as `metal/bootc/README.md` describes.

## The control plane endpoint

The control plane endpoint is `127.0.0.1:7445`. On each node, HAProxy listens on this address and sends the traffic to the API servers that are ready.
kubeadm, the kubelet and Cilium use this endpoint. Thus, they reach the API before Cilium starts. A worker node, which has no API server, can use the same endpoint.

If you add or remove a control plane node, change `kube-apiservers.cfg`. Then run `mise run //metal/kubeadm:haproxy <node>` for each node. The task reloads HAProxy.

Clients outside the cluster use `192.168.69.120`, the address of the `kube-api` Service in `kubernetes/apps/kube-system/cilium/app/networking.yaml`. Cilium announces this address over BGP from each node with a ready API server, so the UDM spreads the traffic over these nodes.
This address needs Cilium. If Cilium is down, run `mise run //metal/kubeadm:kubeconfig <node> --direct` and use the node address.
