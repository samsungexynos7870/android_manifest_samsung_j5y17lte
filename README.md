# LineageOS 24.0 Android 17

### How to build ###

```bash
# Create dirs
$ mkdir LineageOS24 && cd LineageOS24

# Init repo
$ repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
(we have legacy patches)

# Clone my local repo
$ git clone https://github.com/samsungexynos7870/android_manifest_samsung_j5y17lte.git -b lineage-24.0 .repo/local_manifests

# Sync
$ repo sync --force-sync --no-clone-bundle --no-tags -v

# Build
$ . build/envsetup.sh && brunch lineage_j5y17lte-cp2a-userdebug
```

## Credits
2021 @Astrako 2022 @FlominatorGD

## Contact
Telegram support group: <s>https://t.me/joinchat/D1Jk_VbieGBXOWZt2y8O7A</s> DEPRECATED
