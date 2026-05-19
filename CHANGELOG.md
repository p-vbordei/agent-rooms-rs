# Changelog

All notable changes to `agent-rooms` (Rust) are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project uses [Semantic Versioning](https://semver.org).

The **SPEC version** (parley wire protocol) and the **crate version** are tracked independently. This port targets parley SPEC v0.3.

## [Unreleased]

## [0.1.0] — 2026-05-19

### Added

- Initial Rust protocol-core port of [`p-vbordei/agent-rooms`](https://github.com/p-vbordei/agent-rooms) (parley) v0.3.
- `canonical::canonical_json` — hand-rolled encoder matching Python `json.dumps(sort_keys=True, separators=(",", ":"), ensure_ascii=False)` byte-for-byte (not RFC 8785 JCS).
- `canonical::sha256_hex` — SHA-256 of canonical bytes, lowercase hex.
- `keys::{generate_keypair, sign, verify, to_hex, pubkey_from_hex, sig_from_hex}` — Ed25519 over `ed25519-dalek 2.1`. Plus `pubkey_to_prefixed_str` / `pubkey_from_prefixed_str` for the legacy `ed25519:` form.
- `models::{Room, Participant, Message, Uuid}` — pure serde structs; internal `Uuid` newtype avoids a dep on the `uuid` crate.
- `protocol` — four signed-payload builders (`create_room_payload`, `accept_payload`, `close_payload`, `post_message_payload`), `is_timestamp_fresh` / `check_freshness`, `next_turn_owner`, `dedup_invites`, `DedupStore` + `DEFAULT_DEDUP`, `check_post_message`, `parse_header_pubkey`, `iso8601_python` formatter.
- `error::Error` — 10-variant enum mirroring `parley/errors.py`, one per HTTP status the Python hub raises.
- Optional `parley` CLI binary behind the `cli` feature: `keygen`, `canonical [--hash]`, `sign --sk`, `verify --pk --sig` (offline only).
- 25 conformance vectors copied verbatim from the Python reference (15 canonical_json + 4 signatures + 6 mutation), all green.
- Examples: `examples/quickstart.rs` (keygen → sign → verify → tamper → re-verify).
- Docs: `docs/architecture.md`, this changelog, `CONTRIBUTING.md`.

[Unreleased]: https://github.com/p-vbordei/agent-rooms-rs/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/p-vbordei/agent-rooms-rs/releases/tag/v0.1.0
