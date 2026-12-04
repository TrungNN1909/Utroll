# Cozy Wash · Tổng quan

Cập nhật: 04/12/2026, đọc từ commit `519cd06` nhánh `master`.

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
- Build Win64 đã chạy lại trên máy này ngày 04/12/2026 từ commit `519cd06`: thành công, game mở được, log không lỗi. Bản chơi ở `D:\TrungNN\Cozy Wash\Cozy Wash - Build\Builds\Windows\Choi-ca-Un.cmd`.

## Hai checkout trên máy này

- `Cozy Wash - Project`: checkout chính, chủ dự án thường mở bằng Unity Editor. Không build bằng script ở đây khi Editor đang mở.
- `Cozy Wash - Build`: git worktree của cùng repo, dùng để build và để Builder làm việc mà không làm Editor của chủ dự án biên dịch lại. Build tại đây mất khoảng 40 giây.

## Việc đang làm: CW-10 Camera Director

- Designer đã viết đề xuất ngày 04/12/2026: `Docs/Camera-v0.1/GDD-Camera-Director-v0.1-DRAFT.md` và `Phe-duyet-v0.1.md` (9 quyết định, trạng thái "Đề xuất — chưa duyệt"). Phạm vi: chỉ ca Ủn.
- Chờ chủ dự án duyệt. Chưa giao Builder, chưa sửa code.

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
