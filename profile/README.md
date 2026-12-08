# Vexify

**JSQL-NEO** — a Rust-powered embedded database that speaks SQL *and* NoSQL wire protocols.

[![npm](https://img.shields.io/npm/v/jsql-neo?color=red)](https://www.npmjs.com/package/jsql-neo)
[![CI](https://github.com/vexify-org/JSQL-neo/actions/workflows/ci.yml/badge.svg)](https://github.com/vexify-org/JSQL-neo/actions)
[![license](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/vexify-org/JSQL-neo/blob/main/LICENSE)

## What is JSQL-NEO?

One embedded engine, three runtimes (Pure JS / WASM / Native), and four wire protocols:

| Capability | Details |
|---|---|
| SQL engine | MySQL-compatible semantics: JOIN / GROUP BY / window functions / CTE / views / triggers |
| Wire protocols | MySQL, PostgreSQL, MongoDB, Redis — connect with existing drivers |
| Storage modes | `:memory:`, single-file `.jsql`, directory mode, hybrid |
| Durability | WAL with checkpoint + crash recovery, backup/restore with checksums |
| Performance | Columnar fast path, B-tree indexes, index-ordered `ORDER BY`, keyset pagination |
| Extensibility | Plugin hooks, custom aggregates, UDFs, XQL |

## Quick start

```bash
npm install jsql-neo
```

```js
const { Database } = require('jsql-neo');

const db = new Database(':memory:');
await db.query('CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, age INTEGER)');
await db.query("INSERT INTO users VALUES (1, 'alice', 30)");

const rows = await db.query('SELECT name, age FROM users WHERE age >= 18 ORDER BY age DESC');
console.log(rows.rows);

// Or speak MySQL / PostgreSQL / MongoDB / Redis over the wire:
// npx jsql serve --port 3306
```

## Links

- 📖 Documentation: [jsql.vexify.top](https://jsql.vexify.top)
- 📦 npm: [jsql-neo](https://www.npmjs.com/package/jsql-neo)
- 🐛 Issues: [vexify-org/JSQL-neo/issues](https://github.com/vexify-org/JSQL-neo/issues)
- 📄 Changelog: [CHANGELOG.md](https://github.com/vexify-org/JSQL-neo/blob/main/CHANGELOG.md)
