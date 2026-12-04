# Cozy Wash · Nhật ký

Chỉ thêm mục mới ở cuối. Mỗi mục: ngày, việc đã làm, kết quả đã kiểm, việc còn dở.

## 04/12/2026 · Nhận project trên máy mới, dựng bộ não Utroll

- Đọc `README.md`, `CLAUDE.md` và bốn file trong `Docs/Claude-Handoff/`. Repo ở nhánh `master`, commit `519cd06`, có một file chưa theo dõi là `ProjectSettings/PackageManagerSettings.asset`.
- Chủ dự án đặt tên trợ lý là Utroll và chỉ định `D:\TrungNN\Cozy Wash\Agents` làm bộ não. Đã tạo `Bộ nhớ/`, `Bài học/`, `README.md` và file `CLAUDE.md` ở `D:\TrungNN\Cozy Wash` để mọi phiên mở tại đây tự nhận vai.
- Không sửa gì trong repo game.
- Còn dở: chưa chạy phép thử bàn giao với Designer và Builder; chưa chạy lại build và FlowChecks trên máy này; chưa tìm vị trí Unity Editor; hai bài học Ads và Gen ảnh chờ chủ dự án dạy.

## 04/12/2026 · Bộ não thành repo Git, Designer thành subagent, kiểm lại checkout

- Chuyển bộ não từ `D:\TrungNN\Cozy Wash\Agents` sang `D:\TrungNN\Utroll`, khởi tạo Git nhánh `main`. Chủ dự án muốn push lên Git cá nhân (đây là máy công ty); chưa có địa chỉ remote nên chưa push.
- Tạo subagent `game-designer` trong repo game và sửa `CLAUDE.md`, `BAT-DAU.md`, `PROMPT-DESIGNER.md`, `PROMPT-QUAN-LY.md` để Designer viết GDD thẳng vào `Docs/` thay cho Claude Chat. Thêm `model: opus` cho `unity-builder`. Các thay đổi này chưa commit trong repo game.
- Phép thử bàn giao chỉ đọc, mã `UT-20261204-01`: Designer trích đúng quy tắc kính lúp ở dòng 38 của GDD Grooming v0.2 và dòng duyệt trong phiếu phê duyệt; Builder trả đúng Unity 6000.3.12f1, scene `Assets/Salon/Salon.unity`, commit `519cd06`. Utroll đã đối chiếu lại các dòng này.
- FlowChecks chạy lại trên máy này: `PASS combinations=1334 levels=11 tasks=66`.
- Chưa build Windows: Unity Editor của chủ dự án đang mở project này (scene `Wash`), script build cần Editor đóng.
- Codex: chủ dự án sẽ tự tạo tài khoản và mở Codex bằng tay, sau đó mới bảo Utroll kết nối. Chưa làm gì với Codex.
- Còn dở: địa chỉ Git cá nhân và quyết định ngăn `Bộ nhớ/Cozy Wash` có đi kèm khi push hay không; build Windows; commit các thay đổi tài liệu trong repo game; dòng trạng thái lệch ở GDD Grooming v0.2.

## 04/12/2026 · Nối bộ não với GitHub cá nhân

- Chủ dự án đưa remote `https://github.com/TrungNN1909/Utroll.git`. Utroll báo repo đang công khai; chủ dự án xác nhận vẫn push toàn bộ.
- Đã thêm remote `origin` và gộp commit khởi tạo có sẵn trên GitHub (chỉ có `.gitignore`).
- Lệnh push từ phiên Utroll không chạy được: máy chưa lưu đăng nhập GitHub và phiên này không mở được cửa sổ đăng nhập. Chủ dự án cần tự chạy `git push -u origin main` một lần trong terminal để đăng nhập; các lần sau Utroll push được.
- Còn dở: lần push đầu tiên; build Windows; commit các thay đổi tài liệu trong repo game; dòng trạng thái lệch ở GDD Grooming v0.2.
- Cập nhật cùng ngày: lần push đầu tiên đã xong. Utroll chạy lệnh trong Terminal của chủ dự án, chủ dự án cấp quyền trên trình duyệt, GitHub nhận `main` tới commit `bf77240`. Máy đã lưu đăng nhập GitHub.
