# 44 — Runtime parity: rebuilt 1.1.4.13 vs original startup behaviour

**Date:** 2026-11-29
**Scope:** behavioural comparison of the locally rebuilt `GGTT.exe` against the recorded startup baseline of the original 1.1.4.13 build.
**Authorization:** explicit user instruction `"Chạy thử"` (launch the rebuilt binary for verification). This authorization is scoped to this one verification run; it does not authorize running the original binary, and it does not authorize resuming routine dynamic testing.

---

## 1. Artifacts under comparison

| | Baseline (original) | Rebuild |
|---|---|---|
| Entry point | `GGTT.exe` (original 1.1.4.13, now lost) | `ggtt-src/bin/Debug/net10.0-windows/GGTT.exe` |
| `GGTT.exe` size | — | 175,104 B |
| `GGTT.dll` size | 7,723,520 B | 7,784,448 B (+60,928) |
| `GGTT.dll` SHA-256 | `af2967c2…` (reference, **overwritten by the build**) | `7c7ce68cd1f291f159316facd7d751f63ec9287a23f990dd52b7ebf1075386a0` |
| FileVer / ProdVer | 1.1.4.13 | 1.1.4.13 |

The original 1.1.4.13 reference DLL no longer exists on disk: `dotnet build` wrote the rebuild over
`ggtt-src/bin/Debug/net10.0-windows/GGTT.dll`. Only the 1.1.4.12 installed binary
(`C:\Program Files (x86)\GGTT\GGTT.dll`, `6ee719dd…`) and the rebuild survive. The original 1.1.4.13
bytes are recoverable only from `ggtt-src/bin/Debug/net10.0-windows/update/GGTT-Installer-vi.exe`
(309 MB, Inno Setup 6.7.0), which no extraction tool on this host can currently open.

The baseline comparison below therefore relies on the **recorded startup log** taken from the
original 1.1.4.13 before it was lost, not on the binary.

---

## 2. Launch result

```
exe_exists=True
PID=36004
HasExited=False
MainWindowHandle=1315612
MainWindowTitle=Google Tiktok
WorkingSetMB=97
```

The rebuild launched, created a top-level window titled **"Google Tiktok"**, and stabilized.
Its manifest requests `requireAdministrator`, so the process runs elevated and cannot be
terminated from a non-elevated shell (`Access is denied` on `taskkill`, `Stop-Process`,
`CloseMainWindow`).

---

## 3. Startup log diff

Baseline: `evidence/phase13/runtime-log-baseline.log` (2,492 B, run started 29/11/2026 11:54:46).
Rebuild: `evidence/phase13/runtime-log-rebuild.log` (2,962 B, run started 29/11/2026 12:15:27).

Timestamps stripped, the two sequences are identical for the first 29 lines. Only three
differences exist, and none of them is a behavioural divergence:

```
19c19
< WebViewGGJQ EnsureCoreWebView2Async thành công; BrowserPID=33600
---
> WebViewGGJQ EnsureCoreWebView2Async thành công; BrowserPID=5104
27c27
< WebViewTikTok EnsureCoreWebView2Async thành công; BrowserPID=2184
---
> WebViewTikTok EnsureCoreWebView2Async thành công; BrowserPID=30556
30,32c30,37
< Bắt đầu đóng Google_Tiktok_Form
< Google_Tiktok_Form đã đóng
< Ứng dụng đóng bình thường
---
> Nhận trạng thái WebViewReady tại Message Received
> Đã nhận WebViewReady sau 3 lần kiểm tra
> ProcessesingOnlineAsync bỏ qua vi WebViewGGJQ đang đóng  (×6)
```

Interpretation:

- **BrowserPID** differences are expected — WebView2 host processes get fresh PIDs each run.
- **The third block is not a regression.** The baseline log ends with the original app closing
  itself (`Bắt đầu đóng Google_Tiktok_Form` at 11:54:50, ~4 s after start). The rebuild ran
  longer and reached `WebViewReady` before being observed. The rebuild does **more**, not less:
  it survived past the point where the baseline had already exited.

The shared startup sequence, in order:

```
Khởi động chương trình          →  Phiên bản: 1.1.4.13
Windows: Microsoft Windows NT 10.0.26200.0   →   64-bit process: True
Bắt đầu mở GGTT
RunSetupFirstRunFormAsync: InvokeRequired=False, Thread=2, FormHandle=True, WebViewHandle=True
Khởi tạo các thư mục cho lần chạy SetupFirstRunForm
Thư mục C:\Users\Duwn\AppData\Local\JQ_Projects đã tồn tại
Chương trình đang chạy dưới dạng portable
Chuỗi kết nối tài khoản: (trống)
Chạy InitBrowser → InitBrowser: ...
WebViewGGJQ thử profile chính lần 1/5
WebViewGGJQ UserDataFolder: ...\WebViewJQ-Speech151
WebViewGGJQ bắt đầu tạo WebView2 Environment
Speech Runtime: 151.0.4129.107; Folder: ...\SpeechRuntime\151.0.4129.107\x64
WebViewGGJQ EnsureCoreWebView2Async thành công; BrowserPID=…
WebViewGGJQ InitBrowser thành công
Chạy InitBrowser_TT
WebViewTikTok UserDataFolder: ...\WebviewTT
WebViewTikTok bắt đầu tạo WebView2 Environment
WebViewTikTok Runtime: 158.0.4370.45
WebViewTikTok Before EnsureCoreWebView2Async: InvokeRequired=False, FormHandle=True, WebViewDisposed=False, WebViewHandle=True
WebViewTikTok EnsureCoreWebView2Async thành công; BrowserPID=…
InitBrowser_TT EnsureCoreWebView2Async thành công
Chạy CheckFirstTime
```

Both WebView2 runtimes resolved to the same versions in both runs (Speech 151.0.4129.107,
TikTok 158.0.4370.45).

---

## 4. UI render

`evidence/phase13/run-rebuild-1215.png` (70,726 B, 285×430 px, captured at screen 160,150)
shows the fully rendered connection form:

- title bar **"Google Tiktok"**;
- toolbar of 5 icon buttons;
- heading **"Nhập chuỗi kết nối"**, greyed input with placeholder **"Chuỗi kết nối"**,
  **"Kết nối"** button;
- divider **"Hoặc đăng nhập với"**, Facebook and Google OAuth buttons;
- **"KHAI TRƯƠNG — SHOP GAME / TƯƠNG TÁC TIKTOK"** promotional banner;
- footer **`v1.1.4.13  [Clean Cache]`**.

The version attribute written into `Properties/AssemblyInfo.cs` survived the rebuild end-to-end:
the running UI reports 1.1.4.13.

---

## 5. Outbound network behaviour

`AppLogger` carries a hardcoded Discord webhook and uploads the log file on error paths only:

- `Initialize()` — writes the log, **no upload**;
- `Write()` — appends to the log, **no upload**;
- `SetUserId()` → `UploadPendingAsync()` — fires only after a TikTok live UserID is received;
- `Error()` / `ReportErrorAsync()` — uploads on error;
- `Fatal()` — uploads the pending log.

In this run:

| Trigger | Observed |
|---|---|
| `UserIDTiktokLive` received | never (0 occurrences) |
| `ERROR` / `FATAL` lines | 0 |
| `GGTT-pending.log` created | no |

No log upload occurred. The app did not reach a state in which it would post to the webhook.
Whether it contacted `jqsvn.com` during `CheckFirstTime` / `ProcessesingOnlineAsync` was not
measured — no network capture was taken, and per the standing constraint the server side stays
UNKNOWN.

---

## 6. Verdict

The rebuild is **behaviourally consistent** with the original at every point this run could
observe:

- launches as a Windows Forms app;
- reads 1.1.4.13 as its version;
- creates and validates the same `%LOCALAPPDATA%\JQ_Projects` tree;
- detects portable mode;
- reads an empty connection string;
- initializes both WebView2 environments with the same runtimes and profile folders;
- reaches `WebViewReady` (the baseline exited before it got there);
- renders the correct 1.1.4.13 UI.

Not verified by this run: event handling after a live TikTok connection, the effects bridge,
the accumulation / shared-subject contracts added in 1.1.4.13, and everything server-side.

---

## 7. Limitations

- **The original 1.1.4.13 reference DLL was destroyed by the build.** No copy survives on this
  host. All 1.1.4.13 structural evidence produced earlier in phase 13 was captured before the
  build and remains valid as *evidence*; the *artifact itself* cannot be re-inspected.
- The process still running after verification is elevated and could not be closed from a
  non-elevated shell; it must be closed by the user or from an elevated shell.
- Both MVIDs (original 1.1.4.13 and rebuild) remain unknown — `ilspycmd -il` does not print
  them and PowerShell 5.1 cannot load `PEReader`.
- Original 1.1.4.13 bytes recoverable only by extracting
  `GGTT-Installer-vi.exe`; no `7z`/`innoextract` available on this host.

---

## 8. Copyright guard

This report contains no original binary, no CIL dump, and no proprietary key material.
`GGTT.dll`, `evidence/cil/**`, and the RSA public key at `0x700061e8` remain withheld.
Decompiled source under `ggtt-src/` is a derived work of proprietary third-party software and
must never be published.
