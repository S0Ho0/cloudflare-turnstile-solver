# Cloudflare Turnstile & IUAM (`cf_clearance`) Solver — Pure Rust

[![Rust](https://img.shields.io/badge/Rust-1.80%2B-orange?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-blue.svg)](#architecture)
[![Docker Ready](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](#1-docker-recommended)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-@CrackXfU-26A5E4?logo=telegram&logoColor=white)](https://t.me/CrackXfU)

A high-throughput, low-latency **Cloudflare Turnstile** and **IUAM (Under Attack Mode / `cf_clearance`)** solver built from scratch in **pure Rust with zero external crate dependencies**. Directly drives Headless Chrome over raw **Chrome DevTools Protocol (CDP)** WebSocket frames, exposing a lightweight local **REST API** with built-in **SOCKS4/SOCKS5/HTTP proxy** support and Docker packaging.

---

## Table of Contents

- [Highlights](#highlights)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
  - [1. Docker (Recommended)](#1-docker-recommended)
  - [2. Docker Compose](#2-docker-compose)
  - [3. Native Compilation (Linux / WSL2)](#3-native-compilation-linux--wsl2)
- [API Reference](#api-reference)
  - [POST /turnstile](#1-solve-turnstile-token)
  - [POST /iuam](#2-solve-cloudflare-iuam-cf_clearance)
  - [POST /cloudflare](#3-unified-endpoint)
  - [GET /health](#4-health--capacity-monitor)
- [Client Examples (cURL, Python, Node.js)](#client-examples)
- [Configuration & Environment Variables](#configuration--environment-variables)
- [High-Concurrency Scaling](#high-concurrency-scaling)
- [Project Structure](#project-structure)
- [Developer & Contact](#developer--contact)
- [License](#license)

---

## Highlights

- **Pure Zero-Dependency Rust**: The entire networking stack — HTTP/1.1 API server, RFC 6455 WebSocket client, JSON parser/serializer, and SOCKS4/SOCKS5/HTTP proxy bridge — is implemented using only the Rust standard library (`std`). Compiles down to an ultra-compact **~800 KB** static release binary.
- **Fast Cloudflare Turnstile Solving (~1.5s – 2.8s)**: Avoids loading heavy target pages by intercepting document requests and injecting an optimized challenge stub with configurable widget parallelism and racing.
- **Full Cloudflare IUAM & Managed Challenge Support**: Solves Cloudflare Under Attack Mode interstitials, extracts `cf_clearance` and session cookies, captures the browser's egress IP, and returns the exact `User-Agent` for downstream HTTP replay.
- **Multi-Tenant Browser Context Isolation**: Warm persistent Chrome processes execute each solve inside an isolated browser context (`Target.createBrowserContext`) with dedicated cookie jars and memory spaces — zero cross-session contamination.
- **Built-in SOCKS4 / SOCKS5 / HTTP Proxy Bridge**: Transparently handles authenticated SOCKS4, SOCKS5 (RFC 1928/1929), and HTTP `CONNECT` proxies with automatic credential forwarding.
- **Stealth & Fingerprint Patching**: Patches CDP automation signals, WebRTC IP leaks, audio/video codecs, WebGL renderers, screen geometries, device profiles (`src/devices.json`), and Client Hints (`navigator.userAgentData`).

---

## Architecture

```mermaid
flowchart LR
    Client["Client (cURL / Python / Node / Go)"] -->|HTTP/1.1 JSON| Server["Rust HTTP Server (src/server.rs)"]
    Server --> Pool["Worker Pool (src/solver.rs)"]
    Pool --> CDP["Raw CDP over RFC 6455 WS (src/ws.rs)"]
    CDP --> Chrome["Warm Headless Chrome (src/browser.rs)"]
    Chrome --> Context["Isolated BrowserContext + Stealth (src/fingerprint.rs)"]
    Context --> Proxy["Local Proxy Bridge (src/proxy.rs)"]
    Proxy --> Target["Cloudflare Turnstile / IUAM"]
```

---

## Quick Start

### 1. Docker (Recommended)

The multi-stage `Dockerfile` compiles the optimized Rust binary on Debian Bookworm and automatically provisions the latest stable **Chrome for Testing** binary.

```bash
# Clone the repository
git clone https://github.com/S0Ho0/cloudflare-turnstile-solver.git
cd cloudflare-turnstile-solver

# Build the container
docker build -t turnstile-solver .

# Run with port mapping
docker run -d -p 8080:8080 --name solver turnstile-solver
```

### 2. Docker Compose

```bash
docker compose up -d
```

### 3. Native Compilation (Linux / WSL2)

**Prerequisites:** Rust `1.80+` and Google Chrome / Chromium installed.

```bash
# Compile optimized release binary (LTO + strip)
cargo build --release

# Run specifying your Chrome binary path
CHROME_BIN=/usr/bin/google-chrome ./target/release/turnstile-solver
```

The API server starts listening on `http://127.0.0.1:8080`.

---

## API Reference

### 1. Solve Turnstile Token

**Endpoint:** `POST /turnstile`

Solves Cloudflare Turnstile widgets (invisible, managed, non-interactive) and returns a valid `cf-turnstile-response` token.

#### Request Body

```json
{
  "url": "https://example.com/login",
  "sitekey": "0x4AAAAAAAGzw6rXeQWJ_y2P",
  "action": "login",
  "cdata": "optional_payload",
  "proxy": "socks5://user:pass@192.168.1.100:1080"
}
```

| Parameter | Type | Required | Description |
|---|---|---|---|
| `url` | `string` | **Yes** | Target domain or origin where the Turnstile widget is hosted. |
| `sitekey` | `string \| array` | **Yes** | Turnstile sitekey. Pass an array to solve multiple widgets simultaneously. |
| `action` | `string` | No | Turnstile widget `action` metadata parameter. |
| `cdata` | `string` | No | Turnstile `cData` custom payload string. |
| `proxy` | `string \| object` | No | Proxy URI (`http://`, `https://`, `socks5://`, `socks4://`) or structured object. |

#### Response

```json
{
  "token": "1.kMLfH4VM8kCMPXvMy-QcrmUMz4HA4cM44y6qmbYfCgDF16nE1Dh2ExaYPB...",
  "elapsed": "2.41s",
  "elapsed_ms": 2410,
  "status": "completed"
}
```

---

### 2. Solve Cloudflare IUAM (`cf_clearance`)

**Endpoint:** `POST /iuam`

Navigates to the Cloudflare-protected page, completes the interstitial/managed challenge, and returns clearance cookies along with the matching `User-Agent` and egress IP.

#### Request Body

```json
{
  "url": "https://protected-site.com/",
  "proxy": "http://user:pass@192.168.1.100:8080"
}
```

#### Response

```json
{
  "headers": {
    "Cookie": "cf_clearance=155jEz2BCC8oFRCOu0x8...;",
    "User-Agent": "Mozilla/5.0 (Linux; Android 14; Pixel 9 Pro) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/148.0.6512.43 Mobile Safari/537.36"
  },
  "ip": "185.220.101.5",
  "elapsed": "3.12s",
  "elapsed_ms": 3120,
  "status": "completed"
}
```

> **Note**: Cloudflare `cf_clearance` cookies are bound to the resolving IP and `User-Agent`. Always replay requests using the exact same proxy and `User-Agent` returned by the solver.

---

### 3. Unified Endpoint

**Endpoint:** `POST /cloudflare`

Accepts requests with an explicit `mode` field (`turnstile` or `iuam`):

```json
{
  "mode": "turnstile",
  "url": "https://example.com/",
  "sitekey": "0x4AAAAAA..."
}
```

---

### 4. Health & Capacity Monitor

**Endpoint:** `GET /health`

Returns real-time worker pool capacity and active slot occupancy:

```json
{
  "status": "ok",
  "dyno": "local",
  "capacity": 20,
  "available": 18,
  "active": 2
}
```

---

## Client Examples

### cURL

```bash
curl -X POST http://127.0.0.1:8080/turnstile \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/login",
    "sitekey": "0x4AAAAAAAGzw6rXeQWJ_y2P"
  }'
```

### Python

```python
import requests

resp = requests.post(
    "http://127.0.0.1:8080/turnstile",
    json={
        "url": "https://example.com/login",
        "sitekey": "0x4AAAAAAAGzw6rXeQWJ_y2P",
        "proxy": "socks5://user:pass@192.168.1.100:1080",
    },
    timeout=35,
)
data = resp.json()
print("Token:", data["token"], "Elapsed:", data["elapsed"])
```

### Node.js

```javascript
const res = await fetch("http://127.0.0.1:8080/turnstile", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    url: "https://example.com/login",
    sitekey: "0x4AAAAAAAGzw6rXeQWJ_y2P",
  }),
});
const data = await res.json();
console.log(data.token, data.elapsed);
```

---

## Configuration & Environment Variables

All runtime settings can be configured via environment variables:

| Variable | Default | Description |
|---|---|---|
| `PORT` | `8080` | HTTP listening port for the REST API server. |
| `BROWSERS` | `2` | Number of persistent Chrome parent processes (`1` to `16`). |
| `TABS` | `10` | Maximum parallel contexts per browser process (`1` to `50`). |
| `timeOut` | `29000` | Global timeout for a single challenge solve in milliseconds. |
| `HEADLESS` | `true` | Runs Chrome in headless mode (`0`, `false`, `no`, `off` to disable). |
| `PREWARM_BROWSER` | `true` | Pre-launches and warms up Chrome workers on startup. |
| `TURNSTILE_PARALLELISM` | `1` | Number of parallel challenge widgets rendered in the stub (`1` to `8`). |
| `TURNSTILE_AUTO_CLICK` | `true` | Enables automatic DOM target detection and human-like clicking. |
| `DEBUG` | *unset* | Enables verbose terminal logging and stage latency profiling. |

---

## High-Concurrency Scaling

A single solver instance provides `BROWSERS × TABS = 20` concurrent solve slots by default. To scale horizontally across multi-core hosts, run multiple container replicas behind a reverse proxy or load balancer:

```bash
docker compose up -d --scale solver=4
```

---

## Project Structure

```text
cloudflare-turnstile-solver/
├── Cargo.toml           # Zero-dependency Rust package manifest
├── Dockerfile           # Multi-stage Rust + Chrome for Testing image
├── docker-compose.yml   # Horizontal scaling setup
└── src/
    ├── main.rs          # Entry point, config & worker bootstrap
    ├── server.rs        # Custom zero-dependency HTTP/1.1 API server
    ├── solver.rs        # Turnstile & IUAM challenge orchestration
    ├── browser.rs       # Chrome process lifecycle & CDP session control
    ├── ws.rs            # Raw RFC 6455 WebSocket client for CDP
    ├── proxy.rs         # Local SOCKS4/SOCKS5/HTTP proxy bridge
    ├── fingerprint.rs   # Anti-detection & browser fingerprint overrides
    ├── device.js        # Runtime JS stealth & navigator patches
    ├── devices.json     # Realistic device/UA/viewport profile pool
    └── tui.rs           # Terminal status & diagnostics UI
```

---

## Developer & Contact

- **Organization / Dev**: TEAMMS
- **Telegram**: [@CrackXfU](https://t.me/CrackXfU)

---

## License

This project is licensed under the [MIT License](LICENSE).
