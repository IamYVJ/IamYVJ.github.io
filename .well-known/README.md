# .well-known

Files the Playground Android and iOS apps need at the root of `iamyvj.github.io`, which only this
repository can serve:

- `assetlinks.json` — Digital Asset Links, so the Android app (a Trusted Web Activity) opens the
  site full screen without a browser bar. Added once the app's signing key exists.
- `apple-app-site-association` — lets the iOS app open `iamyvj.github.io` links. Added once the
  app's Team ID and bundle ID exist. It has no file extension.

GitHub Pages' Jekyll build skips folders whose names start with a dot, so the empty `.nojekyll`
file at the repository root is what makes this folder reachable. The site has no Jekyll or Liquid
templating, so turning Jekyll off changes nothing else.
