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

`--skip-kinds=Secret` includes the CRDs, which flate leaves out by default.
Do not narrow the diff with `-n`: it can print nothing and exit 0 for a
real change.

Without history, as in kritika's checkout, build the head of the
HelmRelease's namespace alone:

```
flate build all -n <namespace> --path kubernetes/apps --no-progress
```

Use `all`, because `hr` can miss a HelmRelease behind a generated artifact.
A namespace that matches nothing prints nothing and exits 0. Before the
build counts as a check, find an object whose
`helm.toolkit.fluxcd.io/name` label names the target. For a chart that
renders only CRDs, such as `prometheus-operator-crds`, add
`--skip-kinds=Secret` to the build. Leave it out otherwise: the CRD schemas
make the output many times larger.

A namespace build renders every app in the namespace, and one failure sets
the exit status: stderr names the HelmRelease that failed, and the others
still render. Only a failure the change caused is a finding on the changed
line: a value the chart's schema rejects, a template that errors on this
repository's values. A failed input the change does not touch, or a source
flate failed to fetch, says nothing about the change.

A render that succeeds is an offline approximation of what the cluster
applies: Secrets are left out, CRDs are too without `--skip-kinds=Secret`,
patches Flux applies from a parent Kustomization are missing, and templates
that branch on Kubernetes capabilities see flate's bundled version, not the
cluster's. Within that,
take the label values, resource names and ports the search for
dependents needs from the render rather than from a reading of the template.
When the whole output is too long, narrow a build with `--only-kinds <kind>`
or filter the rendered YAML. Where only the head renders, what the base
produced is read upstream, or from the names this repository already
refers to.
