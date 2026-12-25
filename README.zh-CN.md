# Remote Assist WebUI

[English](README.md) | 简体中文

[Remote Assist Tool](https://github.com/kegechen/remote-assist-tool) 的桌面浏览器控制台与纯浏览器 WASM 静态站点发布仓库。

- **原生 WebUI（`remote-assist-webui`）**：内置完整的 Go help 引擎（支持 QUIC、P2P 直连、数据报桌面流、文件浏览、进程管理与 xterm.js 真终端），**不依赖外部 CLI** 即可独立运行（同目录存在 `remote-assist-cli` 或通过 `--cli` 指定时也支持自动复用）。
- **纯浏览器 WASM 静态站点（`remote-assist-webui-web.tar.gz` / `.zip`）与 `remote_help.wasm`**：零安装网页版（含 `/` 控制端与 `/share` 浏览器共享端），可直接部署到 Cloudflare Pages、Nginx 或任意静态托管，或按需嵌入已有网页。

> **本仓库不含源码。** 所有产物均由 [kegechen/remote-assist-tool](https://github.com/kegechen/remote-assist-tool)
> 的源码（`cmd/gui`、`cmd/webwasm`、`cmd/webexport`、`internal/gui/...`）构建，本仓库只负责编译并发布产物。
> Issue、PR、源码改动都请提到主仓库。

## 下载

从[最新 Release](https://github.com/kegechen/remote-assist-webui/releases/latest) 取对应平台的产物：

### 桌面 WebUI 二进制

| 平台 | amd64 | arm64 |
|---|---|---|
| Windows | `remote-assist-webui-windows-amd64.exe` | — |
| Linux | `remote-assist-webui-linux-amd64` | `remote-assist-webui-linux-arm64` |
| macOS | `remote-assist-webui-darwin-amd64` | `remote-assist-webui-darwin-arm64` |

### 纯浏览器 WASM 与静态站点包

| 产物 | 说明 |
|---|---|
| `remote-assist-webui-web.tar.gz` | 由 `cmd/webexport` 导出的完整静态站点（含 `index.html`、`share/index.html`、`_headers`、`web_config.json`、`assets/...`、`remote_help.wasm`） |
| `remote-assist-webui-web.zip` | 同上，ZIP 格式 |
| `remote_help.wasm` | 独立的 Go WASM 协议模块，便于嵌入自有网页或覆盖 relay 的 `--web-assets-dir` |

Release tag 与主仓库的同名客户端 Release 一致：这里的 `v2.1.0` 就是主仓库 `v2.1.0` 源码 tag 编出的产物。

用同一个 Release 的 `SHA256SUMS` 核对下载：

```bash
curl -fLO https://github.com/kegechen/remote-assist-webui/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing   # macOS: shasum -a 256 -c SHA256SUMS --ignore-missing
```

`SHA256SUMS` 和产物来自同一个 Release、走同一条 HTTPS，所以它挡的是"下到的东西不完整/被中途换掉"，
而不是"Release 本身被换掉"。本项目暂未提供签名。

## 快速开始

### 桌面 WebUI

直接运行二进制，会自动启动本地 HTTP 控制台并打开浏览器：

```bash
# Linux / macOS
./remote-assist-webui-linux-amd64

# 指向自建中转服务器
./remote-assist-webui-linux-amd64 --server relay.example.com:8443
```

### 纯浏览器 WASM 静态站点（Cloudflare Pages / Nginx / 静态托管）

解压 `remote-assist-webui-web.tar.gz`（或 `.zip`）。发布包内的 `web_config.json` 默认为空模板 `{}`，部署前按需填入自己的中继 WSS 地址：

```json
{
  "defaultRelay": "wss://relay.example.com:8443/ws",
  "nodes": {
    "A": "wss://relay-a.example.com:8443/ws"
  }
}
```

请确保静态服务为 `.wasm` 返回 `Content-Type: application/wasm`（包内自带的 `_headers` 文件已为 Cloudflare Pages 配好响应头与缓存策略）。

## 相关仓库

- 主仓库、CLI、MCP 接入与完整文档：[kegechen/remote-assist-tool](https://github.com/kegechen/remote-assist-tool)
- relay 中转服务器产物：[kegechen/remote-assist-relay](https://github.com/kegechen/remote-assist-relay)

## 许可证

[MIT](LICENSE)，与主仓库一致。
