# Fork release tooling

This branch (`fork-release`) holds only the tooling that builds signed MuxPod releases of this fork. It shares no history with upstream. The app code stays on `main` and on the release tags.

## Rules in force

| Ref | Rule |
|---|---|
| `main` | Frozen: no push, no force push, no deletion, no bypass. The "Sync fork" button cannot change it. |
| `fork-release` | No force push, no deletion. |
| `v*` tags | Only an admin can create one. Nobody can move or delete one. |
| Releases | Immutable after publication. |
| Actions | Only GitHub-owned actions (the allow list also still names `subosito/flutter-action` at one commit SHA, which the workflows do not use). Every action must be pinned to a full SHA. Default token is read-only. |
| Environment `release` | Holds the signing secrets. Every run needs approval by the owner. Only runs from `fork-release` can use it. |

The certificate pin is set twice, under two names. The build reads the repository variable `UPDATE_CERT_SHA256`. The signing job reads the variable `RELEASE_CERT_SHA256` of the `release` environment. It compares the pin that the build used with `RELEASE_CERT_SHA256`. It fails if one is missing, if the two differ, or if the signer of the APK is another certificate. Keep `RELEASE_CERT_SHA256` only in the environment.

The workflows do not use `subosito/flutter-action`: it calls another action by tag, which the SHA-pinning rule refuses. The build downloads the Flutter archive from the official release list and checks its SHA-256 against a reviewed hash in `build-apk.yml`. A new Flutter version in upstream needs a new reviewed hash line there.

The run fails if the tag does not point to the full commit SHA given as `commit`. Without `allow_non_upstream`, the commit must be on a branch of upstream. Any upstream branch counts, also a feature branch that is not merged.

After the build, a separate job inspects the APK: package name, versionCode and versionName must be the values that the tag gives. The signing job signs only the APK with the hash that passed this inspection.

A push of a `v*` tag starts the workflows of the tagged upstream commit in this fork (`release.yml` and others), with the permissions that they ask for. They cannot read the environment secrets. At v0.8.0 each of their jobs fails at "Set up job", because they use actions by tag and actions outside the allow list. A job that needs a self-hosted runner waits in the queue: cancel that run. This protection depends on the tagged commit, so read its `.github/workflows/` before each tag push.

## Workflow files

| File | Use |
|---|---|
| `build-apk.yml` | Shared build steps. It has no secrets. The other two workflows call it. |
| `test-build.yml` | Builds a commit without a tag, a key or a release. The artifact stays for 1 day. |
| `fork-release.yml` | Builds a reviewed tag, signs the APK in the `release` environment, and publishes the release. |
| `helper-rebuild.yml` | Rebuilds the two helper executables that upstream commits as binaries, and compares the result with the committed files. It is evidence for the code audit. It has no secrets and makes no release. |

## Test build

A test build proves that a commit builds before you make a `v*` tag. It needs no key and no approval.

```bash
gh workflow run test-build.yml -R pepsi133/mux-pod --ref fork-release -f commit=<full sha>
```

The artifact holds `app-release.apk` (signed with a throwaway key) and `apk-info.txt` (hash, permissions, manifest, file list). Do not install this APK for daily use: no later build can update it. For an own patch, push it to a branch of this fork and add `-f allow_non_upstream=true`. Add `-f run_checks=true` to run `flutter analyze` (only errors fail) and `flutter test` (without the tests that upstream tags `repro`) after the build. A failed check fails the run, but the artifact stays.

## One-time setup (owner)

1. Make the release key on a trusted machine. Store the keystore and its password in the password manager. `keytool` makes a PKCS12 keystore, which has one password for the store and the key, so `KEY_PASSWORD` and `KEYSTORE_PASSWORD` hold the same value.
   ```bash
   keytool -genkeypair -v -keystore muxpod-release.jks -alias muxpod \
     -keyalg RSA -keysize 4096 -validity 10000
   ```
2. Read the certificate SHA-256 as 64 lowercase hex characters without colons.
   ```bash
   keytool -exportcert -keystore muxpod-release.jks -alias muxpod | sha256sum | cut -d' ' -f1
   ```
3. Set the variable and the environment secrets.
   ```bash
   gh variable set UPDATE_CERT_SHA256 -R pepsi133/mux-pod --body '<64 hex>'
   gh variable set RELEASE_CERT_SHA256 -R pepsi133/mux-pod --env release --body '<64 hex>'
   base64 -w0 muxpod-release.jks | gh secret set KEYSTORE_BASE64 -R pepsi133/mux-pod --env release
   gh secret set KEY_ALIAS -R pepsi133/mux-pod --env release --body muxpod
   gh secret set KEYSTORE_PASSWORD -R pepsi133/mux-pod --env release
   gh secret set KEY_PASSWORD -R pepsi133/mux-pod --env release
   ```
4. Delete the local keystore copy after the upload if the password manager holds it.

## Release procedure

A tag is a name for an existing commit. Making a tag does not make a commit. The tag below points to the upstream commit itself, so the commit ID stays the same.

1. Fetch upstream without its tags and review the change since the last tag. Read `.github/workflows/` of the candidate commit too, because the tag push in step 2 runs those files in this fork.
   ```bash
   git fetch upstream --no-tags
   git diff <last-tag> <candidate-commit>
   ```
   Run `test-build.yml` on the candidate commit first.
2. If the review passes, tag the reviewed upstream commit and push only that tag.
   ```bash
   git tag -a v0.8.0 <candidate-commit> -m "Reviewed"
   git rev-parse 'v0.8.0^{commit}'    # must print the reviewed commit
   git push origin refs/tags/v0.8.0
   ```
   If the tag name exists locally already (a tag fetched from upstream), do not make it again. Make sure that it points to the reviewed commit, then push it.
   Do not use `git push --tags`. Tags cannot be deleted or moved here.
3. Start the build, then approve the `release` deployment in the Actions tab within 7 days. After 7 days the APK artifact is gone and the build must run again. Reject or cancel a run that you do not approve, because a waiting run blocks the next one.
   ```bash
   gh workflow run fork-release.yml -R pepsi133/mux-pod --ref fork-release -f tag=v0.8.0 -f commit=<full reviewed sha>
   ```
4. Install the APK from the release page by hand. The updater inside unpatched upstream code does not offer this fork's releases in practice: it does not read `-fork.N` tags, and it computes a much lower versionCode from the tag than this fork uses. It accepts only APKs signed with the fork key.

Tag names: `vX.Y.Z` for an upstream version, `vX.Y.Z-fork.N` for a fork build on top of it, with N from 1 to 99 and no leading zeros. Set `allow_non_upstream` if the commit holds an own patch. versionCode = (X*10000 + Y*100 + Z) * 100 + N, with N = 0 for `vX.Y.Z`. Example: v0.8.0 gives 80000 and v0.8.0-fork.1 gives 80001. Do not lower the scheme: Android refuses a lower versionCode.

## To update `main` (optional)

`main` is only a mirror for reading. Builds use tags, not `main`. To move it, disable the "main frozen" ruleset, fast-forward `main` to a reviewed commit, and enable the ruleset again.

## Parked

Google Play and App Store publication. Ask the upstream author first.
