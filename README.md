# AOSPA Sanders Revived Local Manifest

This repository overrides the Sanders build sources with organization-maintained `calcite` branches, including `vendor/aospa`, `build/make`, `device/qcom/common`, `frameworks/native`, Settings, NFC, `mkbootimg`, and `vendor/qcom/common`. Device-specific source changes are kept in those repositories instead of a local patch stack.

Sanders device, kernel, Motorola vendor, QCOM HAL, and hardware repositories are managed by AOSPA's `barista` (`vendor/aospa/products/sanders/beans.xml`).

## How to use

1. Initialize the AOSPA `calcite` source tree:
   ```bash
   repo init -u https://github.com/AOSPA/manifest.git -b calcite --git-lfs
   ```

2. Clone this manifest repository into `.repo/local_manifests`:
   ```bash
   git clone https://github.com/AOSPA-Sanders-Revived/local_manifest.git -b calcite .repo/local_manifests
   ```

3. Sync the base repositories and organization overrides:
   ```bash
   repo sync --current-branch --force-sync --no-tags -j$(nproc --all)
   ```

4. Sync the Sanders projects listed in `beans.xml`:
   ```bash
   python3 vendor/aospa/build/tools/barista.py aospa_sanders
   ```

5. Build:
   ```bash
   ./rom-build.sh sanders -t user
   ```
   *(Or manually)*:
   ```bash
   source build/envsetup.sh
   lunch aospa_sanders-user
   m otapackage
   ```
