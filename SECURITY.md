# Security Policy — Apsil (`apsil.eu`)

## Reporting a Vulnerability (Private Disclosure)

**Never** open a public GitHub issue for a security vulnerability, secret leak, or compliance incident.

- **Email**: `contact@apsil.eu` with subject prefix `[INCIDENT-SEC]`
- **GitHub**: *Private Vulnerability Reporting* on any repository under [`https://github.com/apsil-eu`](https://github.com/apsil-eu)
- **Trust Center**: [`https://apsil.eu/security.html`](https://apsil.eu/security.html)

### Incident Response Commitment

1. Immediate triage and containment (target `< 2 h` for active exposure).
2. Key/token rotation and release mitigation where applicable.
3. **Notification within 24 hours** to Roberts Space Industries (RSI) Support for any incident affecting SDK materials, Star Citizen players, or RSI (*Developer Terms §5*), and notification to affected users as required under GDPR Art. 33–34.

---

## Core Security & Privacy Invariants

- **Apsil Agent (`apsil-agent`)**:
  - `.NET 10 LTS` (`net10.0-windows10.0.19041.0` x64), `AllowUnsafeBlocks=false`, `TreatWarningsAsErrors=true`, **zero external NuGet packages**.
  - Zero administrator/UAC privileges, zero `Registry.*` writes, zero memory reading, zero DLL injection or DirectX/Vulkan hooks.
  - Strictly read-only gRPC allowlist (`TelemetryStream` and `ListTriggerableActions` only; zero `TriggerGameAction`).
  - Local passphrases and optional tokens encrypted via Windows DPAPI (`CurrentUser`); diagnostic exports redact secrets and omit raw frames.
  - Local recordings write `client_id = null`, `shard_id = null`, and `shard_name = null` by default.
- **Apsil Web & Replay Viewer (`apsil-web`)**:
  - Strict `Content-Security-Policy` (`connect-src 'none'`, zero inline `style=`, zero `.style.`, zero `fetch()` / `XHR` / external CDNs) on `apsil.eu` and `replay.apsil.eu`.
  - Optional `.NET 10` API enforces 64 KB body caps and ephemeral RAM HMAC-SHA256 rate-limit buckets (zero plaintext IP storage).
  - `DebriefShare` verifier (`debrief-share.js`) stays cryptographically locked (`PINNED_ROOT_KEYS = []`) pending written RSI approval.
- **Funding & Independence**: 100% self-funded, free, open-source community project (zero ads, zero sponsors, zero paywalls, zero donation collection). Not affiliated with or endorsed by RSI or CIG.
