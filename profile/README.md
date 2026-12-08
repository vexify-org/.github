<div align="center">

# Vexify

**Small, sharp, zero-dependency tools — mostly Rust & JavaScript.**

[![npm](https://img.shields.io/npm/v/jsql-neo?color=red&label=jsql-neo)](https://www.npmjs.com/package/jsql-neo)
[![CI](https://github.com/vexify-org/JSQL-neo/actions/workflows/ci.yml/badge.svg)](https://github.com/vexify-org/JSQL-neo/actions)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/vexify-org/JSQL-neo/blob/main/LICENSE)

</div>

## ⭐ Flagship — JSQL-NEO

**One embedded engine that speaks MySQL, PostgreSQL, MongoDB, Redis and SQL** — pure JS, WASM or native, zero dependencies.

| | |
|---|---|
| **SQL** | MySQL-compatible: JOIN / GROUP BY / window functions / CTE / views / triggers |
| **Protocols** | MySQL · PostgreSQL · MongoDB · Redis — use your existing drivers |
| **Runtimes** | Pure JS · WASM (browser) · Rust native (N-API) |
| **Storage** | `:memory:` · single-file `.jsql` · directory · hybrid |
| **Durability** | WAL + checkpoint + crash recovery · backup/restore with checksums |
| **Performance** | Columnar fast path · B-tree indexes · index-ordered `ORDER BY` · keyset pagination |
| **Extensibility** | Plugin hooks · custom aggregates · UDFs · XQL |

```bash
npm install jsql-neo
```

```js
const { Database } = require('jsql-neo');
const db = new Database('./data/app.jsql');
await db.query('CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, age INT)');
const rows = await db.query('SELECT name FROM users WHERE age >= 18 ORDER BY age DESC');
// npx jsql serve --port 3306   →  now speak MySQL to it
```

### The JSQL ecosystem

- **[XQL](https://github.com/vexify-org/XQL)** — eXtend Query Language: SQL over document collections at NoSQL speed (`@vexify/xql`).
- **[jsql-python](https://github.com/vexify-org/jsql-python)** — Python client & CLI over a stdio bridge to the Node.js engine.
- **[jsql-plugins](https://github.com/vexify-org/jsql-plugins)** — official plugin registry (`jsql plugin install <name>`).
- **[mesh-neo](https://github.com/vexify-org/mesh-neo)** — grid data framework on jsql-neo: CDC mirroring, snapshots, multi-node replicas.
- **[job-neo](https://github.com/vexify-org/job-neo)** — persistent job queue on vkv-neo: delayed/cron jobs, retries, DAG, no Redis.

## 🗄 Storage & data

- **[vkv-neo](https://github.com/vexify-org/vkv-neo)** — ultra-fast embedded KV store, three engines (JS / WASM / Rust), 1.54M bulk writes/s.
- **[vs3-neo](https://github.com/vexify-org/vs3-neo)** — S3-compatible object storage server: versioning, multipart uploads, SigV4, UDFs.
- **[vfs-neo](https://github.com/vexify-org/vfs-neo)** — virtual file system with pluggable storage backends.
- **[ironq](https://github.com/vexify-org/ironq)** — Redis-backed distributed task queue with priorities and dead-letter handling.

## 🌐 Networking & P2P

- **[wrtc-neo](https://github.com/vexify-org/wrtc-neo)** — pure-JS WebRTC for Node.js: ICE/STUN/TURN, DTLS, virtual LAN, DHT, no native build.
- **[minep2p](https://github.com/vexify-org/minep2p)** — P2P library: UDP hole punching, virtual LAN for game multiplayer, resumable transfer.
- **[WeSocket](https://github.com/vexify-org/WeSocket)** — socket.io-compatible realtime engine in pure Rust, zero dependencies.
- **[SpeeDNS](https://github.com/vexify-org/SpeeDNS)** — AI-native private DNS server: one static Rust binary, native MCP.
- **[sysgate](https://github.com/vexify-org/sysgate)** — warm-pool HTTP gateway for gVisor sandboxes.
- **[local-stun](https://github.com/vexify-org/local-stun)** — local IP/port scanner for finding free endpoints.
- **[ghproxy](https://github.com/vexify-org/ghproxy)** — token-guarded GitHub proxy.

## 🖥 Systems & infrastructure

- **[vPanel](https://github.com/vexify-org/vPanel)** — single-binary Rust server console: ~0.4MB RSS, YAML-driven, zero dependencies.
- **[IotaPanel](https://github.com/vexify-org/IotaPanel)** — microkernel Linux panel: auth/proxy/scheduler core, plugins as isolated processes.
- **[vp-store](https://github.com/vexify-org/vp-store)** — vPanel app & plugin store manifests.
- **[memex](https://github.com/vexify-org/memex)** — zero-copy memory exchange between JavaScript and Rust (in-process or mmap).
- **[shared-nothing](https://github.com/vexify-org/shared-nothing)** — lock-free shared-memory object graphs for Node worker threads (Rust N-API).
- **[shrk-neo](https://github.com/vexify-org/shrk-neo)** — move JS objects between workers via SharedArrayBuffer, no JSON, no IPC.
- **[csc](https://github.com/vexify-org/csc)** — chaotic-state streaming transport: non-blocking, loss-tolerant, forward-secret.
- **[OpenSauce](https://github.com/vexify-org/OpenSauce)** — a modern terminal coding agent, written in Rust.
- **[phjs-neo](https://github.com/vexify-org/phjs-neo)** — PHP-hosted JS sandbox VM running full Node.js inside a chroot.
- **[gwa](https://github.com/vexify-org/gwa)** — real Git on Android: NDK-compiled git binary inside an APK.

## 🧰 Developer tooling

- **[request-neo](https://github.com/vexify-org/request-neo)** — Flask/FastAPI-flavored full-stack HTTP framework for Node.js.
- **[vbot-api](https://github.com/vexify-org/vbot-api)** — Express/Koa-style HTTP API framework.
- **[vbot-cli](https://github.com/vexify-org/vbot-cli)** — batteries-included CLI framework: parser, colors, spinners, tables.
- **[yaggs](https://github.com/vexify-org/yaggs)** — modern yargs alternative for CLI argument parsing.
- **[ffiko](https://github.com/vexify-org/ffiko)** — minimal koffi-inspired FFI for Node.js (`.so` / `.dylib` / `.dll`).
- **[ValueScript](https://github.com/vexify-org/ValueScript)** — compiler for an immutable JS superset → plain, self-contained JavaScript.
- **[search-neo](https://github.com/vexify-org/search-neo)** — AI-oriented meta search: Bing + Baidu cross-validation → LLM-ready JSON.
- **[EmberBot](https://github.com/vexify-org/EmberBot)** — OpenAI-compatible gateway hosting AstrBot plugins as LLM providers.

## 🎮 Apps & demos

- **[minesweeper](https://github.com/vexify-org/minesweeper)** — a clean vanilla-JS web Minesweeper.
- **[simple-calculator](https://github.com/vexify-org/simple-calculator)** — a minimal HTML calculator.
- **[flychat](https://github.com/vexify-org/flychat)** — a small PHP chat app.
- **[doc](https://github.com/vexify-org/doc)** — documentation site sources.

<details>
<summary>More repositories</summary>

[`cdn`](https://github.com/vexify-org/cdn) · [`mp-store`](https://github.com/vexify-org/mp-store) · [`mp--store`](https://github.com/vexify-org/mp--store) · [`tsdk-cli`](https://github.com/vexify-org/tsdk-cli) · [`stc`](https://github.com/vexify-org/stc)

</details>

---

<div align="center">

📖 [jsql.vexify.top](https://jsql.vexify.top) · 📦 [npm: jsql-neo](https://www.npmjs.com/package/jsql-neo) · 🐛 [Issues](https://github.com/vexify-org/JSQL-neo/issues)

</div>
