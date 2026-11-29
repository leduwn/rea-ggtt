# Nghiên cứu & Dịch ngược Kỹ thuật Ứng dụng GGTT (REA Analysis Project)

Dự án phân tích tĩnh, dịch ngược và tài liệu hóa toàn diện ứng dụng Windows desktop **GGTT** ("Google Tiktok / TikTok Interactive Tool") sử dụng công cụ **REA (Reverse Engineer Anything)** v6.8.0.

Mục tiêu cốt lõi: Phân tích kiến trúc, công nghệ, chức năng, business logic và các luồng xử lý dữ liệu để phục vụ việc nghiên cứu và tái triển khai độc lập (Clean-Room Reconstruction) bằng mã nguồn mới hoàn toàn.

---

## 1. Thông tin Đối tượng Phân tích (Target Specifications)

- **Tên ứng dụng**: GGTT (Google Tiktok Interactive Tool)
- **Tệp thực thi chính (Launcher)**: `C:\Program Files (x86)\GGTT\GGTT.exe`
  - Định dạng: AMD64 PE32+ Executable (175,104 bytes)
  - SHA-256: `a56efabe710a75d12df8c2aacd16870e6bdde371e8f43f22873cad1c2db7d94b`
  - Vai trò: .NET AppHost Bootloader (nạp CLR và ủy quyền cho `GGTT.dll`)
- **Module nghiệp vụ chính (Primary Logic)**: `GGTT.dll` — bản phân tích hiện hành **1.1.4.13**
  - Định dạng: ECMA-335 CLI Managed Assembly (PE32, AnyCPU, 7,723,520 bytes)
  - SHA-256: `af2967c2b1fd5c68e07aba2958ff34acf46538c7b8099570b5eebac3e8fa218a`
  - MVID: chưa truy vấn cho bản 1.1.4.13
  - Phiên bản: `1.1.4.13`
  - Target Framework: `.NETCoreApp,Version=v10.0` kết hợp `Microsoft.WindowsDesktop.App`
  - Thống kê: 514 TypeDefs, 2,737 MethodDefs, 3,036 Fields, 17,362 Call Edges, 2,401 User Strings.
  - Delta so với baseline **1.1.4.12** (`C:\Program Files (x86)\GGTT\GGTT.dll`, 7,709,184 bytes, SHA-256 `6ee719dd26a248e6295429e523c2220b8e87a4a98168ea0626174aa1fb0ef6b5`, MVID `298ab416-d58b-4c6d-8e4a-91f20ef739a1`): +14,336 bytes, +12 TypeDefs, +52 MethodDefs, +77 Fields, +289 Call Edges, +49 User Strings. Chi tiết: [reports/43-accumulation-and-shared-subject-delta.md](reports/43-accumulation-and-shared-subject-delta.md), [evidence/phase13/delta-11412-to-11413.json](evidence/phase13/delta-11412-to-11413.json).
- **Thư mục cài đặt**: `C:\Program Files (x86)\GGTT` (360 files đã đối soát chuẩn mực)
- **Workspace phân tích**: `rea-ggtiktok`

---

## 2. Cấu trúc Thư mục Dự án Workspace

```
rea-ggtiktok/
├── README.md                           # Báo cáo tổng quan dự án
├── reports/                            # Hệ thống báo cáo kỹ thuật 7 Phase chuẩn mực
│   ├── 01-environment.md               # Phase 1: Môi trường REA, host, providers
│   ├── 02-binary-inventory.md          # Phase 2: Kiểm kê nhị phân, PE headers, imports, checksums
│   ├── 03-technology-stack.md          # Phase 2: Phân tích 8 tầng công nghệ & ma trận clean-room
│   ├── 04-architecture.md              # Phase 3: Kiến trúc phân tầng, UI/CIL, SQLite, IPC
│   ├── 05-function-map.md              # Phase 3: Bản đồ hàm, CIL instruction anchors, token RVA
│   ├── 06-feature-analysis.md          # Phase 4: Phân tích 10 tính năng cốt lõi & data flows
│   ├── 07-reconstruction-roadmap.md   # Phase 5: Lộ trình tái triển khai độc lập (Clean-Room)
│   ├── 08-evidence-audit.md            # Phase 6: Kiểm toán toàn diện bằng chứng, giải quyết 5 mâu thuẫn
│   ├── 09-tiktok-event-pipeline.md     # Phase 6: Pipeline A - Bóc tách sự kiện TikTok Live
│   ├── 10-team-pk-scoring.md           # Phase 6: Pipeline B - Tính điểm Live PK & kế toán quà tặng
│   ├── 11-overlay-protocol.md          # Phase 6: Pipeline C - WebSocket overlay & HTTP media server
│   ├── 12-remaining-unknowns.md        # Phase 6: Ranh giới jqsvn.com, binary đóng & nhật ký rủi ro
│   ├── 13-phase7-consistency-audit.md  # Phase 7: Giải quyết mâu thuẫn 282 vs 360, 36 CIL, 7 claims
│   ├── 14-verified-behavior-contracts.md # Phase 7: Bộ hợp đồng hành vi chính thức được chứng minh
│   ├── 15-combo-accounting-edge-cases.md # Phase 7: Phân tích toán học 12 trường hợp biên kế toán
│   ├── 16-protocol-schema-verification.md# Phase 7: Lược đồ JSON WebSocket & bảng tra cứu 14 MIME
│   ├── 17-clean-room-specification.md  # Phase 7: Bản đặc tả kiến trúc kỹ thuật phòng sạch hoàn chỉnh
│   ├── 18-phase7-handoff.md            # Phase 7: Báo cáo tổng kết và chuyển giao toàn dự án
│   ├── 19-reverse-engineering-coverage.md # Phase 8: Đính chính CLAIM-06 & Ma trận độ bao phủ 2.685 method
│   ├── 20-ui-and-application-control-flow.md # Phase 8: Giao diện người dùng & luồng điều phối vòng đời
│   ├── 21-effects-and-scenario-engine.md # Phase 8: Động cơ kỹ xảo hình ảnh & kịch bản tương tác
│   ├── 22-ai-pose-and-obs-tracking.md  # Phase 8: Nhận diện chuyển động AI Squats & OBS Studio v5
│   ├── 23-game-hotkeys-and-automation.md # Phase 8: Minecraft RCON, Phím nóng Win32 & DirectX scancodes
│   ├── 24-persistence-and-lifecycle.md # Phase 8: winsqlite3 WAL, Sổ cái bất biến, cache dọn dẹp & update
│   ├── 25-cross-module-integration.md  # Phase 8: Bản đồ tương tác toàn hệ thống & kiểm soát backpressure
│   ├── 26-phase8-handoff.md            # Phase 8: Báo cáo tổng kết & chuyển giao toàn diện giai đoạn 8
│   ├── 27-phase9-coverage-reconciliation.md # Phase 9: Tái kiểm toán độ bao phủ, giải mã RSA & Named Pipe
│   ├── 28-conformance-test-audit.md    # Phase 9: Kiểm toán test tuân thủ, 11 đột biến & 15 kiểm thử biên
│   ├── 29-deep-algorithm-verification.md # Phase 9: Xác minh chỉ lệnh CIL 4 thuật toán cốt lõi (C1 - C4)
│   ├── 30-controlled-runtime-test-plan.md # Phase 9: Kế hoạch kiểm thử động an toàn trên máy ảo cô lập
│   ├── 31-controlled-runtime-observations.md # Phase 9: Nhật ký quan sát động (BLOCKED_PENDING_AUTHORIZATION)
│   ├── 32-evidence-reconciliation.md   # Phase 9: Đối soát 12 khẳng định kỹ thuật & nguyên tắc phòng sạch
│   ├── 33-phase9-handoff.md            # Phase 9: Báo cáo tổng kết & chuyển giao toàn diện giai đoạn 9
│   ├── 34-cross-phase-contradiction-audit.md # Phase 10: Kiểm toán giải quyết 5 mâu thuẫn A1-A5
│   ├── 35-canonical-symbol-and-evidence-index.md # Phase 10: Chỉ mục 2.685 phương thức & căn cước nhị phân
│   ├── 36-high-value-method-verification.md # Phase 10: Xác minh 55 method nghiệp vụ & 136 record DTOs
│   ├── 37-canonical-behavioral-contracts.md # Phase 10: Đóng băng khế ước hành vi chuẩn mực
│   ├── 38-test-validity-and-coverage.md # Phase 10: Kiểm toán độc lập chất lượng bộ test tuân thủ & đột biến
│   ├── 39-external-boundaries-and-security.md # Phase 10: Đặc tả ranh giới mạng, IPC, threat model & IP
│   ├── 40-final-technical-research-dossier.md # Phase 10: Hồ sơ nghiên cứu kỹ thuật chung quyết toàn dự án
│   ├── 41-phase10-handoff.md           # Phase 10: Báo cáo nghiệm thu & chuyển giao hoàn tất Phase 10
│   └── 42-phase11-residual-type-verification.md # Phase 11: Phân loại 200 method của 5 kiểu tồn đọng & giải trình +7
├── specifications/                     # Bộ đặc tả kỹ thuật phòng sạch bất biến (Phase 10)
│   ├── 01-scoring-engine-contract.md   # SPEC-01: Khế ước tính điểm PK & định tuyến quà 5 tầng
│   ├── 02-data-persistence-contract.md # SPEC-02: Khế ước SQLite WAL, backup tự động & revision lock
│   ├── 03-network-protocol-contract.md # SPEC-03: Khế ước WebSocket 3784, Media 3785-3788 & 14 MIME
│   ├── 04-scenario-engine-contract.md  # SPEC-04: Khế ước kịch bản, điều kiện & trần hàng đợi 256
│   ├── 05-ai-pose-tracking-contract.md # SPEC-05: Khế ước BlazePose sigmoid, 2254 anchor & squat state
│   ├── 06-security-boundaries-contract.md # SPEC-06: Khế ước bảo mật script, Win32 hotkeys & Named Pipe
│   └── 07-tiktok-ingestion-contract.md # SPEC-07: Khế ước pipeline ingestion TikTok Live & schema sự kiện
├── evidence/                           # Bằng chứng kỹ thuật Clean-Room (Derived Artifacts)
│   ├── flows/                          # Đặc tả JSON cấu trúc luồng của 3 pipeline trọng điểm
│   ├── phase7/                         # Ma trận claim-matrix, contract-provenance, unresolved-claims
│   ├── phase8/                         # Ma trận độ bao phủ 2.685 method, luồng hiệu ứng/tracking, an toàn
│   ├── phase9/                         # Ma trận đối soát khẳng định máy đọc chuẩn hóa
│   │   └── claim-verification-matrix.json # Ma trận 12 khẳng định kỹ thuật có thể xử lý tự động
│   ├── phase10/                        # Cơ sở dữ liệu ký hiệu & khế ước chuẩn mực (Phase 10)
│   │   ├── contradiction-register.json # Sổ đăng ký xử lý dứt điểm 5 mâu thuẫn A1-A5
│   │   ├── canonical-symbol-index.json # Chỉ mục ký hiệu toàn diện 2.685 methods & 502 types
│   │   ├── canonical-claims.json       # 12 khẳng định chuẩn mực CIL & 3 lý thuyết bị bác bỏ
│   │   └── coverage-delta.json         # Báo cáo mở rộng độ bao phủ 55 method & 136 DTOs
│   ├── phase11/                        # Xác minh nhóm kiểu tồn đọng cấp thành viên (Phase 11)
│   │   └── coverage-delta.json         # Phân loại 200 method của 5 type & giải trình chênh lệch +7
│   └── phase12/                        # Giải mã đầy đủ pipeline ingestion TikTok (Phase 12)
│       └── coverage-delta.json         # 54/54 method của 4 type EmbeddedScript*, giải quyết mâu thuẫn 337 vs 123
├── tests/                              # Bộ kiểm thử tuân thủ ngoại tuyến & đột biến (Test Harness)
│   ├── conformance/                    # Bộ test độc lập không tải nhị phân (74/74 assertions PASS)
│   │   ├── fixtures/                   # Dữ liệu kiểm thử giả lập 11 nhóm TC1 -> TC11
│   │   ├── expected/                   # Kết quả kỳ vọng theo đúng chỉ lệnh CIL
│   │   ├── README.md                   # Hướng dẫn thực thi bộ kiểm thử
│   │   └── run_tests.js                # Runner tự động kiểm tra tính tuân thủ (TC1-TC11)
│   └── verification/                   # Harness kiểm thử đột biến & giá trị biên (Phase 9)
│       ├── mutation_tests.js           # Kiểm thử độ nhạy đột biến 11 phân hệ (11/11 mutants killed, 100%)
│       └── boundary_tests.js           # Kiểm thử 15 ca giá trị biên & đầu vào bất thường (15/15 PASS)
└── scripts/                            # Kịch bản phân tích tự động bằng Node.js
    ├── parse_methods.js                # Bộ trích xuất và lọc cấu trúc method từ REA retained view
    └── compare_inventory.js            # Kịch bản đối soát đối chiếu 360 tệp đĩa vs inventory JSON
```

---

## 3. Tóm tắt 10 Tính năng Nghiệp vụ Cốt lõi của GGTT

1. **Bóc tách Livestream TikTok (`WebView2`)**: Sử dụng Chromium nhúng với script hook `window.__ggttEmbeddedCode` để trích xuất quà tặng, bình luận, viewer count.
2. **Live PK & Đấu Nhóm (`TeamChannelPkService`)**: Máy trạng thái quản lý round đấu, tính điểm, ghi nhận combo streak và ghi nhật ký SQLite.
3. **Phát Overlay qua WebSocket (`Fleck`)**: Mở socket `ws://127.0.0.1:3784` truyền dữ liệu thời gian thực cho widget OBS Browser Source.
4. **Máy chủ Media Cục bộ (Port 3785..3788) & AI Server (Port 6211)**: Truyền phát video hiệu ứng MP4/WebM, âm thanh, và Live2D (`.moc3`, `.atlas`) qua dải cổng `websocketport + 1` (3785..3788); mô hình AI phục vụ tại `http://localhost:6211/`.
5. **Điều khiển Game Minecraft (`CoreRCON`)**: Hỗ trợ chuyển tiếp lệnh RCON vào server game Minecraft (tham số lệnh do UI người dùng cấu hình động).
6. **AI Pose Tracking & Hình phạt (`PunishmentTrackingService`)**: Sử dụng ONNX MediaPipe Pose để đếm số lần squat khi thua cuộc và điều khiển camera OBS bám theo người.
7. **Kịch bản Kỹ xảo Đa lớp (`ScenarioEngine`)**: Động cơ kịch bản có điều kiện (thời gian, va chạm, xác suất) kèm tách nền xanh (Chroma Key).
8. **Phím Nóng & Giả lập Phần cứng (`SendInput` / `RegisterHotKey`)**: Phím tắt vật lý (`A`, `D`, `S`, `U`, `I`, `O`, `+`, `-`) điều khiển trận đấu và mô phỏng chuột/phím.
9. **Kế toán Quà tặng & Báo cáo CSV**: Quản lý cơ sở dữ liệu `team.db`, tự động sao lưu an toàn (`before-restore-*`), xuất file đối soát `GGTT-Team-bao-cao.csv`.
10. **Xác thực Toàn vẹn Tiến trình (`EffectProcessTrust`)**: Chống can thiệp bằng manifest có chữ ký số `effects-trust.json` và kiểm tra PID kết nối Named Pipe.

---

## 4. Trạng thái Hoàn thành Toàn bộ Nhiệm vụ

- [x] **Phase 1: Environment Discovery**: Hoàn thành [01-environment.md](reports/01-environment.md).
- [x] **Phase 2: Static Binary Analysis**: Hoàn thành [02-binary-inventory.md](reports/02-binary-inventory.md) & [03-technology-stack.md](reports/03-technology-stack.md).
- [x] **Phase 3: Deep Function Analysis**: Hoàn thành [04-architecture.md](reports/04-architecture.md) & [05-function-map.md](reports/05-function-map.md).
- [x] **Phase 4: Feature Reconstruction Analysis**: Hoàn thành [06-feature-analysis.md](reports/06-feature-analysis.md).
- [x] **Phase 5: Technical Documentation & Roadmap**: Hoàn thành [07-reconstruction-roadmap.md](reports/07-reconstruction-roadmap.md).
- [x] **Phase 6: Deep Reverse Engineering & Evidence Verification**:
  - [x] Kiểm toán Evidence & giải quyết 5 mâu thuẫn: [08-evidence-audit.md](reports/08-evidence-audit.md).
  - [x] Phân tích mã CIL toàn vẹn (32 tệp disassembly ban đầu trong `evidence/cil/`).
  - [x] Truy vết Pipeline A (Bóc tách TikTok Live): [09-tiktok-event-pipeline.md](reports/09-tiktok-event-pipeline.md).
  - [x] Truy vết Pipeline B (Live PK & Kế toán quà tặng): [10-team-pk-scoring.md](reports/10-team-pk-scoring.md).
  - [x] Truy vết Pipeline C (WebSocket Overlay & Media Server): [11-overlay-protocol.md](reports/11-overlay-protocol.md).
  - [x] Phân tích Ranh giới Ngoại vi & Rủi ro: [12-remaining-unknowns.md](reports/12-remaining-unknowns.md).
- [x] **Phase 7: Evidence Hardening & Behavioral Contract Validation**:
  - [x] Giải quyết mâu thuẫn nhị phân 282 vs 360 tệp & mở rộng 36 tệp CIL: [13-phase7-consistency-audit.md](reports/13-phase7-consistency-audit.md).
  - [x] Xác minh 7 tuyên bố kỹ thuật cốt lõi kèm ma trận [claim-matrix.json](evidence/phase7/claim-matrix.json).
  - [x] Đặc tả hợp đồng hành vi chính thức: [14-verified-behavior-contracts.md](reports/14-verified-behavior-contracts.md).
  - [x] Phân tích 12 trường hợp biên kế toán combo: [15-combo-accounting-edge-cases.md](reports/15-combo-accounting-edge-cases.md).
  - [x] Chuẩn hóa lược đồ giao thức WebSocket & HTTP: [16-protocol-schema-verification.md](reports/16-protocol-schema-verification.md).
  - [x] Bản đặc tả kiến trúc phòng sạch hoàn chỉnh: [17-clean-room-specification.md](reports/17-clean-room-specification.md).
  - [x] Báo cáo chuyển giao tổng thể toàn dự án: [18-phase7-handoff.md](reports/18-phase7-handoff.md).
  - [x] Xây dựng bộ kiểm thử ngoại tuyến độc lập [tests/conformance/](tests/conformance/) (55/55 assertions PASS).
- [x] **Phase 8: Systematic Reverse Engineering & Subsystem Coverage**:
  - [x] Đính chính CLAIM-06, Overlay schema, Async SM và lập ma trận 2.685 method: [19-reverse-engineering-coverage.md](reports/19-reverse-engineering-coverage.md), [coverage-matrix.json](evidence/phase8/coverage-matrix.json).
  - [x] Giao diện người dùng & luồng điều phối: [20-ui-and-application-control-flow.md](reports/20-ui-and-application-control-flow.md).
  - [x] Động cơ hiệu ứng & kịch bản tương tác: [21-effects-and-scenario-engine.md](reports/21-effects-and-scenario-engine.md), [effects-flow.json](evidence/phase8/effects-flow.json).
  - [x] Nhận diện chuyển động AI Squats & OBS Studio v5: [22-ai-pose-and-obs-tracking.md](reports/22-ai-pose-and-obs-tracking.md), [tracking-flow.json](evidence/phase8/tracking-flow.json).
  - [x] Tích hợp Game Minecraft RCON, Phím nóng Win32 & DirectX scancodes: [23-game-hotkeys-and-automation.md](reports/23-game-hotkeys-and-automation.md).
  - [x] Lưu trữ dữ liệu SQLite WAL, Kế toán sổ cái, Dọn dẹp cache & Cập nhật: [24-persistence-and-lifecycle.md](reports/24-persistence-and-lifecycle.md).
  - [x] Tích hợp toàn hệ thống, Cơ chế đồng bộ đa luồng & Backpressure throttling: [25-cross-module-integration.md](reports/25-cross-module-integration.md).
  - [x] Mở rộng bộ kiểm thử ngoại tuyến TC1-TC11: [run_tests.js](tests/conformance/run_tests.js) (74/74 assertions PASS, 100%).
  - [x] Kiểm toán an toàn kho lưu trữ & Báo cáo chuyển giao tổng thể: [26-phase8-handoff.md](reports/26-phase8-handoff.md), [sanitized-findings.json](evidence/phase8/sanitized-findings.json).
- [x] **Phase 9: Behavioral Verification, Evidence Reconciliation & Controlled Observation**:
  - [x] Tái kiểm toán độ bao phủ & giải quyết mâu thuẫn 42 vs 36 CIL, cấu trúc RSA & Named Pipe `EffectProcessTrust`: [27-phase9-coverage-reconciliation.md](reports/27-phase9-coverage-reconciliation.md).
  - [x] Kiểm toán độc lập Conformance Harness, Kiểm thử đột biến (11/11 mutants killed, 100%) & Kiểm thử giá trị biên (15/15 passed): [28-conformance-test-audit.md](reports/28-conformance-test-audit.md), [mutation_tests.js](tests/verification/mutation_tests.js), [boundary_tests.js](tests/verification/boundary_tests.js).
  - [x] Xác minh chỉ lệnh CIL nhị phân 4 thuật toán cốt lõi (C1 ScenarioEngine, C2 AI Pose & OBS, C3 SQLite Accounting, C4 WebSocket & Media): [29-deep-algorithm-verification.md](reports/29-deep-algorithm-verification.md).
  - [x] Kế hoạch kiểm thử động an toàn trên máy ảo độc lập (TC-DYN-01 -> 09): [30-controlled-runtime-test-plan.md](reports/30-controlled-runtime-test-plan.md).
  - [x] Khóa thực thi kiểm soát an toàn tuyệt đối (`BLOCKED_PENDING_AUTHORIZATION`): [31-controlled-runtime-observations.md](reports/31-controlled-runtime-observations.md).
  - [x] Đối soát 12 khẳng định kỹ thuật & Ma trận bằng chứng máy đọc: [32-evidence-reconciliation.md](reports/32-evidence-reconciliation.md), [claim-verification-matrix.json](evidence/phase9/claim-verification-matrix.json).
  - [x] Báo cáo tổng kết & Chuyển giao toàn diện giai đoạn 9: [33-phase9-handoff.md](reports/33-phase9-handoff.md).
- [x] **Phase 10: Final Reverse Engineering Audit, Evidence Closure & Canonical Specification**:
  - [x] **Task A**: Giải quyết dứt điểm 5 mâu thuẫn lớn (A1-A5) bằng CIL nhị phân: [34-cross-phase-contradiction-audit.md](reports/34-cross-phase-contradiction-audit.md), [contradiction-register.json](evidence/phase10/contradiction-register.json).
  - [x] **Task B**: Cơ sở dữ liệu ký hiệu & khế ước chuẩn mực (2.685 methods, 502 types, 12 claims): [35-canonical-symbol-and-evidence-index.md](reports/35-canonical-symbol-and-evidence-index.md), [canonical-symbol-index.json](evidence/phase10/canonical-symbol-index.json), [canonical-claims.json](evidence/phase10/canonical-claims.json).
  - [x] **Task C**: Xác minh sâu 55 method nghiệp vụ và chứng minh 136 method là compiler record DTO boilerplate: [36-high-value-method-verification.md](reports/36-high-value-method-verification.md), [coverage-delta.json](evidence/phase10/coverage-delta.json).
  - [x] **Task D**: Đóng băng 6 khế ước hành vi chuẩn mực phòng sạch bất biến: [37-canonical-behavioral-contracts.md](reports/37-canonical-behavioral-contracts.md), bộ đặc tả [specifications/](specifications/).
  - [x] **Task E**: Kiểm toán độc lập tính hợp lệ & độ nhạy bộ kiểm thử (74 conformance PASS, 15 biên PASS, 11 mutants killed 100%): [38-test-validity-and-coverage.md](reports/38-test-validity-and-coverage.md).
  - [x] **Task F**: Phân tích ranh giới bên ngoài (mạng, IPC, threat model) & quy tắc bản quyền phòng sạch: [39-external-boundaries-and-security.md](reports/39-external-boundaries-and-security.md).
  - [x] **Task G**: Hồ sơ nghiên cứu kỹ thuật chung quyết & Báo cáo bàn giao Phase 10: [40-final-technical-research-dossier.md](reports/40-final-technical-research-dossier.md), [41-phase10-handoff.md](reports/41-phase10-handoff.md).
- [x] **Phase 11: Residual Type Verification**:
  - [x] Phân loại cấp thành viên 200/200 method của 5 kiểu tồn đọng; giải trình chênh lệch 193 → 200 tới từng token; đặc tả đầy đủ 3 phương thức nghiệp vụ của `GGTT.TikTokVideoCatalogCommand`: [42-phase11-residual-type-verification.md](reports/42-phase11-residual-type-verification.md), [coverage-delta.json](evidence/phase11/coverage-delta.json).
- [x] **Phase 12: TikTok Live Ingestion Contract**:
  - [x] Giải mã đầy đủ 54/54 method của 4 kiểu `GGTT.EmbeddedScriptDocument`, `GGTT.EmbeddedScript`, `GGTT.EmbeddedScriptException`, `GGTT.EmbeddedScriptLoader` (zero truncated instruction); đóng băng SPEC-07 bốn giai đoạn vòng đời & schema `TikTokGiftEvent`; giải quyết mâu thuẫn 337 vs 123 (IL byte span vs decoded instruction count): [07-tiktok-ingestion-contract.md](specifications/07-tiktok-ingestion-contract.md), [coverage-delta.json](evidence/phase12/coverage-delta.json).

Mọi kết luận kỹ thuật đều đạt trạng thái kiểm toán chuẩn hóa (CONFIRMED / INFERRED / SPECULATIVE) dựa trên dữ liệu giải mã nhị phân có thể kiểm chứng độc lập. Clean-Room Ready 100%.
