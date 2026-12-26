# app-forge fork notes

This public fork exists for the **mac-app-forge** build pipeline. The
`appforge/local` branch carries the minimal local changes needed by the
app-forge recipe and stays based on the pinned upstream release below.

- Upstream: https://github.com/ejbills/DockDoor
- Pinned tag: `1.42.7`
- Pinned commit: `70ecc701966819693a1c6bd5509a657d2a07a829`
- Local branch: `appforge/local`

## Builds

Builds are produced by the mac-app-forge repository
(https://github.com/ycmm52/mac-app-forge), which holds the app definitions,
patches and build scripts. Do not build from ad-hoc local changes on this
fork.

## Local changes

- AppleScript surface disabled in `DockDoor/Info.plist`
  (`NSAppleScriptEnabled=false`, `OSAScriptingDefinition` removed).

## Secrets

No credentials, tokens, signing certificates or API keys are stored in this
repository. Never commit secrets here.
