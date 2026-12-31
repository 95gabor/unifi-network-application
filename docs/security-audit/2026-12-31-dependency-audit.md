# Dependency and security audit: 2026-12-31

Scope: this fork only (`95gabor/unifi-network-application`), a Helm chart with GitHub Actions workflows and a pre-commit config. There are no Dockerfiles, so there is no base image to update. The container images in use are referenced from `charts/unifi-network-application/values.yaml`.

Previous audit: [`2026-12-24-dependency-audit.md`](./2026-12-24-dependency-audit.md) (PR #23).

## 1. Changes in this PR

| Item | Before | After | Reason |
|---|---|---|---|
| peter-evans/create-pull-request (`image-updater.yaml`) | v8.1.4 `197560e4…` | v8.1.5 `e5b5aa8e18f676760a46ca8f5678522165749f77` | Security: removes Undici 5 (see below) |
| 4 pre-commit hook repos (`.pre-commit-config.yaml`) | pinned by tag | same versions, pinned by commit SHA | Resolves finding M-4 (CWE-829): a tag can be moved, a commit cannot |

No chart file changed, so the chart version stays at `0.5.5` and merging does not trigger a chart release.

### create-pull-request v8.1.5

The release contains one commit, dated 2026-12-23: "fix: upgrade Actions toolkit to remove Undici 5 (#4565)". It changes only dependencies and the bundled `dist/index.js`; `action.yml` and `src/` are identical, so inputs and behavior in the action's own source are unchanged.

`npm audit --omit=dev` against each version's lockfile:

| Version | High | Moderate | Vulnerable packages |
|---|---|---|---|
| v8.1.4 | 2 | 1 | `undici` 5.29.0, `@fastify/busboy`, `@actions/http-client` (via undici) |
| v8.1.5 | 0 | 0 | none |

Selected advisories cleared by the bump:

| Advisory | CWE | Issue |
|---|---|---|
| GHSA-2mjp-6q6p-2qxm | CWE-444 | undici HTTP request/response smuggling |
| GHSA-2m5v-pch6-74hx | CWE-295 | undici TLS certificate validation bypass |
| GHSA-4992-7rv2-5pvq | CWE-93 | undici CRLF injection via `upgrade` |
| GHSA-35p6-xmwp-9g52 | CWE-367 | undici response queue poisoning |
| GHSA-g9mf-h72j-4rw9 | CWE-770 | undici unbounded decompression |
| GHSA-x8mw-p69m-v3mx | CWE-754 | busboy denial of service |

These are lockfile matches. Whether each one is reachable from this workflow was not analyzed.

### Hook SHAs

| Hook | Version | Commit |
|---|---|---|
| compilerla/conventional-pre-commit | v4.5.0 | `33b50eb042bee26eac0ee96ad84aa9c1b4dccdd8` |
| pre-commit/pre-commit-hooks | v6.0.0 | `3e8a8703264a2f4a69428a0aa4dcb512790b2c8c` |
| gruntwork-io/pre-commit | v0.1.30 | `40f924cd642f5dc98d12bd97b07f3752223553da` |
| norwoodj/helm-docs | v1.16.1 | `5580cba648acd95542447c4240c78a65a01db437` |

Use `pre-commit autoupdate --freeze` for future updates to keep the SHA pins and `# frozen:` comments.

## 2. Checked, already current

Latest versions were taken from upstream release tags with `git ls-remote --tags`. Every action pin was matched to its tag's commit.

- **Actions**: checkout v7.0.1, setup-python v7.1.0, setup-helm-docs-action v1.0.4, pre-commit/action v3.0.1, setup-helm v5.1.0, chart-releaser-action v1.9.0, login-action v4.8.0
- **Tools**: Helm v4.3.3, helm-docs v1.16.1, semver-tool 3.4.0 (pinned checksum still matches the download)

**Container images**, read from `registry-1.docker.io`:

| Image | Multi-arch digest | Status |
|---|---|---|
| `linuxserver/unifi-network-application:10.6.111` | `sha256:cddabd63d5a1a4f11f476e26e889b679b368131b968047a26d4b81cc3c513f91` | same as `:latest`, pin unchanged (amd64, arm64) |
| `mongo:4.4.30` | `sha256:4be76f674fc4b27859816811b8baa3c51830eb1dbf4ca81a51e26b79edd662ef` | pin unchanged, but the 4.4 line is end-of-life (H-1) |

## 3. Findings

| ID | Sev | CWE | Finding | Status / recommended action |
|---|---|---|---|---|
| H-1 | High | CWE-1104 | `mongo:4.4.30` is end-of-life and gets no security fixes | Open. Needs a planned, stepwise 4.4 → 5.0 → 6.0 → 7.0 → 8.0 migration with a PVC backup. 5.0+ needs AVX on x86 or ARMv8.2-A on arm64. Not automated because of the data-loss risk |
| H-2 | High | CWE-256, CWE-312 | DB credentials are plaintext in values, env vars and the init ConfigMap | Open. Move to a Secret / `existingSecret` |
| M-1 | Medium | CWE-1188 | Default `replace-me` passwords | Open. Fail rendering on defaults |
| M-2 | Medium | CWE-1188 | `dnsPolicy`, `hostNetwork`, `dnsConfig` missing from defaults | Open. Addressed by PR #6, which conflicts with `main` |
| M-3 | Medium | CWE-250 | No `securityContext`, service account token automounted, no MongoDB limits | Open. Needs a test deployment |
| M-4 | Medium | CWE-829 | Pre-commit hooks pinned by tag | **Resolved in this PR** |
| L-1 | Low | CWE-494 | Image-updater trusts the Docker Hub API digest without a registry check | Open |
| L-2 | Low | CWE-250 | Unused `id-token: write` in `release.yaml` | Open |
| L-3 | Low | CWE-200 | Personal email addresses in `Chart.yaml` | Open, maintainer decision |
| L-4 | Low | CWE-250 | Job-level `contents: write` in two workflows | Open. Needed for push |
| L-5 | Low | CWE-1104 | New: `image-updater.yaml` exits when `appVersion` is unchanged, so it misses upstream rebuilds of the same tag | Open. Compare the digest as well as the version |
| L-6 | Low | CWE-522 | New, from zizmor (`artipacked`, low confidence): checkout keeps credentials in `release.yaml` and the `gh-pages` checkout of `sync-readme.yaml` | Accepted for `sync-readme.yaml`, which pushes with them; `release.yaml` needs a check of what chart-releaser relies on |

## 4. Verification

| Check | Result |
|---|---|
| `pre-commit run --all-files` with the SHA pins | pass, including helmlint and Helm Docs (no README diff); `check-executables-have-shebangs` skipped, no matching files |
| `conventional-pre-commit` commit-msg hook | pass |
| `helm lint` (v4.3.3) | 0 failed |
| `helm template` | both images render with the expected digests; a custom tag or empty digest omits the app digest |
| `actionlint` | no issues |
| `zizmor --offline` | 0 high, 2 medium (L-6), 13 suppressed |
| YAML parse of workflows, configs and rendered manifests | pass |

Not run:

- The updated action in a live workflow. No workflow runs on pull requests, so its first real run is the next `image-updater` run after merge.
- `govulncheck` on the Helm and helm-docs binaries, because `vuln.go.dev` is blocked by the session's network policy.
- A CVE scan of the container image contents, and a deployment to a cluster.

## 5. Related PRs

- **#6** (open, `fix(chart): honor persistence toggles and pin helm-docs rev`): a functional fix, not an update PR, so it is left open. It conflicts with `main`. Its helm-docs pin (v1.14.2) is obsolete; the persistence and DNS fixes are still useful and need a rebase.
- **#24** (closed): the image-updater's 10.6.111 bump, already covered by #23.
- **#23** (merged): previous audit and baseline. Earlier update PRs are listed in that report.

No open dependency-update PR needs closing.
