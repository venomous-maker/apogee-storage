# Changelog

Every release of apogee-storage, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.3.1 (2026-12-29)

- Needs grav 1.25.0 or later, and the new releases of the packages it depends on.

## 0.3.0 (2026-12-29)

### Requirements

- Needs grav 1.24.0 or later, for variadic methods.

### Added

- `deleteMany("a.txt", "b.txt")`: paths one by one, beside the form that takes a list.
- `bench/storage.grav`.

### Changed

- Reading an S3 listing no longer copies the rest of the page for every key: about 30 times
  faster for a page of 1,000.
- A memory disk's `size()` no longer copies the file.

### Fixed

- A local disk left files out of `files()` and `allFiles()` when their name held `.tmp` and
  their path a `_` (`mail_views/page.tmpl`). Only files being written
  (`<name>.tmp<pid>_<n>`) are left out now.
- A write that failed left its temporary file behind.

## 0.2.4 (2026-12-15)

- Dependencies moved to their new releases: apogee-package 0.1.4, apogee-crypt 0.2.4.

## 0.2.3 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-package 0.1.3, apogee-config 0.2.1, apogee-container 0.2.1, apogee-crypt 0.2.3.

## 0.2.2 (2026-11-28)

### Fixes

- A Redis connection shared by several threads (the cache, session and queue-dashboard stores, used by a multi-threaded server or queue worker) no longer mixes up replies or stalls: every command is one locked round trip (grav-redis 0.2.2). Uses the new releases of apogee-crypt, apogee-package.

## 0.2.1 (2026-11-27)

### Fixes

- Database connections that the server dropped while idle (MySQL's `wait_timeout`, a restart, a proxy's idle limit) reconnect on their next use instead of failing with "server has gone away" (grav-db 0.2.1). Uses the new releases of apogee-crypt, apogee-package.

## 0.2.0 (2026-11-25)

Needs grav 1.12.0 or newer.

- `StoragePackage`: the module connects itself to an apogee-framework app (apogee-package):
  its settings, wiring moved here from the framework.

### Dependencies

- Uses apogee-package 0.1.0, apogee-crypt 0.2.0 (from their GitHub tags).

## 0.1.2 (2026-11-21)

- The S3 date helper is `S3Dates` (it was `Civil`, which apogee-support also
  defines, so the two could not be in one program).

## 0.1.1 (2026-11-21)

### Performance

- An S3 disk keeps a small pool of keep-alive HTTP clients instead of one
  behind a lock, so requests from several threads run side by side: 320
  uploads from 8 threads against a server with 20 ms of latency took 0.8 s
  instead of 6.5 s.

## 0.1.0 (2026-11-20)

The first release. Needs grav 1.10.0 or newer.

- `Disk`, with the memory, local and S3 disks, and the `Storage` facade with a
  fake for tests.
- S3: Signature Version 4, presigned temporary URLs, paged listings, copies,
  temporary credentials, public URLs through a CDN; Amazon and S3-compatible
  services.
- Local: atomic writes, public URLs, and temporary URLs signed with
  apogee-crypt.
