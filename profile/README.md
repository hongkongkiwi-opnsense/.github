<div align="center">

# `hongkongkiwi-selfhosted`

**Self-hosted OPNsense plugins, TrueNAS apps, pure-Rust daemons and shared homelab tooling.**

<p>
  <a href="https://github.com/hongkongkiwi-selfhosted/opnsense-packages"><img src="https://img.shields.io/badge/pkg%20repo-opnsense--packages-D94F00?style=flat-square" alt="opnsense-packages" /></a>
  <a href="https://github.com/hongkongkiwi-selfhosted/opnsense-packages/releases/tag/pkg-catalog"><img src="https://img.shields.io/github/v/release/hongkongkiwi-selfhosted/opnsense-packages?label=catalog&style=flat-square" alt="Rolling Catalog Release" /></a>
  <a href="https://github.com/hongkongkiwi-selfhosted/truenas-packages"><img src="https://img.shields.io/badge/apps-truenas--packages-0A7EA4?style=flat-square" alt="truenas-packages" /></a>
  <img src="https://img.shields.io/badge/OPNsense-25.1%2B-D94F00?style=flat-square" alt="OPNsense 25.1+" />
  <img src="https://img.shields.io/badge/TrueNAS-SCALE-0A7EA4?style=flat-square" alt="TrueNAS SCALE" />
  <img src="https://img.shields.io/badge/license-BSD--2--Clause-blue?style=flat-square" alt="BSD-2-Clause" />
</p>

</div>

---

## OPNsense Plugins

[`opnsense-packages`](https://github.com/hongkongkiwi-selfhosted/opnsense-packages) is our unified, RSA-4096 signed FreeBSD `pkg(8)` repository. Add it once to your OPNsense firewall and every released `os-*` plugin below appears natively under **Firmware → Plugins** for one-click install and updates.

Run as `root` on your OPNsense firewall:

```sh
fetch -o /tmp/bootstrap.sh https://github.com/hongkongkiwi-selfhosted/opnsense-packages/releases/latest/download/bootstrap.sh && sh /tmp/bootstrap.sh
```

Then install from **System → Firmware → Plugins** in the web UI or via CLI:

```sh
pkg install os-rustdesk-server os-whatsapp-bridge
```

> Requires **OPNsense 25.1+** (`FreeBSD:14:amd64`). See [`opnsense-packages`](https://github.com/hongkongkiwi-selfhosted/opnsense-packages) for manual two-file setup, key fingerprint verification (`9a32fb8d2ce81a10553ca29acf979f209464f98833090d81223ab4ea565ce727`), and catalog architecture.

### Released Plugins & Appliances

| Repository | Package | Description | Latest Release |
| --- | --- | --- | --- |
| [`opnsense-packages`](https://github.com/hongkongkiwi-selfhosted/opnsense-packages) | — | Unified signed `pkg(8)` repository aggregating all released plugins into a single `pkg-catalog` | [`pkg-catalog`](https://github.com/hongkongkiwi-selfhosted/opnsense-packages/releases/tag/pkg-catalog) |
| [`opnsense-os-rustdesk-server`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-rustdesk-server) | `os-rustdesk-server` | Self-hosted RustDesk ID/rendezvous (`hbbs`) and relay (`hbbr`) server managed in OPNsense | [`v1.1.1`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-rustdesk-server/releases/latest) *(in catalog)* |
| [`opnsense-os-whatsapp-bridge`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-whatsapp-bridge) | `os-whatsapp-bridge` | Always-on pure-Rust WhatsApp bridge with QR/pairing UI, REST + SSE API, and signed webhooks | [`v1.2.1`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-whatsapp-bridge/releases/latest) *(in catalog)* |
| [`opnsense-os-huawei-fibre-modem`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-huawei-fibre-modem) | `os-huawei-fibre-modem` | Huawei EchoLife & OptiXstar fibre ONT modem optical telemetry, Ethernet stats, controls, and dashboard widgets | [`v0.7.0`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-huawei-fibre-modem/releases/latest) *(in catalog)* |
| [`opnsense-os-authmonkey`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-authmonkey) | `os-authmonkey` | Self-hosted Rust identity provider, forward-auth SSO, OAuth 2.1 server for MCP, own user database with Google/GitHub/OIDC and magic-link login | [`v0.4.2`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-authmonkey/releases/latest) *(in catalog)* |
| [`opnsense-os-cliproxyapi`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-cliproxyapi) | `os-cliproxyapi` | AI API gateway bundling CLIProxyAPI and CLIProxyAPIPlus with GUI-generated v8 config, client API keys, OAuth login helpers, and syslog/dashboard integration | [`v1.0.0`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-cliproxyapi/releases/latest) *(in catalog)* |
| [`opnsense-os-codex-as-api`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-codex-as-api) | `os-codex-as-api` | ChatGPT/Codex OAuth as an OpenAI and Anthropic compatible API server (Rust) | [`v0.1.0`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-codex-as-api/releases/latest) *(in catalog)* |
| [`opnsense-os-gemini-web2api`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-gemini-web2api) | `os-gemini-web2api` | Gemini web to OpenAI-compatible, native Gemini and MCP API server | [`v0.1.0`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-gemini-web2api/releases/latest) *(in catalog)* |

### In Active Development

These repositories automatically join [`opnsense-packages`](https://github.com/hongkongkiwi-selfhosted/opnsense-packages) once their first `v*` `.pkg` release is tagged:

#### Networking, Tunnels & Proxy

| Repository | Package | Description |
| --- | --- | --- |
| [`opnsense-os-stealth-tunnels`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-stealth-tunnels) | `os-stealth-tunnels` | Unified Rust daemon & OPNsense plugin for VLESS+Reality, Hysteria2, AmneziaWG, and residential exit-node failover |
| [`opnsense-os-proxycheap`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-proxycheap) | `os-proxycheap` | Proxy-Cheap account sync, upstream SOCKS5/HTTP proxies, and PF + Xray-core policy routing |
| [`opnsense-os-turn`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-turn) | `os-turn` | Authenticated STUN/TURN server for WebRTC signalling (`coturn` or bundled Rust `turn-rs` engine) |

#### Infrastructure, Auth & Management

| Repository | Package | Description |
| --- | --- | --- |
| [`opnsense-os-unifi-frontend`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-unifi-frontend) | `os-unifi-frontend` | Manage an existing UniFi Network Application from OPNsense with an embedded console, dashboard widget, and MCP server |
| [`opnsense-os-routerchat`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-routerchat) | `os-routerchat` | On-router Rust ChatOps assistant: chat UI, multi-provider LLM tools, rich diagram/widget artifacts, token savers, proxy support, and reviewed change plans with snapshots, rollback and audit |
| [`opnsense-os-anisette-v3-server`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-anisette-v3-server) | `os-anisette-v3-server` | Self-hosted Anisette v3 server for SideStore, LiveContainer and AltServer |

#### Communications & Bridges

| Repository | Package | Description |
| --- | --- | --- |
| [`opnsense-os-rustpbx`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-rustpbx) | `os-rustpbx` | Managed [RustPBX](https://github.com/restsend/rustpbx) SIP PBX and WebRTC registrar plugin for OPNsense |
| [`opnsense-os-wechat-bridge`](https://github.com/hongkongkiwi-selfhosted/opnsense-os-wechat-bridge) | `os-wechat-bridge` | Always-on pure-Rust WeChat (iLink Bot API) bridge with QR login, REST + SSE API, and signed webhooks |

---

## TrueNAS Apps

[`truenas-packages`](https://github.com/hongkongkiwi-selfhosted/truenas-packages) is the TrueNAS SCALE catalog: one Docker Compose file and README per app, with images built from our repositories or the upstream project's official image.

| App | Image | Description |
| --- | --- | --- |
| [`authmonkey`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/authmonkey) | `ghcr.io/hongkongkiwi-selfhosted/opnsense-os-authmonkey` | Self-hosted identity provider, forward-auth SSO and OAuth 2.1/OIDC server |
| [`whatsapp-bridge`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/whatsapp-bridge) | `ghcr.io/hongkongkiwi-selfhosted/opnsense-os-whatsapp-bridge` | Always-on WhatsApp bridge with REST + SSE API, webhooks and MCP |
| [`wechat-bridge`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/wechat-bridge) | `ghcr.io/hongkongkiwi-selfhosted/opnsense-os-wechat-bridge` | Always-on WeChat iLink bridge with QR login, REST + SSE API and MCP |
| [`cliproxyapi`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/cliproxyapi) | `eceasy/cli-proxy-api` | AI API gateway in front of CLI/OAuth providers |
| [`rustdesk-server`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/rustdesk-server) | `rustdesk/rustdesk-server` | RustDesk ID/rendezvous and relay server |
| [`rustpbx`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/rustpbx) | `ghcr.io/restsend/rustpbx` | SIP PBX, registrar and WebRTC gateway |
| [`turn`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/turn) | `coturn/coturn` | Authenticated STUN/TURN relay for WebRTC |
| [`anisette-v3-server`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/anisette-v3-server) | `dadoum/anisette-v3-server` | Anisette v3 server for SideStore, LiveContainer and AltServer |
| [`codex-as-api`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/codex-as-api) | `ghcr.io/hongkongkiwi-ai-lab/codex-as-api` | ChatGPT/Codex OAuth as OpenAI/Anthropic-compatible API server |
| [`gemini-web2api`](https://github.com/hongkongkiwi-selfhosted/truenas-packages/tree/main/apps/gemini-web2api) | `ghcr.io/hongkongkiwi-ai-lab/gemini-web2api-go` | Gemini web to OpenAI-compatible, native Gemini and MCP API server |

Install by pasting the app's `compose.yaml` into TrueNAS SCALE **Apps → Custom App**; see the catalog README for paths and per-app notes.

---

## Shared Tooling

| Repository | Description |
| --- | --- |
| [`opnsense-packages`](https://github.com/hongkongkiwi-selfhosted/opnsense-packages) | Signed FreeBSD pkg repository and manifest for OPNsense plugins |
| [`truenas-packages`](https://github.com/hongkongkiwi-selfhosted/truenas-packages) | TrueNAS SCALE app catalog (Compose definitions + images) |
| [`ci-workflows`](https://github.com/hongkongkiwi-selfhosted/ci-workflows) | Reusable GitHub Actions workflows and multi-repo sync helpers |
| [`opnsense-plugin-template`](https://github.com/hongkongkiwi-selfhosted/opnsense-plugin-template) | Scaffold for new OPNsense plugin repositories |

---

## Architecture Philosophy

- **Pure-Rust daemons where possible**: Minimal RSS footprint (~2–4 MB), zero C runtime dependencies where feasible for clean FreeBSD 14 `amd64` cross-compilation and multi-arch Linux container images.
- **Native integration**: Standard OPNsense MVC/configd/syslog/widget integration on the router; Docker Compose apps for TrueNAS SCALE.
- **Single source per daemon**: Each daemon lives in its `opnsense-os-*` repository and builds both the FreeBSD `.pkg` and the Linux container image, consumed by both catalogs.
- **Single signed distribution channel**: Tagging `v*` notifies the relevant catalog to rebuild/republish.
