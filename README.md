# Dash vendor configuration

The local `bringup/hos4-global` branch tracks the configuration produced by the Dash extractor for POCO X8 Pro Max OS4.0.2.0.XPLMIXM. The new vendor tree already carries both resulting files. No copyfile overlay is needed for that exact tree.

Global OS4 dropped `SmartGear1T1R 0`. Preserve the four Dash roaming and coexistence values and all three zero wake-lock timeouts. The calibrated display XML is byte-identical to R16. Compare both files after each fresh extraction.

The [R16 manifest](https://github.com/Cursed007/android_local_manifests/tree/crdroid-13.2-dash-20261218) pins the older configuration and vendor revisions. Its expected tree hash applies only to that release.
