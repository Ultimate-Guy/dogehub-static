# dogehub-static: why "later tabs" partially load and spin forever

**Scope.** Static analysis of this repo (`Ultimate-Guy/dogehub-static` @ `04de23d`, an instrumentation/rebrand of `xenonsan/dogeub_static`) plus browser harness runs (headless Chromium via `puppeteer-core` + `@sparticuz/chromium`, local `wisp-js` relay, local targets). Goal: explain the reported symptom — *after the first tab works, subsequent tabs load partially and their tab spinner never stops*.

## TL;DR

The symptom is not a single bug in one place; it is the compounding effect of three design choices in this build's viewer/SW/transport stack, all of which converge on the same end state — **an iframe whose `load` event never fires and a tab whose `isLoading` is never cleared** ("spinner forever", "partially loaded"):

1. **The tab spinner is driven purely by the iframe `load` event, and `isLoading` is set on every URL change and only cleared in the `load` handler** (`chunks/DBPK3IxI.js`, Viewer `Es`). Any request that never completes inside the frame (a hung subresource, a wisp stream that is never closed, a retried port) leaves `isLoading: true` forever. Unlike a browser tab, there is no timeout, no error surface for partial loads, and the 50 ms poller only special-cases the UV error page.
2. **The shared wisp transport (`x/a.mjs` libcurl.js 0.7.4) has no recovery for a wisp WebSocket that hangs or dies silently, and its flow-control has a concrete stall path for large/streamed responses.** One `HTTPSession` (in the shared bare-mux worker) serves every tab with `host_conn_limit = 6`; streams block upload once their per-stream `buffer_size` hits 0 and only unblock on a `CONTINUE` packet from the wisp server, and a wisp that simply stops answering leaves `fetch()` pending forever (no client-side timeout). A slow or stalled first tab therefore makes later tabs to the same host queue with no error surface — "the first page worked, the next ones don't" is the expected failure shape.
3. **The service workers keep process-scoped state (config, cookie store, bare-mux port) and have no keepalive/rebuild path**, so after Chrome's ~30 s idle SW termination the first requests from a *later* tab hit a cold worker that must re-read config from IDB and re-acquire a bare-mux MessagePort from the page (`clients.matchAll` → `getPort`, 1 s timeout with unbounded retry). Scramjet's upstream docs prescribe a 15 s keepalive ping for exactly this; this build has none (`grep keepalive z/b.js` → 0 hits).

Below is the evidence, in the order a request from a later tab flows.

---

## 1. App layer: the spinner is only cleared by `load`

`chunks/DBPK3IxI.js` (deobfuscated at `/tmp/deob/out_DBPK3IxI/deobfuscated.js`):

- Tab store `R`: `updateUrl(tabId, url)` sets `isLoading: url !== "tabs://new"` (lines ~118–124). `goBack` / `goForward` also set `isLoading: true`. Only `setLoading(tabId,false)` clears it.
- Viewer `Es` (~lines 5571–5770):
  - `wispStatus` comes from the tab store; `"init"` → "Finding a Wisp server to route your request…" spinner; `true` → mounts the iframe; `false` → error component `<Rs/>`. The iframe is only rendered when `wispStatus === true`, and all tab iframes stay mounted (`opacity-0` for inactive tabs).
  - Each iframe gets a `load` listener: `aM` calls `setLoading(tab.id, false)`, then if the document contains `#errorTrace-wrapper` or `#uvHostname` (UV's error page) it does `location.replace(tab.url)`; `aN` syncs `title`/url from the frame.
  - A `setInterval(…, 50)` re-checks every mounted iframe for the UV error markers and calls `location.replace` again; a `setInterval(…, 500)` syncs `iframeUrls`.
  - **There is no timeout on `isLoading`.** If the iframe never fires `load`, the tab icon keeps the `animate-spin` class (`_Component5 … animate-spin` in `_Component20` tabs bar, ~line 294).

What "partially loaded" means concretely: the document HTML arrived (so the user sees content), but some subresource (`<img>`, script, font, XHR) is still pending or stalled. Per the HTML spec the iframe `load` event waits for all subresources, so the document can be visually complete while `isLoading` stays `true`. **Verified in harness** (`drive17.mjs` against `harness4.mjs` route `/hang` = HTML with `<img src="/never.png">` where the server never answers): after 8 s the frame is `document.readyState: "interactive"`, `document.title: "HangPage"`, body text "HangPage", image `{complete:false, naturalWidth:0}`, and the app still shows **2 `svg.animate-spin` elements** (the viewport overlay spinner and the tab-bar icon spinner) with tab label "HangPage". That is a literal reproduction of "partially loaded and spinner never stops" for any stalled request — the app has no way to distinguish this from "still loading".

The 50 ms poller makes this worse in one specific case: because `location.replace(tab.url)` is issued on *any* document containing `#uvHostname`, a UV error page (e.g. a single subresource failed with a 500 produced by the SW's error path) will cause the tab to re-navigate to the same URL repeatedly; if the failure is deterministic (wisp dead), this is an infinite reload loop with a spinner.

There is a second, smaller trigger in the same component: `wispStatus` starts as `null`. If the boot effect dies before `setWispStatus(true)` (see §3), the viewer shows the "init" spinner forever (no iframe is ever created, so no `load` can fire). That is the literal "spins forever and nothing loads" state; the sticky-`isLoading` state is "page content visible, spinner forever".

## 2. Transport layer: one wisp WebSocket for everything, no recovery, flow-control deadlock

`x/a.mjs` is libcurl.js 0.7.4 + wasm, exposing `LibcurlClient` (the default export `x/a.mjs` is the bare-mux `BareTransport`). Two classes matter:

- `WispConnection` (line ~5169): one instance per wisp URL, stored in the module-level `_wisp_connections[real_url]`. `connect_ws()` opens `new WebSocket(this.wisp_url)` and **never reconnects**: on `close`/`error` it calls `on_ws_close()`, which marks `connected = false` and closes all active streams with code 3, then dispatches `close`. `WispWebSocket.init_connection()` deletes the dead connection from `_wisp_connections` on close/error, so the *next* WispWebSocket creates a new one — but libcurl.js's libcurl-wasm SOCKFS peers each hold a `new WispWebSocket(url)` per TCP connection (`WispWebSocket` is passed to the wasm module via `set_websocket`), not one per tab. A dead connection therefore fails every stream that was open on it (each gets a close event, each fetch rejects), and a new connection is created on the next new stream.
- `WispStream.send()` (line ~5143) and flow control:

  ```js
  send(data) {
    if (this.buffer_size > 0 || !this.open || this.stream_type === 2) { … ws.send(packet); this.buffer_size--; }
    else { this.send_buffer.push(data); }
  }
  continue_received(buffer_size) {
    this.buffer_size = buffer_size;
    while (this.buffer_size > 0 && this.send_buffer.length > 0) this.send(this.send_buffer.shift());
  }
  ```

  `buffer_size` starts as `null` (`WispConnection.max_buffer_size` is only set when the server's stream-0 `CONTINUE` arrives; on wisp v1 that initial `CONTINUE` carries `send_buffer_size = 128` and is processed before the connection's `open` event, so a normally opened stream gets 128). Server side (`wisp-js` `ServerStream.ws_to_tcp`, lines ~68–90) then only sends a per-stream `CONTINUE` after `options.send_buffer_size / 2` = **64** sent packets to TCP. So:
  - If the first message is not a stream-0 `CONTINUE` (e.g. a wisp v2 `INFO` packet), `buffer_size` stays `null`: `null > 0` is false, so the first `send()` on each stream goes to `send_buffer` (it gets flushed only when `continue_received` is called with a numeric value).
  - Each stream can queue upload data only until the server has drained 64 packets; a slow-draining server (or a large POST/upload, e.g. a web app's telemetry or media) stalls that stream with no timeout. `put_data` on the server closes with `ConnThrottled` only when the *server's* queue overflows (`send_buffer_size` default 128), and the client has no equivalent guard.
  - `WispConnection.on_ws_msg` dispatches `close_stream` only for a `CLOSE` packet; a wisp server that simply stops answering (common on free/public wisps, rate limiting, or a proxy in the middle) leaves streams and their `fetch()` promises **pending forever** — no client-side timeout exists in `HTTPSession.request_async` (there is no `CURLOPT_TIMEOUT`/`CONNECTTIMEOUT` in the options it sets; only the abort signal from the caller).

- `HTTPSession` constructor calls `this.set_connections(50, 40, 6)` (line ~5755) → `_session_set_options(session, connections_limit=50, cache_limit=40, host_conn_limit=6)`: **at most 6 concurrent connections per destination host** (50 total, 40 cached). Every tab's requests go through the one wasm `HTTPSession` in the SharedWorker (`y/a.js`, "bare-mux-worker"). So **the second and later tabs compete with the first tab for 6 connections per host**; if the first tab holds slow connections to the target host (long-poll, streaming, hung image), later tabs' requests to the same host queue behind them with no visible error. That is exactly "later tabs partially load".

- The SharedWorker `y/a.js` is the single `BareTransport` for the whole origin (`bare-mux` singleton, logs "Creating SingletonBox" once per page). `setTransport()` (called from the boot effect, §3) is the only place the transport's wisp URL is configured; it calls `az.setTransport(aA, [{wisp: url}])` where `aA = new URL('./x/a.mjs').pathname` and the bare-mux `sendMessage('set', …)` sets the manual transport code `const { default: BareTransport } = await import("…/x/a.mjs"); return [BareTransport, "…"]`. If `setTransport` is never reached or throws, `y/a.js` has `o = null` and every fetch returns a "there are no bare clients" error (page shows UV's error page → the 50 ms poller's `location.replace` loop).

## 3. Boot sequence: `wispStatus` and `setTransport` are set by one effect that can be aborted mid-flight

`chunks/DBPK3IxI.js` boot effect (deobfuscated `out_DBPK3IxI` lines ~6310–6400, the `$s()` function near the bottom):

```js
useEffect(() => {
  let cancelled = false;
  (async () => {
    if (!window.scr) { load ./z/b.js; }
    const { ScramjetController } = $scramjetLoadController();
    window.scr = new ScramjetController({ prefix:'/k/', files:{ wasm: './z/a.w', all:'./z/b.js', sync:'./z/c.js' }, codec });
    window.scr.init();
    for (const sw of [{path:'./sw.js', scope:'./q/r/'}, {path:'./s_sw.js', scope:'./k/'}])
      await navigator.serviceWorker.register(sw.path, sw.scope ? { scope: sw.scope } : undefined);
    const transport = new BareMuxConnection('./y/a.js');
    setWispStatus('init');
    let found = null;
    if (!options.wServer) found = await probeWisp();     // ve(): neurons/synapses probe; 2.5 s per URL
    const wisp = options.wServer || found;
    setWispStatus(!!wisp);
    if (!wisp) { /* 30 s retry loop */ return; }
    await transport.setTransport('./x/a.mjs', [{ wisp }]);
  })();
  return () => { cancelled = true; };
}, [options.wServer]);
```

Points that matter for "later tabs":

- `options.wServer` is hydrated asynchronously. `OptionsProvider` (`Ns`) does `useState(defaultOptions)` then `useEffect(() => { loadOptions().then(setOptions) }, [])`; `loadOptions()` reads IndexedDB `dub-opt`/`kv` first and **deletes the `localStorage` "options" copy after the first successful IDB save** (`CQRFESJb.js` `k()`: if IDB has options, `u = i; localStorage.removeItem("options"); return i`). So on a returning visit the first render has `wServer: undefined` (or a default), and the boot effect runs once with that, then **runs again** when the hydrated `options.wServer` changes, because the dependency array is `[options.wServer]`.
- Every run re-executes: `window.scr.init()` (a second ScramjetController on the same page), `navigator.serviceWorker.register(...)` for both SWs again, `new BareMuxConnection('./y/a.js')` with `setTransport(...)` again, and `setWispStatus('init')` → probe → `setWispStatus(!!wisp)`. The cleanup sets a local flag `au = true` (the upstream `xenonsan` build's cleanup is a no-op `() => {}`), but `au` is checked **only inside the 30 s retry loop** (`for (; !au;) { await sleep(30000); if (au) return; … }`) — not after the initial `await ve()` probe and not after the initial `await setTransport(...)`. So the first (unhydrated) run is not effectively cancelled: it still probes the network (`ve()` → fetch neuron/synapses → WebSocket probes), still calls `setWispStatus`, and still calls `setTransport` with the probed wisp. Both runs race. (With `initialState = ag()` = `localStorage["options"]`, which is empty after the first IDB migration, the unhydrated state has `wServer: undefined` → first run always takes the probe path; the hydrated run then takes the `options.wServer` path.)
  - Consequence A: if the second run has `wServer` from options and the first run's probe is slow (2.5 s per wisp host, several hosts), `setWispStatus('init')` from the second run can be set *after* the first run already set `true` from the probe, flickering the viewer back to the spinner and unmounting/remounting iframes (`wispStatus` gates the iframe render). Remounting iframes during load = loads "partially" (a fresh navigation each time).
  - Consequence B: two `setTransport` calls with different `{wisp}` values race in the SharedWorker. If the probe finishes after the hydrated run's `setTransport(configured)`, the stale run calls `setTransport(probed)` and the session ends up on a **probed public wisp instead of the configured one**, and bare-mux `set` replaces `o` wholesale so in-flight fetches on the previous transport are dropped.
  - Consequence C: `setWispStatus(true)` is called **before** `await transport.setTransport(...)` resolves. The iframe mounts and starts fetching while the transport is not yet set → `y/a.js` throws "there are no bare clients" → SW returns UV error page or Scramjet 500 → the 50 ms poller sees `#uvHostname` and calls `location.replace(tab.url)` in a loop. With one tab this window is small; with `wispStatus` flicker from the double effect it repeats per tab.

- The probe (`ve()`) itself is a side effect: it opens `new WebSocket(wss://host/connection/)` for each candidate wisp, closes on open, 2.5 s timeout each. Those WebSockets are separate from the libcurl transport's WebSocket, so they add load to the wisp server at exactly the moment tabs start loading. (In the harness they also counted as `/connection/` upgrades: 9 in one run.)

- `setWispStatus(false)` + 30 s retry loop: if the first probe fails (e.g. the public wisp list is stale), every tab shows the `<Rs/>` error; the retry loop re-runs `ve()` every 30 s and on success calls `setTransport` then `setWispStatus(true)`. The `au` flag is checked in the loop, but a cancelled first run that already completed its probe can still flip `wispStatus`/`setTransport` after the hydrated run.

## 4. Service workers: process-scoped state, no keepalive, self-interception

- **UV SW (`sw.js` → `q/c.js` + `q/e.js` + `q/d.js`, scope `/q/r/`)**: `sw.js` calls `importScripts("q/c.js"), importScripts("q/e.js"), importScripts("q/d.js")`. `q/e.js` derives `basePath` from `document.currentScript?.src` when a document exists; in the worker (`document` is undefined) it falls back to `location.pathname` ending in `/sw.js`/`/s_sw.js`. `q/d.js` is UV 3.2.7's `UVServiceWorker`: it constructs `new ultraviolet.BareClient` at module scope; per request it does `this.bareClient.fetch(o, …)`. `BareClient` (bare-mux) in a SW calls `d()` = `self.clients.matchAll({type:'window', includeUncontrolled:true})` and asks each window for a `getPort` MessagePort, racing each client's ping (1.5 s) and the whole batch against a 1 s timeout, and on timeout **retries `d()` with no cap** (page-side equivalents in `q/b.js`, `q/c.js`, and `Ip()` in `c-V_qYdP.js`). If no window answers — e.g. every window is frozen/backgrounded, or a tab's main thread is busy in a long task — the retry loop continues and the `fetch` promise **never resolves**; there is no timeout on `respondWith`, so the network request hangs (browser-level SW timeouts are minutes). The tab spinner stays on. In a multi-tab scenario where one tab is loading a heavy page (main thread busy parsing/rewriting), its `getPort` reply can be delayed past 1 s → the SW logs "failed to get a bare-mux SharedWorker MessagePort within 1s, retrying" and retries — each retry is another 1 s. That is a plausible "later tab spins for a long time" path.

- **Scramjet SW (`s_sw.js` → `z/b.js`, scope `/k/`)**: `s_sw.js` does `importScripts('z/b.js'); const { ScramjetServiceWorker } = $scramjetLoadWorker(); const scramjet = new ScramjetServiceWorker;` then `handleRequest` = `await scramjet.loadConfig(); scramjet.route(e) ? scramjet.fetch(e) : fetch(e.request)`. Inside `z/b.js` module 7510:
  - `loadConfig()` reads the `$scramjet` IndexedDB `config` store (`this.config = await c.get("config","config")`), and `route({request})` then compares `c.url.startsWith(location.origin + this.config.prefix)`. If the IDB read returns null (e.g. first visit before any controller has written config, or a fresh profile), `route` throws on `this.config.prefix`, `handleRequest` rejects inside `respondWith` → browser network error → blank/error iframe. Config and cookie jar are kept in SW module scope; Chrome terminates an idle SW after ~30 s, so the first `/k/...` request from a later tab after a quiet period hits a cold worker and re-reads IDB. (Upstream ProxDocs calls out the related "idle service worker bug" — the worker keeps its routing table in module scope and a cold worker cannot route until the handshake; it prescribes a 15 s `keepalive` string ping. This build has **no keepalive**: `grep -c keepalive z/b.js` → 0.)
  - `handleFetch` (module 5790, exports `Pf`) for a normal navigation: builds headers from the incoming request, sets `Sec-Fetch-Dest`/`Mode` based on destination and referrer analysis (calls `self.clients.matchAll({type:'window'})` and `(0,i.Yq)(D)` to look up the referrer chain, and dispatches `scramjet$type:"cookie"` messages to a FakeServiceWorker via `dispatch`/`syncPool` — that `syncPool` is only for nested fake SWs, not the main request path), then fetches the target through `this.client.fetch(credentials:"omit", redirect:"manual")`. `this.client` is `new i.Ay()` — bare-mux `BareClient` constructed in the SW constructor at module load (`constructor() { this.client = new i.Ay(); (async () => { let c = await IDB("$scramjet",1); let m = await c.get("cookies","cookies"); m && cookieStore.load(m); })(); … }`). So the request path goes through the **same bare-mux SW→page port acquisition** as UV: `BareClient.sendMessage` → `createChannel` → `d()` = `clients.matchAll({type:"window", includeUncontrolled:true})` → for each client `postMessage({type:"getPort",...}, [port])` + ping with 1.5 s timeout → `Promise.race([Promise.any(...), 1 s timeout])`, with `catch → retry d()` on timeout and a hard throw ("All clients returned an invalid MessagePort.") if every client rejects. No cap on the retry.
  - `handleFetch`'s referrer analysis calls `self.clients.matchAll({type:'window'})` for *each* iframe navigation; with many tabs `matchAll` returns all windows and the `for (; D;)` loop walks the referrer chain. Not a hang by itself, but adds latency per navigation proportional to open tabs.

- Both SWs are registered only after `window.scr` is created and `window.scr.init()` returns, inside the boot effect: `navigator.serviceWorker.register('./sw.js', {scope: './q/r/'})` and `navigator.serviceWorker.register('./s_sw.js', {scope: './k/'})`, where every URL is built with `new URL(relative, location.href)` so it is resolved against the page URL. A SW registered from `./sw.js` may control `./q/r/` (same directory or below). This is subpath-safe (on `https://user.github.io/dogehub-static/index.svg`, `./sw.js` → `/dogehub-static/sw.js`, scope → `/dogehub-static/q/r/`). The Scramjet `prefix` (`new URL('./k/', location.href).pathname` → `/dogehub-static/k/`) and asset paths (`./z/a.w`, `./z/b.js`, `./z/c.js`, `./x/a.mjs`, `./y/a.js`) are likewise resolved relative to the page. No subpath defect found here.
  - Note that the prefix is a *path*, and `ScramjetController`/`route()` compare `c.url.startsWith(location.origin + this.config.prefix)` — consistent with a subpath. UV's `__uv$config` derives `basePath` in the SW from `location.pathname` (`/dogehub-static/sw.js` → `/dogehub-static`) or, in a document, from `document.currentScript.src` — also subpath-safe.

## 5. What was verified in the harness (and what was not)

Harness: `harness4.mjs` — HTTPS static site on `https://127.0.0.1:8443` (same origin for SWs), wisp at `wss://127.0.0.1:8443/wisp/` and `/connection/`, target at `http://127.0.0.1:9090`; headless Chromium with `--ignore-certificate-errors`, request interception to stub external fonts/gtag/CDNs; `localStorage.options` either preset with `wServer` or empty with options seeded in IDB `dub-opt` to exercise the probe path (encrypted `synapses.js` payload containing `127.0.0.1:8443`, decrypted with the app's PBKDF2 passphrase).

| Scenario | Result |
|---|---|
| Healthy wisp, 1 tab, UV | frame `readyState: complete`, title "Target Home", images 1/1, `slowLoaded: true` (delayed script executed) |
| Healthy wisp, 2 internal tabs (heavy 30-image page ×2) | both frames complete, images all loaded, spinner cleared on both |
| Healthy wisp, 4 top-level app pages opened simultaneously and navigated immediately | all 4 frames complete |
| Healthy wisp, top-level P2 independent of P1 | P1 unaffected, P2 complete |
| Scramjet route (`prType:'scr'`), 1 internal tab + top-level P2 | `/k/…` frame complete, title read via same-origin frame, Page2 complete |
| Wisp discovered via encrypted `synapses.js` probe (`options.wServer` empty) | probe decrypts, WebSocket probe opens, frame complete |
| Returning user: localStorage empty, options only in IDB (double-run boot effect) | `pageerror: Unable to get bare-mux workerPath from localStorage` logged once during boot (bare-mux `createChannel()` retry path after a ping timeout; `localStorage["bare-mux-path"]` is unset in this fresh-profile flow), frame still ends up complete in this fast local case |
| Target with a never-responding image (`/hang`) | **Reproduced the syndrome**: frame `readyState: interactive`, title/body "HangPage" visible, `<img>` `complete:false`, 2 `animate-spin` icons still shown after 8 s → iframe `load` never fires → `isLoading` stays true |

Not reproduced locally: the full symptom on a *healthy* wisp. That points to the trigger being in the transport/wisp path (public wisp latency/timeouts/stream limits, or the SW idle/port-acquisition races above), which the local loopback harness cannot reproduce: local wisp has no latency, no stream limit, no connection dropping, and the SW is never idled during a 10 s test.

## 6. Recommendations (ordered by expected impact for "later tabs")

1. **Call `setWispStatus(true)` only after `await setTransport(...)` succeeds** (today it is set *before* the transport is configured), and make the boot effect idempotent/guarded so the pre-hydration run cannot race the hydrated run. Simplest fix: wait for options hydration before booting (e.g. render the app only after `loadOptions()` resolves, or key the effect on a `hydrated` flag), and check `cancelled` after every `await` (probe, register, setTransport).
2. **Add a per-tab loading timeout** (e.g. 15–20 s) that clears `isLoading` and shows a retry rather than spinning forever; treat "DOM content loaded" as progress. This alone turns "spins forever" into a usable error surface.
3. **Add a timeout + abort to the SW→page bare-mux port acquisition** (cap retries), and **add a keepalive ping** to the Scramjet SW (string message every 15 s, as ProxDocs requires) and await controller readiness (`await window.scr.init()` / `controller.wait()` if the controller exposes it) before creating frames.
4. **Give libcurl.js a request timeout** (e.g. `CURLOPT_TIMEOUT`/low-speed abort) and a stalled-stream watchdog so a hung wisp stream rejects instead of pending forever; consider raising `host_conn_limit` (currently 6) or giving each tab its own libcurl session/connection pool so a slow tab does not starve later tabs to the same host.
5. **Avoid `location.replace` on UV error pages in the 50 ms poller** for errors that are not the SW's own error page (the `#uvHostname` check matches every UV error, including transient 500s), or add backoff, to prevent reload loops.

---

## Testing gaps / confidence

- The "later tabs" symptom was **not reproduced** on a healthy local wisp (see table). The app-level and transport-level mechanisms above are static-analysis findings plus one harness-verified mechanism (hung subresource → iframe `load` gated → `isLoading` stays true, reproduced in `drive17.mjs`). Confidence that they contribute to the reported behavior is high; confidence about which one dominates in the user's network is medium.
- The strongest single suspect for *later* tabs specifically is the shared `HTTPSession` with `host_conn_limit=6` plus no request timeout (§2), combined with the sticky-`isLoading` design (§1). A slow first tab monopolizing per-host connections makes later tabs to the same host queue indefinitely with no error surface. Second suspect: bare-mux SW→page port acquisition retry loop with no cap when a tab's main thread is busy.
- To reproduce faithfully one would need a wisp relay with injected latency/drops or stream limits, and a long enough test for Chrome to idle-terminate the service workers (>30 s). That was not exercised in this harness; the local wisp has no latency/limits and tests ran ~10 s each.


---

## Appendix: file map used for this analysis

- `chunks/DBPK3IxI.js` — app shell (`ThemedApp`), tab store `R`, Viewer `Es`, boot effect `$s()`, wisp probe `ve()`, license `la()`, routes. Deobfuscated: `/tmp/deob/out_DBPK3IxI/deobfuscated.js`.
- `chunks/CQRFESJb.js` — options persistence (`localStorage "options"` + IDB `dub-opt`/`kv`), modulepreload helper. Deobfuscated: `/tmp/deob/out_CQRFESJb/deobfuscated.js`.
- `chunks/c-V_qYdP.js` — React runtime + bare-mux page side (`u4` connection, `Ip()` getPort retry, `WD`), lucide icons. (grepped)
- `sw.js`, `q/c.js` (ultraviolet bundle), `q/e.js` (`__uv$config`, basePath, XOR codec), `q/d.js` (UVServiceWorker 3.2.7).
- `s_sw.js`, `z/b.js` (Scramjet worker bundle, `$scramjetLoadWorker`, `ScramjetServiceWorker`, syncPool, `handleFetch`), `z/c.js` (sync wasm shim), `z/a.w` (wasm).
- `y/a.js` — bare-mux SharedWorker (`BareTransport` host; "there are no bare clients").
- `x/a.mjs` — libcurl.js 0.7.4 + wasm; `WispConnection`/`WispStream`/`WispWebSocket`, `HTTPSession.set_connections(50,40,6)`, `LibcurlClient`.
- `loadersw.js` — separate `/game/<id>/<path>` game-cache SW (not part of this flow).
