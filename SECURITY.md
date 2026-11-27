# Security Policy

## Supported Versions

Security updates and patches are actively provided for the latest releases of **Aether Runner** across both Web and Android platforms.

| Version | Platform | Supported |
| ------- | -------- | ------------------ |
| 3   | Web (`index.html`) | :white_check_mark: |
| 2.1   | Android (`.apk`) | :white_check_mark: |
| < 1.0   | All Platforms | :x: |

## Privacy & Data Handling

**Aether Runner** runs completely offline and client-side:
- No user accounts, telemetry, or external tracking scripts are used.
- Game progress is stored strictly in your browser/app's local storage or exported manually via portable `AETHER-...` Save Codes.

## Reporting a Vulnerability

If you discover a security vulnerability—such as an issue with Save Code parsing, XSS in the web build, or an Android WebView/APK packaging vulnerability—please report it responsibly instead of opening a public issue:

1. **Where to Report:** Navigate to the **Security** tab of this GitHub repository and click **Report a vulnerability** (GitHub Private Vulnerability Reporting), or contact the repository maintainer directly.
2. **What to Include:** Provide a clear description of the issue, steps to reproduce it, and the platform/version affected (Web or Android APK).
3. **Response Timeline:** You can expect an initial acknowledgment within **48–72 hours** and status updates at least once a week until the issue is resolved.
4. **Disclosure Process:** Once a fix is verified and published in a new release, we will publicly credit you (if desired) in the release notes.
