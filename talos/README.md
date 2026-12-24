# Talos

This directory holds the [Talos Linux](https://www.talos.dev) machine configuration for the cluster.
Patches of several YAML documents build the configuration in layers. Nothing applies this directory
automatically. Tasks render the configuration on demand, and `talosctl` pushes it to the nodes.

## Layout

| Path                          | Purpose                                                                   |
| ----------------------------- | ------------------------------------------------------------------------- |
| `cluster.yaml.j2`             | Documents applied to every node                                           |
| `controlplane.yaml.j2`        | Control-plane-only documents, including `machine.type`                    |
| `workers.yaml.j2`             | Worker-only documents (does not exist yet, created with the first worker) |
| `nodes/<role>/<node>.yaml.j2` | Per-node documents (zone)                                                 |
| `schematic.yaml.j2`           | Shared [Image Factory](https://factory.talos.dev) schematic               |
| `schematics/<node>.yaml.j2`   | Optional per-node schematic override                                      |
| `mise.toml`                   | Tasks (`mise run //talos:...`)                                            |

## Rendering

`mise run //talos:render-config <node>` builds the final machine configuration in three layers:

```
talosctl machineconfig patch <(cluster.yaml.j2) \
    -p @<(controlplane.yaml.j2 | workers.yaml.j2) \
    -p @<(nodes/<role>/<node>.yaml.j2)
```

Each layer passes through `minijinja-cli` (strict Jinja templating) before `talosctl` merges the
layers. The task passes the schematic ID and the node name as `-D` defines. `talosctl` merges each
later patch into the earlier layers with a strategic merge. It deep-merges documents that have the
same kind and name, and it appends new documents.

The directory of a node file is the single source of truth for the role of the node. The task
chooses the role patch from the `nodes/<role>/` directory that contains the node file. The role
patch sets `machine.type`, and the node file does not. As a result, a node cannot claim one role by
filename and a different role by content.

This repository holds no secrets. The 1Password document `talos` in the `kubernetes` vault holds the
secrets bundle that `talosctl gen secrets` writes. The templates read its values by key path, for
example `{{ certs.os.crt }}`.

## Schematics

The schematic defines the Image Factory build: the system extensions and the kernel arguments. The
hidden `//talos:schematic-id` task sends the schematic to the factory with a POST request. The
factory returns an ID that it derives from the content. The templates put this ID in the installer
image of the `UnattendedInstallConfig` document. The `download-image` and `upgrade-node` tasks use
the same ID.

The task resolves the schematic for each node. If `schematics/<node>.yaml.j2` exists, the task uses
it. If not, the task uses the shared `schematic.yaml.j2`. An override is a complete file, not a list
of differences. Overrides are for nodes with hardware that differs from the other nodes. No
overrides exist today.

## Gotchas

- `machine.ca` merges as one unit of certificate and key. A patch that supplies only `key` blanks
  `crt`. For this reason, `controlplane.yaml.j2` repeats the `crt` reference next to the key.
- The secrets bundle holds certificates and keys as base64 (the v1alpha1 format), but the CA and
  service account documents take PEM. When `talosctl` parses the patch, the YAML `!!binary` tag
  decodes the base64.
- If a template names a bundle key that does not exist, the `minijinja-cli` error prints the first
  100 characters of the secret values near that line.
- Talos deletes every directory in `/etc/cri/conf.d/hosts` that it did not create. For this reason, the
  registry mirrors for spegel are `RegistryMirrorConfig` documents in `cluster.yaml.j2`, and spegel
  does not write its own mirror configuration.
- The render of a worker fails until `workers.yaml.j2` and `nodes/workers/` exist. For the first
  worker, create `nodes/workers/<node>.yaml.j2` and `workers.yaml.j2`. `workers.yaml.j2` needs
  `machine: { type: worker }` and a `KubeAPIServerCAConfig` that lists the cluster CA certificate
  under `acceptedCAs`.

## Common tasks

```sh
mise run //talos:render-config <node>        # render a node's full machine config to stdout
mise run //talos:apply-node <node>           # render and apply (talosctl apply-config)
mise run //talos:upgrade-node <node>         # upgrade Talos using the node's schematic image
mise run //talos:upgrade-k8s <version>       # upgrade Kubernetes across the cluster
mise run //talos:validate                    # validate every node's config with a generated secrets bundle
mise run //talos:download-image <version>    # fetch a metal ISO from the Image Factory
mise run //talos:gen-talosconfig             # write a talosconfig from the secrets bundle
```

A control plane node that still runs the old configuration can rebuild the bundle that
`mise run //bootstrap:gen-secrets` replaced:

```sh
talosctl -n <node> get machineconfig v1alpha1 -o jsonpath='{.spec}' |
    talosctl gen secrets --from-controlplane-config /dev/stdin -o -
```

After a refactor of these templates, diff the rendered output before and after. Then make sure that
`render-config <node> | talosctl -n <node> apply-config -f /dev/stdin --dry-run` reports
"No changes." on every node.
