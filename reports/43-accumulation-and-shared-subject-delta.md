# Báo cáo Delta Phiên bản 1.1.4.12 → 1.1.4.13 (Phase 13)

- **Mã tài liệu**: `43-accumulation-and-shared-subject-delta.md`
- **Dự án**: Nghiên cứu & Dịch ngược Phòng sạch Ứng dụng GGTT (Google TikTok / TikTok Interactive Tool)
- **Công cụ**: REA v6.8.0 — provider `rea-dotnet-static` v1 (`inspect_managed_artifact`), `rea-analysis-view` v1; `ilspycmd` 11.2.0.10050 để so sánh cấp tệp
- **Ngày lập**: 2026-11-29
- **Tập tin máy đọc liên kết**: `evidence/phase13/delta-11412-to-11413.json`
- **Mục tiêu**: Ghi nhận đầy đủ phần mã thay đổi giữa bản phát hành 1.1.4.12 và 1.1.4.13, xác lập bề mặt giao thức mới, và giới hạn rõ phần nào thuộc GGTT.dll còn phần nào nằm ngoài phạm vi phân tích.

---

## 1. Căn cước hai bản phát hành

| Thuộc tính | 1.1.4.12 (baseline) | 1.1.4.13 (bản mới) |
|---|---|---|
| Đường dẫn | `C:\Program Files (x86)\GGTT\GGTT.dll` | `ggtt-src/bin/Debug/net10.0-windows/GGTT.dll` |
| Kích thước | 7,709,184 B | 7,723,520 B (**+14,336**) |
| SHA-256 | `6ee719dd26a248e6295429e523c2220b8e87a4a98168ea0626174aa1fb0ef6b5` | `af2967c2b1fd5c68e07aba2958ff34acf46538c7b8099570b5eebac3e8fa218a` |
| MVID | `298ab416-d58b-4c6d-8e4a-91f20ef739a1` | chưa truy vấn |
| FileVersion / ProductVersion | 1.1.4.12 | 1.1.4.13 |
| Định dạng | PE32 `0x014c`, AnyCPU, pure managed IL | như cũ |
| Target Framework | `.NETCoreApp v10.0` + `Microsoft.WindowsDesktop.App` | như cũ |

Phiên bản mới được xác nhận bằng ba nguồn độc lập: `VersionInfo` của tệp, dòng `Phiên bản: 1.1.4.13` trong `GGTT-current.log` của một lần chạy thật (2026-11-29 10:43:34 → 10:45:32, kết thúc `Ứng dụng đóng bình thường`), và `Properties/AssemblyInfo.cs` trong cây dịch ngược.

**Lưu ý về cây nguồn**: `ggtt-src/` (trước khi dịch lại) mang `AssemblyInfo.cs` khai báo 1.1.4.12 và csproj không có override phiên bản. DLL 1.1.4.13 nằm trong `bin/` là do bộ cài ghi đè đầu ra build. Vì vậy toàn bộ so sánh dưới đây được thực hiện giữa **hai cây dịch ngược độc lập**, không dựa vào cây nguồn.

## 2. Chênh lệch kiểm kê metadata

| Tập | Trước | Sau | Δ |
|---|---|---|---|
| TypeDefs | 502 | 514 | +12 |
| Fields | 2,959 | 3,036 | +77 |
| MethodDefs | 2,685 | 2,737 | +52 |
| MemberRefs | 2,339 | 2,343 | +4 |
| Call edges | 17,073 | 17,362 | +289 |
| Field accesses | 14,392 | 14,832 | +440 |
| User strings | 2,352 | 2,401 | +49 |

## 3. Tệp mới — 7 kiểu, 421 dòng

| Tệp | Dòng | Vai trò |
|---|---|---|
| `AccumulationBinding.cs` | 23 | Ánh xạ giá trị cộng dồn lên một thuộc tính lớp compositor |
| `AccumulationInfo.cs` | 29 | Trạng thái đẩy về UI; khớp `EffectReply.accumulations` |
| `AccumulationRules.cs` | 79 | Kiểm định manifest; `Capability = "accumulation-v1"` |
| `AccumulationSettings.cs` | 29 | Khối cấu hình trong manifest |
| `AccumulationState.cs` | 222 | Máy trạng thái cộng dồn |
| `SharedSubjectRules.cs` | 74 | Kiểm định manifest; `Capability = "shared-subject-v1"` |
| `SharedSubjectSettings.cs` | 15 | Vai trò / camera / lớp đi theo người |

TypeDef tăng +12 nhưng chỉ 7 kiểu hiện diện trong cây nguồn. 5 TypeDef còn lại chưa được liệt kê riêng; nhiều khả năng là kiểu bao đóng do trình biên dịch sinh cho các lambda LINQ trong `AccumulationRules` và `SharedSubjectRules` — đây là **suy luận, không phải bằng chứng**.

## 4. Tệp sửa đổi

| Tệp | Thay đổi |
|---|---|
| `CompositeRules.cs` | Danh sách capability được nới; gọi `SharedSubjectRules.Validate(m)` và `AccumulationRules.Validate(m)` trong cổng composite |
| `EffectCommand.cs` | Thêm `accumulationAmount` (int), `accumulationDirection` (int, mặc định 1) |
| `EffectInfo.cs` | Thêm `accumulationMode` |
| `EffectManifest.cs` | Thêm `sharedSubject`, `accumulation` |
| `EffectReply.cs` | Thêm `accumulations` |
| `EffectRules.cs` | Yêu cầu `schemaVersion 2` khi có cộng dồn; danh sách lệnh 11 → 14; kiểm định `accumulationAmount`, `accumulationDirection`, `volume` |
| `ScenarioRules.cs` | Loại điều kiện 3 → 4 (thêm `"accumulation"`); danh sách điều kiện 11 → 12 |
| `Google_Tiktok_Form.cs` | 5,667 → 5,718 dòng (+51) |
| `Google_Tiktok_Setting.cs` | 349 → 354 dòng (+5) |
| `Properties/AssemblyInfo.cs` | Thuộc tính phiên bản 1.1.4.12 → 1.1.4.13 |

`GGTT.csproj` có 9 dòng khác biệt; tất cả là viết lại `HintPath` từ môi trường build cục bộ, **không** thuộc delta hành vi.

## 5. Bề mặt giao thức mới

**Lệnh gửi sang effects bridge** — danh sách trắng 7 → 10:

```
status, catalog, play, prepare, retime, stop, stopAll,
accumulate, stopAccumulations, cancelAccumulation
```

**Capability mới**: `accumulation-v1`, `accumulation-time-v1`, `accumulation-steps-v1`, `shared-subject-v1`.

**Loại điều kiện kịch bản**: `{ time, distance, state }` → `{ time, distance, state, accumulation }`.

**Bảy trường cộng dồn** (`AccumulationRules.Fields`): `remainingMs`, `level`, `progress`, `full`, `empty`, `added`, `subtracted`.

**Tuyến thông điệp WebView mới**: `opengamestore`, `openeffectstore`, định tuyến từ form cài đặt sang form chính.

## 6. Hệ cộng dồn (accumulation)

### 6.1 Cấu hình (`AccumulationSettings`)

`mode` = `time` | `steps`; `playback` = `hold` | `loop`; `maxMs` = 3600000; `maxLevel` = 10; `decayMs` = 5000; `holdMs`; `loopStartMs`; `loopEndMs`; `finishMs` = 2000; `endOnFull` = true; `bindings[]`.

### 6.2 Cổng kiểm định (`AccumulationRules.Validate`)

Yêu cầu `schemaVersion == 2`, `requires` chứa **cả** `accumulation-v1` **và** `"accumulation-" + mode + "-v1"`, và **không** chứa capability của chế độ còn lại. Biên:

- `maxMs ∈ [100, 86400000]`, `maxLevel ∈ [1, 1000]`
- `decayMs ∈ [0, 3600000]`, và `decayMs == 0` hoặc `decayMs >= 100`
- `0 <= holdMs < durationMs`
- `0 <= loopStartMs < (loopEndMs == 0 ? durationMs : loopEndMs)`, `loopEndMs <= durationMs`
- `finishMs ∈ [0, 60000]`

Thông điệp lỗi (nguyên văn): `"Thiếu cấu hình Hiệu ứng cộng dồn."`, `"Cộng dồn: kiểm tra chế độ, giới hạn, nhịp giảm và đoạn duy trì/kết thúc."`.

### 6.3 Liên kết (`AccumulationBinding`) — tối đa 32

- `property ∈ { visible, width, height, opacity, effectStrength, text }`
- `field ∈ { remainingMs, level, progress, full, empty }`
- `format ∈ { number, clock, fraction }`
- `from`, `to` hữu hạn trong `[-1.5, 8]`; `|threshold| <= 86400000`
- Khử trùng theo `target|property|effectId`
- `effectId` chỉ hợp lệ với `property == "effectStrength"`, và phải trỏ tới một `RegionEffect` thực có
- `property == "text"` đòi lớp đích có `kind == "text"`
- Khoảng giá trị theo thuộc tính: `effectStrength` `[-1.5, 1.5]`; `width`/`height` `[0.001, 8]`; còn lại `[0, 1]`

Thông điệp lỗi (nguyên văn): `"Tối đa 32 liên kết cộng dồn."`, `"Liên kết cộng dồn không hợp lệ hoặc bị trùng."`, `"ID hiệu ứng chỉ dùng cho liên kết độ mạnh."`, `"Chọn lớp Văn bản hoặc hiệu ứng vùng thực tế cho liên kết."`, `"Khoảng liên kết cộng dồn vượt giới hạn."`, `"Trường điều kiện cộng dồn không hợp lệ."`.

### 6.4 Máy trạng thái (`AccumulationState`)

Pha: `new` → `active` → `ending` → `finished`. `Cycle` đếm số chu kỳ; `Adds`/`Subtracts` đếm lần điều chỉnh.

- **Chế độ `time`**: giá trị là mili-giây còn lại. `Tick` trừ tuyến tính theo thời gian thực; về 0 thì `End(_last + value/1000)`.
- **Chế độ `steps`**: giá trị là số cấp. `Tick` giảm theo lô: `num = floor((now - _nextDecay) / (decayMs/1000)) + 1`, trừ `num` cấp một lần; `End` xảy ra sớm hơn mốc thực tế (tính lùi về `_nextDecay + (value-1)*decayMs/1000`).
- **`VisualTime`**: nếu `playback == "hold"` thì trả `min(time, holdMs)` — thời gian hình ảnh đóng băng; ngược lại trả `loopStartMs + time % (loopEnd - loopStart)` — thời gian hình ảnh quấn vòng.
- **`Adjust`**: khi đang `ending`, delta dồn vào `_pending` (kẹp theo biên), `Tick` sau khi hết `finishMs` sẽ `Start` chu kỳ mới nếu `_pending > 0`, ngược lại chuyển `finished`. `finishMs == 0` chuyển thẳng `finished`.
- **`Format`**: `clock` → `mm:ss` hoặc `hh:mm:ss` tính từ `RemainingMs`; `fraction` → `Level + "/" + maxLevel`; `number` → `remainingMs` quy đổi giây (`ceil(ms/1000)`), còn lại `"0.##"` với `InvariantCulture`.

### 6.5 Giới hạn phạm vi — quan trọng

`grep -rl AccumulationState` trên toàn cây dịch ngược **chỉ trả về chính tệp định nghĩa**. `accumulationMode` chỉ xuất hiện tại `EffectInfo.cs:16`. Nghĩa là **GGTT.dll không gọi máy trạng thái này**. GGTT.dll kiểm định manifest và chuyển tiếp lệnh `GGTT.Effects.v1`; vòng tick cộng dồn nằm ở runtime overlay/Studio, không thuộc phạm vi đã phân tích.

Không được mô tả GGTT.dll là "cài đặt engine cộng dồn".

### 6.6 Xử lý huỷ trong form chính

Khi lệnh `accumulate` bị huỷ trong lúc đang bay, form gửi bù một lệnh `stop`:

```csharp
if (command.command == "accumulate" && (pending?.Stop.IsCancellationRequested ?? false) && reply.ok && reply.instanceId == command.instanceId)
{
    await effectsBridge.SendAsync(new EffectCommand { requestId = Guid.NewGuid().ToString("N"), command = "stop", instanceId = reply.instanceId }, "GGTT.Effects.v1", effectDeliveryStop.Token);
}
```

Khoá chờ dùng tiền tố `"accumulate:" + instanceId`; `stopAccumulations` huỷ mọi khoá bắt đầu bằng `"accumulate:"`.

## 7. Hệ người dùng chung (shared subject)

Hai vai trò: `scene` và `appearance`. `priority ∈ [-100, 100]`. Yêu cầu `schemaVersion == 2` và `shared-subject-v1`.

- **`scene`**: `cameraLayer` phải rỗng, `attachedLayers` phải rỗng, và manifest phải có ít nhất một lớp `kind == "camera"`. Thông điệp: `"Bố cục người dùng chung cần lớp camera và không khai báo lớp ngoại hình."`
- **`appearance`**: đúng **một** lớp camera, `region == "person"`, không cha, `pose.cameraSync == 1f`, `pose.opacity == 1f`, không `triggered`, không keyframe, không track, không `shapeMask` bật, không `maskAsset`, `chromaKey == null`, `startMs == 0`, `endMs == 0` hoặc bằng `durationMs`, không `visibilityKeys`, `color` toàn `1f`, không reaction có `prop != "none"`, `crop == {0,0,1,1}`. Toàn bộ điều kiện gói trong một thông điệp: `"Ngoại hình dùng chung cần một camera Cả người, đồng bộ và hiện 100% suốt gói, màu trắng, không crop, track, cha, mặt nạ, đạo cụ procedural hoặc Chroma Key trên camera gốc."`
- **Lớp đi theo người**: tối đa 16, không trùng ID, phải là lớp có hình — không camera, không group, không âm thanh. Thông điệp: `"Tối đa 16 lớp đi theo người, không trùng ID."`, `"Lớp đi theo người phải là lớp có hình, không phải camera, nhóm hoặc âm thanh."`
- **Kịch bản**: hành động nhắm vào `camera.id` chỉ được là `effect` hoặc `effect_stop`. Thông điệp: `"Camera ngoại hình giữ đồng bộ; chuyển động, ẩn/hiện camera thuộc gói bố cục."`

## 8. Thay đổi form chính (`Google_Tiktok_Form.cs`, +51 dòng)

1. Đóng form chính giờ đóng form cài đặt con trước:
   ```csharp
   if (formsetting != null && !formsetting.IsDisposed) { formsetting.Close(); }
   DisposeEmbeddedScripts();
   ```
2. `formsetting.Show(this)` → `formsetting.Show()` — bỏ owner, để form cài đặt không bị huỷ theo form chính.
3. Cổng mới `OpenStoreFromSettings(bool effectsStore)`, chặn khi chưa có `StringConnectTiktokLive`:
   ```csharp
   if (string.IsNullOrWhiteSpace(StringConnectTiktokLive))
       MessageBox.Show(this, (LangGG == "vi-VN") ? "Hãy kết nối tài khoản GGTT trước khi mở cửa hàng." : "Connect your GGTT account before opening the store.", "GGTT", MessageBoxButtons.OK, MessageBoxIcon.Asterisk);
   else if (effectsStore) OpenEffectStore(StringConnectTiktokLive);
   else OpenGameStore(StringConnectTiktokLive, this);
   ```
4. Xử lý lệnh effects bridge: danh sách trắng 7 → 10; nhánh khoá `play:` / `accumulate:` / `prepare:requestId`; `CheckEffectContext` mở rộng cho `accumulate`; lệnh `stop` bù khi huỷ (mục 6.6).

Form cài đặt (`Google_Tiktok_Setting.cs`): `OnLoad` thay bằng `RestoreWindowPlacement()`, và định tuyến `opengamestore` / `openeffectstore` sang `OpenStoreFromSettings`.

## 9. Hạn chế & tồn đọng

- MVID của 1.1.4.13 chưa được truy vấn.
- 5 TypeDef tăng thêm không có tệp nguồn tương ứng; nhiều khả năng là kiểu sinh tự động — suy luận.
- `AccumulationState` không có caller trong GGTT.dll (mục 6.5).
- Toàn bộ logic phía máy chủ (`jqsvn.com`, Discord webhook) vẫn **UNKNOWN**: không phát sinh yêu cầu mạng nào trong quá trình phân tích.
- So sánh dựa trên đầu ra ILSpy 11.2. Đó là biểu diễn dẫn xuất, không phải mã nguồn gốc.

## 10. Bảo vệ bản quyền

Báo cáo này **không kèm** tệp nhị phân gốc, không kèm CIL thô, không kèm khóa RSA `0x700061e8`, không kèm mã dịch ngược. Hai cây dịch ngược (`ggtt-src/.decompile-11413/`, `.decompile-11412/`) nằm ngoài git (`ggtt-src/`, `.decompile-11412/`, `.decompile-11413/` đều đã được thêm vào `.gitignore`). Chúng mang các định danh bị SPEC-07 §5 cấm phát hành.
