# PRD: html-video — Clone-Ready Product Spec

**Scope:** whole product, as it exists in the repo today. Only features with real, working code are described as "implemented." Anything on the README roadmap that has no working code is called out as a non-goal for a first clone.
**Audience:** a developer (or agent) rebuilding this product from scratch as their own app, without needing to read the original source line by line.
**Source of truth used:** live code in `packages/*` and `templates/*`, not the dated session logs in `CLAUDE.md` (those lag the code by up to two months) and not the README badges (template count, Remotion status are stale — see §Open Questions).

---

## 1. Introduction/Overview

html-video is a local-first tool that turns a plain-language request (or a pasted article/GitHub link) into a real, rendered MP4 video. A user talks to a coding agent of their choice (Claude Code, Codex, Gemini CLI, the raw Anthropic API, etc.); the agent picks a video template from a curated library, fills it with the user's content as animated HTML, and the tool renders that HTML to MP4 on the user's own machine — no cloud render, no per-video fee.

The core idea that makes it clonable as a distinct product (not just "call an LLM to write HTML") is the **adapter architecture**: rendering is not hard-wired to one engine. A single `render(input, ctx)` contract lets different rendering backends (headless-Chromium-record-and-encode today; React-video-frameworks later) plug in behind one project model, one CLI, and one browser studio.

## 2. Goals

- Reproduce a working end-to-end pipeline: user prompt/link → agent-authored HTML frame(s) → real MP4 file on disk.
- Reproduce the **engine adapter contract** so a second rendering backend can be added later without touching the CLI, studio, or project model.
- Reproduce **multi-frame storyboards**: more than one animated scene, ordered and concatenated into a single MP4.
- Reproduce a **template library** with enough metadata (inputs schema, license, license-compatible provenance) that an agent can pick one programmatically, not just by guessing.
- Reproduce a **local browser studio** (chat-driven, phase-gated conversation → generated project) and a **scriptable CLI** covering the same operations.
- Do NOT reproduce anything the current code doesn't actually do (Remotion as a fully general second engine choice, Motion Canvas, Revideo, Manim — all unbuilt).

## 3. User Stories

Each story is one working session's worth of build. They're ordered so each one produces something manually testable before the next starts.

### US-001: Core project model + on-disk project store

**Description:** As a developer, I need a `Project` data model and a persistence layer so every other feature has somewhere to read/write state.

**Acceptance Criteria:**
- [ ] `Project` type has at minimum: `id`, `name`, `intent?`, `assets[]`, `templateId?`, `agentId?`/`agentModel?`, `status: 'draft'|'previewed'|'rendered'`, `lastPreviewHtmlPath?`, `lastOutputMp4Path?`, `exports[]`
- [ ] `ProjectStore` (or equivalent) supports create/list/load/remove, backed by plain files on disk (JSON project file + an asset dir), no database required
- [ ] Typecheck/lint passes
- [ ] Manual test: create a project via a script, restart the process, list projects, confirm it's still there

### US-002: Engine adapter contract + first adapter (headless-record engine)

**Description:** As a developer, I need one rendering interface that any backend can implement, and one real implementation of it, so "render" is never special-cased per engine.

**Acceptance Criteria:**
- [ ] `EngineAdapter` interface defined once: `id`, `name`, `capabilities`, `validate(template)`, `render(input, ctx): Promise<RenderOutput>`, optional `renderToHtml(input, ctx)` for fast preview
- [ ] First adapter: launches a real headless browser (e.g. Playwright/Chromium), records the animated HTML playing out, pipes the recording through `ffmpeg` to a real `.mp4` file (libx264)
- [ ] Adapter freezes/pauses animations until web fonts finish loading, then unfreezes and treats the freeze window as lead-in to trim — otherwise the first ~seconds of every export show unstyled/un-fonted content (FOUT)
- [ ] Typecheck/lint passes
- [ ] Manual test: point the adapter at a static animated HTML file, get back a non-empty `.mp4`, open it and confirm the animation plays

### US-003: CLI skeleton (doctor, template search, single-frame render)

**Description:** As a user, I want a command-line entry point so I can drive the tool without a browser.

**Acceptance Criteria:**
- [ ] `<cli> doctor` reports whether ffmpeg / the headless browser / at least one coding agent are available on `PATH`
- [ ] `<cli> search-templates --intent "<text>" --top <n>` returns ranked templates from the library (see US-005)
- [ ] `<cli> project-create/list/show/delete`, `project-set-template`, `project-set-var(s)`, `project-add-asset`
- [ ] `<cli> project-render --output <path>` produces a real MP4 for a single-frame project end to end
- [ ] Typecheck/lint passes
- [ ] Manual test: run the four commands above against a fresh project directory and get a playable MP4

### US-004: Coding-agent runtime adapter (multi-backend dispatch)

**Description:** As a user, I want to pick which coding agent authors my video content, including a plain API-key fallback that needs no local CLI installed.

**Acceptance Criteria:**
- [ ] A registry of agent definitions, each declaring how it's invoked: local child-process CLI (build args, parse stdout), HTTP (e.g. call the Anthropic Messages API directly with streaming), or JSON-RPC-over-stdio for agent-protocol backends
- [ ] Auto-detection: probe `PATH` for installed agent CLIs; if none found, fall back to the HTTP/API-key agent
- [ ] One unified `spawnAgent()` call that dispatches on the agent's declared kind and returns/streams text output regardless of backend
- [ ] Typecheck/lint passes
- [ ] Manual test: with no coding-agent CLI installed and only an API key set, confirm the fallback path still produces agent output

### US-005: Template library + metadata schema

**Description:** As a user (via my agent), I want a searchable set of pre-built animated HTML templates with enough metadata to pick one correctly and stay license-clean.

**Acceptance Criteria:**
- [ ] Each template is a directory: source HTML/animation file(s), a metadata file (`id`, `engine`, `category`, `tags`, `best_for`/`not_for`, `inputs` as a JSON Schema + examples, `license: {spdx, attribution_required, redistribution_allowed, commercial_use}`, `author`, a preview image)
- [ ] A registry loads all template directories at startup/on demand and exposes list + get-by-id
- [ ] `search-templates` ranks by matching `tags`/`best_for`/`category` against the free-text intent
- [ ] Any template whose visual design is adapted from a third-party source records that source (name + license) in its metadata — don't ship a template claiming to be original when it's a copy
- [ ] Typecheck/lint passes
- [ ] Manual test: `search-templates --intent "github stars over time"` returns a data-viz template near the top

### US-006: Content graph (multi-frame storyboard IR)

**Description:** As a user, I want videos with more than one scene, generated and ordered consistently, not just one HTML blob.

**Acceptance Criteria:**
- [ ] A `ContentGraph` type: nodes of kind `entity`/`data`/`text` (each with `id`, optional `durationSec`, default e.g. 3s), edges of kind `sequence` (soft ordering preference), `dependency` (hard ordering constraint), `contrast` (no ordering effect, just a semantic hint)
- [ ] `validate(graph)` rejects: empty graph, duplicate node ids, edges referencing unknown nodes, self-edges, and dependency cycles (real cycle detection, not just "reject all cycles by accident")
- [ ] `topoSort(graph)` orders nodes: dependency edges are hard constraints (Kahn's algorithm), sequence edges are a soft tie-break among otherwise-ready nodes, ties fall back to original array order
- [ ] `totalDurationSec(graph)` sums per-node durations in topo order
- [ ] Typecheck/lint passes
- [ ] Manual test: build a 3-node graph with one dependency edge and one intentionally-added cycle; confirm `validate` rejects the cycle and accepts the same graph once the cycle edge is removed

### US-007: Multi-frame project + ffmpeg concat export

**Description:** As a user, I want a project with several content-graph nodes to render as one continuous MP4, not N separate files.

**Acceptance Criteria:**
- [ ] `writeContentGraph`/`readContentGraph` persist and validate a project's graph
- [ ] `writeFrameHtml` topo-sorts the graph and writes one HTML file per node, in order
- [ ] Export loop renders each frame's HTML through the adapter from US-002, then concatenates: same-engine frames use ffmpeg's fast concat-demuxer + stream copy; if a future second engine is mixed in, use ffmpeg's concat **filter** (`filter_complex`) instead — the demuxer path corrupts timestamps across incompatible encoders, so this branch matters even for a single-engine v1
- [ ] Typecheck/lint passes
- [ ] Manual test: `ffprobe` the final MP4 and confirm its duration matches the sum of the per-frame durations (within one frame's tolerance), and `ffmpeg -f null -` decodes it with no errors

### US-008: Local browser studio — chat-driven project creation

**Description:** As a user, I want a browser UI where I describe my video in a chat and watch it get built, instead of hand-writing CLI flags.

**Acceptance Criteria:**
- [ ] A local HTTP server serves a static single-page UI and a REST API: create/list/get project, set template/variables/agent, add asset, preview, export (export streamed as progress events, e.g. SSE)
- [ ] Chat endpoint accepts a user message (plus optional file attachments and/or a pasted URL, which the server fetches server-side and turns into a content asset), routes it to the project's chosen agent (or the default), and appends the reply to chat history
- [ ] A phase classifier drives the conversation: gather intent → pick template → collect content/style → confirm → generate; ambiguous input after generation defaults to asking the user via an explicit menu rather than silently guessing what they meant
- [ ] The generation phase asks the agent for one content-graph block plus one HTML block per frame, in a fixed parseable format, and the server writes those straight into the project via US-007's functions
- [ ] Typecheck/lint passes
- [ ] Verify in browser using dev-browser skill

### US-009: Second engine adapter (proof that the contract holds)

**Description:** As a developer, I want to add a second rendering backend without changing the CLI, studio, or project model, to prove the adapter contract actually decouples engine from product.

**Acceptance Criteria:**
- [ ] A second `EngineAdapter` implementation (e.g. a React-component-based renderer) that satisfies the same interface as US-002
- [ ] At least one template built specifically for this engine, with real data-driven animation (not just a re-skinned static frame)
- [ ] A project can mix frames from both engines and still export as one continuous MP4 via the concat-filter path from US-007
- [ ] Typecheck/lint passes
- [ ] Manual test: render a native-engine-only frame and a bridge/first-engine-only frame side by side; confirm pixel/visual output actually differs frame-to-frame for the second engine (i.e. it's really animating, not producing a static image)

## 4. Functional Requirements

1. The system must let a user create, list, load, and delete a "project" that persists across process restarts, without requiring a database.
2. The system must expose one `render(input, ctx)` contract that all rendering backends implement; no calling code may special-case a specific engine's internals.
3. The system must ship at least one working adapter that produces a real, playable `.mp4` file from an animated HTML source, using a headless browser recording + local `ffmpeg` encode — no cloud render dependency.
4. The system must avoid FOUT/animation-race artifacts in exported video: any animation must not start advancing before its fonts/styles are fully loaded.
5. The system must support projects with a single HTML frame (fast path) and projects with multiple ordered frames driven by a content graph (storyboard path).
6. The content graph must support hard ordering constraints (dependency), soft ordering preferences (sequence), and non-ordering semantic hints (contrast), and must reject invalid graphs (cycles, dangling references, duplicate ids) before any rendering is attempted.
7. Multi-frame export must concatenate per-frame renders into one continuous MP4 with correct total duration; same-engine concatenation may use a fast lossless path, but the system must have a working slower path (re-encoding concat filter) for when frames come from different rendering backends.
8. The system must maintain a library of templates, each carrying machine-readable metadata: an id, an engine, a JSON-Schema-described set of input variables with examples, license terms, and (if visually derived from a third party) a recorded attribution — and must expose search/ranking over this metadata by free-text intent.
9. The system must support at least one plain HTTP/API-key-based way to invoke an LLM to author content, so the product works with zero locally-installed coding-agent CLIs.
10. The system should support pluggable coding-agent backends beyond the API fallback (local CLI child-process agents), auto-detected from `PATH`, user-switchable.
11. The system must provide a scriptable CLI covering: environment check, template search/inspect, project CRUD, template/variable/agent assignment, preview, and export.
12. The system must provide a local browser studio with a chat interface that: accepts text/files/URLs, drives a project through defined phases (intent → template → content/style → confirm → generate), and — on ambiguous post-generation input — asks the user explicitly instead of silently misinterpreting the request.
13. The generation step must produce output in a fixed, parseable format (a structured content-graph block + one HTML block per frame) so the server can mechanically turn agent output into project files, rather than free-form text requiring further LLM parsing.
14. The system must support adding a second rendering engine adapter without modifying the project model, CLI, or studio server — engine-specific logic must live entirely inside that engine's adapter package/module.

## 5. Non-Goals (Out of Scope for a v1 clone)

- Cloud/remote rendering of any kind — everything renders on the user's own machine.
- A general "pick Remotion/Motion Canvas/Revideo/Manim as your primary engine from the studio UI" experience — even where a second adapter exists (US-009), treat it as a narrow proof-of-concept (e.g. one motion-enhancement template), not full engine parity with the first adapter.
- User accounts, billing, multi-tenant hosting, or any SaaS surface — this is a local CLI + local browser tool.
- AI-generated soundtrack/narration mixing — real but separable; skip it in a first clone unless specifically wanted.
- A visual (drag-node/drag-edge) content-graph editor — a read-only graph viewer is enough; editing happens through chat, not a canvas UI.
- Reproducing all 20+ templates from the original library — reproduce the template *format* and 2-3 example templates (one per category you care about); the rest is content work, not architecture.
- Any of the 14 coding-agent integrations beyond the HTTP/API-key fallback and one local-CLI example — the pattern (US-004) matters more than the exhaustive list.

## 6. Design Considerations

- The studio UI is a single static page (no build-time framework required) driving a REST + SSE API — this keeps the "local tool" story simple: one process, no separate frontend build/deploy step.
- Template preview: a poster image (static) is enough for gallery browsing; live animated preview (e.g. an iframe rendering the real HTML) is the better UX for "does this look right before I render," and is worth the small extra cost of running the frame live in an iframe rather than committing to a placeholder SVG.
- Keep the phase/state-machine for the chat flow explicit and card-driven (distinct UI affordances for "confirm," "pick template," "edit menu") rather than trying to classify free-form text with a growing whitelist of regexes — regex whitelists silently fail on unmatched phrasing and are the single hardest thing to debug in this kind of flow.

## 7. Technical Considerations

- **Monorepo layout** (pnpm workspaces is what the original uses, but any workspace tool works): a `core` package owning types + project store + the orchestrator that ties adapters/templates/content-graph together; one package per rendering adapter; a `content-graph` package with zero dependency on rendering or agents (pure data + algorithms); a `runtime`/agent-dispatch package independent of rendering; a `cli` package that composes all of the above plus the HTTP studio server; a static studio UI served by the CLI's server, not a separately-deployed frontend.
- **Adapter isolation is the load-bearing constraint**: the moment adapter-specific code (e.g. "if engine === 'x'") leaks into the CLI, studio server, or core project logic, the meta-layer premise is broken. Every adapter-specific branch belongs inside that adapter package.
- **ffmpeg is a hard dependency** for both single-engine (`-c copy` concat demuxer) and mixed-engine (`filter_complex` concat filter) export; the system should fail with a clear, actionable error (not a silent empty file) if ffmpeg isn't on `PATH`.
- **Headless browser recording correctness**: animations must be frozen (e.g. via an init script that pauses all CSS animation/transition play state) until fonts are confirmed loaded, then unfrozen, with the freeze duration trimmed as lead-in — otherwise every export has a few seconds of unstyled content at the start. This is not an edge case; it reproduces on every single render without the fix.
- **Verifying "is this actually animating"**: don't trust "the file was generated" as proof a renderer works. Verify with `ffprobe` (duration) and either a full `ffmpeg -f null -` decode pass or pixel-level sampling across a few timestamps (e.g. ImageMagick's `-format '%[fx:100*mean]'`) to confirm the frame content actually changes over time, especially for a second/native adapter where "static image dressed as a template" is an easy way to fool yourself.
- **Template metadata is data, not code**: keep it in a plain, human-editable file per template (YAML or JSON) validated against a schema at load time, not hardcoded in the registry — this is what makes "search templates by intent" and "reject a mislicensed template" possible without touching code per template.
- **LLM output contract**: define the exact structured format you expect back from the authoring agent (e.g. one fenced content-graph JSON block + one fenced HTML block per frame) up front, and parse defensively — this is the seam most likely to break silently if the agent's phrasing drifts.

## 8. Success Metrics

- A user with zero locally-installed coding-agent CLI and only an API key can go from a text prompt to a playable single-frame MP4 in one CLI command or one studio chat exchange.
- A 3-frame storyboard project exports as one MP4 whose `ffprobe`-reported duration matches the sum of per-frame durations within one frame, and decodes cleanly end to end with no corrupt-timestamp artifacts.
- Adding a second rendering adapter requires changes only inside that adapter's own package — zero diffs in `core`, `cli`, or the studio server files.
- Template search returns a relevant template in the top 3 results for at least 5 out of 5 manually-tried natural-language intents.

## 9. Open Questions

- The original README claims "21 templates" and describes the second (React-component) rendering engine as "planned, adapter not built yet" — but the live code shows a working second adapter (bridge mode + a native template) and 23 template directories on disk. Decide up front whether your clone's docs will describe *current code state* or *aspirational roadmap state* — mixing the two (as the original currently does) creates confusion about what's actually runnable.
- How much of the 14-coding-agent-backend list is actually worth reproducing versus just implementing the dispatch pattern (US-004) with 1-2 example backends? The original's list is broad but the underlying mechanism (child-process vs HTTP vs JSON-RPC dispatch) is the reusable part.
- Should the AI soundtrack/narration feature (background music + narration mixed into the export) be in scope for a first clone, or deferred entirely? It's a real, separable feature in the original but adds a third-party API dependency (MiniMax) that isn't core to the "HTML becomes video" premise.
- Does the clone need multi-agent-protocol support (JSON-RPC-over-stdio "ACP" agents), or is child-process + HTTP dispatch sufficient? ACP support is the most niche part of the runtime package.
