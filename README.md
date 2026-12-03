# openpgpkey.omarchy.org

The [Web Key Directory](https://datatracker.ietf.org/doc/draft-koch-openpgp-webkey-service/) (WKD) for omarchy.org. Any OpenPGP client can fetch Omarchy's signing keys from the address `pkgs@omarchy.org`, over HTTPS, with no keyserver.

Those keys sign the Omarchy packages and ISOs:

```
40DF B630 FF42 BCFF B047  046C F013 4EE6 80CA C571
Omarchy <pkgs@omarchy.org>

0C37 0F6E 842C 95CE 724A  651F 8421 F6BC 798B 6132
Omarchy Package Signing Key (2026) <pkgs@omarchy.org>
```

`omarchy.gpg` holds the public keys. It is the same file that the `omarchy-keyring` package installs, and the [Omarchy manual](https://omarchy.org/manual/security/) documents the signing key fingerprints.

## Get the keys

```bash
gpg --locate-external-keys pkgs@omarchy.org
gpg --list-keys pkgs@omarchy.org
```

GnuPG looks the keys up through WKD by default and imports every key block served for `pkgs@omarchy.org`. Check that the fingerprints gpg prints match the ones above.

## Update the keys

1. Copy the new `omarchy.gpg` from `pkgbuilds/omarchy-keyring/` in [omacom/omarchy-pkgs](https://github.com/omacom/omarchy-pkgs) over the one here.
2. Export the filtered binary key blocks into the WKD file from a fresh temporary keyring:

   ```bash
   (
     set -euo pipefail
     GNUPGHOME=$(mktemp -d)
     export GNUPGHOME
     trap 'gpgconf --kill all 2>/dev/null || true; rm -rf "$GNUPGHOME"' EXIT
     gpg --batch --quiet --import ./omarchy.gpg
     gpg --batch --quiet \
       --export-options export-minimal \
       --export-filter 'keep-uid=mbox = pkgs@omarchy.org' \
       --export > "$GNUPGHOME/wkd"
     test -s "$GNUPGHOME/wkd"
     mv "$GNUPGHOME/wkd" public/.well-known/openpgpkey/omarchy.org/hu/scsaohmoz4qo7bwupkm398ssojww4ioz
   )
   ```

   This keeps only User IDs for `pkgs@omarchy.org` across every key in `omarchy.gpg` and writes concatenated binary key blocks as defined by the WKD specification. Do not use `gpg-wks-client --install-key` when `omarchy.gpg` holds more than one key: it filters by the first key's full User ID string and strips the User ID from additional keys.
3. Update `EXPECTED_FPRS` in `.github/workflows/check.yml` and the fingerprint list in this README when adding or retiring a key.
4. Open a pull request with the changed files. Merging it deploys them.

## Check

Look the keys up over WKD from an empty keyring:

```bash
(
  set -euo pipefail
  GNUPGHOME=$(mktemp -d)
  export GNUPGHOME
  trap 'gpgconf --kill all 2>/dev/null || true; rm -rf "$GNUPGHOME"' EXIT
  gpg --verbose --auto-key-locate clear,nodefault,wkd --locate-external-keys pkgs@omarchy.org
  gpg --list-keys pkgs@omarchy.org
)
```

It prints `automatically retrieved 'pkgs@omarchy.org' via WKD` and lists both keys. A temporary keyring rules out a copy you already have, and it also rules out a cached failure in your own `dirmngr`.

`gpg-wks-client --check pkgs@omarchy.org` checks WKD reachability, though it inspects only the first key block in the response.

[wkd.dp42.dev](https://wkd.dp42.dev/) runs WKD checks from outside and shows each step.

## What is served

WKD has two lookup methods, and both serve the same file. The specification says a client tries the advanced method on the `openpgpkey` host first. It uses the direct method on `omarchy.org` itself only when that host does not exist in DNS.

| Method | URL |
|---|---|
| Advanced, the keys | `https://openpgpkey.omarchy.org/.well-known/openpgpkey/omarchy.org/hu/scsaohmoz4qo7bwupkm398ssojww4ioz` |
| Advanced, the policy file | `https://openpgpkey.omarchy.org/.well-known/openpgpkey/omarchy.org/policy` |
| Direct, the keys | `https://omarchy.org/.well-known/openpgpkey/hu/scsaohmoz4qo7bwupkm398ssojww4ioz` |
| Direct, the policy file | `https://omarchy.org/.well-known/openpgpkey/policy` |

`scsaohmoz4qo7bwupkm398ssojww4ioz` is the WKD hash of `pkgs`. The direct paths in `public/` are symbolic links to the advanced ones. WKD requires the policy file, which holds one comment line.

`public/_headers` serves the key file as `application/octet-stream`, and lets browser clients read every file.

`public/_redirects` sends a visit to `https://openpgpkey.omarchy.org/` to this repository with a 302. It matches `/` only, so no WKD path changes.

No client or proxy keeps a copy of these files: `public/_headers` sends `Cache-Control: no-store`, and `wrangler.jsonc` turns Workers Cache off. Cloudflare serves the files of the active deployment from its asset store, so a merged key change is live once its deploy finishes.

## How it runs

The host is a Cloudflare Worker with static assets and no script, configured in `wrangler.jsonc`. Cloudflare serves the files from the location nearest the client.

- `openpgpkey.omarchy.org` is the Worker's custom domain, which gives the host its DNS record and certificate.
- `omarchy.org/.well-known/openpgpkey/*` is a Worker route. A route takes precedence over the website's custom domain, for that path only.

Cloudflare Workers Builds deploys `main`: each merge runs `npx wrangler deploy` inside Cloudflare, so GitHub stores no deploy credential.

| Workers Builds setting | Value |
|---|---|
| Repository | this one; the Cloudflare GitHub App gets access to it only |
| Production branch | `main` |
| Deploy command | `npx wrangler deploy` |
| Builds for other branches | off |

To deploy without GitHub, run `npm ci && npx wrangler deploy` from a checkout of `main`.

## CI

`.github/workflows/check.yml` has two jobs:

- `files`, on every pull request and push: `omarchy.gpg` holds the expected primary keys (`40DFB630…` and `0C370F6E…`), the committed WKD file matches the filtered binary export of `omarchy.gpg`, and importing the WKD file into an empty keyring imports both keys cleanly.
- `live`, after each push to `main` and once a day: both methods serve this commit's key file and policy file with `Cache-Control: no-store`, `gpg-wks-client --check` passes, and a fresh WKD lookup imports all expected primary keys.

## Undo

```bash
npx wrangler delete
```

This removes the Worker, its DNS record and its route on `omarchy.org`. No WKD lookup then finds the keys.
