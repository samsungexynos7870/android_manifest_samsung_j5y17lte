# LineageOS 24.0 for Samsung Galaxy J5 (2017) (`j5y17lte`)

LineageOS 24.0 is based on Android 17. This repository includes legacy patches required for this device.

## Build instructions

```bash
# Create and enter the source directory
mkdir Los24 && cd Los24

# Initialize the LineageOS 24.0 source tree
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs

# Add this device's local manifests
git clone -b lineage-24.0 https://github.com/samsungexynos7870/android_manifest_samsung_j5y17lte.git .repo/local_manifests

# Sync the source tree
repo sync --force-sync --no-clone-bundle --no-tags -v

# Configure and build
. build/envsetup.sh && brunch lineage_j5y17lte-userdebug
```

The local manifest overrides `packages/apps/FMRadio` with the Exynos7870 fork
that provides the Broadcom HCI FM JNI backend used by j5y17lte.

## Signing keys (recommended)

The published zips are signed with the Exynos7870-labs private keys, which are
not in any public repository. Without keys the build still succeeds, but it is
signed with the public AOSP test keys: it cannot be installed as an OTA over an
Exynos7870-labs release, and switching between the two requires a clean flash.
Generating your own keys makes your own builds update-compatible with each
other.

The Android 17 / LineageOS 24.0 key template lives in
[FlominatorGD/android_vendor_lineage-priv_keys-template](https://github.com/FlominatorGD/android_vendor_lineage-priv_keys-template):

```bash
git clone https://github.com/FlominatorGD/android_vendor_lineage-priv_keys-template.git \
    vendor/lineage-priv/keys
cd vendor/lineage-priv/keys

python3 -c 'import OpenSSL, cryptography'  # must not fail
```

Edit `gen_keys_py/config.py` and set `SUBJECTS_PARAMS` to your own
name/organisation, then generate the keys:

```bash
python3 ./gen_keys.py
```

The private keys are written to `~/.android-certs`; the signing material and
the regenerated `keys.mk` are written to `vendor/lineage-priv/keys`. Existing
keys in `~/.android-certs` are reused, so a tree that was already signed keeps
its identity and stays OTA-compatible. Back up both directories offline,
encrypted, and never commit them. If you lose them, you cannot sign updates
that install over your existing builds.

## OTA updates

Published builds are hosted in
[Exynos7870-labs/lineage_release](https://github.com/Exynos7870-labs/lineage_release/releases).
The LineageOS Updater fetches its metadata (Updater v2 / `api/v2` JSON) from
the `24.0` branch of that repository and the device tree points
`lineage.updater.uri` there:

- j5y17lte: <https://raw.githubusercontent.com/Exynos7870-labs/lineage_release/24.0/j5y17lte.json>

## Credits

- @Astrako (2021)
- @FlominatorGD (2022, 2026)

## Contact

Telegram support group: **deprecated** — https://t.me/joinchat/D1Jk_VbieGBXOWZt2y8O7A
