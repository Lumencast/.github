# Lumencast

> **The missing standard for server-driven displays.**
>
> A wire protocol, a typed schema and a multi-runtime client kit, Apache 2.0, multi-language, broadcast-grade and IoT-grade.

## Status — last verified 2026-12-08

This profile was last updated **2026-05-03** and described the project as it was in May 2026. Several of its claims were wrong by December 2026 and are corrected below. **This is the public front door of the Lumencast org — it must not describe May.**

| | |
|---|---|
| **Specs** | LSDP/1.1 and LSML 1.1, **draft**. LSML 1.2 is in flight as RFC #34. Nothing is v1.0. |
| **SDKs shipped** | Yes — the old claim "no SDK has shipped a v0 release yet" is **false**: `lumencast-py` v0.1.0, `lumencast-figma` v0.1.1, `lumencast-js` packages at 0.18.4. |
| **Primitives** | **9**, not 8: `stack`, `grid`, `frame`, `text`, `image`, `shape`, `media`, `repeat`, `instance`. |
| **Activity** | Spec repo last commit 2026-10-05; js last commit 2026-09-28; go/py stalled since August 2026; rs last commit 2026-10-03; lsdp-native last commit 2026-10-18. Single maintainer (ClodoCapeo). 0 stars / 0 forks almost everywhere. No external adoption measured. |

A serveur authoritatif détient un état temps-réel. Il doit le **pousser** à un display passif (browser, kiosque natif, OBS browser source, iframe, terminal, mobile) qui le rend visuellement. Le display n'a aucune logique métier, ne mute pas le state local, ne fait aucun calcul. Il rend, point.

This pattern is everywhere — broadcast overlays, trading dashboards, NOC walls, esports brackets, ATC consoles, industrial SCADA, live betting tickers, conference Q&A boards, digital signage, game spectator UIs — and is **systematically reimplemented ad-hoc** in every domain. Lumencast extracts the kernel as :

- **LSDP/1** — *Leaf State Delta Protocol* — a WebSocket protocol that pushes typed state at leaf-grain (`path → value`), with snapshot+delta, sequenced delivery, gap detection, reconnect, and token rotation
- **LSML 1.1** — *Lumencast Scene Markup Language* — a JSON content-addressed format describing a tree of 9 closed primitives (`stack`, `grid`, `frame`, `text`, `image`, `shape`, `media`, `repeat`, `instance`), with bindings, GPU-only animations, operator-input metadata, and 1.1+ extensions (universal props, multi-fill / gradients, vendor primitives via §17)
- **Multi-language** — TypeScript / Go / Rust / Python — cross-paradigm, conformance-suite-tested (with caveats: the interop job only actually gated since [protocol#40](https://github.com/Lumencast/lumencast-protocol/pull/40), 2026-10-05; earlier PASS claims are not reliable)

## Why a standard

The "real-time display" pattern is everywhere yet there is no shared protocol :

| Tool | What it gives | What it doesn't |
|---|---|---|
| Phoenix LiveView | HTML diffs server-pushed | Locked to Elixir/Phoenix. Pushes HTML, not state |
| Hotwire / Turbo Streams | HTML fragments | Locked to Rails. HTML, no schema |
| HTMX + SSE | DOM patches via SSE | DOM-only, no typed schema, large XSS surface |
| Liveblocks | Collaborative state | Bidirectional CRDT. Overkill for displays. SaaS |
| PartyKit | WebSocket-as-a-service | Pubsub generic, no rendering contract |
| Apollo subscriptions | GraphQL push | Typed but no rendering protocol |
| Caspar CG | Industry broadcast graphics | C++ from 2007, not web stack |
| Singular.live, Vizrt | SaaS broadcast graphics | Closed, vendor lock, expensive |

Lumencast fills the gap : an open protocol + schema you self-host, multi-language, broadcast-grade and dashboard-ready.

## The 3 invariants

1. **Push leaf-grain** — state travels as `path → value` patches at the leaf level. The client maintains `path → signal`. Only components reading that path re-render. No DOM diff. No reconciliation.
2. **Closed primitive catalog** — the runtime renders only the 9 LSML primitives. No `eval`, no `dangerouslySetInnerHTML`, no arbitrary HTML. **Security by construction.**
3. **Content-addressed scene bundle** — the bundle's identity is its sha256 hash. Cache forever. Multiple versions co-exist transparently. Rollback is just an URL change.

## Repos

| Repo | Purpose | Status (verified 2026-12-08) |
|---|---|---|
| [`lumencast-protocol`](https://github.com/Lumencast/lumencast-protocol) | LSDP/1.1 + LSML 1.1 specs, conformance fixtures + scenarios, JSON Schema | **draft** — usable as reference |
| [`lumencast-js`](https://github.com/Lumencast/lumencast-js) | TypeScript runtime + Node server SDK monorepo (9 packages) | packages at **0.18.4**, last commit 2026-09-28 |
| [`lumencast-go`](https://github.com/Lumencast/lumencast-go) | Go server SDK + `lumencast` CLI binary | **stalled since 2026-08-16**; canonical tiebreaker |
| [`lumencast-rs`](https://github.com/Lumencast/lumencast-rs) | Rust SDK + embedded Vision renderer | **v0.1.0**, tracks LSML 1.0 (behind spec 1.1/1.2); Vision duplicated in `lumencast-vision` |
| [`lumencast-py`](https://github.com/Lumencast/lumencast-py) | Python SDK | **v0.1.0**, stalled since 2026-08-05 |
| [`lumencast-figma`](https://github.com/Lumencast/lumencast-figma) | **Figma plugin** — author LSML 1.1 scenes visually, round-trip-stable export + import | **v0.1.1**, not published on Figma Community yet |
| [`lumencast-lsdp-native`](https://github.com/Lumencast/lumencast-lsdp-native) | Autonomous Rust server `lsdpd` — **LSDP-TCP/2.0-draft2, a different incompatible wire** | **0.0.0-draft.2**, most active repo Oct 2026 |
| [`lumencast-vision`](https://github.com/Lumencast/lumencast-vision) | Standalone Rust GPU renderer (retained, native/WASM) | created 2026-10-03, quiet since 2026-10-19 |

More languages and runtimes (Flutter, TUI, native) land in subsequent waves once wave 1 stabilises. Vue and Svelte headless adapters already exist inside `lumencast-js` (refs/stores on leaf state — they do not render).

## Authoring tools

The first **Layer 5** authoring tool ships in wave 3a :

- **[`lumencast-figma`](https://github.com/Lumencast/lumencast-figma)** —
  open-source Figma plugin that exports Figma frames to LSML 1.1
  bundles (`.lsml`) and reimports them back. No JSON written by hand,
  full LSML 1.1 surface (text / shape / image / frame / stack /
  instance / multi-fill gradients / Figma variable tokens / operator
  inputs). Apache 2.0, networkAccess: none, zero telemetry. The
  plugin is the leftmost arrow of the Figma → Prism → Orion pipeline.

## Status

This project is **early**. Specs are draft, the SDKs are pre-1.0 and single-maintainer, and cross-SDK parity is not acquired (number canonicalisation unspecified — [protocol#41](https://github.com/Lumencast/lumencast-protocol/issues/41); `x-zab.capture` validated in Go/Rust but not Python). The conformance suite ships with scenarios covering the LSDP/1 + LSML 1.0 contract surface.

Watch the org for releases.

## Spec docs

- [LSDP/1.1 — wire protocol](https://github.com/Lumencast/lumencast-protocol/blob/main/spec/LSDP-1.md)
- [LSML 1.1 — scene format](https://github.com/Lumencast/lumencast-protocol/blob/main/spec/LSML-1.md)
- [LSML 1.2 draft (RFC #34)](https://github.com/Lumencast/lumencast-protocol/blob/main/spec/LSML-1.2.md)
- [Runtime API contract](https://github.com/Lumencast/lumencast-protocol/blob/main/spec/RUNTIME-API.md)
- [Performance budgets](https://github.com/Lumencast/lumencast-protocol/blob/main/spec/PERFORMANCE.md)
- [Error code taxonomy](https://github.com/Lumencast/lumencast-protocol/blob/main/spec/ERROR-CODES.md)
- [Conformance suite](https://github.com/Lumencast/lumencast-protocol/blob/main/conformance/README.md)

## Governance & contributing

- [Contributing guide](https://github.com/Lumencast/lumencast-protocol/blob/main/CONTRIBUTING.md)
- [Governance model](https://github.com/Lumencast/lumencast-protocol/blob/main/GOVERNANCE.md)
- [Code of conduct](https://github.com/Lumencast/lumencast-protocol/blob/main/CODE_OF_CONDUCT.md)
- [Security policy](https://github.com/Lumencast/lumencast-protocol/blob/main/SECURITY.md)
- [Decision log](https://github.com/Lumencast/lumencast-protocol/blob/main/DECISIONS.md)
- [RFC process](https://github.com/Lumencast/lumencast-protocol/blob/main/RFC-PROCESS.md)

## License

[Apache 2.0](https://github.com/Lumencast/lumencast-protocol/blob/main/LICENSE) across the entire ecosystem.

The project name "Lumencast" and the LSDP/LSML acronyms are trademarked separately ; only conformance-passing implementations may use the name without qualification (see [GOVERNANCE.md § Brand](https://github.com/Lumencast/lumencast-protocol/blob/main/GOVERNANCE.md#brand)).
