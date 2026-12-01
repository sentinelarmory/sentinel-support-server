<p align="center">
  <img src="media/banner.png" alt="Sentinel Support" width="100%">
</p>

<p align="center">
  <img alt="Server for Sentinel Support" src="https://img.shields.io/badge/server%20for-Sentinel%20Support-0B1A2E?style=for-the-badge">
  <img alt="WebSocket registration" src="https://img.shields.io/badge/registration-WebSocket%20over%20443-00d4ff?style=for-the-badge">
  <img alt="License: AGPL-3.0" src="https://img.shields.io/badge/License-AGPL--3.0-ff5588?style=for-the-badge">
</p>

# Sentinel Support server

The rendezvous server (`hbbs`) for [Sentinel Support](https://github.com/sentinelarmory/sentinel-support):
the [RustDesk server](https://github.com/rustdesk/rustdesk-server) 1.1.16 with **one file changed**, so
clients can register over WebSocket. That lets the whole system run through a single HTTPS tunnel, with
no open ports.

> **Not affiliated with RustDesk or Purslane Tech.** Independent fork under the same AGPL-3.0 licence.

## Why the change

The open-source `hbbs` accepts device registration only over UDP. Over TCP or WebSocket it answers
`NOT_SUPPORT` (registration over WebSocket is a RustDesk Server Pro feature). A client that can only reach
its server through an HTTPS tunnel therefore never comes online. `src/rendezvous_server.rs` now:

- accepts `RegisterPk` over TCP/WebSocket with the **same checks as UDP** (rate limits, uuid/key mismatch;
  one shared `check_register_pk`), so a known ID cannot be taken over;
- keeps that connection open, pings it with empty frames every 20 s (client keep-alive 60 s) and delivers
  `PunchHole`, `RequestRelay` and `FetchLocalAddr` for that peer over it;
- answers `OnlineRequest` over TCP/WebSocket;
- takes the client IP from `CF-Connecting-IP` first (set by Cloudflare, cannot be forged by the client)
  and keeps the proxy-side port, so every connection has its own address even when technician and
  customer share one public IP.

The relay (`hbbr`) is unchanged; use the upstream image.

## Run

```sh
cargo build --release --bin hbbs
docker build -f Dockerfile.sentinel -t sentinel-support-hbbs .
```

A complete setup (hbbs + hbbr bound to `127.0.0.1`, reached only through a Cloudflare Tunnel at
`wss://<host>/ws/id` and `/ws/relay`) is in the client repo:
[`server/docker-compose.yml`](https://github.com/sentinelarmory/sentinel-support/blob/main/server/docker-compose.yml).
Start `hbbs` with `-k _` so only clients that carry your server's public key are served.

## Licence and credit

Based on [rustdesk-server](https://github.com/rustdesk/rustdesk-server), © Purslane Tech Pte. Ltd.,
and everyone in its history. AGPL-3.0, see [LICENSE](LICENSE). Changes for Sentinel Support are
© 2026 Sentinel, under the same licence.
