# Changelog

## 0.3.0 — 2026-12-27 (qualification snapshot)

- Raise the source minimum Rust version to 1.87. PKCS#11 declarations,
  layouts and original generator provenance remain unchanged.

## 0.2.0 — 2026-12-02

- Clarify raw-pointer table negotiation before forming a full Rust reference.
- Align the package and composition metadata with the Fe11 0.2.0 component set.
- Preserve the PKCS#11 declarations, ABI profiles, upstream header identities and
  generator provenance from 0.1.0. No binding regeneration is required.

## 0.1.0

Initial release of raw Rust declarations for the OASIS PKCS#11 3.2 headers,
including constants, C layouts, function pointers and versioned function tables.
The crate provides Linux x86_64 GNU and Windows x86_64 MSVC ABI profiles, together
with header provenance and upstream attribution.
