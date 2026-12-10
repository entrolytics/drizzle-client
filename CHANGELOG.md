# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [4.0.2] - 2026-12-10

### Changed

- Dependencies updated to their latest releases; built and released with pnpm 12.29.0.

### Removed

- Automated test suite and test tooling.

## [4.0.1] - 2026-11-28

### Changed

- `@neondatabase/serverless` 1.2.2.

## [4.0.0] - 2026-11-28

### Removed

- **Breaking.** `organization.clerkOrgId` and its index. Entrolytics dropped the
  `organization.clerk_org_id` column when sign-in moved from Clerk to the dashboard itself, so a
  query that selected it fails against a current database.

## [3.0.3] - 2026-11-26

### Changed

- Built and released with pnpm 12.24.0. No code changes.

[Unreleased]: https://github.com/entrolytics/drizzle-client/compare/v4.0.2...HEAD
[4.0.2]: https://github.com/entrolytics/drizzle-client/compare/v4.0.1...v4.0.2
[4.0.1]: https://github.com/entrolytics/drizzle-client/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/entrolytics/drizzle-client/compare/v3.0.3...v4.0.0
[3.0.3]: https://github.com/entrolytics/drizzle-client/releases/tag/v3.0.3
