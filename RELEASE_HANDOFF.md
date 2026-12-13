# FITX Android release handoff

- Public APK currently served by `latest.json`: version 1.0.5.
- Latest verified source build: version 1.0.5.
- GitHub Actions run 146: https://github.com/nitaydr1409/fitx/actions/runs/49074806263
- Run 146 completed successfully: signed Release build, emulator regression test, and release artifact upload.
- The signed 1.0.5 binary is now published as `app-release.apk`; its SHA-256 was recomputed after upload and matches `latest.json`.

This separation is intentional: users must never receive a file whose version or checksum has not been verified.
