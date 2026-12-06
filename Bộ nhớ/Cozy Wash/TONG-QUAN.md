# Cozy Wash · Tổng quan

Cập nhật: 06/12/2026. `master` ở commit `519cd06`; việc đang làm nằm ở nhánh `oink-v0.3` (đã có bản MVP v0.5, xem mục "Việc đang làm: MVP v0.5").

Nguồn sự thật là tài liệu trong repo. File này chỉ tóm tắt và chỉ đường. Khi lệch, tin repo.

## Định vị

| | |
| --- | --- |
| Checkout trên máy này | `D:\TrungNN\Cozy Wash\Cozy Wash - Project` |
| Git | `http://git.rocketstudio.com.vn:7990/scm/un/uc1---capypara-wash.git` |
| Unity | 6000.3.12f1, Built-in Render Pipeline, C#, shader tự viết, IMGUI |
| Scene chính | `Assets/Salon/Salon.unity` |
| Trạng thái đầy đủ | `Docs/Claude-Handoff/PROJECT-STATE.md` |
| Vai trò và cách điều hành | `CLAUDE.md`, `Docs/Claude-Handoff/PROMPT-QUAN-LY.md` |

Tài liệu trong repo ghi đường dẫn `E:\Utroll\...`. Đó là máy bàn giao cũ, không có trên máy này. Bản ZIP chơi thử và một số video kiểm thử cũ chỉ nằm ở máy đó.

## Game là gì

Cozy Pet Wash. Chủ mang thú đến gửi ở trại. Người chơi nghe yêu cầu, tắm rửa cho thú, chọn đồ DIY, nhận xu rồi đưa thú vào chuồng.

## Đang ở đâu (Windows 0.2.2)

- Ca heo Ủn chơi đủ 5 bước: rửa bùn, thoa dầu gội, chà bọt, xả, lau khăn. Mỗi bước mở kính lúp rồi tự chọn trong khay 4 dụng cụ (Tool Interaction v0.2, đã duyệt riêng cho Ủn).
- Catalog có 11 ca, 66 bước. Các loài khác vẫn dùng luồng cũ.
- Farm Boarding v1.2 đã duyệt: lobby tiếng Anh 4 khu, idle tính cả thời gian offline.
- FlowChecks đã chạy lại trên máy này ngày 04/12/2026: `PASS combinations=1334 levels=11 tasks=66`.
- Build Win64 gốc (0.2.2, commit `519cd06`) đã chạy lại trên máy này ngày 04/12/2026: thành công. Thư mục `Cozy Wash - Build\Builds\Windows` hiện chứa bản 0.3.0 (xem mục "Việc đang làm").

## Hai checkout trên máy này

- `Cozy Wash - Project`: checkout chính, chủ dự án thường mở bằng Unity Editor. Không build bằng script ở đây khi Editor đang mở.
- `Cozy Wash - Build`: git worktree của cùng repo, dùng để build và để Builder làm việc mà không làm Editor của chủ dự án biên dịch lại. Build tại đây mất khoảng 40 giây.

## Việc đang làm: Grooming v0.3 cho ca Ủn (bản 0.3.0)

- Nguồn: chỉ đạo trực tiếp của chủ dự án ngày 04/12/2026 sau khi chơi thử 0.2.2. Đặc tả: `Docs/Grooming-v0.3/GDD-Tool-Interaction-v0.3-DRAFT.md` và `Phe-duyet-v0.3.md` đã commit ở nhánh `oink-v0.3`; checkout chính còn giữ bản chưa commit giống hệt. Gồm 9 quyết định của chủ dự án, 19 mặc định của Designer (MĐ-01…19) và 3 câu hỏi C1–C3 chờ chủ dự án.
- Nội dung: bỏ kính lúp bắt buộc và hai nút ◀ ▶; lời nhắc theo bước; ngăn kéo 4 ô + mũi tên mở hàng hai; kéo trên màn hình hoặc pet để xoay, chạm đồ để cầm, đồ nhấc trên ngón; booster Kính tìm chỗ (tặng 3, giá 2.000 xu, video +2); tia nước theo đường đạn; đồ to hơn bằng model sẵn có.
- Mã: Builder đã làm đủ 5 pha và ba vòng sửa (B02–B04) ở worktree `Cozy Wash - Build`, nhánh `oink-v0.3`, đã commit trên máy ngày 05/12/2026 (`9af2935`, `6750ba0`, `9ae11b0`), chưa push, chưa gộp vào `master`. FlowChecks: `PASS combinations=3086 levels=11 tasks=66`. Build Win64 0.3.0 thành công.
- Utroll đã chơi thử bằng chuột bốn vòng: giao diện, ngăn kéo, xoay, cầm vòi, tia nước, đồ sai, hoàn thành bước 1 và sang bước 2 đều đúng; đóng game không crash. Bước 3–5 và bảng mua booster mới xác nhận qua ảnh tự chụp của Builder. Chi tiết và phần chưa thử ở nhật ký ngày 04/12/2026.
- Công cụ kiểm không cần chuột (trong worktree): `CozyPetWash.exe --salon-qa-dir <thư mục tạm> --oink-visual-audit -screen-width 432 -screen-height 768 -screen-fullscreen 0` chụp 97 ảnh cho cả 5 bước; `--oink-reach-audit` kiểm mọi vùng bùn có rửa tới được; `--oink-quit-test hose|contact|lobby` kiểm thoát game.
- Chờ chủ dự án chơi thử và trả lời C1–C3.
- Việc art riêng còn lại: model và icon mới cho đồ dùng (chủ dự án muốn tham khảo game Cozy Repair).
- Đề xuất Camera v0.1 (CW-10) không được duyệt và bị v0.3 thay một phần; xem mục 1.2 của GDD v0.3.

## Việc đang làm: MVP v0.5 (build 06/12/2026, chờ chủ dự án xem)

- Nguồn: chỉ đạo ngày 05/12/2026, lưu nguyên văn ở `Docs/MVP-v0.5/Chi-dao-05-12-2026.md`. Grooming v0.4 đã được duyệt cùng ngày (chọn đồ 2D).
- Đặc tả: ba GDD trong `Docs/MVP-v0.5/` và phiếu `Phe-duyet-v0.5.md` (phần E là kết quả build, phần C là 18 câu hỏi chờ chủ dự án).
- Có gì: 11 ca chơi theo cách của Ủn với HUD mới; farm lobby 3D kéo ngang (Tiệm 4 cấp, 3 khu, 12 ô decor, thú tự đi); tab Shop – House – Upgrade; 6 đồ × 10 cấp; quà Daily và Welcome Week; nút video cho thưởng ngay; không lưu bước giữa ca.
- Mở bản demo: `Cozy Wash - Build\Builds\Windows\Choi-MVP.cmd`.
- Mã nằm trọn trên nhánh `oink-v0.3` (commit `fd0c993`, đã push lên git công ty ngày 06/12/2026); nhánh tạm `mvp-lobby` đã gộp vào. Chưa gộp vào `master`.
- Gói cho Codex vẽ UI: `Docs/MVP-v0.5/UI-Art-Brief/`. Codex chạy ở máy khác, không có trên máy này: mỗi lần gửi thì đóng gói tự đủ vào `Cozy Wash - BuildBuildsGoi-Codex-UI-<ngày>` kèm zip (lần đầu 06/12/2026).
- Chủ dự án đã trả lời phần C ngày 06/12/2026 (phần F của phiếu) rồi bảo tạm dừng: các việc theo câu trả lời (95%, banner màn chăm sóc, tiếng Anh toàn bộ, chia thang xu cho 100 và viết `10.1k`, chỉ số no/minh mẫn từng thú, khoá bậc đồ theo cấp Tiệm) **chưa làm**, chờ chủ dự án bảo tiếp tục.
- Chưa làm: model Blender (máy chưa cài Blender), APK/AAB, kiểm trên Galaxy A50, làm lại màn kết quả (chủ dự án nói để sau).

## Quy tắc git chủ dự án dặn ngày 05/12/2026

Project push lên git công ty (remote `origin` của repo project). Bộ não là repo riêng trên GitHub cá nhân, chỉ push khi chủ dự án bảo. Không trộn hai bên.

## Lộ trình chủ dự án nêu ngày 05/12/2026

1. Tối ưu cảm giác vuốt và trải nghiệm ở ca Ủn (Grooming v0.4: FX nước, đồ theo tay có độ trễ nhẹ, bùn đậm và tan nhanh, ánh sáng sáng hơn, thử đồ 2D, bỏ đồ 3D xung quanh và xoay tự do, dấu gợi ý kiểu crosshair). Tham chiếu FX: game web Muddy Pig Wash (`keifurukawafunnych.com/games/mud-pig-wash/`).
2. Áp dụng cho các level còn lại.
3. Quay lại làm lobby để hoàn thiện MVP.

Chủ dự án đã chơi bản 0.3.0 kèm bản sửa vòi và nói "Các bước tôi thấy ổn rồi". Bản sửa vòi đã commit ở nhánh `oink-v0.3` (`2e70b2f`). Grooming v0.4: đặc tả đã commit (`ca6d28c`); bản Windows 0.4.0 đã build và Utroll đã chơi thử ngày 05/12/2026, mã chưa commit, chờ chủ dự án chơi và trả lời C1–C4 trong `Docs/Grooming-v0.4/Phe-duyet-v0.4.md`.

## Đang chờ, chưa được duyệt

- Kiểm khăn, rung và FPS trên Galaxy A50 (cần thiết bị thật).
- CW-10 Camera Director.
- Mở rộng Tool Interaction v0.2 sang loài khác.
- Kế hoạch 100 loài (`Docs/Campaign100/Cozy-Pet-Wash-100-Levels.xlsx`).
- Đổi style UI ngoài lobby đang tạm dừng. Quảng cáo và mua bằng tiền thật cần quyết định riêng; salon hiện chỉ mô phỏng rewarded ads.

## Mã nguồn

| Muốn tìm | Ở đâu |
| --- | --- |
| Luồng chơi, HUD, save, trại | `Assets/Salon/` (28 script) |
| Nước, bọt, khăn, lớp phủ trên thú | `Assets/CapybaraWash/Scripts/` (27 script), shader ở `Assets/CapybaraWash/Shaders/` |
| Danh sách ca và bước | `Assets/Salon/Resources/SalonJobs/Catalog.json` |
| Nghiên cứu nước và biến dạng | `ReferenceLab/` (project Unity riêng) |

## Lệnh hay dùng (chạy ở gốc repo)

```powershell
dotnet run --project Tools/FlowChecks/FlowChecks.csproj
```

```powershell
.\Tools\Windows\Build.ps1 -UnityEditor '<đường dẫn Unity.exe 6000.3.12f1>'
```

Unity Editor trên máy này: `C:\Program Files\Unity\Hub\Editor\6000.3.12f1\Editor\Unity.exe`. Máy có .NET SDK 10.0.301. Build bằng script cần Editor đang đóng với project này.

## Vai trò trong project này

Utroll giữ vai Quản lý theo `CLAUDE.md` của repo. Builder là subagent `unity-builder`, Designer Main là subagent `game-designer`, cả hai nằm trong `.claude/agents/` của repo và dùng model opus. Designer viết GDD thẳng vào `Docs/`, không còn dùng Claude Chat. Phép thử bàn giao chỉ đọc (mã `UT-20261204-01`) đã chạy ngày 04/12/2026 và cả hai vai trả lời đúng.

## Điểm lệch trong tài liệu cần biết

- `Docs/Grooming-v0.2/GDD-Tool-Interaction-v0.2-DRAFT.md` dòng 4 còn ghi "Chờ chủ dự án duyệt, chưa build", trong khi `Phe-duyet-v0.2.md` ghi đã duyệt ngày 04/12/2026. Căn cứ duyệt là phiếu phê duyệt. Chưa sửa dòng này.
- Phiếu đính chính 01 của Grooming v0.2 nằm ngay trong tệp GDD đó, không có tệp riêng.
