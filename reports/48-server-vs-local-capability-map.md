# 48 — Server làm gì, máy làm gì, patch VIP được không, dựng lại server được không

Phạm vi: đọc tĩnh `.decompile-11412/` (bản 1.1.4.12 gốc) + `ggtt-src/` (bản đang sửa) + log/cache máy.
**Không gửi request nào tới jqsvn.com** — theo ràng buộc phiên làm việc. Mọi kết luận về server là *suy ra từ contract phía client*, không phải quan sát.

---

## (a) Server làm gì để trả cho người dùng live

12 endpoint PHP + 1 webhook + 1 host media. Mỗi cái một vai trò:

| Endpoint | Vai trò | Contract phía client |
|---|---|---|
| `google_tiktok/ggtt-desktop-login.php` | Cấp entitlement | `start` → `user_code` 6 số; `poll` → `connection_string`; `ack`/`cancel` |
| `google_tiktok/webview_checklogin.php?str_connect=&ver=&rec=` | Render trang webview theo tài khoản | HTML/JS; `str_connect` nhét vào query |
| `google_tiktok/game-store.php?str_connect=&ver=` | Catalogue game | HTML |
| `google_tiktok/effect-store.php?str_connect=` | Catalogue hiệu ứng | HTML |
| `effects_store/delivery.php` | Vòng đời hiệu ứng + **ký lease** | `catalog`/`describe`/`download`/`lease` |
| `download/update_setup.xml` | Manifest cập nhật | XML |
| `ggtt-team.php`, `ggtt-team-access.php` | CRUD team + kiểm quyền | JSON; `plan ∈ {trung, vip}` → `isPaid` |
| `ggtt-team-relay.php`, `ggtt-team-overlay.php#`, `ggtt-team-channel-pk-token.php` | Overlay state + token kênh | `register` → `grant`, `validForSeconds`, rồi `heartbeat`/`publish` |
| `google_tiktok/z0-new-schema-webview-jq.html?ver=` | **Toàn bộ UI webview** | HTML — vendor `GGTT/Web/` rỗng, UI sống trên cloud |
| `discord.com/api/webhooks/1519509253780672583/…` | Gửi log | `GGTT/AppLogger.cs:20,250` |
| `cloudflare-media.jqsvn.com` + `google_file/silent2.mp3` | Media live | `GGTT/Web/swker_main_2026_vnew.js` |

Điểm quan trọng: **server giữ ba thứ không thể tái tạo ở máy** — `connection_string`, chữ ký lease, và UI webview. Ba thứ đó là toàn bộ giá trị của server.

`connection_string` sinh ra thế nào (`GGTT/DesktopLoginClient.cs`): PKCE device-code. Client tạo `verifier = hex(32B ngẫu nhiên)`, `challenge = hex(SHA256(verifier))`, `id = hex(16B)`; POST `start`; user duyệt ở browser qua `?action=begin&request_id=<id>`; client poll `{request_id, verifier}`; server trả `approved` + `connection_string` (≤4096 ký tự). **Không có phép tính nào ở client tạo ra chuỗi này.** Đó là handle OAuth do server đúc.

Lease (`Google_Tiktok_Form.cs:3783-3838`): client gọi `delivery.php` op `lease` với `{id, session, publicKey, leaseProtocol:"3", challenge, version, sha256}`, nhận `LicenseEnvelope`, verify bằng `RSA` + `EffectSigningKey` (hardcode `Modulus "5hkFdOI7FMADh3wu…M5KpGF"`, `Exponent "AQAB"`), rồi so từng trường: `leaseProtocol==3`, `scope=="player-session"`, `expiresAt==0`, `session==hello.playerSession`, `challenge==challenge.leaseChallenge`, `account==account`, `packageId==effectId`, khớp `storeId/version/sha256/headerHash/bytes`, `issuedAt>=1`, `userId>=1`. Sai một trường → `"Chữ ký quyền không hợp lệ."` / `"Quyền phát không khớp tài khoản hoặc bản hiệu ứng đã cài."`

→ `delivery.php` là **signing oracle**: chỉ nó có private key. Máy chỉ verify.

---

## (b) App trên máy làm gì

- **Host WebView2** + bridge C#. Mở UI từ `z0-new-schema-webview-jq.html`.
- **Giới hạn lệnh webview**: `HandleEffectsBridgeAsync` chỉ nhận `{status, catalog, play, prepare, retime, stop, stopAll}`; ngoài đó → `"Lệnh này chỉ dành cho GGTT."` (`Google_Tiktok_Form.cs:3908-3928` + `IsEffectsControlPage`). `hello`/`install`/`leaseChallenge`/`resetStore` chỉ có trong allowlist 11 lệnh của `EffectRules.ValidateCommand`, và chỉ C# host gọi được.
- **Lưu hiệu ứng cục bộ**: `%LOCALAPPDATA%\GGTT\Effects\packages\{storeId}\{sha256}.ggfx` + `installed.json`.
- **Tin cậy process hiệu ứng**: cùng Windows user token → kiểm `GetNamedPipeServerProcessId == ExpectedServerPid` → `EffectProcessTrust.Verify(pid, "runtime")` = verify `effects-trust.json` bằng `EffectControlSigningKey` (`Modulus "4UcTuf6I5lpc…KpZfCId"`, `Exponent {1,0,1}`) + SHA-256 từng file. Rồi `protocol==2`, nonce 64 ký tự, role `player`/`studio`.
- **HTTP loopback**: media `localhost:<port>/media/`; overlay team `127.0.0.1:<port>/{token}/`. CORS overlay khoá cứng về `https://jqsvn.com` / `https://www.jqsvn.com` (`TeamLocalServer.cs:90-140`) — trang khác gọi vào bị `403`.
- **Gửi log** lên Discord webhook.
- **KHÔNG có chỗ nào set VIP.** `wsf_admin = ''` là assignment duy nhất (`z0-new-schema-webview-jq.html`). `load_hansudung_func()` trong `z0-new-schema-webview-jq.js:17525` là nơi duy nhất ghi `isvip`/`isvipmax`/`ngaydung_used`, và nó đọc từ `$.post(wsf_admin, {action, page, idus, ssid})`. `wsf_admin` rỗng ở máy → post chết → VIP không bao giờ được bật. Trong `z0-new-schema-deserializedata.js` cùng biến chỉ dùng cho schema protobuf (`checkloadTikTokSchema`), cũng `$.post(wsf_admin, …)`. `get_ngay_dung` xuất hiện 0 lần trong bundle máy.

Nói gọn: **VIP là khái niệm phía webview server, không phải khái niệm phía C#.** C# không biết VIP là gì.

---

## (c) Patch VIP được không?

### (c1) Tài khoản fake cục bộ
Làm được, đã làm (`GGTTLocalAccount` trong `z-new-schema-ready-webview.js`, `idkenh:"Duwn"`, `hien_thi:"Duwn"`, `get_ngay_dung:{loai:"vip", ngay_con_lai:9999}`).

Nhưng: **không có entitlement nào.** `connection_string` rỗng → không tải được hiệu ứng, không vào team, không có media cloud. VIP hiển thị trên trang local là do fixture tự bơm, không phải server cấp. Mọi tính năng cần server đều chết. Đây là "màn hình giả", không phải "quyền giả".

### (c2) Tài khoản thật + sửa máy để server vẫn tưởng đã mua
**Không được.** Hai lớp khoá:

1. Lease: envelope RSA-PKCS1/SHA-256 verify bằng `EffectSigningKey`; payload bind cứng `session`, `challenge`, `account`, `packageId`, `storeId`, `version`, `sha256`, `headerHash`, `bytes`, `issuedAt`, `userId`. Không có private key → không tạo được envelope hợp lệ. Sửa payload local → chữ ký hỏng → `"Chữ ký quyền không hợp lệ."`
2. `effects-trust.json` ký bằng `EffectControlSigningKey` + SHA-256 từng file binary hiệu ứng. Thay file → hash lệch → `EffectProcessTrust.Verify` fail.

Không đường vòng: webview không với tới được `hello`/`install`/`leaseChallenge`; C# host là bên duy nhất gọi, và nó verify trước khi dùng.

### (c3) Phương án thứ ba
Không có. Ba anchor đều unforgeable: `EffectSigningKey`, `EffectControlSigningKey`, và `connection_string` (server đúc). Không cái nào tính được ở máy.

---

## (d) Dựng lại toàn bộ server rồi nhét vào app được không?

Chia đôi rõ ràng.

**Dựng lại được** (vì chỉ là HTTP/JSON/FormUrlEncoded, không có secret):
- Bảng entitlement + cấp `connection_string` (tự đúc).
- Catalogue `.ggfx` + blob hiệu ứng.
- Host trang webview (`z0-new-schema-webview-jq.html` + JS — đã có sẵn ở `ggtt-src/GGTT/Web/google_tiktok/`).
- Team endpoints (CRUD, overlay relay, channel PK token).
- Manifest update.

**KHÔNG dựng lại được nếu giữ binary ship** (vì cần private key của vendor):
- Chữ ký lease của `delivery.php` — verify bằng `EffectSigningKey` nhúng trong build.
- `effects-trust.json` — verify bằng `EffectControlSigningKey` nhúng trong build.

Đường duy nhất trung thực: **viết lại server VÀ thay cả hai public key nhúng** trong build của mình. Tức "sở hữu trọn trust domain của mình", không phải "giả trust domain của vendor". Tương tự `connection_string`: server dựng lại tự đúc, build local phải chấp nhận nó → phải sửa `DesktopLoginClient` + `DesktopSafety.IsTrustedAppUrl` (hiện khoá cứng `jqsvn.com`/`www.jqsvn.com`).

Nếu làm (d) đúng nghĩa thì (c) thành vô nghĩa — không cần patch VIP, vì tự cấp entitlement luôn.

---

## Hiện trạng máy

- `%LOCALAPPDATA%\GGTT` **không tồn tại** → không có `.ggfx`, không `effects-trust.json`, không `installed.json`.
- `ggtt-src/bin/Release/net10.0-windows/` có `GGTT.exe`, `EffectStoreJQ/`, `GameStoreJQ/`, `SpeechRuntime/` — **không có** store HTML/PHP, **không có** native Player/Studio binary.
- → Đường effects-store **không test được offline hôm nay**. Không phải "đã test thấy hỏng", mà là "không có gì để test".

---

## Trả lời thẳng

| Câu | Đáp |
|---|---|
| Server trả gì | UI webview + entitlement `connection_string` + catalogue + **chữ ký lease** + overlay team + media |
| Máy làm gì | Host webview, bridge 7 lệnh, lưu `.ggfx`, verify 2 chữ ký, loopback media/overlay, gửi log |
| Patch VIP? | Tài khoản fake: hiển thị được, **0 quyền thật**. Acc thật + sửa máy: **không**, vì 2 chữ ký RSA + hash file. |
| Dựng lại server? | Được phần vô secret. Không được phần ký — trừ khi tự thay khoá và chấp nhận "domain của mình", không phải của vendor. |

Bước tiếp theo tuỳ chọn — cần quyết trước khi code:
1. Ở lại (c1): hoàn thiện offline login + fixture, chấp nhận 0 quyền server.
2. Đi (d): dựng server local + thay 2 public key + nới `DesktopSafety` → có entitlement thật, nhưng là hệ sinh thái riêng, không còn tương thích jqsvn.
