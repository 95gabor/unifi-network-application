# Dependency and security audit: 2026-12-03

Scope: this fork only (`95gabor/unifi-network-application`). The repo is a Helm chart with GitHub Actions workflows and a pre-commit config. It has no Dockerfiles, so the Node/Alpine base-image guideline does not apply directly. The container images in use are `linuxserver/unifi-network-application` (app) and `mongo` (embedded DB), both referenced from `charts/unifi-network-application/values.yaml`.

Previous audit: [`2026-11-26-dependency-audit.md`](./2026-11-26-dependency-audit.md) (shipped in PR #19). This report re-verifies the whole tree one week later and advances the two dependencies that moved.

## 1. Previous update PRs reviewed

| PR | State | Content | Status in this audit |
|---|---|---|---|
| #1–#5, #7–#12 | merged | appVersion bumps by the image-updater workflow | no action |
| #6 | **open** | `fix(chart): honor persistence toggles and pin helm-docs rev` (functional fix, not dependency work) | **left open**, mentioned for rebase (see §6) |
| #13 | merged | action/hook bumps, mongo digest pin | superseded by later PRs |
| #14 | closed | appVersion bump, superseded | no action |
| #15, #16 | merged | chart-releaser, helm-docs hook pin, conventional-pre-commit bumps | no action |
| #17 | merged | SHA pinning of all actions, Helm v4.3.1, app digest pin | earlier baseline |
| #18 | closed | audit doc 2026-11-19 | already closed (superseded by #19) |
| #19 | merged | app digest refresh, Helm v4.3.2, audit 2026-11-26 | **baseline for this audit** |

There are no open dependency-update PRs. The only open PR (#6) is a functional change and is unrelated to this dependency refresh.

## 2. Changes in this PR

| Item | Before | After | Reason |
|---|---|---|---|
| `linuxserver/unifi-network-application` digest (`values.yaml` `image.digest`) | `sha256:31d2bc6f…2e8b` | `sha256:f513921e…c988` | Upstream rebuilt tag `10.6.109` (and `latest`). The new value is the current multi-arch OCI index, confirmed against the live registry (`docker buildx imagetools inspect`). appVersion is unchanged (`latest` still resolves to `10.6.109`); only the image contents were refreshed upstream. |
| pre-commit `norwoodj/helm-docs` hook (`.pre-commit-config.yaml` `rev`) | `v1.14.2` | `v1.15.1` | Latest release. Keeps the pinned script in step with the regenerated README. |
| `gabe565/setup-helm-docs-action` helm-docs version (all 3 workflows) | *(unset → floating `latest`)* | `version: v1.15.1` | **Hardening.** The action defaulted to `latest`, so CI silently installed whatever helm-docs was newest at run time. Because the `helm-docs` pre-commit hook (`language: script`) calls that system binary, the generated README drifted as upstream released v1.15.0/v1.15.1 — an unpinned, non-reproducible toolchain (CWE-494 class). Now pinned and reproducible. |
| `charts/.../README.md` | helm-docs v1.14.2 output | helm-docs v1.15.1 output | Regenerated to match the pinned v1.15.1 (see §5 for how, given the binary could not be run here). |
| Chart version (`Chart.yaml`) | `0.5.1` | `0.5.2` | Patch bump for the digest refresh and toolchain pin; README version badge updated to match. |

### New image digest detail

`linuxserver/unifi-network-application:10.6.109` (= `:latest`), OCI image index `sha256:f513921ea25fc33a2a56f28a8d2111aeeba3dac1ab5e4eb72827b8d81351c988`:

| Platform | Manifest digest |
|---|---|
| linux/amd64 | `sha256:a0b0a4da4759941a4b579bcc567692b6feedfcebdf3980c81b9b187b2cf4607a` |
| linux/arm64 | `sha256:1e5130305ffd3d09069653c1beb020b96a6612f72314a1952fa5629c1f781643` |

The pin uses the multi-arch index digest, so both amd64 and arm64 nodes resolve correctly.

## 3. Checked, already current (no change)

**GitHub Actions** — all pinned to a full commit SHA with a version comment (per #17). Latest release tag confirmed with `git ls-remote --tags` against each upstream:

| Action | Pinned | Latest | SHA |
|---|---|---|---|
| actions/checkout | v7.0.1 | v7.0.1 | `3d3c42e5aac5ba805825da76410c181273ba90b1` |
| actions/setup-python | v7.1.0 | v7.1.0 | `6d4fd22b20465ccc0f7354476588e8df7c9ca0e0` |
| gabe565/setup-helm-docs-action | v1.0.4 | v1.0.4 | `d5c35bdc9133cfbea3b671acadf50a29029e87c2` |
| pre-commit/action | v3.0.1 | v3.0.1 | `2c7b3805fd2a0fd8c1884dcaebf91fc102a13ecd` |
| azure/setup-helm | v5.1.0 | v5.1.0 | `2f5e7bc67f1f9972ab16657bb795f36d8f04de0e` |
| helm/chart-releaser-action | v1.9.0 | v1.9.0 | `92c6b97fa9f664492a2592e0d1d80bc6bf378957` |
| docker/login-action | v4.8.0 | v4.8.0 | `8aa5831fb8d48d8f76594c7ddde61ae58019f550` |
| peter-evans/create-pull-request | v8.1.3 | v8.1.3 | `3ffccacd46053766916f087ce41d627c0b8cf2d1` |

**Helm CLI** (`release.yaml`, `azure/setup-helm` `version`): `v4.3.2` — still the latest `helm/helm` release.

**Pre-commit hooks** (`.pre-commit-config.yaml`):

| Hook | Pinned | Latest | Note |
|---|---|---|---|
| compilerla/conventional-pre-commit | v4.5.0 | v4.5.0 | current |
| pre-commit/pre-commit-hooks | v6.0.0 | v6.0.0 | current |
| gruntwork-io/pre-commit | v0.1.30 | v0.1.30 | current |
| norwoodj/helm-docs | **v1.15.1** | v1.15.1 | **bumped in this PR** (was v1.14.2) |

**Other tools:**
- semver-tool (image-updater): tag `3.4.0`, verified by the pinned SHA-256 of the downloaded script. Latest tag.
- `mongo:4.4.30` digest `sha256:4be76f67…62ef` — **unchanged** (live registry index digest matches the current pin). See finding H-1.

## 4. Findings (carried forward, re-verified)

Each item below changes runtime behavior or needs a maintainer decision/test, so none are auto-applied in this PR.

| ID | Sev | CWE | Finding | Recommended action |
|---|---|---|---|---|
| H-1 | High | CWE-1104 (unmaintained component) | `mongo:4.4.30` is end-of-life (Feb 2024); no further security fixes. Upstream supported lines: 7.0.x, 8.0.x (LTS), 8.3.x, 9.0.x. | Dedicated migration PR: PVC backup first, then stepwise `featureCompatibilityVersion` upgrade (4.4 → 5.0 → 6.0 → 7.0 → 8.0). 5.0+ needs AVX (x86) / ARMv8.2-A (arm64), so Raspberry Pi 4 is unsupported. Verify UniFi's MongoDB compatibility matrix first. Not auto-changed: an unattended data migration risks data loss. |
| H-2 | High | CWE-256 / CWE-312 | DB credentials stored in plaintext in `values.yaml`, env vars, and the init ConfigMap. | Move to a Kubernetes `Secret` (or an `existingSecret` value). |
| M-1 | Medium | CWE-1188 (insecure default) | Default `replace-me` passwords ship in `values.yaml`. | Fail rendering on defaults (`required` in the template). |
| M-2 | Medium | CWE-1188 | `dnsPolicy`/`hostNetwork`/`dnsConfig` referenced by templates but missing from defaults. Addressed in open PR #6, which is stale against `main`. | Rebase and merge #6. |
| M-3 | Medium | CWE-250 (excess privilege) | No pod/container `securityContext`, no `automountServiceAccountToken: false`, no MongoDB resource limits. | Add restricted defaults after a test deploy (the linuxserver s6 image may need specific user/caps). |
| M-4 | Medium | CWE-829 | Pre-commit hooks are pinned by tag, not commit SHA. | Pin to commit SHAs. Deferred to keep this diff focused. |
| L-1 | Low | CWE-494 | The image-updater takes the digest from the Docker Hub API, not a registry-manifest verification. | Optionally add a `docker buildx imagetools inspect` cross-check. |
| L-2 | Low | CWE-250 | `id-token: write` in `release.yaml` is unused (no keyless signing step). | Remove, or add a signing step. |
| L-3 | Low | CWE-200 | Personal email addresses in `Chart.yaml` maintainers. | Use role or GitHub noreply addresses. |
| L-4 | Low | CWE-250 | Job-level `contents: write` in `image-updater` and `sync-readme`. | Keep the minimum scope needed for push. |

**Resolved since the last audit:** the floating-`latest` helm-docs toolchain (previously implicit) is now pinned — see §2. This removes a non-reproducible-build / silent-drift risk that would eventually have broken the `pre-commit` step in `release.yaml` and `sync-readme.yaml` once the committed README no longer matched the newest helm-docs output.

## 5. Verification

**Run in this session:**
- YAML parse (`yq`) of all three workflows, `.pre-commit-config.yaml`, `Chart.yaml`, `values.yaml`: **OK**. The six files under `templates/` are Go templates and fail a plain YAML parse as expected.
- Action/hook pin inventory: every `uses:` in `.github/workflows` is a 40-hex commit SHA with a version comment; latest tags resolved against each upstream with `git ls-remote --tags`.
- Image digests verified against the **live registry** with `docker buildx imagetools inspect`: `10.6.109` and `latest` both resolve to index `sha256:f513921e…c988` (amd64 + arm64 sub-manifests listed in §2); `mongo:4.4.30` index digest unchanged.
- helm-docs v1.14.2 → v1.15.1 output delta verified by **diffing the default template source** (`pkg/document/template.go`) between the two tags. The only Markdown-output change affecting this chart is the Maintainers header `Url` → `URL` (#296); the Values-table rows are byte-identical (v1.15.1 only refactors the inline columns into passthrough sub-templates), there are no backticks in any default value (#386 n/a), and the file already ended with a single trailing newline (#368 n/a). The README was regenerated accordingly (header, version badge, digest row, footer stamp).
- Stale-reference search: no remaining `0.5.1`, `v1.14.2`, or the old digest in `charts/` (the previous audit doc retains them as history, intentionally).

**Not run in this session** (executing downloaded/container binaries is blocked by the sandbox — the same limitation noted in the 2026-11-26 audit):
- `pre-commit run --all-files` (`helmlint`, `helm-docs` v1.15.1)
- `helm lint charts/unifi-network-application` and `helm template …` (default, `--set image.tag=…`, `--set image.digest=""`)
- `actionlint` / `zizmor` on the workflows
- The live `release.yaml` Helm v4.3.2 path (runs on `main` only)

Because the README was regenerated by hand (template-diff method above) rather than by the tool, please run the full verify in CI or locally before merging:
```
pre-commit run --all-files
helm lint charts/unifi-network-application
helm template charts/unifi-network-application | grep image:
```
With `setup-helm-docs-action` now pinned to v1.15.1, the CI `pre-commit` step reproduces exactly the README committed here.

## 6. Related PRs

- **#6** (open, `fix(chart): honor persistence toggles and pin helm-docs rev`): not a dependency PR, not changed here. Its `.pre-commit-config.yaml` change targets the old `helm-docs` `rev` and now also conflicts with this PR's v1.15.1 bump; it needs a rebase against `main`. Left open for the owner (tracked as finding M-2).
- #19 (merged): previous audit — the baseline for this report.
- #18 (closed), #13–#17 (merged/closed): no action.

## 7. Open questions for the maintainer

1. Approve the MongoDB 4.4 → 8.0 migration plan (H-1) and pick a maintenance window.
2. Approve restricted pod defaults (M-3) after a test deployment.
3. Confirm whether `Chart.yaml` maintainer emails should be replaced (L-3).
