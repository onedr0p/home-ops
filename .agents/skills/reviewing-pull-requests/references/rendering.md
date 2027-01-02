# Rendering a HelmRelease with flate

If a chart version or the values of a HelmRelease change, render the
HelmRelease with the values in this repository. Run each command from the
repository root. The path is always `kubernetes/apps`, because flate generates
the artifacts that the apps read from there. With a narrower path, flate
reports these artifacts as not found.

## Compare the two sides

Compare the change with the merge base, the commit that the branch started
from. Do not use `main` as the base. If `main` moved on, the diff also shows
every other change since then.

This command prints the merge base of a pull request:

```
gh api "repos/<owner>/<repo>/compare/main...refs/pull/<number>/head" --jq .merge_base_commit.sha
```

Give that commit to flate:

```
flate diff all --base <merge-base> --path kubernetes/apps --skip-kinds=Secret --no-progress -o diff
```

If the checkout does not have that commit, flate fetches it from `origin`. A
checkout without git history, such as the one in kritika, works too.

By default, flate skips Secrets and CRDs. With `--skip-kinds=Secret`, it skips
only Secrets. Do not narrow the diff with `-n`. It can print nothing and exit
0 for a real change.

## Render one side

If flate cannot fetch the merge base, build the head alone. Then say that the
review did not compare the two sides. To see everything that renders, and not
only what changed, use the same command:

```
flate build all -n <namespace> --path kubernetes/apps --no-progress
```

To read the schema of a CRD, add `--only-kinds=CustomResourceDefinition`. If
that output is too large to keep, read the CRD upstream at the new tag. If any
other output is too long, add `--only-kinds <kind>` or filter the YAML.

## Read the result

An empty diff exits 0. A namespace that matches nothing exits 0 too. Run this
test:

```
flate test -n <namespace> --path kubernetes/apps --no-progress
```

If the test lists the HelmRelease with `✓`, the render counts as a check.

A build or a test of a namespace renders every app in it. One failure sets the
exit status. stderr names the HelmRelease that failed, and the others still
render. If the change caused the failure, it is a finding on the changed line.
Examples are a value that the schema of the chart rejects, and a template that
fails on the values in this repository.

If the change points to a source that flate cannot fetch, it is a finding. If
the change does not touch the input or the source that failed, the failure
says nothing about the change.

A render that succeeds is close to what the cluster applies, but it is not the
same:

- It does not have the Secrets.
- It does not have the patches that Flux applies from a parent Kustomization.
- Templates that depend on the Kubernetes capabilities see the version that is
  built into flate, not the version of the cluster.

Take label values, resource names and ports from the render, not from the
template. You need them to search for what depends on the change.
