# bootc

This directory builds the node image for the cluster: [Fedora bootc](https://docs.fedoraproject.org/en-US/bootc/) with kubeadm, containerd, DRBD9 and gVisor.
It is the planned replacement for the Talos layer in `talos/`. No node runs it yet.

## Layout

| Path            | Purpose                              |
| --------------- | ------------------------------------ |
| `Containerfile` | The node image                       |
| `rootfs/`       | Files that the image copies to `/`   |
| `installer/`    | The live image for the installer ISO |
| `vm/`           | The test image for a virtual machine |
| `mise.toml`     | Tasks (`mise run //metal/bootc:...`) |

## Image

Every node boots the same image. Node-specific state, such as the hostname, the kubeadm configuration and the PKI, comes from provisioning and not from the image.

The image contains these parts:

- DRBD9. A build stage compiles the LINBIT release against the kernel of the base image. The module goes under `updates/`, so it replaces the in-tree DRBD 8.4 module. If `modinfo` reports a different version than `DRBD_VERSION`, the build stops.
- gVisor. The image unpacks the upstream release into `/usr/lib/gvisor`, because `runsc` needs its sidecar binaries next to it. The containerd configuration adds the `runsc` runtime handler.
- Kubernetes. The image contains the kubelet unit, but not the Kubernetes binaries. A system extension from `metal/kubeadm/sysext/` adds them, so a Kubernetes upgrade needs no new image. The kubelet configuration from Talos is in `/usr/lib/kubelet/config.d`. This configuration overrides the file that kubeadm writes.
- API load balancer. HAProxy listens on `127.0.0.1:7445` and sends the traffic to the API servers in `/etc/haproxy/conf.d/kube-apiservers.cfg`. A task in `metal/kubeadm/` writes this file, so a new node needs no new image. HAProxy does not start until the file exists. It replaces Talos KubePrism. It runs as a systemd service, because kubeadm uses it before the kubelet starts.
- Networking. systemd-networkd replaces NetworkManager and builds `bond0` with the VLANs 70 and 90, the same as the Talos configuration.
- Logs. `systemd-journal-upload` sends the journal to VictoriaLogs at `https://vlogs.turbo.ac/insert/journald`. It saves its position in the journal. After an outage of VictoriaLogs, it sends the entries that it missed.
- Access. You connect over SSH as `core`, with the keys from `SSH_KEYS_URL`. Passwords and root logins are off.

## Build

`mise run //metal/bootc:build` builds the image with podman for `linux/amd64`.
On an Apple Silicon Mac, the podman machine emulates amd64, so the DRBD stage is slow.

The task then rechunks the image with `bootc-base-imagectl rechunk`. The rechunked image puts the packages in separate layers. Thus, `bootc upgrade` downloads only the layers that changed.
The rechunk step runs in a privileged container that mounts the podman image store.
If podman runs rootless, the tasks run podman with `sudo`, because the rechunk and ISO steps need the root image store.
On a Mac, `sudo` does not select the root image store of the podman machine. Run `podman machine set --rootful` one time before you use the tasks.

## Test

`mise run //metal/bootc:test` builds the image and boots it in a virtual machine. The task waits until systemd completes the boot. If a unit fails, the task prints the failed units and stops.

The task uses [bcvk](https://github.com/bootc-dev/bcvk), which runs QEMU in a podman container. bcvk needs Linux with KVM, so the task does not run on a Mac. On Fedora, run `sudo dnf install bcvk` one time.

The virtual machine boots the image in `vm/`. This image makes three changes to the node image:

- The virtio NIC of the virtual machine joins `bond0`, in place of the `atlantic` NIC.
- A `root` login over SSH with a key is on, because bcvk connects as `root`.
- `systemd-journal-upload` is off, so the test sends no logs to VictoriaLogs.

The image has no Kubernetes binaries, so the test does not start Kubernetes.

## Virtual machines

`mise run //metal/bootc:vm-create <name>` creates a virtual machine for a test node on expanse, the TrueNAS host. The task uses the TrueNAS API. Before you run it, set `TRUENAS_USERNAME` and `TRUENAS_API_KEY`. `TRUENAS_API_KEY` is an API key or the path of a file that contains the key.

The virtual machine gets 2 CPU cores, 4096 MiB of memory and a disk of 20 GiB. The flags `--cores`, `--memory` and `--disk` change these values. The disk is a thin volume in `ceres/VMs`, so it uses only the space that the virtual machine writes. The NIC attaches to the bridge `br0`. The task does not start the virtual machine.

`mise run //metal/bootc:iso-upload` copies `metal/bootc/metal.iso` to `/mnt/ceres/ISOs/metal.iso` on expanse. Run `mise run //metal/bootc:iso` first. With the flag `--iso`, `vm-create` attaches this ISO as a CD-ROM. The disk is before the CD-ROM in the boot order.

`mise run //metal/bootc:vm-delete <name>` deletes the virtual machine and its disk. The task deletes only a virtual machine that `vm-create` made. The ISO stays on expanse.

These tasks do not install the node image on the virtual machine.

## Install a node

The installer ISO boots a live copy of the node image. The live system uses the network configuration and the SSH keys of the node image. It does not change a disk until you start the install.

1. Run `mise run //metal/bootc:iso`. The task builds the image and writes `metal/bootc/metal.iso`. As an alternative, start the `Metal` workflow by hand on `main` and download the artifact `metal`. That run also pushes the image.
2. Boot the node from the ISO. The node gets its usual address from DHCP.
3. Run `mise run //metal/bootc:install <node>`.
4. Unmount the ISO, then reboot the node.

The install task finds the one disk with the model `MK000480GWCEV` and wipes it. If the node has no such disk, or more than one, the task stops. Other disks stay as they are.
The task installs the image that is in the ISO. The node then gets its updates from `ghcr.io/onedr0p/home-ops-node`.

## Upgrade the nodes

A merge does not change a node. Each node keeps its image until you upgrade it. The image masks `bootc-fetch-apply-updates.timer`, because that timer reboots each node on its own schedule.

Renovate opens pull requests for `DRBD_VERSION` and `GVISOR_VERSION` in `Containerfile`. It also opens them for the version of `image-builder-cli` in `mise.toml`. Only the ISO build uses that version, so the nodes need no upgrade for it.

`Containerfile` does not pin the digest of the Fedora bootc base image. Fedora publishes the `45` tag again each day, and quay.io then deletes the digest from the day before. Each build uses the base image of that day, which brings new packages and can bring a new kernel.

Kubernetes is not in the image. To upgrade Kubernetes, see `metal/kubeadm/README.md`.

The nodes download the image from `ghcr.io/onedr0p/home-ops-node:latest`. They have no registry credentials, so the package must be public.

The `Metal` workflow in `.github/workflows/metal.yaml` builds and tests the image for each pull request that changes `metal/bootc/`. After a merge to `main`, the workflow builds and tests the image again and pushes it. The image gets the tag `latest` and a tag with the commit SHA.
The workflow also runs each Monday at 00:00 UTC, so `latest` gets the new Fedora packages. If a build or a test fails, `latest` stays at the last image that passed.

After a change to the image merges, or after a weekly build, do these steps on your workstation:

1. Wait until the `Metal` workflow completes.
2. Run `kubectl get nodes`. Make sure that all nodes are `Ready`.

You can also push an image from your workstation:

1. Run `mise run //metal/bootc:build`.
2. Run `podman login ghcr.io`. For the password, use a GitHub token that can write packages. If podman runs rootless, run the login with `sudo`, because the tasks use the root image store.
3. Run `mise run //metal/bootc:push`.

If the upgrade changes `DRBD_VERSION` but not the kernel, leave out `--soft-reboot=auto` in the steps below. A soft reboot keeps the old DRBD module in memory.

Then do these steps for each node. Finish one node before you start the next node.

1. Run `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`. The drain moves the pods to the other nodes.
2. Run `ssh core@<node> sudo bootc upgrade --apply --soft-reboot=auto`. The node downloads the image and restarts. The SSH session ends at the restart.
3. Wait until `kubectl get node <node>` shows `Ready`.
4. Run `ssh core@<node> sudo bootc status` to see the image that the node booted.
5. Run `kubectl uncordon <node>`.

A soft reboot restarts only the userspace. If the kernel, the initramfs and the kernel arguments do not change, bootc does a soft reboot. Otherwise, it does a full reboot.

## Roll back a node

bootc keeps the previous image on each node. If a node fails after an upgrade, run `ssh core@<node> sudo bootc rollback --apply`. The node reboots into the previous image.

A rollback also puts `/etc` back to its state before the upgrade. Later changes to `/etc/kubernetes` and `/etc/haproxy/conf.d` are lost. Thus, do not roll back a node after a later Kubernetes upgrade or a later change to the API server list.

The registry still has the image that failed. Correct the image and push it again before you upgrade another node.
