# NVMetrics for macOS

NVMetrics stress tests and benchmarks SSDs and their enclosures, and records speed and temperature during a run.
It requires macOS 15 or later and supports Apple silicon and Intel Macs.

## Download NVMetrics 1.9.2

Get the DMG from the [latest macOS release](https://github.com/RacerMSnow/NVMetrics-Updates/releases/latest).
Open the DMG and drag **NVMetrics** into **Applications**. Existing installations can update from
**NVMetrics ▸ Check for Updates…**.

New in 1.9.2:

- **Filtering History is safe again.** Setting or clearing the setup filter could quit NVMetrics, even while a
  test was running.

New in 1.9.1:

- **Time Machine backups stay safe.** Tests that fill or erase a disk refuse one that holds a backup, or when
  NVMetrics can't tell.
- **Finished runs aren't lost.** If one can't be saved, you can try again or export it.

New in 1.9:

- **The NVMetrics Guide** (Help ▸ NVMetrics Guide) explains every feature, with screenshots and search.
- **Show Me How** walks you through the real screen, one control at a time.
- **USB temperature probes** are read in benchmarks, capacity checks and surface scans too, not only in stress
  tests.
- **A short setup** follows the License Agreement on a new installation.

This repository hosts the compiled releases and the `appcast.xml` update feed. The app and DMG
are signed with Apple Developer ID and notarized by Apple. Sparkle also checks the EdDSA
signature of the update ZIP before installing it.
