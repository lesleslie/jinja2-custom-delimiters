<!-- Keep a Changelog guide -> https://keepachangelog.com -->

# jinja2-custom-delimiters Changelog

## [Unreleased]

## [2026.2.3] - 2026-12-21

### Changed

- Published a signed plugin distribution for JetBrains Marketplace (no functional changes from 2026.2.2)

## [2026.2.2] - 2026-12-21

### Changed

- Widened platform support from PyCharm 2025.2–2025.3 to PyCharm 2025.2–2026.x
- Bumped Java toolchain to 25 (Azul Zulu) for 2026.2 platform
- Hardened license-check failure mode: any failure (network, endpoint moved, cert expired) now surfaces as a loud error with actionable guidance
- Bumped IntelliJ Platform Gradle Plugin to 2.19.0; bumped Gradle wrapper to 9.4.1; bumped foojay-resolver-convention to 1.1.0
- Updated Marketplace release metadata for 2026.2.2 (`release-date=20261221`, `release-version=20262`)

### Fixed

- Format processors now verify the file is a Jinja2 template with custom delimiters configured before enforcing the Marketplace license, so formatting unrelated files is never blocked
- `LicenseGate.isLicensedOrPending()` now limits the permissive null-facade window to first launch (5 seconds) and then fails closed instead of allowing null forever
- Guarded the settings panel's `isModified()`/`reset()`/`apply()` paths against null UI fields while the unlicensed panel is displayed
- Thread-safety hardening in `Jinja2DelimitersSettings`: removed redundant `synchronized` on `getState`; replaced reflective `copyBean` in `loadState` with explicit setters; removed null-fallback paths in getters
- Removed silent fallback in `LicenseGate.isLicensedOrPending()` and `ensureLicensed()`
- Replaced `catch (Throwable ignored)` in `MarketplaceLicenseChecker` with logged+rethrown exceptions

### Removed

- GitHub Actions workflows (replaced by crackerjack audit surface)
- `codecov.yml` (orphaned after workflow deletion)
- `.github/dependabot.yml` (replaced by crackerjack)

## [2026.2.1] - 2026-09-22

### Changed

- Widened platform support from PyCharm 2025.2–2025.3 to PyCharm 2025.2–2026.x
- Bumped Java toolchain to 25 (Azul Zulu) for 2026.2 platform
- Hardened license-check failure mode: any failure (network, endpoint moved, cert expired) now surfaces as a loud error with actionable guidance
- Bumped IntelliJ Platform Gradle Plugin to 2.19.0; bumped Gradle wrapper to 9.4.1; bumped foojay-resolver-convention to 1.1.0

### Fixed

- Thread-safety hardening in `Jinja2DelimitersSettings`: removed redundant `synchronized` on `getState`; replaced reflective `copyBean` in `loadState` with explicit setters; removed null-fallback paths in getters
- Removed silent fallback in `LicenseGate.isLicensedOrPending()` and `ensureLicensed()`
- Replaced `catch (Throwable ignored)` in `MarketplaceLicenseChecker` with logged+rethrown exceptions

### Removed

- GitHub Actions workflows (replaced by crackerjack audit surface)
- `codecov.yml` (orphaned after workflow deletion)
- `.github/dependabot.yml` (replaced by crackerjack)

## [1.0.3] - 2026-01-19

### Fixed

- Removed explicit Python bundled module declaration to match PyCharm platform packaging
- Allowed overlapping custom delimiter prefixes when each configured delimiter token remains distinct
- Rejected null settings values consistently in the persistent settings service
- Aligned Marketplace and README feature descriptions with the plugin's formatter-focused scope
- Added JetBrains Marketplace license verification and gated paid features accordingly

## [1.0.2] - 2026-01-19

### Changed

- Clarified PyCharm Professional-only support in documentation and plugin metadata
- Documented line-prefix behavior (stored settings, not applied during formatting)
- Scoped plugin verification to PyCharm Professional release builds

## [1.0.1] - 2025-12-03

### Added

- **Input validation for settings UI** - Comprehensive validation prevents invalid delimiter configurations
  - Empty delimiter detection
  - Maximum length validation (10 characters)
  - Duplicate delimiter detection
  - Overlapping delimiter detection (substring conflicts)
  - Clear error messages guide users to fix issues
- **Error handling in format processors** - Robust error handling prevents formatter crashes
  - Try-catch blocks wrap all processing logic
  - Errors logged but don't interrupt formatting workflow
  - Graceful fallback to original content on errors
- **Debug logging throughout plugin** - Comprehensive logging aids troubleshooting
  - Pre/PostFormatProcessor operations logged
  - Delimiter conversion tracking
  - File type detection logging
  - Settings usage logging
  - Enable via: Help → Diagnostic Tools → Debug Log Settings → `#com.wedgwoodwebworks.jinja2customdelimiters`

### Fixed

- Build configuration compatibility with Gradle 9.1.0
- Added `pluginUntilBuild` configuration for version compatibility (252 to 253.\*)
- Removed unnecessary `pythonid.xml` dependency
- Fixed GitHub link in plugin.xml change-notes
- Corrected product descriptor release version to match plugin version
- Test code now uses thread-safe getters/setters (76 field accesses updated)
- Removed obsolete test files for deleted lexer/parser features
- Fixed test service initialization to work with IntelliJ test framework
- Updated test to properly validate null rejection behavior

### Changed

- Broadened platform version to 2025.2 for better compatibility across 2025.2.x releases
- Added marketplace tags for improved discoverability (jinja2, template, formatting, python, django, flask, web, html, templating, delimiters)
- Settings now trim whitespace from delimiter inputs

### Improved

- Plugin metadata and version consistency across all configuration files
- Code quality with comprehensive error handling
- Debugging capabilities with detailed logging
- User experience with input validation and helpful error messages

## [0.3.0] - 2025-10-10

### Changed

- **MAJOR ARCHITECTURAL SIMPLIFICATION: Removed custom language implementation**

  - Removed entire custom language infrastructure (lang/, lexer/, parser/, psi/, highlighting/, etc.)
  - Plugin now works directly with PyCharm's built-in Jinja2 language
  - Reduced from dozens of files to just 4 Java source files
  - Simplified approach: Pre/PostFormatProcessors handle delimiter conversion
  - Zero maintenance burden - automatically benefits from PyCharm's Jinja2 updates
- **Replaced custom formatter with PyCharm Professional's Jinja2 formatter delegation**

  - Removed 620 lines of buggy custom formatting code
  - Perfect formatting now leverages PyCharm Pro's battle-tested Jinja2 formatter
  - Resolves all spacing and indentation issues

### Added

- File type icons (16x16 SVG) for `.j2`, `.jinja2`, and `.html.j2` files
- Improved plugin icon (40x40 SVG) meeting IntelliJ Platform specifications
- Documentation clarifying PyCharm Professional requirement for formatting feature
- Troubleshooting guide for common issues

### Fixed

- Plugin icon dimensions (was 16x16, now correct 40x40)
- File type icon missing in Settings → File Types
- Documentation accuracy regarding feature availability by edition
- Formatter now works correctly with Jinja2 language files

### Removed

- Custom language implementation (CustomJinja2Language)
- Custom lexer, parser, and PSI elements
- Custom syntax highlighter (trade-off for reliable formatting)
- Find usages, refactoring, live templates, intentions, and caching features
- Refresh delimiters action (no longer needed)

## [0.2.0] - 2025-10-09

### Added

- Complete plugin.xml extension registrations (settings, language, highlighting, formatting, etc.)
- Thread-safe settings system with synchronized getters/setters
- LRU-based caching service with automatic memory management (1000 entry limit per cache)
- Intention action descriptions for Extract Jinja2 Macro refactoring
- Improved settings UI with better spacing and visual hierarchy

### Fixed

- Package naming consistency across all Java files
- Memory leak in caching service (unbounded cache growth)
- Thread-safety issues in settings access
- All critical blockers preventing plugin functionality

## [0.1.1] - 2025-10-09

### Added

- Initial scaffold created from [IntelliJ Platform Plugin Template](https://github.com/JetBrains/intellij-platform-plugin-template)

[Unreleased]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v2026.2.3...HEAD
[2026.2.3]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v2026.2.2...v2026.2.3
[2026.2.2]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v2026.2.1...v2026.2.2
[2026.2.1]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v1.0.3...v2026.2.1
[1.0.3]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v0.3.0...v1.0.1
[0.3.0]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/lesleslie/jinja2-custom-delimiters/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/lesleslie/jinja2-custom-delimiters/commits/v0.1.1
