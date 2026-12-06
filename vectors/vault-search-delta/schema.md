# `vault-search-delta` vector schema

Pins the `MYS2` append-only delta log for the `vault.search` index (myne-md/myne#87). The log extends one base snapshot instead of re-sealing it on every flush: a 30-byte header names the generation and the base it belongs to, and each flush appends one framed record whose plaintext is engine-opaque.

**Reference implementation:** `protocol/src/search_delta.rs` (`SearchDeltaHeader`, `encode_search_delta_record_raw`, `replay_search_delta`, `SearchDeltaReader`).
**Spec:** `docs/spec/protocol.md` §9.6.6 (header), §9.6.7 (record framing), §9.6.8 (replay), §9.6.9 (compaction), §9.6.11 (bounds), §5.2 (AAD) and §6.4 (non-distinguishing failure surface).

## Header and record layout

```
header (30 B)
  magic                     4 B   "MYS2"
  protocol_version          1 B   0x01
  delta_format_version      1 B   0x01
  epoch                     8 B   u64 big-endian
  base_tag                 16 B   SHA-256(base vault.search header[:34])[:16]

record
  record_len                4 B   u32 big-endian = 64 + plaintext_len
  epoch                     8 B   u64 big-endian, must equal the header's
  record_nonce             24 B
  ciphertext        plaintext_len
  ctx_tag                  32 B   CTX commitment (spec §5.1)
```

Each record seals under the base's `search_index_key` with `AAD_search_index_delta_record` (78 B: `myne.v0.1|`, version byte, length-prefixed role `search-index-delta-record`, `account_number_hash`, epoch, `base_tag`). The two extra binding fields are what make a record moved onto another base or relabelled into another epoch fail the AEAD instead of replaying.

`base_tag` is **derived** from the base header, never stored as an input: a port that copies the tag instead of hashing the header is not pinned.

## Case kinds

- **`encrypt`** — inputs: root key, account number hash, base header, epoch, records (`plaintext_hex`, `nonce_hex`). Output: `expected_log_hex`, header plus framed records byte for byte.
- **`decrypt_ok`** — clean replay of a whole log. Output: the plaintexts in append order, no stop, and `expected_valid_len` (the truncation target for the next append).
- **`decrypt_aead_fail`** — a record the AEAD refuses (another base's tag, another epoch's AAD, a flipped ciphertext byte). All collapse to the single non-distinguishing failure per §6.4; records before it still apply.
- **`parse_fail`** — a structural reject surfaced before decryption: `magic_mismatch`, `delta_format_unsupported`, `base_tag_mismatch`, `record_len_overflow`, `epoch_mismatch`. A port must report these distinctly so the caller can discard the log and keep the base.
- **`replay`** — a torn tail or a retired-epoch record: the replay applies the records before the stop and leaves `expected_valid_len` at the boundary the next append truncates to.

## Coverage floor

The Rust runner asserts at least 15 cases and at least one of every `case_kind`, and one case for each of the five `parse_fail` errors. A regeneration that silently loses a whole reject class fails the suite rather than shrinking the fixture.

## Regeneration

```bash
cargo test -p protocol --lib emit_vault_search_delta_vectors_for_paste -- --ignored
cp /tmp/myne_vault_search_delta_vectors.json vectors/vault-search-delta/v0.1/cases.json
```

The generator lives in `protocol/src/search_delta_tests.rs` and writes only when run explicitly. It is the source of the bytes; do not hand-edit `cases.json`.
