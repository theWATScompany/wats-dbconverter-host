# Changelog

## [1.0.1] - 2026-12-01

First public release. The host is released on its own; plugins are released separately as plugin packages.

### Added
- Database connections can use a Windows account, or the signed-in user's own Windows login.
- Fonts and icons are included, so the window works without internet access.

### Changed
- The installer contains the host only: no plugins and no connection templates.
- Upgrades earlier versions of the host, including the older vendor-specific host installers. Connections, jobs and
  job positions are kept.

### Fixed
- The "already uploaded" check is per database connection.
- The host no longer contacts a database while its connection has no server set.
