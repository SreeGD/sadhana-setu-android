# Sadhana Setu — Android (TWA wrapper)

Trusted Web Activity wrapper for the [Sadhana Setu](https://sreegd.github.io/sadhana-setu/) PWA.
The app is a thin Android shell; all UI + logic live on the web side.
Updates to the PWA appear in the installed app on the next launch — no Play Store roundtrip needed.

- **Package ID:** `io.github.sreegd.sadhanasetu`
- **Wrapped URL:** `https://sreegd.github.io/sadhana-setu/`
- **Asset-link verification:** `https://sreegd.github.io/.well-known/assetlinks.json`
  (served by the [sreegd.github.io](https://github.com/SreeGD/sreegd.github.io) repo)
- **Min SDK:** 21 (Android 5.0)

## Prerequisites

- Node 18+ and `@bubblewrap/cli` installed globally (`npm install -g @bubblewrap/cli`)
- One-time: `bubblewrap doctor` to install the bundled JDK 17 + Android SDK to `~/.bubblewrap/`
- Signing keystore at `~/keystores/sadhana-setu.keystore` (passphrase in `~/keystores/sadhana-setu.password.txt`)

## Rebuild

```bash
export BUBBLEWRAP_KEYSTORE_PASSWORD="$(cat ~/keystores/sadhana-setu.password.txt)"
export BUBBLEWRAP_KEY_PASSWORD="$BUBBLEWRAP_KEYSTORE_PASSWORD"
echo "N" | bubblewrap build --skipPwaValidation
```

Outputs (gitignored):
- `app-release-signed.apk` — sideload via `adb install` or email-to-self
- `app-release-bundle.aab` — for Play Store upload

## Bumping the version

Edit `twa-manifest.json`: increment `appVersionCode` (integer) and `appVersionName` (semver).
Then regenerate the Android sources and rebuild:

```bash
# Re-materialize the project from the updated twa-manifest.json:
node /tmp/init_twa.mjs   # or use bubblewrap update
echo "N" | bubblewrap build --skipPwaValidation
```

## What's NOT in this repo

- **Signing keystore** (`~/keystores/sadhana-setu.keystore`) — losing it means you can never
  update the app on Play Store. Back it up to a safe place.
- **Keystore password** (`~/keystores/sadhana-setu.password.txt`) — same.
- Build outputs (APK/AAB) — rebuild on demand.

## Related repos

- [sadhana-setu](https://github.com/SreeGD/sadhana-setu) — the PWA itself (HTML/CSS/JS)
- [sreegd.github.io](https://github.com/SreeGD/sreegd.github.io) — landing + `.well-known/assetlinks.json` for TWA verification
