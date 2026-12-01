# NVMetrics for macOS

NVMetrics tests SSD and enclosure performance and records throughput and temperature during a run.
It requires macOS 15 or later and supports Apple silicon and Intel Macs.

## Download NVMetrics 1.5

Get the DMG from the [latest macOS release](https://github.com/RacerMSnow/NVMetrics-Updates/releases/latest).
Open the DMG and drag **NVMetrics** into **Applications**. Existing installations can update from
**NVMetrics ▸ Check for Updates…**.

- The first-launch welcome puts the License Agreement, Privacy Policy and Acknowledgements together.
  The illustrated tutorial opens after you accept the agreement.
- After upgrading to 1.5, the ten-page tutorial opens once and What's New includes the 1.4 feature
  tour. You can revisit both from Help.
- Format Comparison verifies the target before each erase. Copy tests clean up their own workspaces,
  and capacity checks report paths left behind if cleanup fails.
- History validates imported measurements, and CSV exports protect text fields in spreadsheets.

This repository hosts the compiled releases and the `appcast.xml` update feed. The app and DMG
are signed with Apple Developer ID and notarized by Apple. Sparkle also checks the EdDSA
signature of the update ZIP before installing it.
