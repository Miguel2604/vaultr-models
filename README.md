# vaultr-models

Public model artefacts consumed by the [Vaultr](https://github.com/Miguel2604/Pin)
mobile app at runtime. Each release is an immutable, tag-versioned bundle
of weights downloaded by the app during onboarding.

This repository exists because the main Vaultr source is private; model
weights, however, are Apache 2.0–licensed and need a public,
unauthenticated CDN so that end users on iOS and Android can download
them without GitHub credentials. GitHub Releases gives us a Fastly-backed
CDN with tag-based immutable URLs at zero infrastructure cost.

## Releases

| Tag | Platform | Model | License | Size (zip) |
|-----|----------|-------|---------|------------|
| [`smolvlm-500m-android-v1`](https://github.com/Miguel2604/vaultr-models/releases/tag/smolvlm-500m-android-v1) | Android | SmolVLM-500M-Instruct (Q8 GGUF) | Apache 2.0 | ~496 MB |

iOS uses Apple's CDN for FastVLM and is not mirrored here.

## URL contract

Each release exposes a single zip asset whose name matches the tag:

```
https://github.com/Miguel2604/vaultr-models/releases/download/<tag>/<tag>.zip
```

The Vaultr app's `CaptionModelService.getModelUrl()` references this
URL directly. Once a tag is published, the URL is treated as immutable.
A new model version means a new tag, a new zip, and a new app release
that points at it.

## Attribution

Each release archive ships with `LICENSE` (Apache 2.0) and `NOTICE`
files that attribute the upstream model authors. See the in-archive
`NOTICE` for the canonical attribution; the per-release notes summarise
the same information.

## Why a separate repo

- The Vaultr application source is private; model weights are public.
- GitHub release assets in private repos require authentication to
  download. Mobile apps cannot ship credentials. Splitting the public
  bits into their own repo solves this cleanly.
- The split also keeps the main repo's clone size sane — model assets
  stay in this repo's release storage, never in git history.
