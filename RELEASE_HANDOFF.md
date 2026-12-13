# FITX Android release handoff

- Public APK currently served by `latest.json`: version 1.0.4.
- Latest verified source build: version 1.0.5.
- GitHub Actions run 146: https://github.com/nitaydr1409/fitx/actions/runs/49074806263
- Run 146 completed successfully: signed Release build, emulator regression test, and release artifact upload.
- The public `app-release.apk` is not replaced until the signed 1.0.5 binary can be transferred and its SHA-256 recomputed.

This separation is intentional: users must never receive a file whose version or checksum has not been verified.
