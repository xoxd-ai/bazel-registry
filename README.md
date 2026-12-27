# xoxd-ai/bazel-registry

An [in-house Bazel module registry](https://bazel.build/external/registry) for
Tinyland-authored Bzlmod modules (`tummycrypt_*`, `rules_tectonic`,
`spear_resumes`, `dsa_study_packet`, ...). It is a static, content-addressed
directory of `MODULE.bazel` + `source.json` + `metadata.json` triples under
`modules/<name>/<version>/`, served to consumers over raw GitHub URLs. The root `MODULE.bazel`,
`BUILD.bazel` and `.bazelrc` hold only this repo's own checks, which
GloriousFlywheel runs (see "Validation" below). Consumers never read them.

## Estate Bazel version SSOT

The estate-wide proven Bazel version is recorded once, in this repo's root
[`.bazelversion`](./.bazelversion). Every Tinyland repo that runs Bazel
converges its own root `.bazelversion` to that same value. Bumping it is a
deliberate, cross-repo decision tracked by a Linear issue (the current value,
convention, and full rationale are in
[`docs/bazel-adoption-v0.md`](./docs/bazel-adoption-v0.md)), not a per-repo
drift.

### `.bazelversion` here

Bazel at this root runs the registry checks under this version. It is also
consumed two ways by copy:

1. `npm run smoke:resolve` / `npm run smoke:stage1-consumer`
   (`scripts/smoke-active-registry.mjs`,
   `scripts/smoke-stage1-consumer-targets.mjs`) each copy it verbatim into a
   generated temp smoke workspace before invoking `bazel mod graph` /
   `bazel build` there.
2. Spoke repos carry their own root `.bazelversion`. They converge it to this
   value by hand when they re-pin this registry, and record the value they
   converged on next to that pin; each spoke's `scaffold-doctor` then holds
   them to their recorded value. That check is offline — it catches spoke-side
   drift, it does not read this file over the network. See
   [`docs/bazel-adoption-v0.md` §5](./docs/bazel-adoption-v0.md#5-conformance-gate-scaffold-doctor-ssot-check)
   for the exact limits.

`npm run validate` cross-checks `.bazelversion` here against the pin recorded
in `package.json`'s `bazelEstate.version`, so a drift between the two
is caught even without running the network/token-dependent smoke scripts.

## The two-registry chain

Consumers resolve Bzlmod modules through a fixed two-registry chain, in
order: this registry first (in-house modules resolve before anything else),
then `bcr.bazel.build` (Bazel Central Registry) as fallback. See
[`docs/bazel-adoption-v0.md` §2](./docs/bazel-adoption-v0.md#2-two-registry-chain).

## How spokes pin this registry

Spokes pin this registry to an immutable commit SHA in their own `.bazelrc`
(`common --registry=https://raw.githubusercontent.com/xoxd-ai/bazel-registry/<40-char-sha>`),
not the mutable `main` ref, so module metadata cannot change silently
underneath them. A sibling spoke's documented refresh one-liner (quoted verbatim
in [`docs/bazel-adoption-v0.md` §3](./docs/bazel-adoption-v0.md#3-exact-sha-registry-pin-convention))
is the canonical way to re-pin after this registry advances:

```
sed -i '' "s|bazel-registry/[0-9a-f]\{40\}|bazel-registry/$(gh api repos/xoxd-ai/bazel-registry/commits/main --jq .sha)|" .bazelrc
```

A SHA bump must land alongside a `MODULE.bazel.lock` refresh in the same
commit — see `docs/bazel-adoption-v0.md` §3 for the full convention.

## Validation

- `npm run validate` (`scripts/validate-registry.mjs`) — pure static checks:
  every `source.json` has SRI integrity, no `tinyland.dev` tarball
  references, its `url` resolves to an allowed GitHub source host (a
  `github.com/<owner>/<repo>/archive/refs/tags/<tag>.tar.gz` release archive,
  a versioned `github.com/<owner>/<repo>/releases/download/<tag>/<asset>.tar.gz`
  release asset, an `api.github.com/repos/<owner>/<repo>/tarball/<ref>`
  authenticated tarball for private repos, or a
  `raw.githubusercontent.com/xoxd-ai/<repo>/<40-hex commit>/<path>.tar.{gz,xz}`
  blob of a public `xoxd-ai` repo with one well-formed sha256 integrity --
  package-registry hosts such as
  `registry.npmjs.org` and `npm.pkg.github.com` are explicitly refused),
  `metadata.json` and `MODULE.bazel` agree on name/version, and
  `.bazelversion` matches the recorded estate pin. No network.
- `npm run test:validate-source-hosts`
  (`scripts/test-validate-registry-source-hosts.mjs`): fixture-driven
  negative control for the source-host allowlist above. Builds throwaway
  one-module registry fixtures in a temp dir and runs `validate-registry.mjs`
  against each, proving both that allowed URL shapes still pass and that
  `registry.npmjs.org`, `npm.pkg.github.com`, and any other unlisted host are
  rejected. `npm run validate` alone can't prove the refusal path: this
  repo's real `modules/` tree has no disallowed-host entries to exercise it.
- `scripts/check-immutable-history.mjs` (`//:immutability_gate_test`):
  rejects edits to already-shipped module version directories (immutability
  gate). It reads the pushed window's authenticated Git history, which GF's
  head work stages into `gf_history_inputs/`; `just immutability-gate` stages
  the same window locally.
- GloriousFlywheel runs all of these as the `validate` and
  `immutability-gate` rows of `.github/lanes.json`, for every pushed head.
  The `validate` row also builds the token-free consumer surfaces below,
  resolved from this checkout's own registry tree through the root
  `MODULE.bazel` (`file://%workspace%`). A developer runs the same targets with
  `just check` (TIN-8469).
- `npm run smoke:resolve` / `npm run smoke:stage1-consumer` — network and
  GitHub-token dependent; exercise `.bazelversion` and this registry's module
  metadata through real `bazel mod graph` / `bazel build` runs in throwaway
  workspaces. Each smoke finds `bazelisk` or `bazel` on `PATH` without
  running it, starts its server with `--max_idle_secs=120` and runs
  `bazel shutdown` before it deletes the workspace (TIN-5770).
- `npm run smoke:scheduling-kit-only` / `npm run
  smoke:scheduling-bridge-only` / `npm run smoke:tempo-store-only` — isolated
  one-direct-dependency consumers.
  Each resolves the selected graph and builds only that module's `//:pkg`, so
  an aggregate root dependency cannot raise and mask scheduling-bridge's
  declared scheduling-kit edge. The bridge proof reads the latest active
  published bridge version and its declared kit version directly from registry
  metadata; it does not invent an unpublished successor.
  The tempo-store consumer has two extra dependencies while 0.1.0 is the newest
  version: `aspect_bazel_lib` 2.22.5 and `rules_nodejs` 6.7.3. That entry
  declares neither, and the older versions it selects alone do not load on
  Bazel 9. A newer tempo-store version
  must declare its own (TIN-8469).

- `npm run smoke:public-frontend-only` / `npm run smoke:rules-tectonic-only`
  — token-free consumers of public archives: `xoxd_public_chrome` +
  `xoxd_theme` (public-frontend release assets) and `rules_tectonic` (public
  tag archive, `//tectonic:all`). They never attach credentials, even if a token
  is in the environment, so a green run proves the public path. GF's
  `validate` row builds the same targets for every pushed head, resolved from
  the root `MODULE.bazel` pins (TIN-8469).

- `npm run smoke:prompt-toon-only` is a token-free consumer of the public
  `prompt_toon` tag archive. It builds the data-only surface,
  `//:delegation_policy` and `//:skills`, and checks that the graph selects the
  latest published version. GF's `validate` row builds the same targets.

The three isolated package smokes are required GF/self-hosted CI steps in
`.github/workflows/validate.yml`. Kit, Bridge and Tempo consume commit-pinned
private archives through GitHub's authenticated API tarball endpoint and fail
closed when `TINYLAND_REGISTRY_GITHUB_TOKEN` is absent. All three run only in
the `trusted-private-consumers` job. It runs on main and on a pull request
whose head branch lives in this repository, never on a fork (TIN-8910). The kit smoke moved there when
`xoxd-ai/scheduling-kit` went private (TIN-8727). It builds the newest kit
entry, `1.0.0.bcr.1`. The bridge smoke builds `0.9.0`, which pins kit
`0.12.0.bcr.1` so the kit edge also resolves to an API tarball. The aggregate
and Stage 1
legacy-compatibility audits still run and report their failures, but they do not
mask or block current package successors while immutable older private entries
retain browser-archive URLs that GitHub App tokens cannot read.

The aggregate audit (`smoke:resolve`) leaves out exactly one module,
`dsa_study_packet`: its 0.2.0 entry pulls rules_python 2.4.0, which needs
Bazel 9 (`flag_alias`). It was excluded while the estate Bazel was 8.2.1.
The estate value is now 9.2.0 (TIN-5447, R804). Lifting the exclusion is a
follow-up once the trusted log shows the next failure.
`AUDIT_EXCLUDED_MODULES` in `scripts/smoke-active-registry.mjs` holds the list
and the reason, and the step logs every exclusion. `continue-on-error` stays
on this step until the post-merge trusted log shows what the next failure is;
removing it is a follow-up.

## Docs

- [`docs/bazel-adoption-v0.md`](./docs/bazel-adoption-v0.md) — the full
  estate-wide Bazel adoption spec (Step A): single-version convergence,
  the two-registry chain, the exact-SHA pin convention, endpoint-free
  `.bazelrc.flywheel`, and the scaffold-doctor conformance gate. Step B
  (Bazel 9.x migration) is specified separately in
  `docs/bazel-9x-migration-spec-v0.md` (TIN-3897).
