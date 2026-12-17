<div align="center">

# `hongkongkiwi-opnsense`

**Self-hosted OPNsense plugins, pure-Rust router daemons, and homelab networking tools.**

<p>
  <a href="https://github.com/hongkongkiwi-opnsense/opnsense-packages"><img src="https://img.shields.io/badge/pkg%20repo-opnsense--packages-D94F00?style=flat-square" alt="opnsense-packages" /></a>
  <a href="https://github.com/hongkongkiwi-opnsense/opnsense-packages/releases/tag/pkg-catalog"><img src="https://img.shields.io/github/v/release/hongkongkiwi-opnsense/opnsense-packages?label=catalog&style=flat-square" alt="Rolling Catalog Release" /></a>
  <img src="https://img.shields.io/badge/OPNsense-25.1%2B-D94F00?style=flat-square" alt="OPNsense 25.1+" />
  <img src="https://img.shields.io/badge/FreeBSD-14%20amd64-AB2B28?style=flat-square" alt="FreeBSD 14 amd64" />
  <img src="https://img.shields.io/badge/license-BSD--2--Clause-blue?style=flat-square" alt="BSD-2-Clause" />
</p>

</div>

---

## Install All Plugins via `opnsense-packages`

[`opnsense-packages`](https://github.com/hongkongkiwi-opnsense/opnsense-packages) is our unified, RSA-4096 signed FreeBSD `pkg(8)` repository. Add it once to your OPNsense firewall and every released `os-*` plugin below appears natively under **Firmware → Plugins** for one-click install and updates.

Run as `root` on your OPNsense firewall:

```sh
fetch -o /tmp/bootstrap.sh https://github.com/hongkongkiwi-opnsense/opnsense-packages/releases/latest/download/bootstrap.sh && sh /tmp/bootstrap.sh
```

Then install from **System → Firmware → Plugins** in the web UI or via CLI:

```sh
pkg install os-rustdesk-server os-whatsapp-bridge
```

> Requires **OPNsense 25.1+** (`FreeBSD:14:amd64`). See [`opnsense-packages`](https://github.com/hongkongkiwi-opnsense/opnsense-packages) for manual two-file setup, key fingerprint verification (`9a32fb8d2ce81a10553ca29acf979f209464f98833090d81223ab4ea565ce727`), and catalog architecture.

---

## Public Repositories

### Released Plugins & Appliances

| Repository | Package | Description | Latest Release |
| --- | --- | --- | --- |
| [`opnsense-packages`](https://github.com/hongkongkiwi-opnsense/opnsense-packages) | — | Unified signed `pkg(8)` repository aggregating all released plugins into a single `pkg-catalog` | [`pkg-catalog`](https://github.com/hongkongkiwi-opnsense/opnsense-packages/releases/tag/pkg-catalog) |
| [`opnsense-os-rustdesk-server`](https://github.com/hongkongkiwi-opnsense/opnsense-os-rustdesk-server) | `os-rustdesk-server` | Self-hosted RustDesk ID/rendezvous (`hbbs`) and relay (`hbbr`) server managed in OPNsense | [`v1.1.1`](https://github.com/hongkongkiwi-opnsense/opnsense-os-rustdesk-server/releases/latest) *(in catalog)* |
| [`opnsense-os-whatsapp-bridge`](https://github.com/hongkongkiwi-opnsense/opnsense-os-whatsapp-bridge) | `os-whatsapp-bridge` | Always-on pure-Rust WhatsApp bridge with QR/pairing UI, REST + SSE API, and signed webhooks | [`v1.2.1`](https://github.com/hongkongkiwi-opnsense/opnsense-os-whatsapp-bridge/releases/latest) *(in catalog)* |
| [`opnsense-os-huawei-fibre-modem`](https://github.com/hongkongkiwi-opnsense/opnsense-os-huawei-fibre-modem) | `os-huawei-fibre-modem` | Huawei EchoLife & OptiXstar fibre ONT modem optical telemetry, Ethernet stats, controls, and dashboard widgets | [`v0.7.0`](https://github.com/hongkongkiwi-opnsense/opnsense-os-huawei-fibre-modem/releases/latest) *(in catalog)* |
| [`opnsense-os-authmonkey`](https://github.com/hongkongkiwi-opnsense/opnsense-os-authmonkey) | `os-authmonkey` | Self-hosted Rust identity provider, forward-auth SSO, OAuth 2.1 server for MCP, own user database with Google/GitHub/OIDC and magic-link login | [`v0.4.2`](https://github.com/hongkongkiwi-opnsense/opnsense-os-authmonkey/releases/latest) *(in catalog)* |
| [`opnsense-os-cliproxyapi`](https://github.com/hongkongkiwi-opnsense/opnsense-os-cliproxyapi) | `os-cliproxyapi` | AI API gateway bundling CLIProxyAPI and CLIProxyAPIPlus with GUI-generated v8 config, client API keys, OAuth login helpers, and syslog/dashboard integration | [`v1.0.0`](https://github.com/hongkongkiwi-opnsense/opnsense-os-cliproxyapi/releases/latest) *(in catalog)* |

### In Active Development

These repositories automatically join [`opnsense-packages`](https://github.com/hongkongkiwi-opnsense/opnsense-packages) once their first `v*` `.pkg` release is tagged:

#### Networking, Tunnels & Proxy

| Repository | Package | Description |
| --- | --- | --- |
| [`opnsense-os-stealth-tunnels`](https://github.com/hongkongkiwi-opnsense/opnsense-os-stealth-tunnels) | `os-stealth-tunnels` | Unified Rust daemon & OPNsense plugin for VLESS+Reality, Hysteria2, AmneziaWG, and residential exit-node failover |
| [`opnsense-os-proxycheap`](https://github.com/hongkongkiwi-opnsense/opnsense-os-proxycheap) | `os-proxycheap` | Proxy-Cheap account sync, upstream SOCKS5/HTTP proxies, and PF + Xray-core policy routing |
| [`opnsense-os-turn`](https://github.com/hongkongkiwi-opnsense/opnsense-os-turn) | `os-turn` | Authenticated STUN/TURN server for WebRTC signalling (`coturn` or bundled Rust `turn-rs` engine) |

#### Infrastructure, Auth & Management

| Repository | Package | Description |
| --- | --- | --- |
| [`opnsense-os-unifi-frontend`](https://github.com/hongkongkiwi-opnsense/opnsense-os-unifi-frontend) | `os-unifi-frontend` | Manage an existing UniFi Network Application from OPNsense with an embedded console, dashboard widget, and MCP server |
| [`opnsense-os-routerchat`](https://github.com/hongkongkiwi-opnsense/opnsense-os-routerchat) | `os-routerchat` | On-router Rust ChatOps assistant: chat UI, multi-provider LLM tools, rich diagram/widget artifacts, token savers, proxy support, and reviewed change plans with snapshots, rollback and audit |
| [`opnsense-os-anisette-v3-server`](https://github.com/hongkongkiwi-opnsense/opnsense-os-anisette-v3-server) | `os-anisette-v3-server` | Self-hosted Anisette v3 server for SideStore, LiveContainer and AltServer |

#### Communications & Bridges

| Repository | Package | Description |
| --- | --- | --- |
| [`opnsense-os-rustpbx`](https://github.com/hongkongkiwi-opnsense/opnsense-os-rustpbx) | `os-rustpbx` | Managed [RustPBX](https://github.com/restsend/rustpbx) SIP PBX and WebRTC registrar plugin for OPNsense |
| [`opnsense-os-wechat-bridge`](https://github.com/hongkongkiwi-opnsense/opnsense-os-wechat-bridge) | `os-wechat-bridge` | Always-on pure-Rust WeChat (iLink Bot API) bridge with QR login, REST + SSE API, and signed webhooks |

---

## Architecture Philosophy

- **Pure-Rust daemons where possible**: Minimal RSS footprint (~2–4 MB), zero C runtime dependencies where feasible for clean FreeBSD 14 `amd64` cross-compilation.
- **Native OPNsense integration**: Standard MVC controllers, `configd` service lifecycle, `syslog` logging, and dashboard widgets—never modifying core OPNsense files.
- **Single signed distribution channel**: Tagging `v*` in a plugin repo notifies [`opnsense-packages`](https://github.com/hongkongkiwi-opnsense/opnsense-packages) to rebuild and sign the rolling `pkg-catalog` release.
