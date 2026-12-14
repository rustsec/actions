# Install cargo-audit

`rustsec/actions/cargo-audit-install` installs the latest stable `cargo-audit`.
It uses `cargo-binstall` to download a binary from RustSec's GitHub releases.
If a compatible binary or `cargo-binstall` is unavailable, it builds from
crates.io using the published lockfile.

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: rustsec/actions/cargo-audit-install@main
  - run: cargo audit
```

To pin `cargo-audit` to a particular release, set the `version` input.

```yaml
- uses: rustsec/actions/cargo-audit-install@main
  with:
    version: '0.23.0'
```
