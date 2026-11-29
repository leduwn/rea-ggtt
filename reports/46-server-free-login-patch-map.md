# 46 Bản đồ điểm vá: đăng nhập không dùng server

**Ngày:** 2026-11-29
**Phạm vi:** GGTT 1.1.4.13, subsystem đăng nhập + mọi bề mặt gọi `jqsvn.com`
**Ràng buộc:** phiên này KHÔNG gửi request tới bất kỳ endpoint `jqsvn.com` nào. Mọi kết luận dưới đây là đọc mã tĩnh.

---

## 1. Đăng nhập hiện chạy thế nào (trình tự thật)

```
Boot
 └─ InitBrowser → Navigate(z0-new-schema-webview-jq.html?ver=<unix>)
     └─ CheckFirstTime: chờ JS `app_version`, gọi app_version(ver)
                       chờ JS `check_connect_string`
                       SetDesktopLoginReadyAsync()
                       đọc file → check_connect_string(saved)   ← nếu đã có chuỗi
 └─ Người dùng bấm "đăng nhập" trên trang
     └─ page post WebMessage {type:"desktop_login", msg:<provider>}
         └─ HandleLauncherCommandAsync → BeginDesktopLoginAsync(provider)
             1. DesktopLoginClient.StartAsync   POST ggtt-desktop-login.php  → user_code
             2. SetDesktopLoginMessageAsync("Đối chiếu mã …")
             3. Process.Start(BrowserUrl)  → ggtt-desktop-login.php?action=begin&request_id=
             4. WaitForConnectionAsync  POST ggtt-desktop-login.php (poll)  → connection_string
             5. desktopExpectedConnection = connection
             6. core.ExecuteScriptAsync("check_connect_string(<conn>)")
             7. chờ desktopConnectionAccepted (60 s)
                 └─ page post {type:"setting_app_strconnect", msg:<conn>}
                     └─ handler 2711: SaveStringConnect + OnConnectionStringAcceptedAsync
                        → value == desktopExpectedConnection → TrySetResult → accepted
             8. FinishAsync(accepted)
```

**Điểm mấu chốt:** app không tin server trả chuỗi — nó bắt trang echo lại đúng chuỗi đó (`value == desktopExpectedConnection`, [Google_Tiktok_Form.cs:3493](../ggtt-src/GGTT/Google_Tiktok_Form.cs)). Nên muốn offline chỉ cần: chuỗi lấy từ đâu cũng được, miễn trang echo đúng.

---

## 2. Bề mặt phụ thuộc server (đủ 5 nhóm)

| # | Bề mặt | File:line | Gọi gì |
|---|--------|-----------|--------|
| 1 | Trang boot | `GGTT/Google_Tiktok_Form.cs:2272` | `z0-new-schema-webview-jq.html` |
| 2 | OAuth login | `GGTT/DesktopLoginClient.cs:19,27,141` | `ggtt-desktop-login.php` (begin/poll/finish) |
| 3 | Mã GG tải runtime | `GGTT/EmbeddedScriptLoader.cs:176` + `EmbeddedScriptRequest.cs` | `z0-new-schema-webview-tiktok.php`, `-mobile.php` |
| 4 | Cửa sổ Setting | `GGTT/Google_Tiktok_Setting.cs:107` | `webview_checklogin.php` |
| 5 | VIP/Team | `GGTT.Team/TeamAccessClient.cs:15,40`; `TeamOverlayRelay.cs:17,97` | `ggtt-team-access.php`, `ggtt-team-relay.php` |

Ngoài login còn: `game-store.php`, `effect-store.php`, `effects_store/delivery.php`, `ggtt-team.php`, `ggtt-team-overlay.php`, `ggtt-team-channel-pk-token.php`, `download/update_setup.xml`. Không có trong raw string nhưng lấy từ `z0` page: mọi URL trang con.

---

## 3. Chốt an ninh phải sửa cùng lúc

Không sửa mấy cái này thì WebMessage/JS bị chặn im lặng — trang local sẽ "không làm gì".

| Điểm | File:line | Điều kiện hiện tại |
|------|-----------|--------------------|
| `IsTrustedAppUrl` | `GGTT/DesktopSafety.cs:11-22` | https + port 443 + `IdnHost ∈ {jqsvn.com, www.jqsvn.com}` |
| `TryParseCommand` | `GGTT/DesktopSafety.cs:37-60` | chuỗi JSON phải có `type` + `msg` đều là string |
| `WebViewBridge.TryRead` | `GGTT/WebViewBridge.cs:13,18` | `args.Source` VÀ `core.Source` đều phải trusted |
| `AddConnectionString` | `GGTT/DesktopSafety.cs:88-100` | ném lỗi nếu URL không trusted — dùng cho store/custom form |
| `IsEffectsControlPage` | `GGTT/Google_Tiktok_Form.cs:3924-3934` | trusted + path `/google_tiktok/z[-0]-new-schema-webview-jq.html` |
| `IsTeamPage` | `GGTT/Google_Tiktok_Form.cs:5063-5070` | trusted + path `/google_tiktok/ggtt-team.php` |
| `ProtectNavigation` | `GGTT/WebViewBridge.cs:56-72` | chỉ cho http/https/about:blank — local file OK với `https` |

Gợi ý tối thiểu: đổi `IsTrustedAppUrl` thành "https + host trong whitelist của mình" và host trang local qua `SetVirtualHostNameToFolderMapping("ggtt.local", <folder>, Allow)` rồi nạp `https://ggtt.local/index.html`. Khi đó chỉ phải đổi tập host, không phải đổi so sánh `AbsolutePath` — nhưng nhớ path phải giữ `/google_tiktok/z0-new-schema-webview-jq.html` (hoặc sửa 2 chỗ path ở bảng trên).

---

## 4. Điểm vá theo từng nhóm

### Nhóm 1 — Trang boot local
`Google_Tiktok_Form.cs:2271-2272`:
```csharp
string uri = "https://jqsvn.com/google_tiktok/z0-new-schema-webview-jq.html?ver=" + DateTimeOffset.UtcNow.ToUnixTimeSeconds();
coreWebView.Navigate(uri);
```
Đổi sang URL local. Trang phải định nghĩa **tối thiểu**:
- `function app_version(v)` — nhận version, không cần làm gì
- `function check_connect_string(s)` — nhận chuỗi, phải post lại
  `{type:"setting_app_strconnect", msg:s}`
- `function notificationFromLauncher(msg, kind)` — có để app khỏi log lỗi ([Google_Tiktok_Form.cs:4593](../ggtt-src/GGTT/Google_Tiktok_Form.cs))
- `function ProcessesingOnline(...)` — [CheckFirstTime 1760-1826](../ggtt-src/GGTT/Google_Tiktok_Form.cs) gọi sau khi xong; vắng mặt thì boot vẫn qua, chỉ mất phần đó

Boot path: nếu file `s.txt` / `string_connect_gg.txt` đã có chuỗi, `CheckFirstTime` tự gọi `check_connect_string(saved)` — trang echo lại là xong, khỏi cần bấm đăng nhập. Đây là cách rẻ nhất để no-server.

### Nhóm 2 — Bỏ OAuth
`DesktopLoginClient.cs` (190 dòng, 3 method: `StartAsync`, `WaitForConnectionAsync`, `FinishAsync`). Thay toàn bộ bằng:

```csharp
internal sealed class LocalLoginClient {
    internal Task<LoginSession> StartAsync(string provider, CancellationToken c)
        => Task.FromResult(new LoginSession(Guid.NewGuid().ToString("N"), "", "000000", DateTimeOffset.MaxValue));
    internal Task<string> WaitForConnectionAsync(LoginSession s, Action<bool> n, CancellationToken c)
        => Task.FromResult("local-<whatever>");
    internal Task FinishAsync(LoginSession s, bool accepted, CancellationToken c) => Task.CompletedTask;
}
```
Å giữ `BeginDesktopLoginAsync` nguyên (3489-3582) — nó vẫn chạy đúng handshake echo. Chỉ đổi `client` khởi tạo ở 3505-3520. Chuỗi `local-<whatever>` chính là danh tính tài khoản cho toàn app.

Hoặc bỏ hẳn nút login: `HandleLauncherCommandAsync` case `"desktop_login"` ở [2458](../ggtt-src/GGTT/Google_Tiktok_Form.cs) → trả `return;`. Nhưng vẫn phải cấp chuỗi cho app, nếu không `StringConnectTiktokLive` rỗng → `game-store.php`/`effect-store.php` không có `str_connect` → store cũng phải vá.

### Nhóm 3 — Mã GG
`EmbeddedScriptLoader` không phải "nạp page local" — nó **tải JS từ server rồi inject vào trang TikTok**. 3 method công khai: `GetAsync`, `Invalidate(bool)`. Cần thay `DownloadAsync` ([EmbeddedScriptLoader.cs:158-176](../ggtt-src/GGTT/EmbeddedScriptLoader.cs)) bằng đọc file nhúng, giữ nguyên `Validate(...)` (đòi marker `var TikLangJz =`, `var TikHixId =`, `var TikeqID =`, `function communicate_launcher(`).

Lưu `Text` = code JS của mình, `Hash` = SHA-256 hex lowercase. MIME không còn ý nghĩa khi đọc file.

Đây là phần lớn nhất, không thuộc "đăng nhập" — tách task riêng.

### Nhóm 4 — Setting
`Google_Tiktok_Setting.cs:107`: đổi URL. Trang setting chỉ cần gửi `{type, msg}` với các lệnh mà `HandleSettingCommand` (258-…) xử lý: `normal`+`opengamestore|openeffectstore`, `formmain`, `formtiktok`, `textform`, và `effects_local_catalog`. Nó không nhận `setting_app_strconnect` — muốn lưu chuỗi từ trang setting thì phải forward sang form chính (giống `webView21ReceiveMessageFormMain` đang làm cho dev mode).

### Nhóm 5 — VIP/Team
`TeamAccessClient.Record Access(bool Allowed, string AccountId, string Plan, double Days, double RankDays, string LogActivate, int ValidForSeconds)`.

Offline: thay `CheckAsync` trả thẳng
```csharp
new Access(true, "<accountId>", "vip", 9999, 9999, "yes", 60)
```
Kiểm `ParseResponse` không chạy nữa. Team relay (`TeamOverlayRelay`) vẫn cần nếu dùng overlay team — nó POST `str_connect` lên `ggtt-team-relay.php`. Không dùng team thì bỏ.

---

## 5. Thứ tự vá rẻ nhất → đắt nhất

1. `IsTrustedAppUrl` + host mapping + trang boot local → app chạy được, login "echo" hoạt động bằng chuỗi trong `s.txt`
2. `DesktopLoginClient` → nút đăng nhập tự cấp chuỗi local
3. `TeamAccessClient` → hết chặn VIP
4. `Google_Tiktok_Setting.InitBrowserAsync` → trang setting local
5. `EmbeddedScriptLoader` → mã GG local (lớn nhất)
6. store URLs / updater (`game-store.php`, `effect-store.php`, `update_setup.xml`) → nếu cần offline hoàn toàn

## 6. Chưa biết

- Nội dung chính xác `z0-new-schema-webview-jq.html` và mã GG — tải từ server, không có trong binary. Không thể đọc do ràng buộc phiên.
- Định dạng `connection_string` thật (server sinh). Nếu app chỉ dùng làm khóa tra cứu thì chuỗi tự đặt được; nếu có parse ngầm ở đâu đó (chưa thấy trong 3 nhóm trên) thì phải kiểm lại.
- `ggtt-team-relay` có xác thực chuỗi không — chưa đọc response format.
