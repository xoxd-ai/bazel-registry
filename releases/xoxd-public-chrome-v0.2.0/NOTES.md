xoxd_public_chrome 0.2.0 lets a translated page pass its own words to the navigation and the theme picker. `PublicNavigation` and `ThemePicker` take an optional `labels` prop. A label left out keeps its English default, the 0.1.0 word, so a caller that passes no `labels` renders the 0.1.0 markup. The package index and a new `./labels` entry export `NavigationLabels`, `ThemePickerLabels`, the defaults `DEFAULT_NAVIGATION_LABELS` and `DEFAULT_THEME_PICKER_LABELS` and the merge helpers `navigationLabels` and `themePickerLabels`. The `./labels` entry imports no Svelte component. The archive is MIT licensed and built from site.scaffold commit cdc1e230209e97f96358452c1d9506661eabac85. The source repository remains private.

A consumer site on 0.1.0 must change these things:

- Pin `svelte` to exact `5.57.2`. The peer was `^5.56.8`. Skeleton peers stay exact `5.0.1`.
- Update the `bazel_dep` on `xoxd_public_chrome` to `0.2.0`. Its `compatibility_level` stays 1.

The archive contains no agent directives, private CI, private documentation, credentials or telemetry.

Use it through this registry: `bazel_dep(name = "xoxd_public_chrome", version = "0.2.0")`. It supplies `@xoxd_public_chrome//:pkg`, linked as `@xoxd/public-chrome`. No npm registry or authentication is needed. SHA256SUMS and manifest.json record the exact archive bytes: sha256 59e9b3b550769eb68b82b9f3d8bfa76b3d0fbcd62b16c64e4b91b162b7c0b2fa, 23 files.

Validated: deterministic normalized archive. The registry verifier and its admission fixtures pass. Verify the published asset downloads anonymously after publication.
