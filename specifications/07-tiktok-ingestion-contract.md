# Clean-Room Specification 07: TikTok Live Ingestion Pipeline & Event Schema

- **Spec ID**: `SPEC-07`
- **Subsystem**: `TIKTOK_EVENT_PIPELINE`
- **Authoritative Proof**: `CLM-11`, `CLM-07` (validation rules cross-referenced in §2), `reports/09-tiktok-event-pipeline.md`, Evidence `ev_bfd34b626776bfe9e3f68dc3ef153b32c064bafa39fbce11adebb2ec7d3db0c8` (`0x060002c9`, `0x060007b3`, `0x06000300`, `0x060007b9`, `0x0600028f`, `0x06000295`, `0x0600025b`..`0x0600025d`, `0x060002d2`, `0x0600080b`)

## 1. Type Surface (CONFIRMED)

Four analyzed types carry the whole ingestion pipeline. All extend `System.Object` (`0x01000013`) except the exception (`0x01000021`). Type flags `1048832` (public, beforefieldinit, sealed for the record types).

| TypeDef | Full Name | Fields | Methods (MethodDef rows) | Count |
|---|---|---|---|---:|
| `0x02000047` | `GGTT.EmbeddedScriptDocument` | 298–303 | `0x06000247`–`0x0600025f` (583–607) | 25 |
| `0x02000049` | `GGTT.EmbeddedScript` | 310–311 | `0x0600027b`–`0x0600028a` (635–650) | 16 |
| `0x0200004a` | `GGTT.EmbeddedScriptException` | 312 | `0x0600028b`–`0x0600028c` (651–652) | 2 |
| `0x0200004b` | `GGTT.EmbeddedScriptLoader` | 313–325 | `0x0600028d`–`0x06000297` (653–663) | 11 |

Total **54 MethodDefs**, coverage `complete-within-view`, `source_coverage.state = complete`. `EmbeddedScript` is an immutable record `(Code, Hash)`; `ToString` emits via the `#US` fragments `"EmbeddedScript"` (`0x7000307c`), `"Code = "` (`0x7000309a`), `", Hash = "` (`0x700030aa`).

## 2. Four-Stage Lifecycle

### Stage 1 — WebView2 Initialization (`0x060002c9` / `0x060007b3 MoveNext`)
1. Create the profile directory under a per-account `userDataFolder`, then `EnsureCoreWebView2Async(userDataFolder)`.
2. Navigate to `"about:blank"`, then enable `IsScriptEnabled = true`.
3. Emit the stage log line `InitBrowser_TT` in the documented format before returning to the caller.
4. `MoveNext` (`0x060007b3`) is the compiler async state machine for the call at `0x060002c9`; both belong to `Google_Tiktok_Form`. Treat initialisation as a single awaitable step whose continuation drives Stage 2.

### Stage 2 — Script Acquisition & Validation (`0x0600028f` `GetAsync`, `0x06000295` `Validate`)
`EmbeddedScriptLoader.GetAsync` — `il_size 267`, `instruction_count 92`, `decoded 92`, `truncated 0`, 1 exception region:
1. Take an exclusive `Monitor` gate over the loader instance for the duration of the fetch (never two concurrent fetches inside one process).
2. Perform the HTTP request and hand the raw response to `Validate`.
3. Return the immutable `EmbeddedScript(Code, Hash)`; on any failure throw `EmbeddedScriptException`.

`EmbeddedScriptLoader.Validate` — `il_size 336`, `instruction_count 123`, `decoded 123`, `truncated 0`, 1 exception region. Its seven rules (1 MB ceiling, BOM trim, MIME allowlist, null-byte rejection, denial detection, structural JS token checks, SHA-256 fingerprint) are frozen in **SPEC-06 §1** and are not restated here. Two facts measured in this audit tighten SPEC-06 §1 and must be honoured:

- **Denial sentinels are three, not two**: `"error"` (`0x700030be`), `"no-data"` (`0x700030ca`), `"denied"` (`0x70003102`). Any exact match, or a response matching `\A[a-fA-F0-9]{32}\z` (`0x700030da`), throws with message `"Máy chủ từ chối cấp mã GG. Hãy kiểm tra tài khoản, quyền sử dụng và kết nối lại GGTT."` (`0x70003110`).
- **Format-error message** for a payload that passed the sentinel check but failed the structural checks: `"Máy chủ trả mã GG không đúng định dạng hoặc nội dung không đầy đủ. Hãy thử lại hoặc liên hệ hỗ trợ."` (`0x70003353`), preceded by the literal `"response"` (`0x70003341`) used as the local/parameter label.

### Stage 3 — Document Bootstrap & Script Injection (`0x0600025b`, `0x0600025c`)
`EmbeddedScriptDocument.Bootstrap` — `il_size 66`, `instruction_count 33`: builds the **liveness probe** script and evaluates it in the page. The probe returns one of four states and is the only writer of the initial `ready` state. Assembled from `#US` fragments (`0x70002994` `" { "`, `0x700029da`..`0x70002b7b`), the executed JS is exactly:

```js
(() => {if(location.href.split('#')[0]!=="<page-url>")return 'stale';
const old=window.__ggttEmbeddedCode;
if(old&&['executing','installed','failed'].includes(old.state))return old.state;
window.__ggttEmbeddedCode={token:<token>,state:'ready'};return 'ready';})()
```

- Redirect check first (`location.href` minus fragment must equal the expected page URL) → `'stale'`.
- Existing non-`ready` state is preserved (idempotent re-entry; a Repeat call cannot downgrade `executing`/`installed`/`failed`).
- Otherwise set a fresh `{token, state:'ready'}` object.

`EmbeddedScriptDocument.Inject` — `il_size 64`, `instruction_count 36`: **token-gated** injection. Gate script (`0x70002bc3`..`0x70002c48`):

```js
if(!window.__ggttEmbeddedCode||window.__ggttEmbeddedCode.token!==<token>||window.__ggttEmbeddedCode.state!=='ready')
  throw new Error('GGTT_EMBED_STALE');
window.__ggttEmbeddedCode.state='executing';
```

- Three-way conjunct: object presence, exact token equality, `state === 'ready'`. Any miss throws the literal `GGTT_EMBED_STALE` and leaves state untouched.
- On pass, transition to `'executing'`, then execute the fetched script body.
- Script body is wrapped by `Inject` with the header comment `"// --- MÃ BÓC TÁCH NGUYÊN BẢN TỪ JQSVN.COM ---"` and a tail (`0x70002d47`, `0x70002dce`) that flips to installed and reports back:

```js
;window.__ggttEmbeddedCode.state='installed';({ggttEmbeddedReady:<n>});
```

- `"ggttEmbeddedReady"` (`0x70002dd6`) is the acknowledgement property name consumed in Stage 4.
- Failure path (`0x70002dfa`, `0x70002e48`) is **optional-chained** so it cannot mutate a foreign page context:

```js
if(window.__ggttEmbeddedCode?.token===<token>)window.__ggttEmbeddedCode.state='failed';
```

### Stage 4 — Acknowledgement (`0x0600025d`, `0x060002d2` / `0x0600080b MoveNext`)
`EmbeddedScriptDocument.Acknowledged` — `il_size 95`, `instruction_count 40`, **2 exception regions**:
1. `JsonDocument.Parse` the inbound `WebMessageReceived` payload string.
2. `GetProperty("ggttEmbeddedReady")` (`0x70002dd6`); success only when the property is present, so a bare `{...}` without the key is a rejection, not an error.
3. `0x060002d2` `webView21_WebMessageReceived_1` (+ `0x0600080b MoveNext`) is the WinForms handler that routes every page message into this acknowledgement check; unparseable payloads are discarded, never fatal.

### Stage 4 state machine summary (CONFIRMED literals)

| From | Event | To |
|---|---|---|
| (absent) | Bootstrap on matching URL | `ready` |
| (absent) | Bootstrap on mismatched URL | (absent, probe returns `'stale'`) |
| `ready` | Inject with matching token | `executing` |
| `executing` | injected script tail | `installed` |
| `ready`/`executing` | Fail with matching token | `failed` |
| any non-`ready` | Bootstrap | unchanged (idempotent) |

No transition exists out of `failed` except a fresh Bootstrap after page navigation resets the object. Minimum gate for any injection is `state==='ready'` **and** token equality; there is no path that injects into `installed` or `failed`.

## 3. Event JSON Schema (`TikTokGiftEvent`)

The deserializer contract (CLM-11) accepts a flat JSON object. Draft-07 equivalent:

| Property | Type | Constraint | Required |
|---|---|---|---|
| `type` | string | enum `gift`, `comment`, `like`, `member`, `room_status` | yes |
| `giftId` | string | — | yes |
| `giftName` | string | — | yes |
| `diamondCount` | integer | `minimum: 1` | yes |
| `userId` | string | — | yes |
| `nickname` | string | — | yes |
| `timestamp` | integer | — | yes |
| `quantity` | integer | `minimum: 1`, default `1` | no |
| `comboCount` | integer | `minimum: 1`, default `1` | no |
| `comboId` | string | — | no |
| `isComboFinished` | boolean | default `false` | no |
| `secUid` | string | — | no |
| `avatar` | string | `format: uri` | no |

Deduplication (CLM-11): maintain a sliding buffer keyed on `message_id` **and** `combo_id`; a `(message_id, combo_id)` pair already present is dropped before scoring, preventing double-count on reconnect. `combo_id` empty/absent means a non-combo gift and is scored per event.

### 3.1. Conformance vectors (must reproduce exactly)

Vector 1 — single Rose, combo complete:
```json
{"type":"gift","giftId":"5655","giftName":"Rose","diamondCount":1,"quantity":1,"comboCount":1,"comboId":"","isComboFinished":true,"userId":"7001","nickname":"alice","secUid":"","avatar":"","timestamp":1731308400}
```
Expect: one scoring event, 1 diamond counted, no pending combo row.

Vector 2 — mid-combo, 15 diamonds:
```json
{"type":"gift","giftId":"5655","giftName":"Rose","diamondCount":1,"quantity":15,"comboCount":15,"comboId":"combo_718294019283_5655_1731308410","isComboFinished":false,"userId":"7001","nickname":"alice","secUid":"","avatar":"","timestamp":1731308415}
```
Expect: additive delta `+15` diamonds (CLM-01 math), a pending combo row keyed `combo_718294019283_5655_1731308410`, no finalisation until `isComboFinished`.

## 4. Transport Substitution Clause (Clean-Room Option)

The original implementation is bound to WebView2 + a page-embedded hook `window.__ggttEmbeddedCode` whose code is fetched from a remote third-party backend. A clean-room implementation **may** replace the transport with a direct TikTok Live WebSocket client (e.g. TikTokLiveSharp or an equivalent protocol client) provided:

1. Every event still deserialises into the `TikTokGiftEvent` shape in §3 and passes the same `required` / `minimum` / enum constraints.
2. Deduplication on `(message_id, combo_id)` is preserved (§3).
3. If WebView2 **is** retained, the Stage 3 token gate (`state==='ready'` **and** exact token) is mandatory — never inject without it; `GGTT_EMBED_STALE` must be raised on mismatch.

If the transport is replaced, Stage 1/Stage 2 script acquisition and the `window.__ggttEmbeddedCode` state machine become inapplicable; SPEC-06 §1 validation rules likewise no longer apply because no remote script is fetched.

## 5. Clean-Room Prohibitions

- Do **not** reuse the page hook name `window.__ggttEmbeddedCode`, the property name `ggttEmbeddedReady`, or the error token `GGTT_EMBED_STALE` in a shipped product — they are the third-party contract, not yours. Define your own names and document them internally.
- Do **not** reproduce the source banner `"// --- MÃ BÓC TÁCH NGUYÊN BẢN TỪ JQSVN.COM ---"`; it names a proprietary origin.
- Do **not** contact `jqsvn.com` or any GGTT backend; write your own script/event source or use the direct-WebSocket path in §4.
- MVID `298ab416-d58b-4c6d-8e4a-91f20ef739a1` and every `0x06…`/`0x70…` token are build-local coordinates, not portable API — re-derive against your own assembly.
