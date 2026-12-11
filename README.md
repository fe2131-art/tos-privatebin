# PrivateBin for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[PrivateBin](https://github.com/PrivateBin/PrivateBin) — a minimalist,
open-source online pastebin: pastes are encrypted in the browser before
upload, so the server only ever stores ciphertext and only someone with
the paste link (and its key) can read it. Pastes can expire after a
chosen time or burn after reading — for TerraMaster NAS devices running
TOS 7.0+.

Single container. Packaged from the official PrivateBin Docker image on
Docker Hub, `privatebin/nginx-fpm-alpine:2.1.1` (Zlib License for the
project's own code; bundled libraries under GPLv2, BSD-3-Clause and MIT,
as disclosed in the project's own LICENSE.md). PrivateBin has no accounts
and no login by default: anyone who can reach the app can create pastes,
and anyone with a paste link can read that paste — keep it on the local
network (see the listing text for details). Pastes persist in the TOS
data folder.

## Package contents

The submitted package (`privatebin-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `privatebin-fe2131art.lang` | Multilingual listing text (26 languages) |
| `privatebin-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`privatebin/nginx-fpm-alpine:2.1.1` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image ships no
healthcheck of its own, so the compose adds one: a wget probe of the
server's own `/` page (the image is Alpine-based and ships wget, no
curl).

## Rebuilding

`build_packages.py` rebuilds the submitted package deterministically
from `src/privatebin/` — rebuilding the same sources reproduces the
same sha256 for both archives:

```sh
python3 build_packages.py
```

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-privatebin#privacy-policy

## Licence

The upstream licence full text is in `upstream-LICENSE.txt` in this repository.
This packaging is not affiliated with or endorsed by the upstream project; all trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
