# Remote Assist WebUI

English | [简体中文](README.zh-CN.md)

The desktop browser console and pure-browser WASM static site for
[Remote Assist Tool](https://github.com/kegechen/remote-assist-tool).

- **Native WebUI (`remote-assist-webui`)**: runs standalone with a built-in Go help engine (QUIC, P2P direct connection, datagram streaming, file browser, process manager, and xterm.js PTY terminal) — no external CLI binary required (if a `remote-assist-cli` binary sits alongside it, it can still be used via auto-discovery or `--cli`).
- **Browser WASM static site (`remote-assist-webui-web.tar.gz` / `.zip`) & `remote_help.wasm`**: zero-install web client (`/` controller + `/share` browser screen sharing) ready to deploy on Cloudflare Pages, Nginx, or any static host, or embed into an existing site.

> **This repository contains no source code.** All assets are built from the source in
> [kegechen/remote-assist-tool](https://github.com/kegechen/remote-assist-tool)
> (`cmd/gui`, `cmd/webwasm`, `cmd/webexport`, `internal/gui/...`), and this repository only
> builds and publishes release artifacts. Issues, pull requests, and source changes belong to the main repository.

## Download

Grab the asset for your platform from the [latest release](https://github.com/kegechen/remote-assist-webui/releases/latest):

### Desktop WebUI binaries

| Platform | amd64 | arm64 |
|---|---|---|
| Windows | `remote-assist-webui-windows-amd64.exe` | — |
| Linux | `remote-assist-webui-linux-amd64` | `remote-assist-webui-linux-arm64` |
| macOS | `remote-assist-webui-darwin-amd64` | `remote-assist-webui-darwin-arm64` |

### Browser WASM & static site

| Asset | Description |
|---|---|
| `remote-assist-webui-web.tar.gz` | Complete static site exported by `cmd/webexport` (`index.html`, `share/index.html`, `_headers`, `web_config.json`, `assets/...`, `remote_help.wasm`) |
| `remote-assist-webui-web.zip` | Same static site in ZIP format |
| `remote_help.wasm` | Standalone Go WASM protocol module for embedding or overriding relay `--web-assets-dir` |

Release tags match the client release of the same name in the main repository, so
`v2.1.0` here is built from the `v2.1.0` source tag in `kegechen/remote-assist-tool`.

Verify downloads against `SHA256SUMS` from the same release:

```bash
curl -fLO https://github.com/kegechen/remote-assist-webui/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing   # macOS: shasum -a 256 -c SHA256SUMS --ignore-missing
```

`SHA256SUMS` and the assets travel over the same HTTPS connection from the same release, so it
protects against a truncated or swapped download in transit, not against the release itself being
replaced. The project does not sign its releases yet.

## Quick start

### Desktop WebUI

Run the binary directly; it starts a local HTTP console and opens your browser automatically:

```bash
# Linux / macOS
./remote-assist-webui-linux-amd64

# Point to a custom relay server
./remote-assist-webui-linux-amd64 --server relay.example.com:8443
```

### Static WASM site (Cloudflare Pages / Nginx / static hosting)

Extract `remote-assist-webui-web.tar.gz` (or `.zip`). The bundled `web_config.json` is an empty template `{}` — configure your own relay WSS endpoint(s) before deploying:

```json
{
  "defaultRelay": "wss://relay.example.com:8443/ws",
  "nodes": {
    "A": "wss://relay-a.example.com:8443/ws"
  }
}
```

Ensure `.wasm` files are served with `Content-Type: application/wasm` (the included `_headers` file configures this automatically for Cloudflare Pages).

## Documentation

- Main repository, CLI, MCP setup, and full docs: [kegechen/remote-assist-tool](https://github.com/kegechen/remote-assist-tool)
- Relay server binaries: [kegechen/remote-assist-relay](https://github.com/kegechen/remote-assist-relay)

## License

[MIT](LICENSE), same as the main repository.
