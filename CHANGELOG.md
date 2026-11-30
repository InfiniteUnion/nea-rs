# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.1](https://github.com/InfiniteUnion/nea-rs/compare/v0.8.0...v0.8.1) - 2026-11-30

### Fixed

- remediate cargo audit findings
- remediate cargo audit findings

### Other

- bump pinned action SHAs

## [0.8.0](https://github.com/InfiniteUnion/nea-rs/compare/v0.7.3...v0.8.0) - 2026-11-09

### Fixed

- accept NEA forecast code RA

### Other

- capture NEA upstream decode failure
- bump pinned action SHAs

## [0.7.3](https://github.com/InfiniteUnion/nea-rs/compare/v0.7.2...v0.7.3) - 2026-11-07

### Fixed

- remediate cargo audit findings

### Other

- bump pinned action SHAs

## [0.7.2](https://github.com/InfiniteUnion/nea-rs/compare/v0.7.1...v0.7.2) - 2026-10-22

### Fixed

- *(deps)* update audited certificate dependencies
- *(sampler)* retry transient GET transport failures

### Other

- *(sampler)* run retry regressions and document policy
- *(sampler)* isolate fallible transport attempts
- bump pinned action SHAs

### Fixed

- Retry transient upstream sampler GET transport failures with a bounded three-attempt budget,
  full error-chain diagnostics, and offline regression coverage in CI.
- Update locked certificate dependencies to fix RUSTSEC-2026-0382 and RUSTSEC-2026-0383:
  `rustls-webpki` 0.103.16 and `webpki-root-certs` 1.0.10.

## [0.7.1](https://github.com/InfiniteUnion/nea-rs/compare/v0.7.0...v0.7.1) - 2026-10-11

### Other

- make sure that in between items there is a space
- use custom rustfmt fork

## [0.7.0](https://github.com/InfiniteUnion/nea-rs/compare/v0.6.1...v0.7.0) - 2026-09-30

### Fixed

- add `VARIABLE` variant to wind direction

### Other

- capture NEA upstream decode failure

## [0.6.1](https://github.com/InfiniteUnion/nea-rs/compare/v0.6.0...v0.6.1) - 2026-09-30

### Fixed

- bump rustls to 0.23.45 for RustSec-2026-0285

### Other

- bump pinned action SHAs

## [0.6.0](https://github.com/InfiniteUnion/nea-rs/compare/v0.5.1...v0.6.0) - 2026-09-10

### Added

- update satay

### Other

- bump pinned action SHAs
- bump pinned action SHAs
- update README

## [0.5.1](https://github.com/InfiniteUnion/nea-rs/compare/v0.5.0...v0.5.1) - 2026-08-22

### Added

- update satay internals

### Fixed

- remediate cargo audit findings

### Other

- update lta in the URL
- add permission to build-rustdoc.sh
- add missing script for rustdoc
- remove rustdoc ci and connect via cloudflare
- deploy rustdoc
- bump pinned action SHAs
- update bump-actions secret
- bump pinned action SHAs
- update bump-actions secret
- update bump-actions
- add bump-actions

## [0.5.0](https://github.com/InfiniteUnion/nea-rs/compare/v0.4.1...v0.5.0) - 2026-08-06

### Fixed

- ensure that `Fair & Warm` is correct

### Other

- capture NEA upstream decode failure
- add cargo audit

### Other

- add pull request and weekly Cargo security audits

## [0.4.1](https://github.com/InfiniteUnion/nea-rs/compare/v0.4.0...v0.4.1) - 2026-08-02

### Other

- *(deps)* bump quinn-proto to 0.11.16 (RUSTSEC-2026-0185)
- add better process for sampler

## [0.4.0](https://github.com/InfiniteUnion/nea-rs/compare/v0.3.0...v0.4.0) - 2026-07-29

### Added

- ensure that NA is serialized properly

## [0.3.0](https://github.com/InfiniteUnion/nea-rs/compare/v0.2.1...v0.3.0) - 2026-07-08

### Fixed

- decode failure on WD

### Other

- add scheduled upstream API sampler

## [0.2.1](https://github.com/InfiniteUnion/nea-rs/compare/v0.2.0...v0.2.1) - 2026-06-25

### Other

- update dependencies

## [0.2.0](https://github.com/InfiniteUnion/nea-rs/compare/v0.1.1...v0.2.0) - 2026-06-24

### Added

- update satay version

### Other

- update README

## [0.1.1](https://github.com/InfiniteUnion/nea-rs/compare/v0.1.0...v0.1.1) - 2026-06-04

### Added

- update tests info
