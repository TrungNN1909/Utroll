# Cozy Wash · Tổng quan

Cập nhật: 11/12/2026. `master` ở commit `519cd06`; việc đang làm nằm ở nhánh `oink-v0.3` (bản ghép MVP v0.6 rạng sáng 08/12; xem mục "Việc đang làm: MVP v0.6").

Nguồn sự thật là tài liệu trong repo. File này chỉ tóm tắt và chỉ đường. Khi lệch, tin repo.

Bản chơi thử mới nhất là **v0.8e** (Windows, tối 10/12/2026): `Cozy Wash - Build/Builds/Windows-v08e`, nhánh `oink-v0.3` commit `eea88fd`, chưa push (hơn remote 55 commit). Gồm v0.8c + tab Shop và Upgrade dựng lại theo demo mới của artist (MĐ-335) + 10 thú mới ở level 19–28 (MĐ-336: cavy, boston, dachshund, hollandlop, pug, ragdoll, samoyed, blacksheep, shiba, siamese). Game hiện có **28 thú, 28 level, 170 bước**; FlowChecks PASS trên bản ghép. Bản v08e chưa chạy bài kiểm nào và chưa chơi tay. Fit Tool mới: `Builds/Fit-Tool-v4` (28 thú). Còn thiếu: tranh chân dung artist cho 10 thú mới và 10 chủ mới (đang dùng ảnh tạm); kính lệch trước mặt ở 10 thú mới, chờ chủ dự án chỉnh trong Fit Tool v4.

Bản trước đó là **v0.8c** (Windows, 11/12/2026): `Cozy Wash - Build/Builds/Windows-v08c`, nhánh `oink-v0.3` commit `4aec291`, chưa push (hơn remote 44 commit); gồm v0.8 + 8 điểm UI (MĐ-320…328) + 6 điểm tinh chỉnh sau chơi thử (MĐ-329…334: siết mask cuộn vào mặt kem phẳng cả Shop/Upgrade/Deco, đẩy icon tool + nâng icon xu, nút Back/Setting màn nhận ca căn giữa style artist, sprite xanh `frame_farm_pet_selected` cho nút chọn ở Deco, bỏ đổ bóng toàn bộ chữ có outline, nút hoá đơn `x2 Reward` giống dáng `Collect` màu xanh lá với icon ads 4:3, đổi 18 khách sang tên tiếng Anh tự nhiên). APK mới nhất vẫn là v07d (0.7.0, mã 15).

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
- Catalog lúc đó có 11 ca, 66 bước (từ tối 06/12/2026 trên nhánh `oink-v0.3` còn 9 ca, 56 bước).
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
- Gói cho Codex vẽ UI: `Docs/MVP-v0.5/UI-Art-Brief/`. Codex chạy ở máy khác, không có trên máy này: mỗi lần gửi thì đóng gói tự đủ vào `Cozy Wash - Build\Builds\Goi-Codex-UI-<ngày>` kèm zip (lần đầu 06/12/2026).
- Chủ dự án đã trả lời phần C ngày 06/12/2026 (phần F của phiếu). Các việc theo câu trả lời đã làm xong tối 06/12, xem mục dưới.
- Chưa làm: APK/AAB, kiểm trên Galaxy A50, làm lại màn kết quả (chủ dự án nói để sau), shop bán đồ ăn cho thú, phương án tăng trưởng (chờ chủ dự án chọn A/B/C).

## MVP v0.5, bản tối 06/12/2026 (9 thú, farm Blender, UI mới; chờ chủ dự án xem)

- Kết quả đầy đủ: phần G của `Docs/MVP-v0.5/Phe-duyet-v0.5.md`. Đặc tả bổ sung: `Phieu-bo-sung-06-12.md` (MĐ-135…152). Lời chủ dự án: `Tra-loi-06-12-2026.md`.
- Game còn đúng 9 thú theo bộ model chính thức: Oink (lợn, level 1), Taro (capybara), Pebble (tê giác), Acorn (wombat), Rice (lừa), Biscuit (corgi), Clover (chuột lang), Maple (mèo), Cotton (cừu). Tắm bằng anim Idle, lắc đầu khi bị xịt nước (Utroll tự làm anim trong Blender).
- Farm dựng từ 42 model Blender; UI vẽ bằng bộ 161 sprite của Codex; thang xu chia 100; ngưỡng 95% kèm gợi ý chỗ sót; banner ở màn chăm sóc; toàn bộ chữ tiếng Anh; bậc đồ khoá theo cấp Tiệm; chỉ số no và minh mẫn theo từng thú.
- Mở bản demo: `Cozy Wash - Build\Builds\Windows-v05\Choi-MVP.cmd`. Tệp nén: `Builds\CozyPetWash-Windows-v05-2026-12-07.zip`. Bốn cặp so sánh với ảnh đã duyệt: `Builds\QA-v05\compare`; ảnh mọi màn: `Builds\QA-v05\captures`.
- Mã: nhánh `oink-v0.3`, commit `e409f9e`, hơn `origin/oink-v0.3` 27 commit, **chưa push** (chủ dự án nói sẽ tự push). Nhánh `pets-9` và `farm-3d` đã gộp, worktree tạm đã gỡ.
- Blender portable 5.3.0 ở `D:\TrungNN\Blender` (chủ dự án cho tải ngày 06/12). Nguồn farm ở `cozy-farm\`, script chuẩn hoá thú ở `cozy-pets\`. Chạy không giao diện: `blender.exe -b --factory-startup -P <script>`. Phiên này không có Blender MCP.
- Utroll tự quyết khi chủ dự án bảo không cần chờ duyệt (liệt kê ở phần G): gợi ý chỗ sót MĐ-150, giá cho 9 thú nhân 0,85 (MĐ-152, Designer chưa soát), ảnh đại diện 3D tạm cho 5 loài, vài lựa chọn ở farm và UI.
- Còn chờ chủ dự án: phương án tăng trưởng (câu 3), banner "200 dps" (câu 6), trần video (câu 10), nút thông tin (câu 16), duyệt các mục Utroll tự quyết. Cần Codex vẽ thêm 5 avatar và vài nền màu (mục 8 của `UI-Art-Brief/README-CODEX.md`).

## Việc đang làm: v0.7 (APK 0.7.0 ngày 08/12, sáu điểm chỉnh ngày 09/12)

- **Trạng thái mới nhất (10:15 ngày 10/12, phiên `claude2`):** nhánh chính `oink-v0.3` ở `7ba6899`, **chưa push**; bản Windows `Builds\Windows-v07j`. Game có 20 level, 117 bước, 7 đồ nghề làm lại theo style iso (4 đời × 10 cấp, shader `Salon/ToolMaterial`, viền trắng khi cầm), mảng bùn cứng, màn nhận thú góc chính diện, thú farm đeo đồ, màn hoá đơn kết ca (×2 nhân đôi), banner ở mọi màn chơi, popup phủ kín thanh điều hướng, âm thanh tổng hợp + nhạc lobby, ngày đêm ở farm. Không còn nhánh dở. Chưa chơi tay, chưa build APK. Việc còn mở và bài học: hai mục cuối của `NHAT-KY.md`. Quyết định: `Docs/MVP-v0.7/Chi-dao-09-12-2026.md` (MĐ-262…300) và `Chi-dao-10-12-2026.md` (MĐ-301…307). Hướng tiếp theo chủ dự án nêu: cập nhật nhanh UI (đổi sprite, vị trí UX).

- Bản v0.7.0: nhánh `oink-v0.3`, APK build từ commit `2919dd9` (`Builds/Android/CozyPetWash-v0.7.0-2026-12-08.apk`, không nằm trong git). Có: splash, 15 thú theo thứ tự level của chủ dự án (corgi, mèo, cáo, chinchilla, sóc, chuột lang, capybara, gấu mèo, lợn VIP, wombat, gà, dê, cừu, lừa, tê giác), không còn bước vòng cổ, icon thú dựng từ model, thú nghỉ ở farm, farm 12 thú, lắc đầu/máy sấy/gió mới, bọt toon, 20 món đồ, save schema 8.
- Đang làm (09/12, chưa kiểm): MĐ-262…267 ở `Docs/MVP-v0.7/Chi-dao-09-12-2026.md`, bốn nhánh `hose-v06`, `farmcam-v07`, `arrival-style-v06`, `diyfit-v07`. Chi tiết và những thứ không nằm trong git: mục 09/12 của `NHAT-KY.md`.
- Luật làm việc chủ dự án dặn: kiểm gọn để tiết kiệm quota; APK chỉ build khi anh bảo; lộ trình thêm thú tới 100 con, farm tối đa 12.

## MVP v0.6 (bản ghép 08/12/2026, đã thành nền của v0.7)

- **Cập nhật chiều 08/12 (sau buổi chơi thử):** bản mới nhất là `Cozy Wash - Build\Builds\Windows-v06e\Choi-MVP.cmd`, nhánh `oink-v0.3` commit `1d4b060`, chưa push. Thêm so với bản sáng: camera farm kéo hai chiều (MĐ-223), ngưỡng 92% cho bước không dùng vòi (MĐ-224), tia nước thẳng luôn bật (MĐ-225, bỏ luật tắt nước MĐ-220), zoom đều mọi góc (MĐ-226), màn trang trí bỏ dòng mô tả và căn chữ, 20 món đồ dùng chung model với tủ đồ 4 tab (MĐ-227…239, `GDD-DIY-v0.6-DRAFT.md`, save schema 6). Chưa ghép: `arrival-style-v06` (demo cảnh khách dắt thú theo style farm, worktree `Cozy Wash - Arrival`), chờ chủ dự án chọn khung rộng hay cận. Chờ quyết thêm: giá đồ trang trí (mốc đủ đồ nghề lùi 1 ngày), kính và vòng cổ còn khớp xấu. Chủ dự án dặn giảm số lần test để tiết kiệm quota.

- Nguồn: `Docs/MVP-v0.6/Chi-dao-07-12-2026.md` (12 mục và 9 lời bổ sung, nguyên văn). Đặc tả: `GDD-MVP-v0.6-DRAFT.md` (14 mục, MĐ-153…199, 219…222) và `GDD-Farm-Iso-v0.6-DRAFT.md` (MĐ-200…218). **Phiếu kết quả: `Docs/MVP-v0.6/Ket-qua-v0.6-08-12-2026.md`** (đọc tệp này trước khi làm tiếp).
- Bản chơi: `Cozy Wash - Build\Builds\Windows-v06\Choi-MVP.cmd`; tệp nén `Builds\CozyPetWash-Windows-v06-2026-12-08.zip`. Hồ sơ cũ không thấy tutorial; chạy `Reset-Data.cmd` để xem.
- Mã: nhánh `oink-v0.3`, commit `6bb457d`, hơn remote 101 commit, **chưa push** (chủ dự án tự push). Đã gộp mọi nhánh v0.6 trừ `shader-farm` (bản thử OmniShade/Toony, không dùng nữa vì farm đã sang style vẽ tay nướng sẵn; hai gói trả tiền chỉ nằm trong repo công ty).
- Có gì: đồ 3D theo cấp (60 model, 60 icon); vòi đầu nhọn với tia nước kiểu v0.5, chỉ rửa chỗ trúng, ra xa thú thì tắt nước, to dần theo cấp; tự hoàn thành 98%; bọt dày và luật Sway; UI theo bộ ảnh Codex (85/114 màn khớp); popup có hoạt cảnh; tutorial lần đầu; **farm lobby vẽ tay nhìn chéo, hai bên đường, ba ô Coming soon** (mặc định); skill `add-new-pet`.
- Chủ dự án đã chọn: style vẽ tay nhìn chéo cho farm (style "phồng" dừng); Pet Pen đối diện Tiệm; chỉ rửa chỗ tia nước trúng; mức dừng 97% khi không xoay thú là ổn; cảm giác tia nước phải như v0.5.
- Còn chờ chủ dự án (liệt kê trong phiếu kết quả): thẻ thú, Winter Pack, nhịp popup, tên ô Coming soon, zoom, thời gian ca và giá Tiệm 4, năm câu ở `Phe-duyet-v0.6.md`; nhờ Codex vẽ 10 icon vòi đầu nhọn, 5 chân dung, hình cửa hàng.
- Chưa làm: APK/AAB, kiểm trên Galaxy A50, chơi tay bằng chuột trên bản ghép.
- Worktree hiện có: `Project` (master), `Build` (oink-v0.3), `FX` (hose-v06), `Popup` (ui-polish-v06), `Shader` (style-iso). Ba worktree sau đã gộp xong, có thể dùng lại cho việc mới (Library đã import).
- Blender: nguồn farm vẽ tay `D:\TrungNN\Blender\cozy-farm\style-iso\` (68 model, 4 atlas, `manifest.json`, `README.md`); đồ theo cấp `D:\TrungNN\Blender\cozy-tools\`; thú `D:\TrungNN\Blender\cozy-pets\`.
- Halloween Smash trên máy này là `D:\TrungNN
0y4l sMa2h` (nguồn tham chiếu popup, tutorial).
- Luật chạy kiểm: mọi lượt dùng `--salon-qa-dir`; bài `--mvp-loop` (một giờ, mở cửa sổ game trên máy chủ dự án) chỉ chạy một lần trên bản ghép.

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
