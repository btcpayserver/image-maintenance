# Updating Docker-gen and ACME companion

Read [shared conventions](conventions.md); use this guide's release rules for
these images.

Treat these images as a coupled nginx toolchain. Review both upstreams during
each update, even if only one needs a release.

## Repositories and workspace

| Component | BTCPay fork | Upstream | Published image |
| --- | --- | --- | --- |
| Docker-gen | `btcpayserver/docker-gen` | `nginx-proxy/docker-gen` | `btcpayserver/docker-gen` |
| ACME companion | `btcpayserver/docker-letsencrypt-nginx-proxy-companion` | `nginx-proxy/acme-companion` | `btcpayserver/letsencrypt-nginx-proxy-companion` |

Use `submodules/docker-gen` and
`submodules/docker-letsencrypt-nginx-proxy-companion`. Check open PRs and configure
`upstream` using the table. Verify branch names: forks use `master`, upstream uses
`main`. Use separate clones for concurrent updates.

## 1. Select upstream and review compatibility

Set `UPSTREAM` from the table and capture the latest stable release:

```bash
UPSTREAM_TAG=$(gh release view --repo "$UPSTREAM" --json tagName --jq .tagName)
git check-ref-format "refs/tags/$UPSTREAM_TAG"
gh release view "$UPSTREAM_TAG" --repo "$UPSTREAM"
```

Compare against published fork images and read every intervening release's notes
and migration guidance.

In the fork clone, fetch origin and the selected upstream tag, verifying its
peeled commit against the authoritative remote:

```bash
git fetch origin
git fetch --no-tags upstream "refs/tags/$UPSTREAM_TAG:refs/tags/$UPSTREAM_TAG"
git ls-remote upstream "refs/tags/$UPSTREAM_TAG" "refs/tags/$UPSTREAM_TAG^{}"
```

Fetch upstream history as needed for the shared patch inventory.

Image-specific compatibility requirements:

- Preserve Docker-gen's `read` and `coalesceempty` functions and suppression of
  empty `groupByMulti` keys. Removing them requires a separately approved
  consumer migration.
- Check acme.sh certificate-state compatibility and document unsafe rollback
  paths between the deployed and proposed versions.

## 2. Rebase and validate the fork patches

Find the merge base between the fork's `origin/master` and its verified previous
upstream history. List and review **every** fork commit after that base. Create
a new local preparation branch from `origin/master` and rebase the required
patches onto the selected tag:

```bash
git switch -c "maintenance/$PROJECT-$UPSTREAM_TAG" origin/master
git rebase --onto "$UPSTREAM_TAG" "$MERGE_BASE"
```

Set `PROJECT` to `docker-gen` or `acme-companion` and `MERGE_BASE` to the reviewed
commit. Retain only necessary BTCPay patches; exclude maintenance instructions.

Complete shared patch review. Add or update regression tests for retained BTCPay
patches, run the upstream test suite, and build the Alpine image locally
(`Dockerfile.alpine` for Docker-gen; inspect the companion's current `Dockerfile`).

Use regression fixtures to exercise template compatibility functions and empty
grouping behavior, not just template parsing. Validate companion startup and
configuration; never use production certificate state or request live
certificates as a routine smoke test.

Review `.github/workflows/build-publish.yml` and test workflows after the rebase:

- Retain current upstream action versions, permissions, SBOM and provenance.
- Publish only the intended BTCPay image for `linux/amd64`, `linux/arm64` and
  `linux/arm/v7`.
- Adapt branch triggers and `latest` conditions to the fork's `master`.
- Inspect all push/dispatch triggers and Docker metadata outputs. Ensure
  preparation validation cannot log in or publish: branch pushes and manual
  dispatch can trigger publication, not just tags.

## 3. Approved publication

Use `<upstream-version>-1`, incrementing the BTCPay revision for another build,
not `basedon-*`. Match workflow triggers (companion: `v*`; Docker-gen: `*.*.*`)
and inspect metadata output for the exact image tag and aliases. Semver metadata
can strip a leading `v`. Check Git and registry availability, including aliases.

Agree on the integration strategy with the maintainer. Publication and `master`
rewrites require approval; for a rewrite, record the reviewed remote SHA and use
`--force-with-lease=refs/heads/master:<reviewed-old-sha>`.

After approval, verify remote `master` equals the tested source, create an
annotated release tag at that exact commit, verify its peeled target, and push
only the intended tag. Watch `build-publish.yml` to successful completion. Verify
`DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` configuration and repository write
access without exposing credentials.

From this repository root, verify the published image with the shared image
helper (set `IMAGE` and `IMAGE_VERSION` to the exact published reference):

```bash
bash scripts/check.sh image "$IMAGE:$IMAGE_VERSION"
docker buildx imagetools inspect "$IMAGE:$IMAGE_VERSION"
docker buildx imagetools inspect "$IMAGE:$IMAGE_VERSION" \
  --format '{{json .Provenance}}'
```

Require all three platforms and source identity matching the approved commit.
Repeat applicable version/startup/template smoke checks against the **published**
image, not only the local build. Record evidence as required by shared conventions.

Complete the [submodule pin handoff](conventions.md#submodule-pin-handoff): after
approved publication and verification, commit and push the published source pin
without requesting separate approval.
