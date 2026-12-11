# SEI Hub — privileged helper, releases

Published builds of the privileged helper of the Corsano SEI Hub (`com.corsano.seihub.helper`):
the small Android app that installs hub updates, reboots the box and applies network settings on
behalf of the hub app.

This repository holds binaries and release notes only. The source is kept in a private repository.

## Releases

None yet.

A release will consist of:

- the APK, to be signed with the key of the box's firmware before it is installed,
- its SHA-256,
- the release notes: version, what changed, which hub app certificates and which update root keys
  it trusts, and the channel it accepts.
