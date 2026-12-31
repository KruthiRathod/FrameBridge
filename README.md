# FrameBridge v0.1.0

Verified portable media handoffs between devices, drives, and mounted cloud folders. 
FrameBridge is a separate tool from FrameSafe, FrameProof, FrameVault, and FrameTransit. It packages a selected media tree into a portable ZIP64 archive with a strict SHA-256 manifest, then verifies and imports it on a receiving device. No transcoding, source deletion, or overwrite. The format is independent of how you transport the archive.

## Desktop interface (optional)

Run `python -m framebridge gui` with Python Tk installed (usually supplied with official Windows Python; on Linux install your distribution's Tk package if needed). The standard native window supports Pack, Verify and Receive, explicit paths, trusted sender identity, safe resume, and live operation logs. No visual storefront or separate installer is supplied.

## Quick start

Python 3.10 or newer; no third-party runtime dependencies. From this directory:

```bash
python -m framebridge pack "/path/to/card/DCIM" "/path/to/exchange/shoot.zip"
```

The JSON result contains `identity`, a 64-hex SHA-256 fingerprint of the exact canonical manifest. Give this fingerprint **to the intended receiver via an independent, trusted channel** (e.g. a known phone call or trusted message). Copy the completed ZIP to removable media, a mounted cloud folder, or share it through a trusted existing transfer service. Do not trust a token supplied by an untrusted package or by the same untrusted transport.

On the receiving machine:

```bash
python -m framebridge verify "/path/to/exchange/shoot.zip" --expect SENDER_IDENTITY
python -m framebridge receive "/path/to/exchange/shoot.zip" "/path/to/new-shoot-folder" --expect SENDER_IDENTITY
```

The receiver checks every archived payload first, then verifies each staged and final file and the final inventory. A successful receive writes `.framebridge-receipt.json` containing the verified identity, file count and bytes. Keep originals until you have verified your own backups.

`inspect PACKAGE` prints manifest details with `verified: false`; it is not a verification and never supplies trusted sender identity.

`receive ... --resume` re-verifies already complete files in a previously interrupted destination only when its incomplete marker binds it to the same trusted sender identity. It refuses mismatched existing files, symlinks, path collisions and unexpected inventory. A crash during fallback publication can leave an incomplete destination file; use a new destination or manually investigate it before retrying. Do not assume that a partial transfer has been verified.

Optional install from a local checkout (if build-time setuptools is available): `python -m pip install .`. The entry point is then `framebridge`. Running from the checkout does not require pip.

## Safety and limits

- SHA-256 checks every byte, providing strong integrity evidence, not film/image quality, sender identity by itself, signatures or encryption.
- ZIP64, stored only (no decompression bombs from compressed media); archive paths are strict portable relative filenames; collisions, duplicate entries, non-regular paths, malformed manifests, extra entries and links are rejected.
- File content and relative paths are preserved. Timestamps, permissions, extended attributes, empty directories and filesystem metadata are not transported.
- Source files and trees are enumerated and checked for changes during export. Use an idle source; no simultaneous source or destination writes. Not hardened against a privileged hostile local process racing filesystem operations.
- New destination directories only; `--resume` is explicitly scoped to a matching incomplete prior import. No merge, no write to an existing completed media file, and no automatic source deletion.
- Packages are **not encrypted**; use a trusted encrypted transport/storage if footage is sensitive. FrameBridge does not manage cloud credentials, access permissions, sharing links, OAuth, public listeners, direct network upload/download, or remote service quotas. Mounted cloud drives are ordinary local paths; a local checksum does not certify that cloud replication is complete or retained. Receiver verification remains essential.
- Halting during copy may leave an incomplete destination; never interpret it as a completed receipt. Export uses an exclusive no-clobber publication, with a readback. Hard-link unavailable filesystems can require additional temporary space and an exclusive copy. Have adequate free capacity and avoid FAT32's 4 GiB single-file limit.
- Export supports file trees or single files. 100,000 files and 32 MiB manifest limit. Cross-platform filenames required; large paths may exceed OS limits. This is a CLI and optional Tk initial release, not a desktop installer or cloud API.

## Test

```bash
python -m unittest discover -s tests -v
```

Tests use synthetic local files and independent sender/exchange/receiver directories. Hosted Windows/Linux CI configuration included; actual Windows, removable physical cards, and cloud replication are not certified by the local tests.
