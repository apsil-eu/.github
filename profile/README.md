# Apsil (`apsil.eu`)

[![Apsil — Free 3D Replay & Telemetry Analyzer for Star Citizen](https://apsil.eu/assets/og-preview-1200x630.png)](https://apsil.eu/)

**Free, open-source, offline-first 3D replay & local telemetry analyzer for Star Citizen 5.0+.**
Review dogfights, Star Marine breaches, and races in 3D using the official read-only CIG Telemetry SDK (gRPC) and passive `r_DisplayInfo` capture — **zero admin rights, zero uploads, 100% self-funded.**

[Website (`apsil.eu`)](https://apsil.eu/) · [Replay Viewer (`replay.apsil.eu`)](https://replay.apsil.eu/) · [Data Packs](https://apsil.eu/packs.html) · [Security & Trust Center](https://apsil.eu/security.html) · [Community Discord](https://discord.gg/XgQJ6UKEfp)

> **Beta (`0.9.x`) Notice:** Verified against **Star Citizen `5.0.4`** using [`cig-oss/starcitizen-sdk`](https://github.com/cig-oss/starcitizen-sdk) (tag `sc-5.0.4`, commit `6142464d`). Apsil is a solo-maintained open-source community project with best-effort compatibility as the game updates.

---

## Repositories

| Repository | Description | License |
|---|---|---|
| **[`apsil-agent`](https://github.com/apsil-eu/apsil-agent)** | Windows `.NET 10 LTS` local telemetry & passive OCR recorder (`ApsilAgent_v*.zip`, zero admin rights, zero NuGet deps) | `GNU AGPL-3.0` |
| **[`apsil-web`](https://github.com/apsil-eu/apsil-web)** | 3D/2D Replay Viewer (`replay.apsil.eu`, offline `CSP connect-src 'none'`), static product site (`apsil.eu`), optional Portal & `.NET 10` API | `GNU AGPL-3.0` (Tier 1 pack: `MIT`) |
| **[`apsil-contracts`](https://github.com/apsil-eu/apsil-contracts)** | Open telemetry & `.apreplay` schemas, official SDK `.proto` definitions, design tokens, SVGs & SIL OFL 1.1 fonts | `MIT` + `SIL OFL 1.1` |

---

## Quickstart

1. **Try the viewer instantly (no install, no account)**: open **[https://replay.apsil.eu/](https://replay.apsil.eu/)** and run a built-in 1-click MIT demo replay.
2. **Record your own flights on Windows 10/11 (x64)**:
   - Install **[.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)**.
   - Download `ApsilAgent_v*.zip` from [`apsil-agent` Releases](https://github.com/apsil-eu/apsil-agent/releases), verify its SHA-256 checksum, extract it, and run `ApsilAgent.exe`.
   - Follow [`apsil-agent/QUICKSTART.md`](https://github.com/apsil-eu/apsil-agent/blob/main/QUICKSTART.md) and drop your `.apreplay` into `https://replay.apsil.eu/`.

---

## Safety Guarantees & Non-Goals

- **Zero admin / UAC rights** and zero Windows Registry writes.
- **Zero memory reading, DLL injection, or DirectX/Vulkan hooks** on `StarCitizen.exe`.
- **Strictly read-only gRPC**: allowlist restricted to `TelemetryStream` and `ListTriggerableActions` — zero `TriggerGameAction` calls or macros.
- **Zero `.p4k` extraction or CIG copyrighted assets** in any public repository.
- **Offline-first & private by default**: strict `CSP connect-src 'none'` on `apsil.eu` and `replay.apsil.eu`; local recordings null out `client_id` / `shard_id` / `shard_name` by default; optional Portal is never required.
- **100% self-funded**: free forever, zero ads, zero commercial sponsors, zero paywalls, and no active or planned donations.

---

## Contributing & Licensing

- Contributions across `apsil-eu/*` use **Developer Certificate of Origin (DCO 1.1, `git commit -s`)** with **inbound = outbound** licensing (`GNU AGPL-3.0` for `apsil-agent` and `apsil-web`; `MIT` for `apsil-contracts` and Tier 1 `default-pack.public.js`) — **no manual CLA and no commercial dual-licensing**.
- **Security**: never open a public issue for a vulnerability or secret leak — report privately to `contact@apsil.eu` (subject: `[INCIDENT-SEC]`) or via GitHub Private Vulnerability Reporting. See [SECURITY.md](https://github.com/apsil-eu/.github/blob/main/SECURITY.md) and [apsil.eu/security.html](https://apsil.eu/security.html).
- **Independence**: Apsil (`apsil.eu`) is an independent, unofficial community project, not affiliated with, endorsed by, sponsored by, or supported by Roberts Space Industries (RSI) or Cloud Imperium Games (CIG).
