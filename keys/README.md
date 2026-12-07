# Trusted firmware signing keys (public)

The single source of the public keys devices built with esp-fleet-ota trust. Firmware and the browser flashing
page embed these at build time; nothing fetches them at runtime.

| File | key_id | Signature format | Fingerprint (SHA-256 of the DER SubjectPublicKeyInfo) |
|---|---|---|---|
| `esp-fleet-ota-v1.pem` | `esp-fleet-ota`, version 1 | `vault:v1:<base64 DER>` (OpenBao transit) | `c47d4ef66aabd9cabc15d27b7d7437bb3c5eadb9ae1c17fe091c28125d1b661e` |
| `esp-fleet-ota-dev-v1.pem` | `esp-fleet-ota-dev`, version 1 | `vault:v1:<base64 DER>` (OpenBao transit) | `d9601240ee1ad5c40bebc0a4487f803360aceb53c2547ba007785c5e94aa392b` |
| `esp-fleet-ota-breakglass.pem` | `esp-fleet-ota-breakglass` | bare `<base64 DER>` (YubiKey PIV) | `bb243647296b140f62b5c8fa059a9c83c351c85d84502378e4957aaa94188553` |

**`esp-fleet-ota-dev` is a development key.** It signs only `dev`-channel manifests (bench images) and must be
trusted only by bench builds of a product, never by production firmware: a production build that embeds it would accept
anything signed for the bench. ECDSA P-256, created 2026-11-27 in an OpenBao transit engine, non-exportable.

**`esp-fleet-ota-breakglass` is the offline recovery key** (ADR 0050/0053 in huynle/infra). It is an ECDSA P-256 key
generated on 2026-12-06 on the owner's YubiKey (PIV slot 9c, PIN and touch for every signature), with no backup by
design; the private key never left the device. Its signatures are bare base64 DER (no `vault:` prefix). Production
and bench firmware embed it so that a compromised or lost OpenBao signer can be replaced over the air. A second
break-glass key would get a new key_id, not a version.

Check a file: `openssl pkey -pubin -in <file> -outform DER | shasum -a 256`.
