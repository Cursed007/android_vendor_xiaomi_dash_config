# Dash vendor configuration

POCO X8 Pro Max (dash), Android 17, crDroid 13.2. This repository contains the two full text configurations that differ from [oss-dash's pinned vendor base](https://gitlab.com/oss-dash/proprietary_vendor_xiaomi_dash/-/tree/40baa7101d3b48911574c59c495fc5065f2b98d6). The original vendor binaries remain with oss-dash.

The [release manifest](https://github.com/Cursed007/android_local_manifests/tree/crdroid-13.2-dash-20261218) places these files at their original paths inside `vendor/xiaomi/dash` using Android repo copyfile entries. The vendor checkout will show two modified files. The resulting Git tree should be `eae23f0161bd1caaaef7d22edcc8f83a754457f5`.

For a future base, review the display calibration and Wi-Fi coexistence values against its corresponding files before updating this repository. Keep the extraction logic in the [device tree](https://github.com/Cursed007/android_device_xiaomi_dash/tree/d8abf3e00edb4a3e99c48fd5ea2f36039502818d) consistent.
