# Rendering a HelmRelease with flate

When a chart version or a HelmRelease's values change, render the
HelmRelease with this repository's values, from the repository root. The
path is always `kubernetes/apps`: the artifacts that the apps read are
generated from there, and a narrower path reports them as not found.

With git history, diff the whole tree against the base, which flate renders
from that revision's Git objects:

```
flate diff all --base origin/main --path kubernetes/apps --skip-kinds=Secret --no-progress -o diff
```

flate skips Secrets and CRDs by default; `--skip-kinds=Secret` skips only
Secrets. Do not narrow the diff with `-n`: it can print nothing and exit 0
for a real change.

Without history, as in kritika's checkout, build the head of the
HelmRelease's namespace alone:

```
flate build all -n <namespace> --path kubernetes/apps --no-progress
```

A namespace that matches nothing also exits 0, so the render counts as a
check only when `flate test` lists the HelmRelease with `✓`:

```
flate test -n <namespace> --path kubernetes/apps --no-progress
```

To check a CRD schema, build with `--only-kinds=CustomResourceDefinition`,
or read it upstream at the new tag when that output is too large to keep.

A namespace build renders every app in the namespace, and one failure sets
the exit status: stderr names the HelmRelease that failed, and the others
still render. Only a failure the change caused is a finding on the changed
line: a value the chart's schema rejects, a template that errors on this
repository's values. A failed input the change does not touch, or a source
flate failed to fetch, says nothing about the change.

A render that succeeds is an offline approximation of what the cluster
applies: Secrets are left out, patches Flux applies from a parent
Kustomization are missing, and templates that branch on Kubernetes
capabilities see flate's bundled version, not the cluster's. Within that,
take the label values, resource names and ports the search for
dependents needs from the render rather than from a reading of the template.
When the whole output is too long, narrow a build with `--only-kinds <kind>`
or filter the rendered YAML. Where only the head renders, what the base
produced is read upstream, or from the names this repository already
refers to.
