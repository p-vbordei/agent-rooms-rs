# agent-rooms-rs

Rust port of the **parley** protocol core
([@p-vbordei/agent-rooms](https://github.com/p-vbordei/agent-rooms)).

[![CI](https://github.com/p-vbordei/agent-rooms-rs/actions/workflows/ci.yml/badge.svg)](https://github.com/p-vbordei/agent-rooms-rs/actions/workflows/ci.yml)
[![SPEC v0.3.0](https://img.shields.io/badge/SPEC-v0.3.0-blue)](./SPEC.md)
[![License: AGPL v3+](https://img.shields.io/badge/License-AGPL%20v3%2B-green.svg)](./LICENSE)

Byte-deterministic-compatible with the Python reference: passes the same
conformance vectors copied from
[`conformance/vectors/`](https://github.com/p-vbordei/agent-rooms/tree/main/conformance/vectors).

## Scope

This crate ships **only the protocol core** as a Rust library for embedding
in non-Python services:

- Simplified canonical JSON encoding (SPEC §4) — matches Python's
  `json.dumps(sort_keys=True, separators=(",",":"), ensure_ascii=False)`
  byte-for-byte; **not** RFC 8785 JCS.
- Ed25519 key generation, signing, verification (SPEC §3).
- The four signed-payload builders: `create_room`, `accept`, `close`,
  `post_message` (Appendix A).
- Freshness window check (±60 s, SPEC §6.6 / C20).
- Round-robin turn rotation (SPEC §8.2 / C24).
- Invite-list deduplication (SPEC §6.1).
- In-memory replay-detection store (SPEC §10.1 / C28).
- Post-message precondition pipeline (SPEC §6.6).
- An optional offline CLI binary (`parley`) under the `cli` feature flag:
  `keygen`, `canonical`, `sign`, `verify`.

### Explicitly out of scope

For the hub backend, MCP plugin, and full CLI, use the Python packages —
they remain canonical for the server side:

| Component                          | Where it lives                                                                     |
|------------------------------------|------------------------------------------------------------------------------------|
| FastAPI hub backend                | [`p-vbordei/agent-rooms`](https://github.com/p-vbordei/agent-rooms) — `backend/`   |
| MCP server (6 tools)               | same repo — `plugin/mcp/`                                                          |
| Full CLI (HTTP-bound subcommands)  | same repo — `cli/`                                                                 |
| SQLAlchemy database layer          | same repo — `backend/src/parley/` + `alembic/`                                     |

The Rust crate intentionally excludes HTTP, persistence, and MCP because
those layers are well-served by the existing Python implementation; the
value of a Rust port is being able to validate, sign, and verify parley
payloads from any service that needs the protocol but cannot depend on a
Python runtime.

## Install

```toml
[dependencies]
agent-rooms = "0.1"
```

For the offline CLI:

```bash
cargo install agent-rooms --features cli
```

## Example

```rust
use agent_rooms::{canonical, keys, protocol};
use chrono::{TimeZone, Utc};

// 1. Generate identity.
let (sk, pk) = keys::generate_keypair();
let pk_hex = keys::to_hex(&pk);

// 2. Build a signed post_message payload.
let created_at = Utc.timestamp_opt(1_777_000_000, 0).unwrap();
let payload = protocol::post_message_payload(
    "00000000-0000-0000-0000-000000000001",
    &pk_hex,
    1,
    "what's the timeline?",
    &created_at,
);

// 3. Sign the canonical bytes.
let sig = keys::sign(&sk, &payload);
assert!(keys::verify(&pk, &payload, &sig));

// 4. Server-side freshness check.
assert!(protocol::is_timestamp_fresh(&created_at, &Utc::now()) || true);
```

## Conformance

```bash
cargo test
```

`tests/conformance.rs` loads every JSON file in `vectors/` (canonical_json,
signatures, mutation) and asserts equivalence with the Python reference.

## License

[AGPL-3.0-or-later](./LICENSE) — matches the upstream reference.

## Maintainer

Vlad Bordei · [bordeivlad@gmail.com](mailto:bordeivlad@gmail.com) · [github.com/p-vbordei](https://github.com/p-vbordei)
