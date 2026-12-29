# jwlFusion Changelog

## Unreleased

### Added

### Changed

### Fixed

### Removed

____
## [v2.14.0] - 2026-12-29
### Changed

- Updated jwlCore libs to v1.4.0
  - Fixes in bookmark merge
  - Fixes in database trim

## [v2.13.0] - 2026-12-20
### Changed

- Updated jwlCore libs to v1.3.0
  - More accurate counts

## [v2.12.0] - 2026-12-18
### Changed

- Updated jwlCore libs to v1.2.1
  - Replace overlapped highlights
  - Insert every incoming BlockRange
  - Merge tagged empty notes
  - Check for missing media
  - Fix schema downgrade
  - Improve media merging
  - Fix trim

## [v2.11.0] - 2026-11-23
### Changed

- Updated jwlCore libs to v1.1.0
  - Thread/memory tweaks

## [v2.10.0] - 2026-11-23
### Changed

- Updated jwlCore libs to v1.0.0
  - Added guard for archives with missing media

## [v2.8.0] - 2026-08-14
### Changed

- Updated jwlCore libs to v0.33.0
  - Fixed two table merges

## [v2.7.1] - 2026-07-04
### Changed

- Updated jwlCore libs to v0.32.1
  - More small fixes

## [v2.7.0] - 2026-07-01
### Changed

- Updated jwlCore libs to v0.32.0
  - Fixed potential tag reindexing issues

## [v2.6.0] - 2026-05-07
### Added

- Added `--downgrade` option to output in schema v14 (for JW Library < v15.8)

### Changed

- Updated jwlCore libs to v0.31.1
  - Default to schema v16

## [v2.5.1] - 2026-05-06
### Changed

- Updated jwlCore libs to v0.30.1
  - Fix NULL Title

## [v2.5.0] - 2026-05-06
### Changed

- Updated jwlCore libs to v0.30.0
  - Downgrade schema to v14 to allow import/restore on older JW Library versions

## [v2.4.0] - 2026-03-10
### Changed

- Updated jwlCore libs to v0.28.0
  - Fixed trim
- Updated SQLite for Windows

## [v2.3.0] - 2025-11-03
### Changed

- Updated jwlCore libs to v0.27.0
  - Fix empty title in Bookmarks causing exception

## [v2.2.0] - 2025-10-12
### Changed

- Updated jwlCore libs to v0.26.0
  - Don't clean up (remove) empty *tagged* notes
  - Reindex tag positions

## [v2.1.0] - 2025-09-27
### Changed

- Adjusted error reporting

## [v2.0.0] - 2025-09-24
### Added

- Added color and adjusted output formatting

## [v1.18.0] - 2025-09-23
### Changed

- Updated jwlCore libs to v0.25.0
  - Always merge InputField, even when empty (clearing target)

## [v1.17.0] - 2025-09-22
### Changed

- Updated jwlCore libs to v0.24.0
  - Fix problematic TagMap table merging
  - Don't merge empty InputFields
  - Better exception handling/reporting

## [v1.16.0] - 2025-09-14
### Changed

- Updated jwlCore libs to v0.23.0
  - Authoritative (primary) over-writes Notes in secondary, even if less recent

## [v1.15.0] - 2025-09-12
### Added

- Show total number of merged (added/updated items)
- Handle wrong file paths

### Changed

- Updated jwlCore libs to v0.22.0
  - more precise count of merged items

## [v1.14.0] - 2025-09-08
### Changed

- Updated jwlCore libs to v0.21.0

## [v1.13.0] - 2025-09-02
### Changed

- Updated jwlCore libs to v0.20.0
- Cosmetic fixes

## [v1.12.0] - 2025-09-01
### Changed

- Show merged archive with full path
- Cosmetic fixes

### Fixed

- Correct archive name in manifest

## [v1.11.0] - 2025-08-30
### Added

- Check for old schema

### Changed

- Adjusted path joining (troublesome on macOS)
- Updated jwlCore libs to v0.18.0

## [v1.10.3] - 2025-08-28
### Added

- Set permissions on temp folder in macOS

## [v1.10.2] - 2025-08-28
### Changed

- Updated jwlCore libs to v0.16.0

## [v1.10.1] - 2025-08-28
### Changed

- Adjust version string
- Changed signature on jwlCore for macOS

## [v1.10.0] - 2025-08-26
## Changed

- Updated jwlCore libs to v0.15.0
  - adjusted ID for macOS libs

## [v1.9.0] - 2025-08-23
### Changed

- Updated jwlCore libs to v0.13.0
  - Compare Notes on GUID only

## [v1.8.0] - 2025-08-22
### Changed

- Updated jwlCore libs to v0.12.0

## [v1.7.0] - 2025-08-19
### Changed

- Updated jwlCore libs to v0.11.0

## [v1.6.0] - 2025-08-15
### Added

- Added more progress feedback

### Changed

- Updated jwlCore libs to v0.10.0
- Using faster zip compression

## [v1.5.0] - 2025-08-13
### Changed

- Updated jwlCore libs to v0.9.0
  - Improved Bookmark merge

## [v1.4.0] - 2025-07-30
### Changed

- Updated jwlCore libs to v0.8.0 (Android-ready)

## [v1.3.0] - 2025-07-27
### Added

- Added Windows ARM64 build (needs testing)

### Changed

- Use different result message passing
- Updated jwlCore libs to v0.6.0

## [v1.1.2] - 2025-07-23
### Changed

- Updated jwlCore libs to v0.3.0

## [v1.1.1] - 2025-07-23
### Changed

- Updated jwlCore libs to v0.2.1

### Fixed

- Deallocate error message string after echo

## [v1.1.0] - 2025-07-23
### Added

- Receive and output error messages from jwlCore
- Handle failed merge

### Changed
- Updated jwlCore libs to v0.2.0

## [v1.0.0] - 2025-03-28

- Stable release with jwlCore moved up to beta

## [v0.12.0] - 2025-03-20
### Added

- Show total time and CPU time

### Changed

- Updated jwlCore
  - Fixed merging Bookmarks

## [v0.11.0] - 2025-03-20

- Remove useless dependencies
- Include zip and unzip utilities in Windows package

## [v0.10.0] - 2025-03-18

- Use system zip and unzip

## [v0.9.0] - 2025-03-17

- Thank you, @Drizztfire & @benny-danny, for testing and reporting
- Set permissions on output archive
- Update jwlCore
  - Replace existing Bookmarks instead of skipping them
  - Update trim query

## [v0.8.3] - 2025-03-16

- Set default output directory to executable directory
- Re-enable some debugging output

## [v0.8.2] - 2025-03-16

- Hide temp directory
- Force remove temp directory on macOS and Linux

## [v0.8.1] - 2025-03-15

- Use os instead of osproc for system commands

## [v0.8.0] - 2025-03-15

- Implement own functions to resolve system modules not working on macOS
  - archive unzipping
  - create and remove directories

## [v0.7.0] - 2025-03-13

- Fixed double-compression
- Implemented own temporary directory procedure

## [v0.6.2] - 2025-03-13

- Replace joinPath procedure with simple concatenation

## [v0.6.1] - 2025-03-11

- Put jwlCore in same directory as executable (instead of lib/), as on Windows
- Various fixes with shared library loading for macOS and Linux
- Removed support for Windows on arm64 until a SQLite library can be obtained
- Add debug info output

## [v0.6.0] - 2025-03-05

- Rebuild jwlCore for other architectures

## [v0.5.2] - 2025-03-02

- Update jwlCore

## [v0.5.1] - 2025-02-25

- Update `jwlCore.dll`

## [v0.5.0] - 2025-02-25

- Initial release (beta)

____
[v2.14.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.14.0
[v2.13.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.13.0
[v2.12.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.12.0
[v2.11.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.11.0
[v2.10.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.10.0
[v2.8.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.8.0
[v2.7.1]:https://github.com/erykjj/jwlFusion/releases/tag/v2.7.1
[v2.7.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.7.0
[v2.6.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.6.0
[v2.5.1]:https://github.com/erykjj/jwlFusion/releases/tag/v2.5.1
[v2.5.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.5.0
[v2.4.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.4.0
[v2.3.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.3.0
[v2.2.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.2.0
[v2.1.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.1.0
[v2.0.0]:https://github.com/erykjj/jwlFusion/releases/tag/v2.0.0
[v1.18.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.18.0
[v1.17.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.17.0
[v1.16.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.16.0
[v1.15.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.15.0
[v1.14.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.14.0
[v1.13.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.13.0
[v1.12.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.12.0
[v1.11.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.11.0
[v1.10.3]:https://github.com/erykjj/jwlFusion/releases/tag/v1.10.3
[v1.10.2]:https://github.com/erykjj/jwlFusion/releases/tag/v1.10.2
[v1.10.1]:https://github.com/erykjj/jwlFusion/releases/tag/v1.10.1
[v1.10.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.10.0
[v1.9.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.9.0
[v1.8.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.8.0
[v1.7.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.7.0
[v1.6.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.6.0
[v1.5.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.5.0
[v1.4.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.4.0
[v1.3.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.3.0
[v1.1.2]:https://github.com/erykjj/jwlFusion/releases/tag/v1.1.2
[v1.1.1]:https://github.com/erykjj/jwlFusion/releases/tag/v1.1.1
[v1.1.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.1.0
[v1.0.0]:https://github.com/erykjj/jwlFusion/releases/tag/v1.0.0
[v0.12.0]:https://github.com/erykjj/jwlFusion/releases/tag/v0.12.0
[v0.11.0]:https://github.com/erykjj/jwlFusion/releases/tag/v0.11.0
[v0.10.0]:https://github.com/erykjj/jwlFusion/releases/tag/v0.10.0
[v0.9.0]:https://github.com/erykjj/jwlFusion/releases/tag/v0.9.0
[v0.8.3]:https://github.com/erykjj/jwlFusion/releases/tag/v0.8.3
[v0.8.2]:https://github.com/erykjj/jwlFusion/releases/tag/v0.8.2
[v0.8.1]:https://github.com/erykjj/jwlFusion/releases/tag/v0.8.1
[v0.8.0]:https://github.com/erykjj/jwlFusion/releases/tag/v0.8.0
[v0.7.0]:https://github.com/erykjj/jwlFusion/releases/tag/v0.7.0
[v0.6.2]:https://github.com/erykjj/jwlFusion/releases/tag/v0.6.2
[v0.6.1]:https://github.com/erykjj/jwlFusion/releases/tag/v0.6.1
[v0.6.0]:https://github.com/erykjj/jwlFusion/releases/tag/v0.6.0
[v0.5.2]:https://github.com/erykjj/jwlFusion/releases/tag/v0.5.2
[v0.5.1]:https://github.com/erykjj/jwlFusion/releases/tag/v0.5.1
[v0.5.0]:https://github.com/erykjj/jwlFusion/releases/tag/v0.5.0
