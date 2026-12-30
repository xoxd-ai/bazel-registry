# Private module sources

Linear: TIN-8727. First measured on November 26, 2026. Checked against main
on December 21, 2026 (TIN-9251).

This page says how a module whose source repository is private is listed
here, and what a consumer needs to fetch it. It changes no shipped entry.
Shipped versions stay immutable under the rule in [AGENTS.md](../AGENTS.md).

## Which sources are private

The `repositories:` list of the token step in
[`.github/workflows/validate.yml`](../.github/workflows/validate.yml) names
the private source repositories that the `trusted-private-consumers` job
reads. Three of them carry the history on this page:

| Module | Source repository | Private since |
| --- | --- | --- |
| `tummycrypt_scheduling_bridge` | `xoxd-ai/scheduling-bridge` | Before this page |
| `tummycrypt_scheduling_kit` | `xoxd-ai/scheduling-kit` | November 26, 2026 |
| `tummycrypt_tinyland_business_pg` | `xoxd-ai/tinyland-business-pg` | November 26, 2026 |

## Shipped entries

Every shipped `tummycrypt_scheduling_bridge` entry from 0.7.2 up uses the API
tarball form. Kit and business_pg entries come in two forms.

| Form | Kit versions | business_pg versions |
| --- | --- | --- |
| Browser tag archive, `github.com/<owner>/<repo>/archive/refs/tags/<tag>.tar.gz` | 1.0.0 and every version before it | 0.1.0, 0.1.1 and 1.0.0 |
| API tarball at a full commit | 0.11.1.bcr.1, 0.12.0.bcr.1, 1.0.0.bcr.1 and 2.0.0 | 0.1.1.bcr.1, 1.0.0.bcr.1, 2.0.0 and 2.1.0 |

Each `.bcr.1` entry relists the release before it in the API tarball form.
Some older tag archive entries name an earlier owner. GitHub redirects those
to `xoxd-ai`.

What a fetch of a tag archive did on November 26, 2026:

| Request | Answer |
| --- | --- |
| No credential | 404 |
| A personal access token with `repo` scope, sent to `github.com` | 302 to a `codeload.github.com` URL that carries its own signed token |
| That codeload URL, with no credential | 200 |

With the token, the bytes matched the recorded `integrity` for kit 0.11.1,
0.12.0 and 1.0.0 and for business_pg 0.1.1 and 1.0.0. The tag archive
entries are still correct. They need a credential that `github.com` accepts.

The Validation section of the [README](../README.md) records that GitHub App
installation tokens cannot read browser archive URLs. This page did not test
an App token.

## How the next versions are listed

A new version of a module whose source is private uses the API tarball form
at a full commit:

```json
{
  "url": "https://api.github.com/repos/xoxd-ai/<repo>/tarball/<40-hex commit>",
  "strip_prefix": "xoxd-ai-<repo>-<40-hex commit>",
  "integrity": "sha256-<base64>",
  "archive_type": "tar.gz"
}
```

1. Use the full 40 character commit of the release tag, never the tag name.
2. Set `archive_type`, because the URL has no file extension.
3. The top directory of the archive is `<owner>-<repo>-<commit>`. Read it
   from the archive, then set `strip_prefix` to it.
4. Fetch the tarball twice and record the `integrity` only when both hashes
   match. The kit's 1.0.0 commit, `e439322375843aac69ff89c6c89dfe9240f3d11a`,
   gave the same hash on two fetches on November 26, 2026. That commit is the
   one `1.0.0.bcr.1` lists.

GitHub writes the owner and the repository name into that top directory. An
owner rename or a repository rename therefore changes the bytes behind a
shipped API tarball URL. Cut a version in this form after a planned rename has
landed, so its entry names the final repository. An owner rename is handled
through `registry-owner-renames.json`. That file has no rule for a repository
rename, so an entry cut before one would need a new version.

## What a consumer needs

For an entry in the API tarball form:

1. A Bazel credential helper registered for `api.github.com` and for
   `codeload.github.com`. Bazel asks the helper on each host it reaches.
2. The helper answers only for `xoxd-ai` repositories the token can read.
   A token sent with a request for a repository it cannot read turns even a
   public archive into a 404.
3. A GitHub App installation token with `contents: read`. Its
   `repositories:` list names every private source repository the build
   fetches, not only `scheduling-bridge`.

For a shipped entry in the tag archive form, a consumer has two choices.
It can move to an entry in the API tarball form, such as the `.bcr.1`
relisting of the same release. Or it can register a helper for `github.com`
that sends a token GitHub accepts there. That helper must also match the
earlier owner paths that redirect.

## The registry's own checks

GloriousFlywheel runs the `validate` and `immutability-gate` rows of
`.github/lanes.json` for every pushed head. A GF worker has no network for
private sources, so those rows build no private module.

The private source smokes run in the `trusted-private-consumers` job of
`.github/workflows/validate.yml`. That job runs on a push to main, on a
dispatch and on a pull request whose head branch lives in this repository.
It never runs for a fork pull request. Its token covers `scheduling-kit`
and `tinyland-business-pg` as well as `scheduling-bridge`. The
`smoke:scheduling-kit-only` step builds the newest listed kit version. The
`smoke:touched` step builds the newest listed version of each module that a
change touched.

A fork pull request that adds a private module version therefore gets no
private source build before merge. The first build of that version runs in
the trusted job on the push to main.
