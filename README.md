# Fork release tooling

This branch (`fork-release`) holds only the tooling that builds signed MuxPod releases of this fork. It shares no history with upstream. The app code stays on `main` and on the release tags.

## Rules in force

| Ref | Rule |
|---|---|
| `main` | Frozen: no push, no force push, no deletion, no bypass. The "Sync fork" button cannot change it. |
| `fork-release` | No force push, no deletion. |
| `v*` tags | Only an admin can create one. Nobody can move or delete one. |
| Releases | Immutable after publication. |
| Actions | Only GitHub-owned actions and `subosito/flutter-action` at one commit SHA. Every action must be pinned to a full SHA. Default token is read-only. |
| Environment `release` | Holds the signing secrets. Every run needs approval by the owner. Only runs from `fork-release` can use it. |

The pin is set twice. The build reads the repository variable. The signing job reads the environment variable and fails if the two differ.

The run fails if the tag does not point to the full commit SHA given as `commit`.

Upstream workflows on `main` (`release.yml` and others) pin actions by tag, so they fail at start under the SHA-pinning policy. They cannot read the environment secrets.

## One-time setup (owner)

1. Make the release key on a trusted machine. Store the keystore and both passwords in the password manager.
   ```bash
   keytool -genkeypair -v -keystore muxpod-release.jks -alias muxpod \
     -keyalg RSA -keysize 4096 -validity 10000
   ```
2. Read the certificate SHA-256, then write it as 64 lowercase hex characters without colons.
   ```bash
   keytool -list -v -keystore muxpod-release.jks -alias muxpod | grep 'SHA256:'
   ```
3. Set the variable and the environment secrets.
   ```bash
   gh variable set UPDATE_CERT_SHA256 --body '<64 hex>'
   gh variable set UPDATE_CERT_SHA256 --env release --body '<64 hex>'
   base64 -w0 muxpod-release.jks | gh secret set KEYSTORE_BASE64 --env release
   gh secret set KEY_ALIAS --env release --body muxpod
   gh secret set KEYSTORE_PASSWORD --env release
   gh secret set KEY_PASSWORD --env release
   ```
4. Delete the local keystore copy after the upload if the password manager holds it.

## Release procedure

A tag is a name for an existing commit. Making a tag does not make a commit. The tag below points to the upstream commit itself, so the commit ID stays the same.

1. Fetch upstream and review the change since the last tag.
   ```bash
   git fetch upstream --tags
   git diff <last-tag> <candidate-commit>
   ```
2. If the review passes, tag the reviewed upstream commit and push only that tag.
   ```bash
   git tag -a v0.8.0 <candidate-commit> -m "Reviewed"
   git push origin v0.8.0
   ```
   Do not use `git push --tags`. Tags cannot be deleted or moved here.
3. Start the build, then approve the `release` deployment in the Actions tab.
   ```bash
   gh workflow run fork-release.yml --ref fork-release -f tag=v0.8.0 -f commit=<full reviewed sha>
   ```
4. The app updates itself from this fork's releases. It accepts only APKs signed with the fork key.

Tag names: `vX.Y.Z` for an upstream version, `vX.Y.Z-fork.N` for a fork patch on top of it (set `allow_non_upstream`). versionCode = (X*10000 + Y*100 + Z) * 100 + N. Do not change this scheme: Android refuses a lower versionCode.

## To update `main` (optional)

`main` is only a mirror for reading. Builds use tags, not `main`. To move it, disable the "main frozen" ruleset, fast-forward `main` to a reviewed commit, and enable the ruleset again.

## Parked

Google Play and App Store publication. Ask the upstream author first.
