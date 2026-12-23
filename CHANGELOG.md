# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [8.0.11] - 2026-12-23

### Changed

- Base image updated to `bfren/nginx-php`
  [10.0.11](https://github.com/bfren/docker-nginx-php/blob/v10.0.11/CHANGELOG.md), which includes `tzdata`, so setting
  `BF_TZ` no longer needs network access when the container starts. The nginx and PHP versions are unchanged.

### Security

- The system cron requests `wp-cron.php` every minute as `www` instead of root
  ([docker-alpine-s6#228](https://github.com/bfren/docker-alpine-s6/issues/228)).

## [8.0.10] - 2026-12-21

### Security

- PHP updated to [8.3.38](https://www.php.net/ChangeLog-8.php#8.3.38),
  [8.4.29](https://www.php.net/ChangeLog-8.php#8.4.29) and [8.5.14](https://www.php.net/ChangeLog-8.php#8.5.14), which
  each fix 15 vulnerabilities. These images move to Alpine 3.25.
- The PHP 8.2 images still have PHP 8.2.35, without the 12 security fixes in 8.2.36 or the 15 in 8.2.37 - when this
  version was released, Alpine 3.22 had neither. Use PHP 8.3 or later to get them. PHP 8.2 security support ends on
  2026-12-31.
- Base image updated to `bfren/nginx-php`
  [10.0.10](https://github.com/bfren/docker-nginx-php/blob/v10.0.10/CHANGELOG.md), which stops anything running as
  `www`, such as a vulnerable PHP application, from using nginx to become root in the container. It also fixes the
  hourly clean-up of old PHP sessions, and moves to Nushell 0.118.0.

## [8.0.9] - 2026-12-16

### Security

- Base image updated to `bfren/nginx-php`
  [10.0.9](https://github.com/bfren/docker-nginx-php/blob/v10.0.9/CHANGELOG.md), which updates nginx to 1.30.9 for PHP 8.3,
  8.4 and 8.5, fixing six vulnerabilities. It also fixes a use-after-free in BusyBox `awk` (CVE-2026-38753) in every
  image.
- The PHP 8.2 images do not have the fixes in nginx 1.30.9, or the 12 security fixes in PHP 8.2.36 - when this version
  was released, Alpine 3.22 had neither. Use PHP 8.3 or later to get them.

## [8.0.8] - 2026-12-09

### Changed

- WordPress updated to 7.2.
- NinjaFirewall updated to 4.11 (installed when `BF_WP_INSTALL_NINJAFIREWALL=1`).
- Base image updated to `bfren/nginx-php`
  [10.0.8](https://github.com/bfren/docker-nginx-php/blob/v10.0.8/CHANGELOG.md), which moves to `bfren/nginx` 9.1.1.

## [8.0.7] - 2026-12-06

### Changed

- Base image updated to `bfren/nginx-php`
  [10.0.7](https://github.com/bfren/docker-nginx-php/blob/v10.0.7/CHANGELOG.md), which moves to `bfren/nginx` 9.1.0
  and `bfren/alpine-s6` 7.1.0.

## [8.0.6] - 2026-12-03

### Changed

- Base image updated to `bfren/nginx-php`
  [10.0.6](https://github.com/bfren/docker-nginx-php/blob/v10.0.6/CHANGELOG.md), which updates nginx to 1.30.8 for
  PHP 8.3, 8.4 and 8.5.

## [8.0.5] - 2026-11-25

### Added

- `docker-compose.yml` - the Quickstart example as a file you can copy.

### Changed

- Base image updated to `bfren/nginx-php` 10.0.5, which moves to `bfren/nginx` 9.0.4 and `bfren/alpine-s6` 7.0.3 -
  see the [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).

### Fixed

- README: the Quickstart is now numbered steps, and its example now includes the MariaDB database it connects to.
- README: turning on NinjaFirewall is now a list of steps.
- README: the Quickstart keeps its passwords in `.env`, and WordPress and MariaDB read the same `DB_PASSWORD`, so
  the two can't differ.

## [8.0.4] - 2026-11-20

### Changed

- Base image updated to `bfren/nginx-php` 10.0.4, which updates PHP to 8.3.37, 8.4.28 and 8.5.13 - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).
- NinjaFirewall (installed with `BF_WP_INSTALL_NINJAFIREWALL=1`) updated to 4.10.1.

## [8.0.3] - 2026-11-18

### Changed

- Base image updated to `bfren/nginx-php` 10.0.3, which moves to `bfren/nginx` 9.0.3 and nginx 1.30.7 - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).
- WordPress updated to 7.1.5.

## [8.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/nginx-php` 10.0.2, which moves to `bfren/nginx` 9.0.2 and Nushell 0.117.0 - your own
  Nushell scripts may need changes - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).

## [8.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/nginx-php` 10.0.1, which moves to Alpine 3.22.8 and 3.24.4 (with security fixes) and
  rebuilds BusyBox, figlet and Nushell - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).

## [8.0.0] - 2026-11-05

### Added

- Images for `linux/arm/v7` are built again.

### Changed

- **Breaking:** base image updated to `bfren/nginx-php` 10.0.0 - see the
  [Nginx + PHP changelog](https://github.com/bfren/docker-nginx-php/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- NinjaFirewall (installed with `BF_WP_INSTALL_NINJAFIREWALL=1`) updated to 4.9.2.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

### Removed

- **Breaking:** the PHP `imap` extension - WordPress does not use it, and Alpine no longer packages it for PHP 8.4 and
  8.5. Install it in your own image if a plugin needs it.

### Fixed

- A failed plugin download no longer leaves an empty plugin directory that later starts treat as installed - which
  meant Ninja Firewall could be silently missing. An empty directory left by an earlier version is now reinstalled.

[8.0.11]: https://github.com/bfren/docker-wordpress/compare/v8.0.10...v8.0.11
[8.0.10]: https://github.com/bfren/docker-wordpress/compare/v8.0.9...v8.0.10
[8.0.9]: https://github.com/bfren/docker-wordpress/compare/v8.0.8...v8.0.9
[8.0.8]: https://github.com/bfren/docker-wordpress/compare/v8.0.7...v8.0.8
[8.0.7]: https://github.com/bfren/docker-wordpress/compare/v8.0.6...v8.0.7
[8.0.6]: https://github.com/bfren/docker-wordpress/compare/v8.0.5...v8.0.6
[8.0.5]: https://github.com/bfren/docker-wordpress/compare/v8.0.4...v8.0.5
[8.0.4]: https://github.com/bfren/docker-wordpress/compare/v8.0.3...v8.0.4
[8.0.3]: https://github.com/bfren/docker-wordpress/compare/v8.0.2...v8.0.3
[8.0.2]: https://github.com/bfren/docker-wordpress/compare/v8.0.1...v8.0.2
[8.0.1]: https://github.com/bfren/docker-wordpress/compare/v8.0.0...v8.0.1
[8.0.0]: https://github.com/bfren/docker-wordpress/compare/v7.3.2...v8.0.0
