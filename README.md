# ShiftEqua Demo for Windows

ShiftEqua is the new name of this scheduling application.

The current minor update is **0.23.3-beta** (`v0.23.3-beta`), 2026-12-29 — manual preview.

- [Download the Windows installer](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/download/v0.23.3-beta/ShiftEqua_Demo_Setup_0.23.3-beta.exe)
- [Release notes](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/tag/v0.23.3-beta)
- [SHA-256 checksums](https://github.com/LittleDespairs/ShiftEqua-Demo-Beta/releases/download/v0.23.3-beta/SHA256SUMS.txt)
- [Historical release: 0.21.5](RELEASE_0.21.5.md)
- [Normal and Demo downloads](https://download.shiftequa.co.il/)
- [Employee portal](https://portal.shiftequa.co.il/login)

The generator keeps absences in the schedule history and looks for replacements. The final summary reports staffing gaps down to the minute and checks minimum numbers of women and men after balancing.

Try assigning a shift on the weekly overview. You can also select a schedule cell to choose a shift or change its hours. Select **Take a tour** beside the page title to practice again.

To manage real organizations or test employee invitations, use the [standard Windows installer](https://github.com/LittleDespairs/ShiftEqua-Releases/releases/tag/v0.23.3-beta). It can open separate company workspaces without replacing another company's local data. Demo opens with sample data and does not register or load cloud organizations.

The release also includes `ShiftCare_Demo_Setup_0.23.3-beta.exe` as a compatibility filename for older clients. It contains the same installer as the canonical ShiftEqua download. Historical release notes and checksums remain unchanged.

Use the revised Feedback form to try the bug report and feature request workflows with sample data. Demo keeps reports local and does not deliver them to support.

This repository distributes Windows installers and release metadata. Current application source code is maintained in a private repository and is not included in this release snapshot. Historical commits and releases are preserved.

The 0.23.3-beta Demo installer is **not Authenticode-signed** and is installed manually. Windows may show an unknown publisher warning. The Demo is intended for feature walkthroughs, with sample data and product limits, rather than production scheduling.

Automatic update installation, cloud synchronization, backups and commercial activation are disabled in Demo. In the standard product, clients through 0.22.3 may require one manual update; current builds can verify an unsigned update against the official GitHub asset size and SHA-256. A configured publisher certificate pin adds a mandatory signature check. New commercial offline activation still requires the approved license issuer public key. Existing cloud legacy entitlements and trials remain supported.


Android development is deferred and no Android package is included in this release.
