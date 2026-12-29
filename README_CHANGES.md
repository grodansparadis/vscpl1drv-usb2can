# Changes in vscpl1drv-usb2can

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## v0.0.2 - 2026-12-29

- Build: the 64-bit driver is named vscpl1_usb2candrv.dll too, as in the module definition file and the manual (it was vscpl1_usb2can.dll)
- CI: a Windows build (windows-build.yml) of the driver, 64-bit and 32-bit, with MSBuild, and a release workflow (release.yml): pushing a version tag builds it, publishes the GitHub release with this file's section as its notes and a zip per platform attached, and starts the PDF manual
- Removed the vscp submodule; the build never used it
- The vscp submodule (vscp) points to the latest vscp master (d75d4f5c6)
- Updated copyright (dd0532f)
- Added submodule (f6f7296)
- Moved from main repo. (7a9c8a8)
- Initial commit (0436abf)
