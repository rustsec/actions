# RustSec GitHub Actions Configs

This repo contains our configuration files for GitHub Actions.

## cargo-audit-install

A [composite action](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action) that installs [`cargo-audit`](https://github.com/rustsec/rustsec/tree/main/cargo-audit) so it can be used in subsequent steps.

### Usage

```yaml
jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install cargo-audit
        uses: rustsec/actions/cargo-audit-install@main

      - name: Run audit
        run: cargo audit
```
