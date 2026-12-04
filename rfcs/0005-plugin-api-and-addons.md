# RFC 0005: Plugin API scope, listener modes, borrowing and add-ons

**Status:** Draft. Agreed in discussion with the project lead (2026-12-04);
not accepted yet.
**Topics:** 3 and 4 (plugins, events), 1a (where API calls run), 8
(external plugins), 11 (custom content, for behaviour pack scripts).
**Builds on:** [RFC 0001](0001-plugins.md), [RFC 0002](0002-core.md),
[RFC 0003](0003-region-api.md).

## Problem

The Go plugin API is the only way into the engine: vanilla systems, Go
plugins and, later, Bedrock add-ons all go through it. It needs three things
that no RFC decides yet:

1. **How far the API goes.** Server owners compare Helix with Paper.
2. **Server-wide plugins on a server of parallel regions.** A plugin such as
   an anti-cheat wants every block break in every region. The work for an
   event must still stay in the region where it happens, so a crowded region
   lags only itself.
3. **Bedrock add-ons.** Behaviour packs with scripts (the Script API) should
   run on Helix unchanged, with the same results as on BDS.

## Decisions

### 1. Scope: Paper as the checklist

- Every option Paper gives Java servers that can exist on Bedrock gets a
  Helix equivalent. More where Helix can do more because it is written from
  scratch.
- Paper is a list of features, not a design to copy. Helix keeps its own API
  style (`API_DESIGN.md`), and no Paper code or documentation text is used.
- Simple first: the common case is a line or two; the advanced options sit
  behind it.
- One API. Add-on support (decision 5) is a plugin like any other and uses
  only public API. If it needs something the API lacks, the API gets it, and
  Go plugins get it too.

### 2. Listener modes: where a listener is registered, not where it runs

A listener is registered once and runs where the event happens (RFC 0002,
decision 3). The same event and the same listener function can be
registered three ways:

| Mode | Registered for | Runs on | Can cancel or change the event | Plugin state |
|---|---|---|---|---|
| **Server-wide** (today's default) | every region | the event's region | yes | must be safe across regions; per-player data attached to the player needs no locks |
| **Scoped** | some worlds, regions or an area (filters, RFC 0001) | the event's region; other regions never call it | yes | as above |
| **Central** | every region | the global owner, from a queue | no (the region never waits) | one goroutine, in order, no locks |

- An anti-cheat cancels impossible actions with a server-wide listener (cheap
  checks, in the region) and does its heavy analysis with a central one (off
  the regions entirely).
- A central listener gets a copy of the event with its world, position,
  region and player. Copies are made only when a central listener exists, so
  the mode costs nothing unused (goal 6).

### 3. Borrowing regions

RFC 0003 rejects locking other regions and leaves "pausing two regions for
one call" (`server.Together`) as an open question until someone needs it.
Add-ons need it (decision 5), and plugins working across the server need it
too, so this RFC proposes it as a public primitive:

- `task.Borrow(fn)` runs `fn` with direct access to any region it touches.
  A region is borrowed the first time `fn` touches it: it stops at the end of
  its current tick and hands control over. All borrowed regions are released
  when `fn` returns. Regions `fn` never touches keep ticking.
- Callable from the global owner, a central listener, a background task or
  the script thread (decision 5). Never from a region: a region never waits
  (RFC 0003).
- **One borrow session at a time, server-wide.** This is what keeps it free
  of deadlocks (RFC 0003's reason for rejecting locks). Sessions are short:
  the watchdog limits them, as it limits scripts.
- While a session waits for a region, it keeps answering that region's
  requests (decision 5's before-events), so a region waiting for an answer is
  never stuck behind a borrower that wants it.
- The cost RFC 0003 warns about stays: a slow session delays the regions it
  borrowed. It never delays the others. Plugins use `Run`/`RunAt` first and
  borrow only when one step must see and change several regions at once.

### 4. Plugins on the global owner and on regions at once

The global owner (RFC 0002, decision 5) runs server-wide events and tasks
while regions tick. A plugin may listen on both. From the global owner it
reaches regions with `Run`/`RunAt` (messages) or `task.Borrow` (decision 3).

### 5. Bedrock add-ons (Script API)

- **Engine:** QuickJS, the engine BDS uses, from the same or the nearest
  upstream version that Mojang's copy started from, with Mojang's changes
  worked out clean-room (from BDS's behaviour, written up as notes) and
  applied. Run natively through cgo: BDS's speed and resources. No sandbox
  mode is planned.
- **Same results as BDS.** QuickJS's built-ins are its own C code and behave
  the same on any machine. The few that call the C library (the math
  functions, number to text and back, dates) use the same routines as BDS's
  Linux build, built into Helix, so every platform matches. Proven with
  test262 and a test add-on run on BDS and on Helix, diffed.
- **One script thread, as BDS:** add-ons run one after another. One thread
  however many add-ons there are; an idle add-on costs nothing.
- **Before-events** are central listeners that wait: the region's listener
  sends the event to the script thread and waits for the answer (cancel or
  changed fields). Scripts may only read the world there, as in BDS.
- **After-events, `system.run`, jobs** run on the script thread's own 20 TPS
  script tick, separate from the regions: a slow script tick runs late and
  never slows a region.
- **World access** from the script tick borrows regions (decision 3), so
  scripts read and write at full speed and see their own changes at once, as
  on BDS.
- **Watchdog** as BDS: slow-script warnings, stopping a script that hangs
  (QuickJS's interrupt handler), a memory limit per add-on.
- The `@minecraft/*` modules are bindings onto the plugin API. Their public
  type definitions and documentation define what to build.

## Changes to earlier decisions

These need the project lead's acceptance with this RFC:

- **RFC 0003, decision 4 and "Alternatives considered":** locking other
  regions was rejected. Decision 3 here adds borrowing as an explicit,
  single-session escape hatch; messages stay the default.
- **API_DESIGN.md topic 8** plans external plugins on a WASM host with
  sandboxing. Add-ons run on native QuickJS instead; WASM plugins for other
  languages stay open.
- **API_DESIGN.md topic 11** says custom content uses Helix's own system, not
  Bedrock behaviour packs. Behaviour pack scripts become supported; whether
  their JSON content (custom blocks, items, entities) is too is still open.

## Open questions

- Whether the script thread's QuickJS has one runtime with a context per
  add-on (what BDS appears to do) or a runtime each.
- BDS's exact order inside the tick for before-events, after-events and
  `system.run`, and its watchdog limits (to be read from BDS).
- Exact names: `task.Borrow`, how a listener asks for central mode.
- Benchmarks: a busy event (player movement) with real add-ons, on BDS and
  on Helix.

## Alternatives considered

- **QuickJS in WASM** (wazero or wasmtime): crash isolation, but slower
  JavaScript, and the lead does not need a sandbox. Kept possible: the
  bindings sit behind a small interface.
- **A worker pool running add-ons in parallel:** more throughput, but more
  work to keep BDS's order. Rejected for now; possible later without
  changing how add-ons behave.
- **A thread per add-on:** too many threads. Rejected.
- **A Go JavaScript engine (goja):** a different engine, so different
  results. Rejected.
- **Several borrow sessions at once with back-off:** more parallel, but
  complex and can spin under load. Rejected for one session at a time.
