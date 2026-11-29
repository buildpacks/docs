+++
title="Understand build failures"
weight=99
summary="How to troubleshoot when things go wrong."
+++

While `Buildpacks` help developers transform source code into container images that can run on any cloud, creating an error-free experience remains far from achieved.

This guide catalogs some commonly reported issues that may prevent image build completion and provides troubleshooting tips to help end-users navigate these issues.

If you would like to report an issue, please open a PR against this page using the included template (see bottom of page in Markdown).

#### Issue: `ERROR: failed to build: failed to fetch base layers: saving image with ID "sha256:<sha256>" from the docker daemon: Error response from daemon: unable to create manifests file: NotFound: content digest sha256:<sha256>: not found`

**Occurs when**: building and saving to a docker daemon
**Analysis**: this seems to indicate a problem with the underlying image store in `Docker`
**Remediation**: remove existing images with `docker image prune` (potentially, from multiple storage drivers if switching between `overlay2` and `containerd`)
**Related error messages**:

* `ERROR: failed to initialize analyzer: getting previous image: get history for image "test": Error response from daemon: NotFound: snapshot sha256:<sha256> does not exist: not found`
* `ERROR: failed to export: saving image: failed to fetch base layers: open /tmp/imgutil.local.image.<identifier>/blobs/sha256/<sha256>: no such file or directory`

**For more information**:

* [Issue link on GitHub](https://github.com/buildpacks/pack/issues/2270)
* [Slack thread](https://cloud-native.slack.com/archives/C0331B61A1Y/p1717422902392339?thread_ts=1717185700.984459&cid=C0331B61A1Y)
* [Another Slack thread](https://cloud-native.slack.com/archives/C033DV8D9FB/p1730243369203799)

#### Issue: `failed to fetch base layers` with the containerd image store

**Occurs when**: `pack build` exports an image to the local Docker daemon (`--publish` is not set), Docker Engine is older than 29.9.0, and the daemon uses the containerd image store.

**Analysis**: A Docker pull could reuse an already-unpacked layer without fetching the compressed blob for the run image. The image can run, but `docker save` fails when the lifecycle tries to export its base layers.

**Remediation**: Upgrade the Docker daemon to Engine 29.9.0 or later. In CI, check the **Server** version in `docker version`; updating only the Docker CLI does not fix this issue. Use `docker info` to check whether the daemon uses the containerd image store.

**Related error messages**:

* `failed to fetch base layers: ... no suitable export target found: image with reference ... was found but does not provide the specified platform`
* `failed to fetch base layers: open /tmp/imgutil.local.image.*/blobs/sha256/...: no such file or directory`

**For more information**:

* [Buildpacks issue #2747](https://github.com/buildpacks/pack/issues/2747)
* [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29/)

<!--
#### Issue: `<error text>`
**Occurs when**: <creating a builder, building, running the application, etc.>
**Analysis**: < why this issue occurs >
**Remediation**: < how to avoid this issue >
**Related error messages**:
* `<error text>`
**For more information**:
* <link to GitHub issue, Slack thread, etc.>
--->
