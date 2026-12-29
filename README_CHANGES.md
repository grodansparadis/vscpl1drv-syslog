# Changes in vscpl1drv-syslog

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## v0.0.2 - 2026-12-29

- CI: a release workflow (release.yml): pushing a version tag publishes the GitHub release with this file's section as its notes and starts the PDF manual (nothing is built)
- Removed the vscp submodule; the build never used it
- The vscp submodule (vscp) points to the latest vscp master (d75d4f5c6)
- Updated copyright (af4cc3c)
- Added submodule (ed6a131)
- Moved from main repo. (5669be2)
- Initial commit (6297c83)
