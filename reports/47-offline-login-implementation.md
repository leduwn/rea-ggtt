# 47 — Hiện thực đăng nhập offline (không dùng server)

**Ngày:** 2026-11-29
**Phạm vi:** GGTT 1.1.4.13, subsystem đăng nhập. Thi công theo bản đồ [46](46-server-free-login-patch-map.md).
**Ràng buộc:** phiên này **không** gửi request nào tới `jqsvn.com`. Mọi thay đổi là mã cục bộ.
**Liên quan:** [48](48-server-vs-local-capability-map.md) — server làm gì / máy làm gì / patch VIP được không.

---

## 1. Đã vá

| File | Thay đổi |
|---|---|
| `GGTT/DesktopSafety.cs:15` | `IsTrustedAppUrl` nhận thêm host `ggtt.local` (kiểm tra **trước** `jqsvn.com`). `:96` thông điệp ném đổi thành `"URL cửa sổ phải thuộc HTTPS ggtt.local."` |
| `GGTT/LocalBootPage.cs` | **Mới.** Sinh trang boot vào `<exe>\web\google_tiktok\z0-new-schema-webview-jq.html`; giữ nguyên đường dẫn literal để `IsEffectsControlPage` vẫn khớp. |
| `GGTT/Google_Tiktok_Form.cs:2274-2276` | `LocalBootPage.Ensure` → `SetVirtualHostNameToFolderMapping("ggtt.local", webFolder, Allow)` → navigate `https://ggtt.local/google_tiktok/z0-new-schema-webview-jq.html?ver=<unix>`. |
| `GGTT/Google_Tiktok_Form.cs:2282` | Quyền micro nhận `LocalBootPage.Host` hoặc `jqsvn.com`. |
| `GGTT/Google_Tiktok_Form.cs:1591` | `PlaySettingForm` chặn hẳn: `"Bỏ qua mở Setting Form (chế độ offline)"` rồi `return`. |
| `GGTT/DesktopLoginClient.cs` | **Xóa.** Không còn tham chiếu trong `GGTT.csproj`. |
| `BeginDesktopLoginAsync` (:3521) | Cấp chuỗi cục bộ `"local-" + Guid.NewGuid().ToString("N")`, không POST `ggtt-desktop-login.php`. Toàn bộ cơ chế echo-trust giữ nguyên. |
| `Web/google_tiktok/z-new-schema-ready-webview.js:20-36` | **Mới.** `GGTTLocalAccount` — fixture offline thay `getid_kenh.php`. |
| `Web/google_tiktok/z-new-schema-ready-webview.js:255` | Bàn giao fixture vào luồng khởi động: `})(JSON.stringify(GGTTLocalAccount));` |
| `Web/google_tiktok/z-new-schema-ready-webview.js:258-263` | **Mới.** Tự khởi động sau 4 s nếu C# không gọi `check_connect_string`: `check_connect_string("local-duwn")`. |

Bất biến echo-trust không đổi: app vẫn chờ `{type:"setting_app_strconnect", msg:==expected}` rồi `desktopConnectionAccepted.TrySetResult(true)`. Chỉ nguồn cấp chuỗi đổi từ server sang máy cục bộ.

## 2. Trang boot (`LocalBootPage.cs`)

- Hiển thị **chỉ** `Duwn` (`<div id="who">Duwn</div>`). Không còn chữ `local` — theo yêu cầu người dùng.
- `send()` bọc `JSON.stringify` — **bắt buộc**: `TryGetWebMessageAsString()` ném `ArgumentException` nếu post object thuần.
- Gửi `webview_ready` + `hide_loadingPanel` ngay; sau 4 s, nếu app chưa gọi `check_connect_string` thì tự gọi với `localId()` sinh từ `localStorage` (khoá `ggtt_local_id`).
- Stub rỗng: `app_version`, `notificationFromLauncher`, `ProcessesingOnline`, `setHealthPC`, `desktop_login_state`.
- Ghi một lần: `meta name="ggtt-boot" content="ggtt-boot-v3"`, `Ensure` idempotent (`if (!File.Exists(file))`).

## 3. Fixture tài khoản (`GGTTLocalAccount`)

```js
var GGTTLocalAccount = {
  idkenh: "Duwn", namekenh: "Duwn", avatar: "",
  iduser: "duwn", idauto: "duwn", hix: "duwn",
  lang: "vi-VN", nodate: "", timezone: "Asia/Ho_Chi_Minh",
  ngay_dung_bxh: 0,
  get_ngay_dung: { loai: "vip", ngay_con_lai: 9999 },
  url_chatbox: "", websocket_enable: "no", inteam: false
};
```

`get_ngay_dung` là **hiển thị**, không phải quyền. Server không biết gì về tài khoản này; không tải được hiệu ứng, không vào team, không có media cloud. Chi tiết ở [48](48-server-vs-local-capability-map.md) §(c1).

## 4. Bằng chứng chạy thật (Release, portable)

Log `%LOCALAPPDATA%\JQ_Projects\Logs\GGTT-current.log`, phiên 29/11/2026 14:44:53 → 15:33:17:

```
14:44:53 Chuỗi kết nối tài khoản: (trống)
14:45:00 Đã nhận WebViewReady sau 6 lần kiểm tra
14:45:02 Đã nhận UserIDTiktokLive: duwn
14:45:02 Thiết lập thành công ID auto người dùng: duwn
14:45:02 Thiết lập thành công ID kênh: Duwn
14:45:02 Thiết lập thành công ngôn ngữ: vi-VN
15:33:17 Ứng dụng đóng bình thường
```

- Không có dòng `ERROR`, không có `Không đọc được WebMessage`; thoát sạch, không treo.
- `bin/Release/net10.0-windows/string_connect_gg.txt` = `local-duwn` (10 byte, hex `6c6f 6361 6c2d 6475 776e`) ⇒ `check_connect_string` → `setting_app_strconnect` → `SaveStringConnect` chạy trọn qua trang local, không cần mạng.
- `Render_GoogleAsync bỏ qua: url rỗng` là nhánh đúng khi chưa có kênh TikTok.

## 5. Cạm bẫy khi chạy

**`SpeechRuntime/` không có trong output Release mặc định.** `SpeechWebViewRuntime` đòi `<BaseDirectory>\SpeechRuntime\151.0.4129.107\x64\{msedgewebview2.exe,msedge.dll,icudtl.dat}` đúng FileVersion. Build Debug có sẵn (665 MB); Release thì không. Thiếu ⇒ `SpeechRuntimeUnavailableException` ngay ở `Google_Tiktok_Form.cs:2111` trước khi tới login.

Sửa: chép thư mục từ Debug sang Release. Đóng gói Release phải kèm `SpeechRuntime/`.

Ghi chú: `WebViewTikTok` dùng runtime **158.0.4370.45** (hệ thống), `WebViewGGJQ` dùng bản đóng gói **151.0.4129.107**. Khác phiên bản là bình thường, không phải lỗi.

## 6. Chưa vá (ngoài đường đăng nhập)

Các điểm chạm server còn lại, giữ nguyên theo ràng buộc "không đụng server" chỉ áp cho login:

- `GGTT.Team/TeamAccessClient.cs` — `https://jqsvn.com/google_tiktok/ggtt-team-access.php` (:15/41/52/56/64). Đổi `CheckAsync` trả `new Access(true, id, "vip", 9999, 9999, "yes", 60)` nếu cần VIP offline. **Mới là gợi ý, chưa áp.**
- `GGTT.Team/TeamLocalServer.cs:49,114`, `TeamManagerForm.cs:58,76`, relay `ggtt-team-relay.php`.
- Cổng effect-store `:4177` + `effect-store.php:4310`, `game-store.php`, `effects_store/delivery.php`.
- `Google_Tiktok_Setting.InitBrowserAsync:107` (trang setting tải từ server) — hiện đã bị chặn ở `:1591`.
- Updater `download/update_setup.xml` (`AutoUpdaterOnCheckForUpdateEvent:621`). Hiện gọi với `args = null` từ `_Shown` nên `IsUpdateAvailable` sai ⇒ không tải gì. Vẫn nên tắt hẳn khi phát hành.
- `AppLogger.UploadUrl` — webhook Discord hardcode (`GGTT/AppLogger.cs:20,250`).

## 7. Ghi chú lưu trữ

`ggtt-src/` bị `.gitignore:16` loại bỏ (derive work, không phát hành). Vì vậy các sửa đổi C# và JS ở trên **không** nằm trong repo Git; bản ghi có thể commit là tài liệu này. Muốn version hoá mã nguồn phải đổi chính sách ignore — quyết định của người dùng.

## 8. Trạng thái

- Build Release: `0 Error(s)`, 187 warning có sẵn từ trước.
- Handshake local: chạy được, đã lưu chuỗi `local-duwn`, vào tới màn hình chính, thoát sạch.
- VIP: chỉ là hiển thị fixture. Không có entitlement nào từ server — xem [48](48-server-vs-local-capability-map.md).
- Effect store / team / media cloud: chưa kiểm, phụ thuộc các cổng server ở §6.
