---

layout: col-sidebar
title: "Recommended Control: Creduent — DNSSEC-Bound Cryptographic Agent Identity & Delegation"

---

## Overview

[Creduent](https://idevsec.com/creduent) is an open-source (Apache-2.0) cryptographic identity, domain-binding, and capability delegation protocol (`creduent://`, IANA CRI Scheme Number 1045) for autonomous AI agents and Model Context Protocol (MCP) workflows. Rather than relying on static API keys or self-asserted server metadata, Creduent anchors agent public keys to DNSSEC-verified domain ownership (`_creduent.<domain>` TXT) and signed `/.well-known/creduent.json` manifests (Ed25519 over RFC 8785 JCS).

- **License**: Apache-2.0
- **Standards**: IANA URI Scheme `creduent://` (CRI 1045), IETF `draft-kanojia-creduent-agent-uri-02`, W3C `w3id.org/creduent`, bidirectional `did:creduent` / `did:web`
- **MCP Server**: `io.github.idevsec/creduent` (`verify_agent`) on the Official MCP Registry
- **SDKs & CLI**: `npm install @idevsec/creduent` / `pip install creduent` / `npm install -g @idevsec/creduent-cli`

## Risk Coverage

Creduent provides cryptographic and policy-enforced mitigations for 6 of the OWASP MCP Top 10 risks:

| MCP Risk | Creduent Mitigation | Mechanism |
|----------|---------------------|-----------|
| **MCP01**: Token Mismanagement | Replaces long-lived static bearer tokens with short-lived, attenuated Creduent Delegation Tokens (CDTs) bound to the caller's private key | `CREDUENT-007` CDT + `X-CDT-PoP-Signature` Proof-of-Possession |
| **MCP02**: Privilege Escalation | Enforces monotonic hop-by-hop capability narrowing (`allowed_capabilities` subset check, max chain depth 8) and `max_reversibility` ceilings; widening hops fail closed (`CDT_PRIVILEGE_ESCALATION`) | Deterministic delegation chain verification |
| **MCP04**: Supply Chain Attacks | Signed `/.well-known/creduent.json` manifests (Ed25519 over RFC 8785 JCS) bound to `_creduent.<domain>` DNSSEC TXT records; SDKs ship with OIDC Trusted Publishing and npm Sigstore provenance | JCS-signed manifests + DNSSEC domain binding |
| **MCP07**: Insufficient Auth | Verifies MCP host/server identity via `creduent://` or `did:creduent` before tool invocation (`verify_agent`), with explicit `revoked` tombstone and `unverified` recovery reset (`POST /recovery/override`) | Cryptographic identity verification + revocation |
| **MCP08**: Lack of Audit | `ProvenanceGuard` defaults unbound tool self-assertions to `IRREVERSIBLE` (fail-closed), and `LedgerChainVerifier` validates hash-chained action provenance logs across Python and TypeScript SDKs | Fail-closed provenance + hash-chained ledger verification |
| **MCP09**: Shadow MCP Servers | `creduent audit <domain>` inspects `/.well-known/creduent.json`, optional `protocol: "mcp"` endpoint hints, DNSSEC `AD` status, and registry attestation posture to detect unregistered or unverified endpoints | Domain-anchored discovery + `creduent audit` diagnostics |

## Technical Architecture

### 1. Domain-Bound Identity Manifest (`/.well-known/creduent.json`)
Operators publish an RFC 8785 JCS-canonicalized, Ed25519-signed manifest at `https://<domain>/.well-known/creduent.json` containing the agent's canonical `creduent://<domain>/<name>` URI, active/revoked public keys (`v2.0`), HTTPS endpoint, optional transport hint (`protocol: "mcp"`), and capability policy.

### 2. DNSSEC TXT Binding (`_creduent.<domain>`)
A DNSSEC-signed TXT record at `_creduent.<domain>` binds the agent's Ed25519 public key fingerprint to internet domain ownership, ensuring that compromising an origin web server alone cannot forge a valid agent identity.

### 3. Attenuated Multi-Hop Delegation (`CREDUENT-007`)
When an orchestrator delegates a task to a downstream MCP client or subagent, each hop issues a signed CDT that can only narrow `allowed_capabilities` and `max_reversibility` (up to depth 8). Leaf callers must sign HTTP requests with `X-CDT-PoP-Signature` (`Ed25519(Method|Path|Timestamp|TokenID)`).

### 4. Fail-Closed Provenance & Ledger Verification
At runtime, `ProvenanceGuard` treats any tool lacking verifiable provenance bindings as `IRREVERSIBLE`, and `LedgerChainVerifier` independently checks hash-chained execution logs against historical key states.

## References

- [Creduent Protocol & Documentation](https://idevsec.com/creduent)
- [GitHub Repository (`idevsec/creduent`)](https://github.com/idevsec/creduent)
- [IETF Internet-Draft (`draft-kanojia-creduent-agent-uri-02`)](https://datatracker.ietf.org/doc/draft-kanojia-creduent-agent-uri/)
- [IANA URI Scheme Registration (`creduent://`, CRI 1045)](https://www.iana.org/assignments/uri-schemes/prov/creduent)
- [W3C Permanent Identifier (`w3id.org/creduent`)](https://w3id.org/creduent)
- [Python SDK (`creduent` on PyPI)](https://pypi.org/project/creduent/)
- [JS/TS SDK (`@idevsec/creduent` on npm)](https://www.npmjs.com/package/@idevsec/creduent)
