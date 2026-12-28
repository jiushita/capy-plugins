# Capy Official Plugin Registry (`capy-plugins`)

Public, zero-server distribution repository for official **Capy** `.capypkg` plugins (Track B WASM extensions and Track D out-of-process `capy-sidecar-v1` native plugins).

## Endpoints

- **GitHub Pages (Primary CDN)**: `https://jiushita.github.io/capy-plugins/index.json`
- **GitHub Raw (Fallback)**: `https://raw.githubusercontent.com/jiushita/capy-plugins/main/docs/index.json`
- **Release Packages**: [GitHub Releases](https://github.com/jiushita/capy-plugins/releases)

## Trust Root (Ed25519 Public Key)

Every official `.capypkg` artifact and `docs/index.json` envelope is signed with the official Ed25519 key embedded in `opsd`:

- **Key ID**: `capy-official-v1`
- **Algorithm**: `Ed25519`
- **Public Key (Hex)**: `dd0b2e57b3400a7ef87698df02939250a285a10496271262805e26ea76202b6f`

## Publishing New Releases

```bash
opsctl plugin registry-build \
  --dir ./dist/plugins \
  --base-url https://github.com/jiushita/capy-plugins/releases/download/<tag> \
  --out ./docs/index.json \
  --registry-id capy-official \
  --key /path/to/capy-official-v1.pkcs8.hex \
  --key-id capy-official-v1
```
