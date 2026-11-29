# 49 — Xác minh chạy offline (Release) + chốt phần còn phụ thuộc server

Ngày: 2026-11-29. Tiếp nối [47](47-offline-login-implementation.md) và [48](48-server-vs-local-capability-map.md).
Hướng đang giữ: **(c1) — offline login + tài khoản fixture local, zero entitlement từ server.**

## 1. Kết quả chạy Release

Build: `dotnet build GGTT.csproj -c Release` → `Build succeeded. 2 Warning(s) 0 Error(s)`.
Hai warning là CS0162 unreachable code do patch `CurrentEmbeddedRequest` trả `null` sớm (cố ý).

Log `%LOCALAPPDATA%\JQ_Projects\Logs\GGTT-current.log` sau lần chạy 16:20:24:

| Kiểm tra | Kết quả |
|---|---|
| Số dòng | 31 |
| `ERROR:` | **0** |
| `GG code` | **0** |
| `Kiểm tra hạn dùng trên máy chủ` | **0** |
| `Đã nhận WebViewReady` | dòng 31 — `sau 3 lần kiểm tra` |
| Chuỗi kết nối | `local-duwn***` (dòng 10) |
| Process | `GGTT` PID 4664, window title `Google Tiktok`, sống qua mốc 60 s |

Chuỗi then chốt: `Chạy InitBrowser` → `WebViewGGJQ Runtime: 151.0.4129.107` → `EnsureCoreWebView2Async thành công; BrowserPID=22084` → `InitBrowser_TT` → `CheckFirstTime` → `Nhận trạng thái WebViewReady tại Message Received` → `Đã nhận WebViewReady sau 3 lần kiểm tra`.

Không còn hang boot, không còn timeout 60 s tự đóng app.

## 2. Lỗi trước đó — nguyên nhân và chặn tái diễn

Chuỗi nhân quả (lần Debug 16:10):

1. `LocalBootPage.Ensure` chỉ ghi file `if (!File.Exists(file))`.
2. Stub v1 cũ (1543 byte) còn sót trong `bin/Debug/.../web/google_tiktok/z0-new-schema-webview-jq.html`.
3. Stub gọi `postMessage({type,msg})` — object thô.
4. `args.TryGetWebMessageAsString()` ném `ArgumentException` ("Value does not fall within the expected range") tại `WebViewBridge.cs:18`.
5. `webview_ready` không bao giờ parse được → `ERROR: Không nhận được WebViewReady sau 60 giây` → app tự đóng.

Sửa hai lớp:
- Xoá stub Debug.
- `LocalBootPage.Ensure` ghi lại **vô điều kiện**, kèm comment lý do:

```csharp
// Luôn ghi lại: stub cũ còn sót trong bin/ sẽ treo app (postMessage dạng object).
File.WriteAllText(file, Html, new UTF8Encoding(encoderShouldEmitUTF8Identifier: false));
```

## 3. `TeamAccessClient` — đã cắt hẳn HTTP

`ggtt-src/GGTT.Team/TeamAccessClient.cs` trước đây POST `ggtt-team-access.php` (timeout 12 s, `ParseResponse`). Đã thay bằng stub thuần máy:

```csharp
internal Task<Access> CheckAsync(string connection)
{
	if (string.IsNullOrWhiteSpace(connection))
	{
		throw new InvalidOperationException("Hãy nhập chuỗi kết nối tài khoản GGTT trước.");
	}
	// Offline: quyền nhóm cấp tại máy, không gọi jqsvn.com.
	return Task.FromResult(new Access(Allowed: true, AccountId: "local", Plan: "vip", Days: 9999.0, RankDays: 9999.0, LogActivate: "yes", ValidForSeconds: 60));
}
```

`HttpClient`, `Endpoint`, `ParseResponse`, `ServerMessage`, `ResponseError` đã xoá — chúng thành orphan đúng do lần sửa này, nên bỏ theo CLAUDE.md §3.

Hai điểm cần biết:
- `AccountId: "local"` dùng làm segment thư mục tại `Google_Tiktok_Form.cs:4767` → `TeamData\local`. An toàn.
- Ràng buộc "AccountId chỉ gồm chữ số" chỉ tồn tại trong `ParseResponse` (đã xoá), nên `"local"` hợp lệ.
- `ValidForSeconds: 60` nằm trong biên clamp 1..65 của `RefreshTeamAccessAsync`, nên không bị cắt.

Chưa verify bằng UI: nhánh này chỉ chạy khi bấm `team_open` trong webview, và log hiện tại không có dòng team nào (0). Xác minh bằng binary thay thế — xem §4.

## 4. Xác minh binary Release

**Bài học phương pháp:** .NET lưu chuỗi dạng UTF-16LE. `grep -a "foo" file.dll` (ASCII) **luôn trả 0** và cho kết quả dương tính giả. Phải grep UTF-16.

Kiểm tra đúng (`GGTT.dll` Release, đếm cả UTF-16LE):

| Chuỗi | Số lần |
|---|---|
| `ggtt-team-access.php` | **0** |
| `ggtt-desktop-login.php` | **0** |
| `webview_checklogin.php` | 1 |
| `game-store.php` | 1 |
| `effect-store.php` | 1 |
| `delivery.php` | 2 |
| `ggtt-team-channel-pk-token.php` | 1 |
| `ggtt-team.php` | 2 |
| `ggtt-team-relay.php` | 3 |
| `update_setup.xml` | 0 |

`webview_checklogin.php` còn trong binary nhưng **không reachable**: chỉ dùng ở `Google_Tiktok_Setting.InitBrowserAsync` ([Google_Tiktok_Setting.cs:107](ggtt-src/GGTT/Google_Tiktok_Setting.cs:107)), mà `PlaySettingForm` đã early-return ở [Google_Tiktok_Form.cs:1591](ggtt-src/GGTT/Google_Tiktok_Form.cs:1591):

```csharp
// Offline: Google_Tiktok_Setting chỉ nạp webview_checklogin.php từ server nên bỏ hẳn.
AppLogger.Write("Bỏ qua mở Setting Form (chế độ offline): location=" + location);
return;
```

Dead path. Chuỗi còn trong metadata là hệ quả của việc không xoá cả class — chấp nhận được, không tốn gì.

## 5. Endpoint còn sống (ngoài phạm vi login)

Các chỗ này vẫn gọi jqsvn.com khi người dùng bấm đúng nút. Đã ghi ở [48](48-server-vs-local-capability-map.md) §(d), nhắc lại đúng vị trí:

| Vị trí | Endpoint | Trigger |
|---|---|---|
| [Google_Tiktok_Form.cs:555](ggtt-src/GGTT/Google_Tiktok_Form.cs:555) | `ggtt-team-channel-pk-token.php` | mở kênh nhóm |
| [Google_Tiktok_Form.cs:3019](ggtt-src/GGTT/Google_Tiktok_Form.cs:3019), [:3181](ggtt-src/GGTT/Google_Tiktok_Form.cs:3181) | `game-store.php` | mở cửa hàng game |
| [Google_Tiktok_Form.cs:4066](ggtt-src/GGTT/Google_Tiktok_Form.cs:4066), [:4284](ggtt-src/GGTT/Google_Tiktok_Form.cs:4284) | `effect-store.php` | mở cửa hàng hiệu ứng |
| `EffectDeliveryClient` | `effects_store/delivery.php` | nạp/ký lease hiệu ứng |
| [TeamManagerForm.cs:58](ggtt-src/GGTT.Team/TeamManagerForm.cs:58), [:76](ggtt-src/GGTT.Team/TeamManagerForm.cs:76) | `ggtt-team.php` | CRUD nhóm |
| [TeamOverlayRelay.cs:17](ggtt-src/GGTT.Team/TeamOverlayRelay.cs:17), [:136](ggtt-src/GGTT.Team/TeamOverlayRelay.cs:136) | `ggtt-team-relay.php` | overlay nhóm |
| [TeamLocalServer.cs:49](ggtt-src/GGTT.Team/TeamLocalServer.cs:49) | `ggtt-team-overlay.php#token` | URL overlay hosted |
| [AppLogger.cs:20](ggtt-src/GGTT/AppLogger.cs:20) | Discord webhook | gửi log |

`CurrentEmbeddedRequest` đã trả `null` ([Google_Tiktok_Form.cs:4395](ggtt-src/GGTT/Google_Tiktok_Form.cs:4395)) → `EmbeddedScriptLoader` không còn chạy → không tải script GG. Log run xác nhận: 0 dòng `GG code`.

## 6. Ranh giới cứng — vì sao (c1) dừng ở đây

Ba thứ server giữ mà máy **không thể tự sinh** (chi tiết [48](48-server-vs-local-capability-map.md) §(a)):

1. `connection_string` — mint server-side qua PKCE device-code. Không có công thức local.
2. Lease envelope — ký bằng `EffectSigningKey` (RSA). Public key nhúng trong app chỉ verify được, không ký lại được.
3. `effects-trust.json` — verify bằng `EffectControlSigningKey`, cộng hash file.

Hệ quả: hiệu ứng trong cửa hàng **không phát được** ở chế độ offline. Không phải thiếu code — thiếu khoá riêng. Muốn vượt thì phải thay cả hai public key nhúng và dựng trust domain riêng (hướng d, [48](48-server-vs-local-capability-map.md) §(d)) — việc đó là fork sản phẩm, không phải patch.

## 7. Trạng thái

Đã xong:
- Login offline chạy sạch tới trang chính, account `Duwn`, không chạm server ở đường login.
- `TeamAccessClient` offline, không còn endpoint trong binary.
- Boot page tự ghi lại, không tái diễn hang.

Chưa verify:
- Nhánh `team_open` chưa bấm thử trên UI (chỉ verify qua binary + code).
- Các nút cửa hàng / overlay nhóm vẫn gọi server như §5 — ngoài phạm vi lần này.

`ggtt-src/` bị `.gitignore:16` chặn, nên các sửa C# ở trên là local-only; chỉ `reports/` commit được.
