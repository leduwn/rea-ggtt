# Báo cáo Xác minh Nhóm Kiểu Dữ liệu Tồn đọng (Phase 11)

- **Mã tài liệu**: `42-phase11-residual-type-verification.md`
- **Dự án**: Nghiên cứu & Dịch ngược Phòng sạch Ứng dụng GGTT (Google TikTok / TikTok Interactive Tool)
- **Công cụ**: REA v6.8.0 — provider `rea-dotnet-static` v1 (`inspect_managed_members`), `rea-analysis-view` v1
- **Ngày lập**: 2026-11-29
- **Tập tin máy đọc liên kết**: `evidence/phase11/coverage-delta.json`
- **Mục tiêu**: Khép kín 5 kiểu dữ liệu còn nằm trong danh mục ưu tiên của Báo cáo 27 (`PARTIALLY_VERIFIED` / `UNVERIFIED_STUB`) bằng phân tích tĩnh cấp thành viên đầy đủ, tách bạch rõ logic nghiệp vụ thực sự khỏi mã boilerplate do trình biên dịch sinh.

---

## 1. Phạm vi & Căn cước Bằng chứng

| Thuộc tính | Giá trị |
|---|---|
| Tập tin | `GGTT.dll` v1.1.4.12 |
| SHA-256 | `6ee719dd26a248e6295429e523c2220b8e87a4a98168ea0626174aa1fb0ef6b5` |
| MVID | `298ab416-d58b-4c6d-8e4a-91f20ef739a1` |
| Kích thước | 7,709,184 bytes |
| Evidence | `ev_d1672265cb764da9006b4247f960b6e24b05bc8cedb13dee58cbe382bf2da881` |
| Độ bao phủ | `complete-within-view` 3037/3037 mục trong phạm vi chọn |
| `type_names` khớp | 5/5, `unmatched_type_names: []` |

Số liệu thô của lượt chọn: 5 TypeDef, 85 Field, **200 MethodDef**, 125 call edge, 260 field access, 23 chuỗi `#US`. Độ phủ chuỗi người dùng là `partial`: một mục `invalid-string` tại `metadata.#US:0x70014c6d` (không thuộc 5 kiểu này).

---

## 2. Đối soát Chênh lệch 193 vs 200

Báo cáo 27 ghi nhận tổng **193** phương thức cho 5 kiểu. Truy vấn cấp thành viên trả về **200**. Chênh lệch **+7** được giải quyết triệt để ở mức token:

| Kiểu dữ liệu | Báo cáo 27 | Truy vấn | Δ | Thành viên bổ sung |
|---|---:|---:|---:|---|
| `GGTT.TikTokVideoCatalogCommand` | 17 | 19 | +2 | `<Clone>$` (`0x06000374`), copy-`.ctor` (`0x06000375`) |
| `GGTT.Team.TeamWidget` | 86 | 87 | +1 | `.ctor` khởi tạo mặc định (`0x0600054d`) |
| `GGTT.Team.TeamShift` | 32 | 33 | +1 | `.ctor` khởi tạo mặc định (`0x06000590`) |
| `GGTT.Team.TeamGift` | 42 | 43 | +1 | `.ctor` (`0x060005f9`) |
| `TeamJournalPage` | 16 | 18 | +2 | máy móc record (`.ctor` + `<Clone>$`/copy-`.ctor`) |
| **Tổng** | **193** | **200** | **+7** | |

Kết luận: chênh lệch là do phép đếm của Phase 9 bỏ sót thành viên máy móc thông thường, **không phải kiểu mới, không phải logic ẩn**.

---

## 3. Phân loại 200 Phương thức

| Kiểu | Tổng | Loại | Phương thức nghiệp vụ | Boilerplate |
|---|---:|---|---:|---:|
| `GGTT.TikTokVideoCatalogCommand` | 19 | `RECORD_WITH_BUSINESS_LOGIC` | **3** | 16 |
| `GGTT.Team.TeamWidget` | 87 | `PURE_PROPERTY_BAG_DTO` | 0 | 87 |
| `GGTT.Team.TeamShift` | 33 | `PURE_PROPERTY_BAG_DTO` | 0 | 33 |
| `GGTT.Team.TeamGift` | 43 | `PURE_PROPERTY_BAG_DTO` | 0 | 43 |
| `TeamJournalPage` | 18 | `PURE_RECORD_DTO` | 0 | 18 |
| **Tổng** | **200** | | **3** | **197** |

Tỷ lệ logic nghiệp vụ: **1.5%**. Toàn bộ 197 phương thức còn lại có khuôn dạng truy cập tự động `il=7` (getter) / `il=8` (setter) hoặc đúng bộ máy record chuẩn của Roslyn.

### 3.1. `TeamWidget` — túi thuộc tính
17 thuộc tính quan sát được: `Id, Kind, Title, X, GiftClockX, GiftClockY, GiftIds, SegmentMinWidth, SegmentMaxWidth, GiftResetEnabled, GiftTimedEnabled, GiftResetSeconds, GiftResetAt, GiftTiles, RoundId, RoundEndsAt, RoundSecondsLeft`.
43 cặp accessor + một `.ctor` (`0x0600054d`, `il=139`, `ins=39`) khởi tạo 5 tập `List<T>` (`0x0a0003fb`, `0x0a0005d6`, `0x0a0005d7`) và gọi `TeamJson.Id` (`0x060004e6`). Không logic.

### 3.2. `TeamShift` — túi thuộc tính
16 cặp accessor (gồm `get_Rounds 0x0600058e` / `set_Rounds 0x0600058f`) + `.ctor` (`0x06000590`, `il=139`, `ins=39`) khởi tạo `MemberIds` (`0x0a0003fb`), `Rules` (`0x0a0005d8`), `Rounds` (`0x0a0005d7`), gọi `TeamJson.Id` hai lần. Không logic. *(Thuộc tính nhịp round/PK nằm ở kiểu này, không ở `TikTokVideoCatalogCommand` — đính chính nhận định cũ.)*

### 3.3. `TeamGift` — túi thuộc tính
21 cặp accessor. Thuộc tính: `GroupId, ChannelUid, ShiftId, DeliveryId, Channel, RoomId, SourceId, ComboId, ReceivedAt, SenderId, SenderName, SenderUsername, …`. `.ctor` (`0x060005f9`) không cấp phát tập hợp, chỉ gọi `Object..ctor`. Không logic.

### 3.4. `TeamJournalPage` — record thuần
Đủ bộ record: `get_EqualityContract`, `ToString`, `PrintMembers`, `op_Equality`, `op_Inequality`, `GetHashCode`, `Equals(object)`, `Equals(T)`, `<Clone>$`, copy-`.ctor`, `Deconstruct`. Không logic.

---

## 4. Khế ước `GGTT.TikTokVideoCatalogCommand`

Ba phương thức mang toàn bộ nghiệp vụ của kiểu. Số chỉ lệnh giải mã đầy đủ: 92 + 13 + 12.

### 4.1. `TryParse` — `0x0600036a`, `il=231`, `ins=92`, 0 chỉ lệnh bị cắt
Chữ ký: `static` trả `bool`, tham số `(string, out class:344&)`; `local_var_sig_token 0x110000e7`.

Luồng kiểm tra theo thứ tự (bám offset chỉ lệnh):

1. **Chặn kích thước**: `callvirt String.get_Length` → `ldc.i4 2048` → `ble.s`; vượt 2048 ký tự thì `ldc.i4.0 / ret` (thất bại).
2. **Phân tích JSON**: `JsonDocument.Parse` (`0x0a000223`), lấy `RootElement` (`0x0a000224`).
3. **Kiểu gốc**: `JsonElement.get_ValueKind` phải `== 1` (Object), ngược lại nhảy tới khối thất bại.
4. **Thuộc tính `requestId`** (`#US 0x70004eb0`): `TryGetProperty` phải trả true và `ValueKind == 3` (String).
5. **Thuộc tính `channel`** (`#US 0x70004d9a`): cùng điều kiện.
6. **Trích xuất**: `GetString` lấy `requestId`; `GetString` + `String.Trim` (`0x0a0001d6`) lấy `channel`.
7. **Thẩm định**: `Regex.IsMatch` (`0x0a0003c9`) với
   - `requestId` ↔ `\A[a-zA-Z0-9_-]{1,80}\z` (`#US 0x70005af5`)
   - `channel` ↔ `\A[a-z0-9._]{1,24}\z` (`#US 0x70005b25`)
8. Mọi cổng hỏng: `ldc.i4.0 / stloc / leave` → trả `false`, tham số `out` không bị gán.

### 4.2. `ToScript` — `0x0600036b`, `il=41`, `ins=13`
`get_RequestId` + `get_Channel` → `newobj <>f__AnonymousType46`2` (`0x0a0003ca`) → `JsonSerializer.Serialize` (`MethodSpec 0x2b00006c`) → `String.Concat` (`0x0a0001e5`) ghép tiền tố cầu nối JS `#US 0x70005b4f`:

```
(() => { const service = window.JxTikTokVideoCatalogService; if (!service || 
```

và hậu tố `#US 0x70005c80`. Trả `string`.

### 4.3. `Failure` — `0x0600036c`, `il=36`, `ins=12`
Dựng hai kiểu ẩn danh lồng nhau (`<>f__AnonymousType48`4` `0x0a0003cb`, `<>f__AnonymousType47`2` `0x0a0003cc`), gán `total = 0` (`ldc.i4.0`, khóa `"total"` `#US 0x70004dd4`), kèm chuỗi lỗi do bên gọi truyền vào; `JsonSerializer.Serialize` (`MethodSpec 0x2b00006d`). Một tham số `string`.

### 4.4. Ghi chú an toàn phòng sạch
Cả ba phương thức là đặc tả hành vi (kích thước, kiểu JSON, biểu thức chính quy, định dạng cầu nối), không phải mã nguồn sao chép. Tên cầu nối `window.JxTikTokVideoCatalogService` thuộc giao thức nội bộ của bên thứ ba — nhóm Clean-Room **không** dùng lại tên này, mà tự định nghĩa tên riêng.

---

## 5. Tác động tới Độ bao phủ Tổng thể

| Chỉ số | Giá trị |
|---|---|
| Phương thức lập chỉ mục trong Phase 11 | 200 |
| Logic nghiệp vụ | 3 |
| Boilerplate | 197 |
| Tổng phương thức phân tích sâu lũy kế (Phase 10: 233) | 433 |
| Kiểu bị loại khỏi danh mục ưu tiên Báo cáo 27 | 5/5 |

Cả 5 kiểu (trong đó 3 kiểu `PARTIALLY_VERIFIED` gồm `TeamWidget`, `TeamShift`, `TeamGift`; 2 kiểu `UNVERIFIED_STUB` gồm `TikTokVideoCatalogCommand`, `TeamJournalPage`) nay đã có kết luận dứt điểm: **không còn logic nghiệp vụ chưa xác minh**.

---

## 6. Kết luận Nghiệm thu Phase 11

1. Chênh lệch +7 đã được truy vết tới từng token và giải thích đầy đủ.
2. 200/200 phương thức của 5 kiểu đã được phân loại cấp thành viên.
3. Toàn bộ nghiệp vụ còn lại của nhóm kiểu này gói gọn trong 3 phương thức của `GGTT.TikTokVideoCatalogCommand`, đã đặc tả đầy đủ bằng offset chỉ lệnh.
4. Không có phát hiện mâu thuẫn với khẳng định CLM-01..CLM-12; không phát sinh điểm mù bảo mật mới.
5. Dữ liệu máy đọc: `evidence/phase11/coverage-delta.json`.
