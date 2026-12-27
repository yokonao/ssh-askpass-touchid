# Changelog

## v0.2.2 - 2026-12-27

### Security

- Built with Go 1.27.5, which includes security fixes to the `encoding/json`, `encoding/json/v2`, `mime`, `mime/multipart`, and `net/http` packages.

## v0.2.1 - 2026-11-29

### Security

- Built with Go 1.27.4. Since v0.2.0 (Go 1.27.1), Go 1.27.2 through 1.27.4 include security fixes to the `go` command, cgo, the compiler, the linker, and the `crypto/tls`, `crypto/x509`, `html/template`, `net/http`, `net/textproto`, and `os` packages.

## v0.2.0 - 2026-10-03

### Added

- `--version` prints the version.

### Changed

- The checksum file is `checksums.txt`.
- Release archives also contain `CHANGELOG.md`.

## v0.1.0 - 2026-09-27

### Added

- `ssh-askpass-touchid`, an `SSH_ASKPASS` helper that approves ssh-agent key use with Touch ID. It refuses passphrase prompts and has no password fallback.
