---
name: reviewing-pull-requests
description: Use when reviewing a pull request or Renovate update in this Flux repository, or checking what a change under kubernetes/ affects. Covers finding a dependency's upstream, breaking changes, Renovate's rules here, searching what depends on a change, decisions that are not findings, and what a check proves. references/rendering.md renders and diffs HelmReleases with flate.
---

# Reviewing pull requests in home-ops

Flux applies `kubernetes/` from `main`, so a merge rolls out within
minutes. Secrets are ExternalSecrets that read from 1Password. Judge their
key names and mappings from the manifests.

## A Renovate update

Judge whether the update is safe to merge. Find what changed upstream
between the old and the new version, and whether anything in this
repository depends on it.

### The release notes

The Renovate body has a collapsed "Release Notes" section with upstream
excerpts. Read it first. If it is missing, cut or unclear, read the
upstream. For a major update or a jump over several versions, always read
the upstream. Read every release after the old version, up to and including
the new one. Breaking changes land in the middle.

If Renovate links the wrong release, name the correct one in the review. Do
not ask for an edit of the generated description.

### Finding the upstream

- An image at `<registry>/<owner>/<repo>` usually comes from
  `<owner>/<repo>` on GitHub. If it does not, the body or the image's
  `org.opencontainers.image.source` label names the source.
- For an image update, read the configuration of the pinned digest from the
  registry. Its version and revision labels show what the image was built
  from. Compare them with the release that you review.
- On `ghcr.io/home-operations/*` images, the revision is a
  `home-operations/containers` commit, not a commit of the app. The diff of
  that commit says why a digest-only update was rebuilt.
- If a new tag or digest drops a platform, compare the remaining platforms
  with the architecture of the nodes. The Talos factory image URL names that
  architecture. An image without it is a finding.
- The source of a chart is the `OCIRepository` template in the HelmRelease
  of the app (`spec.chart.kind: OCIRepository`). `spec.chart.spec.url` is
  the registry path, and `spec.chart.spec.ref.tag` is the version.
- A chart path under an owner (`oci://<registry>/<owner>/...`) is that
  owner's chart on GitHub. `sources` or `home` in `Chart.yaml` names the
  repository. In the registry, the configuration of the chart's tag is its
  `Chart.yaml`.
- A chart path under `ghcr.io/home-operations/charts-mirror/<chart>` is a
  mirror of a chart that its project does not publish in OCI form. The
  chart's metadata in `home-operations/charts-mirror` names the upstream
  Helm repository. The changelog and the releases are in the project's own
  GitHub repository.
- The chart version and the app version differ. Read the changelog of the
  chart. If `appVersion` moved, read the changelog of the app too.
- A repository that publishes many charts puts the chart name before the
  version in its release tags (`<chart>-1.2.3`, not `v1.2.3`). If you do not
  find a release, list the releases and look for the chart name.
- A digest-only update keeps the same tag. Compare the creation date and the
  version and revision labels of the two images. Then say whether the image
  was rebuilt or the version of the app changed, and why. A tag such as
  `latest` can hide a new version.
- If a release note says "see #2785", read it with `gh issue view` or
  `gh pr view`. From an issue, go to the merged PR that closed it
  (`gh pr list -R <repo> --search "#<n>" --state merged`). The PR says what
  changed and in what scope. The issue and the note often do not.

### What breaks

Minor and patch updates have breaking changes too. Two kinds are easy to
judge wrong:

- A one-way migration of a schema or of data. For a database migration, read
  [Accepted here](#accepted-here) first.
- Label values that changed under the same key, and resource names that lost
  or gained a prefix. They break anything that selects the old value, but a
  search for the key still matches. "Chart name prefix removed" can mean
  either one. Find out which from the PR or the template, not from the
  sentence.

An update also moves images that are not in the diff. A chart or an operator
can change its default images. It can also stop setting them, and then the
built-in defaults of another operator apply. Nothing here pins these images,
so Renovate never shows them and only the review does. Name each such image
with its old and new version. Read both versions from the source of the
chart or the operator. If the chart sets the version and the HelmRelease
does not pin it, read `values.yaml` of the chart at the new tag. If an
operator sets the version, read the source of the operator.

For an update under `kubernetes/`, render it and search for what depends on
it, as [A change under `kubernetes/`](#a-change-under-kubernetes) describes.
A breaking change that touches nothing here is not a finding. Say what you
searched for.

### Renovate's rules

The Renovate configuration of this repository says how Renovate treats the
update:

- The `automerge` rules say whether the PR merges on its own. If it does,
  the review is the last look before the merge.
- The `groupName` rules say which PRs move several packages at once. Review
  each package.
- The shared preset puts `!` only in the title of a major update and of a
  minor update from 0.x. In these titles, `!` alone is not a finding.

## A change under `kubernetes/`

If a chart version or the values of a HelmRelease change and `flate` is
available, render the HelmRelease. `references/rendering.md` says how.

### Exposure here

The question is not whether this repository sets the old thing. The question
is whether anything here depends on it. Search `kubernetes/` for the kind of
thing that changed:

- For a label key or value, search for what selects it. Examples are
  `matchLabels` and `selector` fields of monitors, network policies and
  disruption budgets, and label matchers in PromQL rules and dashboards.
- For a resource name, search for what refers to it. Examples are route
  backends, DNS names across namespaces
  (`<name>.<namespace>.svc.cluster.local`), selectors, and Flux `dependsOn`
  and `healthChecks`.
- For a value, a flag or a CRD field, search the HelmRelease `values`,
  `valuesFrom` and `postRenderers`, and the kustomize patches. Include the
  patches that the FluxInstance applies to every HelmRelease, such as the
  CRD upgrade policy. Also search the custom resources that other apps
  create from the dependency's CRDs (`apiVersion: <group>`).

Before you tell the author to rename something or to set a new value, make
sure that it is correct. Read the diff of the upstream PR, or the template of
the chart at the new tag. This command prints a file at a tag:

```
gh api -H "Accept: application/vnd.github.raw+json" "repos/<owner>/<repo>/contents/<path>?ref=<tag>"
```

If you cannot make sure, do not suggest an edit. Say what to look at after
the merge. A wrong edit that someone applies is worse than no edit.

Put a finding on the changed line in the diff. Name the dependent file and
line in its explanation.

### Accepted here

These are decisions of the maintainer, not findings:

- An app without a login of its own, where only the `envoy-internal` gateway
  exposes its web port. A release that adds an endpoint or an admin action
  behind that port does not change this. Neither does the first-run setup
  page of a new app, where the description has the administrator created
  right after the merge. Judge a route on `envoy-external`, a LoadBalancer
  Service for that port, or a new port as usual.
- A one-way migration of an app's own database, where a shared backup
  component covers that database. The Kopiur component takes a snapshot of
  the app's volume every hour. The CNPG component always archives the WAL,
  the change log of Postgres. If these backups stop, an alert fires. Flux
  tries a failed upgrade again and does not roll it back. Say in the summary
  that a revert needs a restore. If the release notes ask for a new backup,
  say which backup must succeed before the merge. If the migration deletes
  user data, breaks a running instance or needs another manual step first, it
  is a finding.
- The loss of disposable data on an `emptyDir` in an update that replaces
  the pod. Every rollout and node drain deletes that data too. If the change
  moves lasting data there, it is a finding. If the pod holds accepted work
  that nothing else has, such as queued mail, it is a finding too.
- A short failure to apply a resource before the thing that it needs exists,
  such as its CRD. Flux tries again within minutes. If the failure stays,
  disrupts a running workload, loses data or removes something still in use,
  it is a finding. If a workload starts too early or uses the wrong revision
  because a readiness check or a dependency is missing, it is a finding too.
- A memory limit without a memory request. This is the convention here.
- A missing comment for a clear value. Comments here are short on purpose.
  The same is true for a missing runbook entry for a one-time rollout step
  that the pull request description has. If the change makes a comment or a
  document wrong, it is a finding. If someone needs the explanation to
  operate, troubleshoot or recover the service, it is a finding too.
- The queries, labels and layout of a Grafana dashboard that upstream
  publishes. If the dashboard breaks here, it is a finding. An example is a
  panel that needs a datasource or a metric that this cluster does not have.

## What a check proves

- Write each inference out, and only one that the evidence supports. If the
  new chart renders, the tag exists and the values fit its schema. If this
  repository sets a value explicitly, a new default for it changes nothing.
  Look at each prerequisite that comes with it separately, such as a new
  kernel or Kubernetes version.
- Compare a version requirement with the version that this repository pins.
  A target in git does not prove that a rollout reached every node. Say that
  the line rests on the target.
- Put the evidence in the claim: the value and the file that has it, or the
  source that says so. "`auth.enabled: true` already set in the HelmRelease
  values" has its proof. "auth checked" does not.
- What the repository cannot show is not a check. An example is a setting
  that you change in the UI of an app, because the app keeps it on its
  volume. If a risk depends on such a setting, say what to look at before or
  after the merge. Do not report the risk on that assumption alone. If the
  evidence shows how a defect affects this deployment, it is a finding.

## In kritika

A checked line is a note on one thing that the review looked at. The
confidence scorer of kritika sees the description, the diff, the summary,
the checked lines, the sources and the names of the commands. It has no
tools, so it never sees what a command printed. A release note that no
checked line covers can lower its score.

- For an update, give a checked line to every breaking change and every
  upgrade note. Do the same for every step in the upgrade guide. Include an
  entry that touches nothing here. Name the entry, then say why it does not
  apply or what it changes.
- The scorer does not see this skill. If an entry under
  [Accepted here](#accepted-here) applies, give it a checked line with its
  evidence. For a migration, name the database and the backup component that
  covers it. A schedule does not prove that a backup succeeded, so do not
  say that it did.
