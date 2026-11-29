# 45 — Cơ chế đăng nhập, đăng xuất và VIP/entitlement

**Ngày:** 2026-11-29
**Phạm vi:** mô tả hành vi phía client của `GGTT` (bản 1.1.4.13, source tái tạo tại `ggtt-src/`)
**Tính chất tài liệu:** mô tả kỹ thuật. Tài liệu này **không** phải hướng dẫn vượt qua cơ chế cấp quyền của nhà cung cấp. Xem §8.

---

## 0. Đọc nhanh: mô hình hai tầng

App có **hai thứ tách biệt**, đừng lẫn:

| | Tầng A — Danh tính tài khoản | Tầng B — Quyền VIP |
|---|---|---|
| Dữ liệu | một chuỗi gọi là **"chuỗi kết nối"** (`connection_string`) | một bản ghi `Access` do server trả về |
| Lưu ở đâu | file trên máy (`s.txt` hoặc `string_connect_gg.txt`) | không lưu; chỉ nằm trong RAM, hết hạn liên tục |
| Do ai cấp | server `ggtt-desktop-login.php` khi đăng nhập OAuth, **hoặc** người dùng dán tay | server `ggtt-team-access.php` |
| Dùng để làm gì | định danh tài khoản cho toàn bộ app (mua đồ, mở store, gọi API) | **chỉ** mở khoá "quản lý nhóm" (Team) |
| Kiểm tra lại khi nào | chỉ khi người dùng đổi chuỗi | mỗi **30 giây** khi cửa sổ nhóm đang mở |

Hệ quả quan trọng nhất: **không có VIP ≠ không dùng được app.** Không có VIP chỉ là cửa sổ quản lý nhóm không mở được. Toàn bộ phần TikTok live, đọc bình luận, Google TTS, hiệu ứng, shop vẫn chạy với một chuỗi kết nối hợp lệ bất kể plan.

---

## 1. Đăng nhập

### 1.1. Có hai đường vào, cùng một đích

Người dùng có hai cách để có "chuỗi kết nối":

1. **Dán tay** vào ô "Chuỗi kết nối" rồi bấm "Kết nối".
2. **Đăng nhập Facebook/Google** bằng luồng *device code* (mục 1.2).

Cả hai đều kết thúc ở **cùng một hàm JS trong trang web**:

```javascript
check_connect_string("<chuỗi kết nối>")
```

Đây là điểm mấu chốt để hiểu kiến trúc: **form đăng nhập không nằm trong app.** Nó nằm trong trang remote `https://jqsvn.com/google_tiktok/z0-new-schema-webview-jq.html` được nạp vào `coreWebView`. App chỉ:
- nạp trang đó (`InitBrowser`);
- đợi trang đó khai báo hàm `check_connect_string` (đợi tối đa ~3 lần kiểm tra trong `CheckFirstTime`);
- gọi hàm đó bằng `ExecuteScriptAsync`;
- nhận kết quả qua WebMessage.

Nếu trang không có `check_connect_string`, app báo `"GGTT connection page is not ready."` và dừng.

### 1.2. Luồng đăng nhập OAuth (device code kiểu PKCE)

Endpoint: `https://jqsvn.com/google_tiktok/ggtt-desktop-login.php`

Đây **không** phải OAuth redirect. Nó là luồng "mở trình duyệt, đối chiếu mã 6 số", giống device authorization grant của OAuth 2.0 / RFC 8628 nhưng tự chế.

Các bước, theo đúng thứ tự thực thi trong code:

**Bước 1 — mở phiên (`DesktopLoginClient.StartAsync`)**

- Chỉ chấp nhận provider `"facebook"` hoặc `"google"`; khác → `"Unknown login provider."`
- Sinh ngẫu nhiên mật mã:
  - `verifier` = 32 byte ngẫu nhiên (`RandomNumberGenerator`), hex thường → 64 ký tự
  - `challenge` = `SHA256(ASCII(verifier))`, hex thường
  - `request_id` = 16 byte ngẫu nhiên, hex thường
- `POST` JSON `{action:"start", request_id, provider, challenge}`
- Server phải trả `status == "pending"` **và** `request_id` trả về đúng bằng cái đã gửi; sai → `"Invalid login session response."`
- Server trả `user_code` phải **đúng 6 chữ số ASCII**; sai → `"Invalid login confirmation code."`
- Phiên hết hạn sau **5 phút** (`ExpiresAt = UtcNow.AddMinutes(5)`)

Điều đáng chú ý: app **không bao giờ gửi `verifier` lên trong bước `start`**, chỉ gửi `challenge`. Đây chính là cấu trúc PKCE — chứng minh sau này (bước poll) không thể bị đánh cắp từ request đầu.

**Bước 2 — mở trình duyệt**

```
Process.Start(new ProcessStartInfo(session.BrowserUrl.AbsoluteUri) { UseShellExecute = true })
```

URL: `https://jqsvn.com/google_tiktok/ggtt-desktop-login.php?action=begin&request_id=<request_id>`

Lúc này app hiện `"Đối chiếu mã {UserCode} trên trình duyệt"`. Người dùng thấy mã 6 số trong app, sang trình duyệt đăng nhập Facebook/Google và nhập mã đó.

**Bước 3 — poll (`WaitForConnectionAsync`)**

Vòng lặp `while (UtcNow < session.ExpiresAt)`:

- Chờ `min(15, 3 + failures*3)` giây → lần lượt **3, 6, 9, 12, 15, 15, 15…** giây
- `POST` JSON `{action:"poll", request_id, verifier}`
- Đọc `status`:

| `status` | Hành vi |
|---|---|
| `"account"` | tiếp tục poll (người dùng đã đăng nhập provider nhưng chưa xác nhận mã) |
| `"approved"` | đọc `connection_string`, validate, **trả về** |
| `"expired"` | `TimeoutException("Login session expired.")` |
| `"cancelled"` | `OperationCanceledException` |
| khác | `InvalidDataException("Login was not completed. Please try again.")` |

Hết 5 phút mà không có kết quả → `TimeoutException("Login session expired.")`

Chuỗi kết nối nhận được phải:
- không rỗng/toàn khoảng trắng
- dài **≤ 4096** ký tự
- **không chứa ký tự điều khiển**

Sai → `"Invalid connection string response."`

**Bước 4 — đóng phiên (`FinishAsync`)**

Luôn chạy trong `finally`, kể cả khi lỗi hay người dùng bấm huỷ:

`POST` `{action: accepted ? "ack" : "cancel", request_id, verifier}`

Có timeout riêng **3 giây**, và lỗi ở bước này bị nuốt im lặng (`try{}catch{}`). Nghĩa là app không bao giờ treo vì server không trả lời `ack`.

### 1.3. Giao kèo JS với trang remote

Trang web phải implement đúng ba thứ sau. Đây là **hợp đồng**, không phải gợi ý:

**(a) Hàm nhận lệnh từ app:**

```javascript
desktop_login("ready")            // app hỏi trạng thái hiện tại
desktop_login("cancel")           // người dùng bấm huỷ
desktop_login("facebook")         // bắt đầu đăng nhập Facebook
desktop_login("google")           // bắt đầu đăng nhập Google
```

App gọi hàm này qua `ExecuteScriptAsync`, đã escaped bằng `JsonSerializer.Serialize` → an toàn injection.

**(b) Hàm app gọi để báo trạng thái ngược lại cho trang:**

```javascript
desktop_login_state({ available, busy, message, error, language })
```

| Trường | Ý nghĩa |
|---|---|
| `available` | `desktopLoginReady && StringConnectTiktokLive` rỗng — tức là trang đã sẵn sàng **và** chưa có tài khoản nào kết nối |
| `busy` | đang có phiên đăng nhập chạy (`desktopLoginCts != null`) |
| `message` | dòng trạng thái tiếng Việt cho người dùng đọc |
| `error` | `true` nếu lần trước thất bại |
| `language` | `vi-VN` hoặc ngôn ngữ đang chọn |

App gọi hàm này có guard: `if (typeof desktop_login_state === 'function')` — trang cũ chưa có hàm này thì không crash.

**(c) Hàm nhận chuỗi kết nối cuối cùng:**

```javascript
check_connect_string("<connection_string>")
```

App gọi hàm này **sau khi** đã có chuỗi, và đợi trang gọi ngược lại WebMessage báo đã nhận.

### 1.4. Xác nhận hai chiều (bước dễ hiểu sai nhất)

Sau khi `check_connect_string` được gọi, app **không tin ngay**. Nó làm một phép so khớp:

```csharp
if (desktopExpectedConnection != null && value == desktopExpectedConnection)
    desktopConnectionAccepted?.TrySetResult(true);
else
    desktopLoginCts?.Cancel();
```

Nghĩa là: nếu trang gọi lại `setting_app_strconnect` với một chuỗi **khác** chuỗi app vừa gửi, app **huỷ toàn bộ phiên đăng nhập**. Đây là chống trường hợp trang "sửa" chuỗi trên đường đi.

App đợi tối đa **60 giây** cho xác nhận này (`desktopConnectionAccepted.Task.WaitAsync(TimeSpan.FromSeconds(60))`).

### 1.5. Ngân sách thời gian của một lần đăng nhập

| Giai đoạn | Giới hạn |
|---|---|
| Toàn bộ thao tác (CTS của form) | 6 phút |
| Phiên server (`ExpiresAt`) | 5 phút |
| Chờ trang xác nhận chuỗi | 60 giây |
| Chờ đóng phiên (`ack`/`cancel`) | 3 giây |

Vượt 6 phút → thông điệp `"Đã hủy. Bạn có thể đăng nhập lại."`

### 1.6. Các thông điệp người dùng thấy trong quá trình đăng nhập

```
Đang mở trang đăng nhập…
Đối chiếu mã {UserCode} trên trình duyệt
Mạng gián đoạn, đang thử lại…        (khi retry tạm thời)
Đang kết nối tài khoản…
Đã kết nối tài khoản.                 (thành công)
Đã hủy. Bạn có thể đăng nhập lại.     (người dùng huỷ / hết 6 phút)
Chưa hoàn tất đăng nhập. Hãy thử lại hoặc dùng chuỗi kết nối như trước.   (lỗi khác)
```

### 1.7. Lỗi tạm thời vs lỗi thật

`IsTransient` chỉ coi là tạm thời (đáng retry):
- `OperationCanceledException`
- `HttpRequestException` không có `StatusCode` (mất mạng thật) hoặc 408 / 429 / ≥5xx

Còn lại (4xx khác, sai schema JSON, mã 6 số sai) là lỗi thật, không retry.

---

## 2. Đăng xuất

### 2.1. Kết luận thẳng: **app không có chức năng đăng xuất**

Grep toàn bộ `GGTT/` và `GGTT.Team/` cho `logout|dang xuat|đăng xuất|signout` — **không có kết quả nào**.

Không có nút logout, không có hàm logout, không có endpoint logout. Phiên server chỉ tồn tại trong 5 phút của một lần đăng nhập và tự chết.

Lý do kiến trúc: "đăng nhập" chỉ để **lấy được một chuỗi**. Sau khi chuỗi đã nằm trên máy, phiên server không còn ý nghĩa. App không có khái niệm "phiên đăng nhập" lâu dài — chỉ có "đang có chuỗi hay không".

### 2.2. Thứ duy nhất tương đương đăng xuất

Lệnh `remove_connect_string` — tức là **xoá chuỗi kết nối**:

```csharp
SaveStringConnect("");
isHoiCloseForm = false;
Application.Restart();
```

Người dùng thấy hai hộp thoại xác nhận liên tiếp:

```
⚠️ Chương trình sẽ xóa chuỗi kết nối và khởi động lại, bạn có thể kết nối với 1 tài khoản GG khác bằng chuỗi kết nối khác!
[Xóa chuỗi kết nối?]
[Xác nhận?]
```

Sau khi xoá, app **tự khởi động lại** (`Application.Restart()`), và lần khởi động kế tiếp sẽ đọc được chuỗi rỗng → hiện trang nhập chuỗi / đăng nhập.

Có một lệnh khác tên `reconnect` cũng restart app nhưng **không** xoá chuỗi — nó chỉ khởi động lại, giữ nguyên tài khoản.

### 2.3. Chuỗi kết nối lưu ở đâu

Phụ thuộc app đang chạy kiểu nào. `IsInstalled()` = đường dẫn assembly có chứa `"Program Files"`.

| Kiểu chạy | Thư mục | File |
|---|---|---|
| Cài đặt (in `Program Files`) | `%LOCALAPPDATA%\JQ_Projects` | `s.txt` |
| Portable | cạnh `GGTT.exe` | `string_connect_gg.txt` |

Đọc lúc khởi động: `File.ReadAllText(SaveStrConnectPath)` — nếu chưa có file thì coi như rỗng.

Ghi: nếu file chưa tồn tại thì tạo mới với **UTF-8 BOM**, sau đó `File.WriteAllText`.

Log khởi động chỉ in **10 ký tự đầu + `***`**, không in toàn bộ chuỗi:

```
Chuỗi kết nối tài khoản: abc123defg***
```

### 2.4. Dùng lại chuỗi = "đăng nhập" không cần xác thực

Vì chuỗi là **bearer credential** thuần tuý, ai có file `s.txt` / `string_connect_gg.txt` thì có tài khoản đó. App không có bước xác thực lại, không có refresh token, không có hạn dùng phía client cho chuỗi (hạn dùng thuộc tính VIP mới có hạn, xem §3).

Đây là điểm cần lưu ý về an toàn: **bảo vệ file này tương đương bảo vệ mật khẩu.** Không chia sẻ log, không commit thư mục `JQ_Projects`, không copy file sang máy khác nếu không tin máy đó.

### 2.5. Đổi tài khoản khi đang mở cửa sổ nhóm

Nếu người dùng đổi chuỗi trong lúc cửa sổ quản lý nhóm đang mở, app **không** tự đóng nhóm. Thay vào đó, tick 30 giây kế tiếp sẽ phát hiện `teamConnection != StringConnectTiktokLive` và đặt:

```
Tài khoản GGTT đã đổi. Đóng và mở lại quản lý nhóm.
```

Quyền VIP của tài khoản cũ bị vô hiệu hoá ngay (`teamAllowedUntil = MinValue`).

---

## 3. VIP / entitlement

### 3.1. "VIP" thực chất gác cái gì

Chỉ một thứ: **quản lý nhóm** (Team) — bảng điểm nhóm, nhận quà, PK kênh, overlay hiển thị trên live.

Không gác: đọc bình luận, Google TTS, hiệu ứng, shop, mở Setting, đổi ngôn ngữ.

### 3.2. Bản ghi `Access` — ý nghĩa từng trường

Server trả JSON, client deserialize thành:

```csharp
internal sealed record Access(
    bool Allowed,
    string AccountId,
    string Plan,
    double Days,
    double RankDays,
    string LogActivate,
    int ValidForSeconds);
```

| Trường | Ý nghĩa | Client kiểm tra gì |
|---|---|---|
| `Allowed` | server cho phép hay không | phải `true` |
| `AccountId` | ID tài khoản **phía server** | phải không rỗng **và toàn chữ số ASCII** |
| `Plan` | gói | phải đúng `"trung"` hoặc `"vip"` |
| `Days` | số ngày còn lại của gói | phải `> 0` |
| `RankDays` | số ngày còn lại của quyền xem BXH | phải `> 0` |
| `LogActivate` | cờ kích hoạt | phải đúng chuỗi `"yes"` |
| `ValidForSeconds` | **thời gian thuê** của lần xác thực này | bị clamp, xem §3.4 |

`AccountId` là ID server, **không phải** TikTok username, và **không phải** chuỗi kết nối. Nó được dùng làm tên thư mục dữ liệu nhóm: `TeamData/<AccountId>`.

### 3.3. Quy tắc chấp nhận chính xác

Đây là toàn bộ logic quyết định "cho vào hay không", không có chỗ nào khác:

```
allowed =
      access != null
   && access.Allowed == true
   && access.AccountId không rỗng
   && access.AccountId toàn chữ số 0-9
   && access.Plan ∈ { "trung", "vip" }
   && access.Days > 0
   && access.RankDays > 0
   && access.LogActivate == "yes"
```

Sai bất kỳ điều kiện nào → ném `InvalidOperationException` với thông điệp ưu tiên `message` từ server; nếu server không gửi `message` thì dùng câu mặc định:

```
Cần còn ngày Trung/VIP và BXH để dùng quản lý nhóm.
```

So sánh chuỗi là **ordinal, phân biệt hoa thường**. `"VIP"`, `"Yes"`, `" vip"` đều **không** hợp lệ.

`message` từ server chỉ được dùng nếu: là chuỗi, độ dài 1..500. Không thì bỏ qua.

### 3.4. Thời hạn rất ngắn — đây là thiết kế có chủ ý

```csharp
teamAllowedUntil = DateTimeOffset.UtcNow.AddSeconds(Math.Clamp(access.ValidForSeconds, 1, 65));
```

Tức là: dù server có nói `ValidForSeconds = 86400`, client **vẫn** chỉ tin **65 giây**.

Kết hợp với tick:

```csharp
teamTimer = new Timer { Interval = 30000 };   // 30 giây
```

Nghĩa là quyền VIP được **hỏi lại mỗi 30 giây** khi cửa sổ nhóm mở. Đây là lý do app không lưu kết quả kiểm tra VIP xuống đĩa: không có "cache offline".

Hệ quả thực tế cần biết:
- Mất mạng giữa chừng → sau tối đa 65 giây quyền hết hạn → nhận quà dừng.
- Server đổi plan của bạn → có hiệu lực trong ≤ 65 giây.
- Nếu server trả `ValidForSeconds = 0` hoặc âm, clamp thành **1 giây** — coi như gần như tắt ngay.

### 3.5. Ba nơi dùng `TeamAllowed`

```csharp
private bool TeamAllowed
{
    get
    {
        if (teamStore != null && UtcNow < teamAllowedUntil)
            return teamConnection == StringConnectTiktokLive;
        return false;
    }
}
```

Nghĩa là phải đồng thời: đã mở store, còn hạn thuê, **và** chuỗi trên form vẫn đúng chuỗi lúc mở nhóm. Đổi chuỗi → `false` ngay lập tức dù `teamAllowedUntil` còn hạn.

Ba consumer:

**1. `TeamGiftsAllowed`** — thêm một lớp:
```csharp
if (TeamAllowed) return teamLogActive;
return false;
```
`teamLogActive` là cờ từ dữ liệu nhóm (`logActive == "True"`), tức là người dùng có bật nhận quà trong nhóm hay không. Cả hai phải cùng đúng.

**2. `TeamReceiving`** — thêm lớp thứ ba:
```csharp
if (TeamGiftsAllowed && teamConnected) return TeamReceivingGroup() != null;
```
`teamConnected` = đang bắt được live TikTok. `TeamReceivingGroup()` = nhóm đang chọn có thành viên hoặc có PK đang bật.

**3. `window.GGTTTeamTransport.configure({enabled: ...})`** — kill-switch ở tầng vận chuyển:
```javascript
window.GGTTTeamTransport.configure({
  enabled: teamStore != null && TeamAllowed,
  groupId, previewGroupId, channel, channelUid, activation
})
```
Lớp JS phía overlay nhận `enabled` và tự tắt khi `false`. Đây là lớp phòng thủ thứ hai: dù JS cố gọi, transport vẫn đóng.

### 3.6. Bảng chặn ở phía xử lý sự kiện

Hai chỗ kiểm tra `TeamAllowed` trực tiếp, không qua property nào khác:

**(a) Danh mục nhóm** — chỉ chấp nhận khi có quyền:
```
type == "team_catalog" && teamScoring != null && TeamAllowed && activation khớp
```

**(b) Chấm điểm quà:**
```csharp
if (teamScoring != null && TeamStoreGiftAllowed(gift) && activation match) { ... }
...
window.GGTTTeamTransport?.ack(gift.DeliveryId);   // LUÔN chạy, không điều kiện
```

Chi tiết cuối này quan trọng để hiểu hành vi: **`ack` luôn được gửi**, kể cả khi quà bị bỏ qua vì không có quyền. Lý do là để overlay phía web không bị kẹt hàng đợi — nếu không ack, quà sẽ tồn tại mãi trong queue của trang và có thể gây trùng lặp khi quyền được khôi phục. Quà không có quyền thì **không được ghi vào store**, nhưng vẫn được xác nhận đã nhận.

`TeamStoreGiftAllowed` có ngoại lệ: nếu là quà **test** (`TeamPreviewService.IsTest(gift)`) thì chỉ cần `TeamAllowed`; quà thật thì cần `TeamGiftsAllowed` (tức là thêm `teamLogActive`).

### 3.7. `activation` — khoá phiên thứ hai

Ngoài `TeamAllowed`, cả `team_catalog` và chấm điểm quà đều so `activation` khớp. Đây là một chuỗi token sinh ra khi mở cửa sổ nhóm; nó bị đổi mỗi lần mở lại. Tác dụng: message từ một phiên overlay cũ (ví dụ trang chưa reload sau khi đóng/mở nhóm) bị loại, không lọt vào store của phiên mới.

Nó cũng được truyền xuống JS trong `configure({activation})` ở §3.5.

### 3.8. Khi kiểm tra VIP thất bại

`TeamTick` bắt mọi exception và **không** đóng cửa sổ nhóm. Thay vào đó đặt `teamStatus`:

- `InvalidOperationException` → hiện đúng `ex.Message` (tức là thông điệp server hoặc "Cần còn ngày Trung/VIP và BXH để dùng quản lý nhóm.")
- Lỗi khác (mạng, timeout, JSON) → `"Không kiểm tra được hạn dùng. Nhận quà sẽ tự tiếp tục khi xác thực thành công."`

Điểm cần hiểu: **nhóm vẫn mở**, dữ liệu vẫn xem được, nhưng `TeamAllowed` là `false` nên nhận quà và vận chuyển đều tắt cho tới lần kiểm tra thành công kế tiếp.

### 3.9. Thông điệp lỗi từ `TeamAccessClient`

Nguyên văn, người dùng sẽ thấy đúng những câu này:

| Tình huống | Câu |
|---|---|
| Chuỗi rỗng | `Hãy nhập chuỗi kết nối tài khoản GGTT trước.` |
| Timeout 12 giây | `Kiểm tra hạn dùng quá thời gian chờ. Kiểm tra kết nối đến jqsvn.com rồi thử lại.` |
| Không kết nối được | `Không kết nối được máy chủ kiểm tra hạn dùng jqsvn.com. Kiểm tra mạng rồi thử lại.` |
| HTTP 404 | `Máy chủ chưa có endpoint quản lý nhóm (HTTP 404). Upload ggtt-team-access.php và ggtt-team.php vào /google_tiktok/ trên jqsvn.com.` |
| 3xx redirect | `Endpoint kiểm tra hạn dùng bị chuyển hướng (HTTP {code}). Kiểm tra cấu hình /google_tiktok/ggtt-team-access.php trên máy chủ.` |
| 403 (HTML) | `Endpoint quản lý nhóm trả HTTP 403 dạng HTML, chưa đọc được lý do kiểm tra quyền. Upload bản mới ggtt-team-access.php và ggtt-team.php; nếu vẫn lỗi, kiểm tra log PHP/Nginx trên máy chủ.` |
| 2xx nhưng không phải JSON object | `Endpoint kiểm tra hạn dùng trả phản hồi không hợp lệ (HTTP {code}). Kiểm tra /google_tiktok/ggtt-team-access.php và log PHP trên máy chủ.` |
| 4xx/5xx khác có `message` | dùng `message` từ server |
| 4xx/5xx khác không `message` | `Máy chủ từ chối kiểm tra hạn dùng (HTTP {code}). Kiểm tra endpoint ggtt-team-access.php.` |

Giới hạn phản hồi: **32 768 byte**. Lớn hơn → coi là không hợp lệ, không parse.

---

## 4. Ranh giới tin cậy (trust boundary)

Mọi thứ liên quan đăng nhập và nhóm chỉ chạy khi view hiện tại là URL tin cậy:

```csharp
// DesktopSafety.IsTrustedAppUrl
scheme == "https"
&& port == 443
&& UserInfo rỗng
&& IdnHost ∈ { "jqsvn.com", "www.jqsvn.com" }
```

Kiểm tra này áp dụng cho:
- các cổng đăng nhập (`desktop_login`, gọi `check_connect_string`)
- phát tín hiệu vận chuyển nhóm (`GGTTTeamTransport.configure`)

Nghĩa là: nếu WebView bị điều hướng sang trang khác (kể cả subdomain khác cùng domain), **không** có lệnh đăng nhập nào được gọi và **không** có cấu hình transport nào được phát.

Có một chi tiết đáng chú ý: `DesktopSafety.AddConnectionString(url, connectionString)` ném
`ArgumentException("URL cửa sổ phải thuộc HTTPS jqsvn.com.")` khi URL không hợp lệ. Tức là app chủ động **không** nhét chuỗi kết nối vào URL của cửa sổ không tin cậy.

---

## 5. Bảng endpoint

| Endpoint | Phương thức | Dùng cho | Phản hồi mong đợi |
|---|---|---|---|
| `https://jqsvn.com/google_tiktok/ggtt-desktop-login.php` | POST JSON | bắt đầu / poll / ack / cancel phiên đăng nhập | JSON `{status, request_id, user_code?, connection_string?, message?}` |
| `https://jqsvn.com/google_tiktok/ggtt-team-access.php` | POST form `str_connect` | kiểm tra quyền VIP | JSON `Access` |
| `https://jqsvn.com/google_tiktok/webview_checklogin.php?str_connect=&ver=&rec=` | GET | **cửa sổ Setting** (WebView2 riêng), kiểm tra chuỗi trước khi cho dùng Setting | HTML |
| `https://jqsvn.com/google_tiktok/z0-new-schema-webview-jq.html?ver=<epoch>` | GET | trang UI chính + form đăng nhập | HTML + JS có `check_connect_string`, `desktop_login`, `desktop_login_state` |
| `https://jqsvn.com/google_tiktok/game-store.php?str_connect=&ver=` | GET | cửa sổ Game Store (WebView2 riêng) | HTML |
| `https://jqsvn.com/google_tiktok/ggtt-team-relay.php` | POST form / JSON | đăng ký + đẩy overlay nhóm lên server *(class có, nhưng **không có caller** trong build 1.1.4.13 — xem ghi chú dưới)* | JSON `{grant, validForSeconds}` |
| `https://jqsvn.com/google_tiktok/ggtt-team.php` | GET (WebView) | trang quản lý nhóm | HTML |

**Về `webview_checklogin.php`:** khác với các endpoint gọi bằng HTTP client, nó là URL được nạp vào WebView2 của cửa sổ `Google_Tiktok_Setting`:

```csharp
string uri = "https://jqsvn.com/google_tiktok/webview_checklogin.php?str_connect="
           + Uri.EscapeDataString(strconect ?? "")
           + "&ver=" + DateTimeOffset.UtcNow.ToUnixTimeSeconds()
           + "&rec=" + Uri.EscapeDataString(rec ?? "");
webView21.CoreWebView2.Navigate(uri);
```

Ba tham số: `str_connect` (chuỗi kết nối hiện tại), `ver` (epoch giây, chống cache), `rec` (tham số `rec` truyền từ form chính xuống — dùng làm gì thì phía client không rõ). Chạy trong `Google_Tiktok_Setting_Shown`, tức là **mỗi lần mở cửa sổ Setting**. Nghĩa là mở Setting cũng là một lần trang remote kiểm tra chuỗi kết nối.

Lưu ý: chuỗi kết nối bị đưa vào **query string** ở đây (`?str_connect=...`), tức là nằm trong URL của trang. So với đường đăng nhập (§1) chỉ gửi qua POST body, đây là bề mặt lộ rộng hơn (URL có thể vào history/log của WebView2). Đáng ghi nhận khi đánh giá an toàn.

**Về `game-store.php`:** cùng dạng. Hai chỗ nạp nó vào `gameStoreWebView`, cả hai đều đặt chuỗi kết nối vào query:
- `ReloadGameStoreWebViewAsync` (`Google_Tiktok_Form.cs:3014`) — nạp lại khi cửa sổ Game Store đã mở;
- `ShowGameStore` (`Google_Tiktok_Form.cs:3176`) — lần mở đầu tiên.

Vậy chuỗi kết nối đi vào query string ở **hai** bề mặt: `webview_checklogin.php` (Setting) và `game-store.php` (Game Store, hai chỗ nạp). URL trang chính thì **không** — nó chỉ nhận `ver`. Đây là điểm cần biết khi nói về lưu trữ/lộ credential.

**Về `ggtt-team-relay.php`:** class `TeamOverlayRelay` (`GGTT.Team/TeamOverlayRelay.cs`) có đủ code đăng ký (`action=register`, `token`, `str_connect` → lấy `grant`) và đẩy frame overlay, kèm vòng retry 1/2/4/6/8/10 s. Nhưng **không có chỗ nào `new TeamOverlayRelay(...)` trong build này** — grep toàn bộ `GGTT/` và `GGTT.Team/` chỉ ra định nghĩa class và constructor, không có caller. Nghĩa là đường overlay-đẩy-lên-server hiện **không chạy** trong 1.1.4.13; có thể là code chờ dùng hoặc tàn dư. Không nên mô tả nó như hành vi đang hoạt động.

**Giới hạn quan trọng của tài liệu này:** toàn bộ hành vi **phía server là CHƯA BIẾT**. Các file PHP trên không có trong tay, không được phân tích, và theo ràng buộc của phiên làm việc thì không được gửi request tới chúng. Mọi mô tả ở trên là **phía client** — tức là những gì app gửi đi, những gì app chấp nhận, và những gì app làm khi từ chối. Server thực sự kiểm tra gì, lưu gì, tính `Days`/`RankDays` ra sao — không rõ.

---

## 6. Tóm tắt hành vi khi dùng bình thường

**Lần đầu mở app:**
1. Đọc `s.txt` / `string_connect_gg.txt`. Rỗng → `Chuỗi kết nối tài khoản: (trống)`
2. `InitBrowser` nạp trang remote
3. `CheckFirstTime` đợi `WebViewReady`, đợi `check_connect_string` tồn tại
4. `desktopLoginReady = true` → báo trang `desktop_login_state({available:true, …})`
5. Trang hiện form: ô chuỗi kết nối + nút Facebook + nút Google

**Người dùng dán chuỗi:**
6. Trang gọi `setting_app_strconnect` → app ghi file + gọi `OnConnectionStringAcceptedAsync`
7. Account coi như đã kết nối, không cần xác thực gì thêm

**Người dùng đăng nhập OAuth:**
6'. Trang gọi `desktop_login("google")` → §1.2 chạy → chuỗi về → app gọi `check_connect_string` → trang xác nhận → app ghi file

**Mở quản lý nhóm:**
8. `Kiểm tra hạn dùng trên máy chủ` → `CheckAsync` → nếu qua → thư mục `TeamData/<AccountId>`
9. Tick 30 giây hỏi lại liên tục; mỗi lần gia hạn ≤ 65 giây
10. Mọi lần `TeamAllowed` = `false`: tắt nhận quà, tắt transport, nhưng không đóng cửa sổ

**Đăng xuất:** không có. Chỉ có "Xoá chuỗi kết nối" → restart → trạng thái như lần đầu.

---

## 7. Những điểm dễ hiểu sai

- **"Đăng nhập" không tạo ra phiên lâu dài.** Nó chỉ lấy một chuỗi. Chuỗi chết hay sống là do server quyết định khi dùng, không phải do app.
- **"VIP" không phải trạng thái account.** Nó là một lần trả lời của server, có hạn ≤ 65 giây, hỏi lại mỗi 30 giây.
- **Hai tầng độc lập.** Có chuỗi hợp lệ mà hết VIP → app vẫn dùng bình thường; chỉ nhóm tắt. Có VIP mà chuỗi bị đổi → `TeamAllowed` = `false` ngay cả khi `teamAllowedUntil` còn hạn.
- **Không có cache VIP.** Tắt mạng 65 giây là đủ để mất quyền nhận quà.
- **Quà vẫn `ack` khi bị từ chối.** Không phải bug; là để tránh kẹt queue phía overlay.
- **`AccountId` không phải chuỗi kết nối.** Nó là ID server, dùng làm tên thư mục dữ liệu nhóm. Đổi tài khoản = đổi thư mục = dữ liệu nhóm tách biệt.

---

## 8. Giới hạn của tài liệu và bảo hộ bản quyền

Tài liệu này **chỉ mô tả phía client** của một sản phẩm của bên thứ ba. Nó:

- **không** chứa binary gốc `GGTT.dll`;
- **không** chứa CIL thô (`evidence/cil/**`);
- **không** chứa khoá công khai RSA proprietary tại `0x700061e8`;
- **không** chứa nội dung của bất kỳ file PHP nào phía server (những file này không có trong tay);
- **không** đưa ra hướng dẫn vượt qua cơ chế cấp quyền, giả mạo phản hồi server, hay sửa binary để bỏ kiểm tra.

Mã nguồn decompile tại `ggtt-src/` là **tác phẩm phái sinh** của phần mềm proprietary của bên thứ ba. Không được công bố. Tài liệu này mô tả **hành vi** quan sát được từ mã đó, phục vụ mục đích hiểu và bảo trì trên máy cục bộ — không phải để tái phân phối sản phẩm hay né giấy phép.
