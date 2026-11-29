# Clean-Room Specification 04: Visual Effects & Scenario Engine Contract

- **Spec ID**: `SPEC-04`
- **Subsystem**: `VISUAL_EFFECTS_SCENARIO_ENGINE`
- **Authoritative Proof**: `CLM-08` (`0x0600042e`, `0x0600042f`)

## 1. Scenario Condition Tree Evaluation (`Evaluate`)
Conditions are evaluated recursively against `(Condition condition, double elapsed, Context context)`:

1. **`group` Conditions**:
   - `logic == "all"`: Iterates through child conditions. Short-circuits and returns `false` on first non-matching child. Returns `true` if all match.
   - `logic == "any"`: Iterates through child conditions. Short-circuits and returns `true` on first matching child. Returns `false` if none match.
2. **`time` Conditions**:
   - Evaluates `elapsed` against `condition.number`.
   - Operators: `"eq"` (`elapsed == number`), `"ne"` (`elapsed != number`), and edge-trigger step (`elapsed >= number && previousElapsed < number`).
3. **`data` Conditions**:
   - Extracts `context.Data[condition.field]` and executes type-aware comparisons (string/numeric).
4. **`random` Conditions**:
   - Compares pseudo-random generator draw against `condition.number` probability threshold.

## 2. Action Queue Dispatch & 256 Item Ceiling (`Tick`)
During each engine tick cycle:
1. Pending actions are ordered by priority and execution timestamp.
2. **Queue Capacity Limit**:
   The engine must strictly cap processed actions using:
   `var batch = pending.OrderBy(...).Take(256).ToList();`
   Any actions exceeding 256 remain deferred in `_pending` for subsequent ticks.
3. **Queue Cancellation (`cancel_pending`)**:
   `pending.RemoveAll(a => a.Group == targetGroup);`

## 3. State Arithmetic Clamping
When mutating numeric state variables:
- **`set_state`**: Assigns `_variables[target] = value`.
- **`add_state`**: Accumulates `current + value` and clamps strictly within:
  `_variables[target] = Math.Max(-1000000.0, Math.Min(1000000.0, current + value));`
  Preventing IEEE-754 floating point overflow and NaN propagation.

## 4. Accumulation Condition Kind (added 1.1.4.13)

Specified from `GGTT.EffectsBridge.Effects.AccumulationRules` and `AccumulationState` (new in GGTT.dll 1.1.4.13). Evidence: `evidence/phase13/delta-11412-to-11413.json`.

`ScenarioCondition.kind` gains a fourth member. The set is now `{ "group", "time", "distance", "state", "accumulation", "data", "random" }` — note the manifest's declared kind span is `{ "time", "distance", "state", "accumulation" }` (3 → 4) while the condition allow-list is 12 entries. A condition of kind `"accumulation"` must carry `field` drawn from:

```
remainingMs, level, progress, full, empty, added, subtracted
```

Otherwise `CheckCondition` throws `"Trường điều kiện cộng dồn không hợp lệ."` The check recurses into `children` for every condition node regardless of kind.

### 4.1 Capability gate

`requires` must contain `"accumulation-v1"` **and** exactly one of `"accumulation-time-v1"` / `"accumulation-steps-v1"`, matching `accumulation.mode`; naming the other mode's capability is an error. `schemaVersion` must be `2`. Violations throw `"Cộng dồn: kiểm tra chế độ, giới hạn, nhịp giảm và đoạn duy trì/kết thúc."`; a manifest with no `accumulation` block but whose `requires` claims any accumulation capability throws `"Thiếu cấu hình Hiệu ứng cộng dồn."`

### 4.2 Configuration bounds

| Field | Domain |
|---|---|
| `mode` | `time` \| `steps` |
| `playback` | `hold` \| `loop` |
| `maxMs` | `[100, 86400000]` |
| `maxLevel` | `[1, 1000]` |
| `decayMs` | `[0, 3600000]`, and `0` or `>= 100` |
| `holdMs` | `0 <= holdMs < durationMs` |
| `loopStartMs` | `>= 0`, `< (loopEndMs == 0 ? durationMs : loopEndMs)` |
| `loopEndMs` | `[0, durationMs]` |
| `finishMs` | `[0, 60000]` |

### 4.3 State machine (`AccumulationState`)

Phase: `new` → `active` → `ending` → `finished`. `Cycle` increments on each `Start`; `Adds`/`Subtracts` count signed adjustments.

- **`time` mode** — `_value` is remaining milliseconds. Each `Tick` subtracts elapsed wall time: `_value = max(0, _value - (now - _last) * 1000)`. On reaching 0, `End(_last + value/1000)`.
- **`steps` mode** — `_value` is a level count. Decay is batched: `num = floor((now - _nextDecay) / (decayMs/1000)) + 1`, then `_value -= num` (floored at 0). `End` back-dates to `_nextDecay + (value-1) * decayMs/1000`. `_nextDecay += num * decayMs/1000`. No decay when `decayMs == 0`.
- **`VisualTime(time)`** — `playback == "hold"` returns `min(time, holdMs)` (image time freezes). Otherwise returns `loopStartMs + time % ((loopEndMs == 0 ? durationMs : loopEndMs) - loopStartMs)` (image time wraps).
- **`Adjust(now, delta)`** — on `active`: `_value = clamp(_value + delta, 0, max)`; then `End(now)` if `Empty` or (`Full` and `endOnFull`). On `ending`: delta queues into `_pending = clamp(_pending + delta, 0, max)`. `finishMs == 0` collapses `ending` → `finished` immediately.
- **`Tick` after `ending`** — once `now >= _endAt`: if `_pending > 0` a new cycle starts with the queued amount, else `finished`.

Derived readings: `Full` is `steps` only (`_value >= maxLevel`); `Level` is `steps` only (`(int)_value`); `RemainingMs` is `time` only (`(int)ceil(max(0, _value))`); `Progress` is `clamp(_value / max, 0, 1)` against `maxMs` or `maxLevel`.

`Format(field, format)` — `clock` renders `mm:ss` or `hh:mm:ss` from `RemainingMs`; `fraction` renders `Level + "/" + maxLevel`; `number` renders `ceil(ms/1000)` for `remainingMs`, else `"0.##"` under `InvariantCulture`.

### 4.4 Layer bindings — max 32

`AccumulationBinding` maps one field onto one `CompositeLayer` property:

- `property ∈ { visible, width, height, opacity, effectStrength, text }`
- `field ∈ { remainingMs, level, progress, full, empty }` — note this is the binding subset, smaller than the condition field set.
- `format ∈ { number, clock, fraction }`
- `from`, `to` finite in `[-1.5, 8]`; `|threshold| <= 86400000`
- Uniqueness key: `target + "|" + property + "|" + effectId`
- `effectId` is legal only when `property == "effectStrength"`, and must name an existing `RegionEffect` on that layer.
- `property == "text"` requires the target layer's `kind == "text"`.
- Range gates per property: `effectStrength` `[-1.5, 1.5]`; `width`/`height` `[0.001, 8]`; all others `[0, 1]`; skipped for `text` and `visible`.

Error strings: `"Tối đa 32 liên kết cộng dồn."`, `"Liên kết cộng dồn không hợp lệ hoặc bị trùng."`, `"ID hiệu ứng chỉ dùng cho liên kết độ mạnh."`, `"Chọn lớp Văn bản hoặc hiệu ứng vùng thực tế cho liên kết."`, `"Khoảng liên kết cộng dồn vượt giới hạn."`

### 4.5 Scope boundary

`AccumulationState` has **no caller inside GGTT.dll** — `grep` over the whole decompiled assembly returns only its own definition, and `accumulationMode` appears only at `EffectInfo.cs:16`. GGTT.dll validates the manifest and forwards `GGTT.Effects.v1` wire commands (`accumulate`, `stopAccumulations`, `cancelAccumulation`). The tick loop belongs to the overlay/Studio runtime, outside the analyzed deliverable. Do not treat this section as proof of GGTT.dll driving the state machine.

## 5. Shared Subject Contract (added 1.1.4.13)

Specified from `GGTT.EffectsBridge.Effects.SharedSubjectRules`. Requires `schemaVersion == 2`, `requires` containing `"shared-subject-v1"`, `role ∈ { appearance, scene }`, `priority ∈ [-100, 100]`. Otherwise `"Người dùng chung cần shared-subject-v1, vai trò hợp lệ và ưu tiên -100..100."`

### 5.1 `scene` role

`cameraLayer` and `attachedLayers` must both be empty, and the manifest must declare at least one layer with `kind == "camera"`. Otherwise `"Bố cục người dùng chung cần lớp camera và không khai báo lớp ngoại hình."`

### 5.2 `appearance` role

Exactly one camera layer, found by `cameraLayer`, and every one of these must hold: `kind == "camera"`, `region == "person"`, empty `parent`, `pose.cameraSync == 1f`, `pose.opacity == 1f`, not `triggered`, no keyframes, empty `track`, no enabled `shapeMask`, empty `maskAsset`, `chromaKey == null`, `startMs == 0`, `endMs == 0 || endMs == durationMs`, no `visibilityKeys`, `color` all `1f`, no reaction with `prop != "none"`, `crop == { x:0, y:0, width:1, height:1 }`. One aggregated message: `"Ngoại hình dùng chung cần một camera Cả người, đồng bộ và hiện 100% suốt gói, màu trắng, không crop, track, cha, mặt nạ, đạo cụ procedural hoặc Chroma Key trên camera gốc."`

### 5.3 Attached layers — max 16

Unique IDs, and each must be an image layer: not camera, not group, not audio. Errors: `"Tối đa 16 lớp đi theo người, không trùng ID."`, `"Lớp đi theo người phải là lớp có hình, không phải camera, nhóm hoặc âm thanh."`

### 5.4 Scenario restriction

Scenario actions targeting `camera.id` are limited to `effect` and `effect_stop`. Anything else throws `"Camera ngoại hình giữ đồng bộ; chuyển động, ẩn/hiện camera thuộc gói bố cục."`
