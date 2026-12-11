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

## 04/12/2026 · Bắt đầu CW-10 Camera Director, build Windows gốc

- Chủ dự án bảo bắt đầu việc kế tiếp theo bàn giao và build một bản Windows khi xong. Việc kế tiếp theo `PROJECT-STATE.md` và roadmap là CW-10 Camera Director; thiết kế camera chưa có bản duyệt.
- Tạo git worktree `D:\TrungNN\Cozy Wash\Cozy Wash - Build` (detached tại `519cd06`) vì Unity Editor của chủ dự án đang mở checkout chính. Build Win64 tại đó bằng `Tools/Windows/Build.ps1`: thành công sau 41 giây. Chạy thử `CozyPetWash.exe --oink-demo` 12 giây: cửa sổ mở, phản hồi, `Player.log` không có lỗi. Chưa chơi hết ca trên bản này.
- Designer (mã `CW-10-D01`, opus, effort high) viết `Docs/Camera-v0.1/GDD-Camera-Director-v0.1-DRAFT.md` và `Phe-duyet-v0.1.md` trong checkout chính, chưa commit. Utroll đã đọc cả hai tệp và đối chiếu ba điểm với mã: pitch kẹp ±82°, dấu gợi ý sau 2,5 s, hai nút ◀ ▶ ở `SalonHudOinkTools.cs:45-46`. Tốc độ xoay 105°/s chưa đối chiếu.
- Designer ghi nhận các chỗ vênh trong tài liệu: story CW-10 link tới `PROGRESS.md` và `AGENTS.md` không có ở gốc repo; `08_UI_UX.md` mô tả camera phối cảnh và tô sáng dụng cụ đúng, trái với salon hiện tại (camera trực giao) và v0.2 đã duyệt.
- Còn dở: chủ dự án duyệt 9 quyết định CW-10; sau đó commit tài liệu vào một nhánh riêng, giao Builder làm ở worktree, rồi build bản Windows có CW-10.

## 04/12/2026 · Chủ dự án chơi thử Ủn và chỉ đạo đổi gameplay (Grooming v0.3)

- Chủ dự án không duyệt đề xuất Camera v0.1 mà đưa chỉ đạo trực tiếp sau khi chơi bản 0.2.2: bỏ hai nút xoay ngang; kính lúp thành booster tích trữ, mua bằng xu hoặc xem ads, bấm thì tự quay pet tới chỗ cần làm sạch; lời nhắc theo bước thay chữ "Touch and drag on Oink."; khay đồ thành một khung 4 ô có mũi tên mở rộng lên, người chơi tự chọn đồ như DIY; chạm màn hình hoặc pet thì xoay camera, chạm vào đồ thì cầm đồ, đồ nhấc lên khỏi ngón tay; tia nước cần có trọng lực; đồ dùng to và đẹp hơn, tham khảo game Cozy Repair (`youtube.com/watch?v=WtaZZVbUMQs`).
- Designer (mã `GR-03-D01`) viết `Docs/Grooming-v0.3/GDD-Tool-Interaction-v0.3-DRAFT.md` và `Phe-duyet-v0.3.md` trong checkout chính: 9 quyết định của chủ dự án (ghi nguyên văn), 19 mặc định của Designer (MĐ-01…MĐ-19) chờ chủ dự án xem trên build, 3 câu hỏi. Phiếu Camera v0.1 được ghi là bị thay một phần. Utroll đã đọc toàn bộ GDD v0.3.
- Mâu thuẫn Designer nêu: story CW-15 ghi trợ giúp miễn phí và không quảng cáo giữa bước, trong khi booster v0.3 thu phí và có video. Chỉ đạo mới của chủ dự án được ưu tiên; CW-15 chưa sửa.
- Utroll không xem được khung hình video tham khảo (trình duyệt chặn ảnh chụp). Phần đồ dùng "đẹp hơn" ở lượt này chỉ gồm phóng to và trình bày lại model sẵn có; model và icon mới là việc art riêng.
- Builder (mã `GR-03-B01`, opus, effort high) được giao làm 5 pha ở worktree `Cozy Wash - Build`, nhánh `oink-v0.3`, không commit: luồng và HUD, điều khiển một ngón, booster, nước có trọng lực, kích thước đồ. Phiên bản tăng lên 0.3.0.
- Quy ước lần này: Builder không được chạm vào Unity Editor đang mở của chủ dự án và không chạy công cụ lái chuột thật trong `Tools/DesktopPlaytest`, nên phần cảm giác và hình ảnh do chủ dự án tự chơi thử.
- Kết quả Builder (khoảng 31 phút): báo đủ 5 pha, 21 file sửa và 5 file mới, chưa commit. Utroll tự chạy lại: FlowChecks `PASS combinations=1385 levels=11 tasks=66`; `Build.ps1` thành công; chạy bản build 12 giây với hồ sơ QA tạm, cửa sổ phản hồi, `Player.log` không lỗi, chỉ tới màn Lobby. Checkout chính không bị sửa ngoài tài liệu.
- Chưa kiểm: toàn bộ màn chăm sóc 0.3.0 (hình ảnh, kéo xoay, cầm đồ, tia nước, ngăn kéo, bảng mua booster). Hai bài PlayMode Oink cũ gọi API đã bỏ, cần viết lại.
- Rủi ro Builder tự nêu: hướng mô hình đầu vòi chọn bằng suy luận; khăn phóng to có thể lẹm vào thân; trên Windows 540×960 mép dưới khăn không giữ được cách điểm chạm 16 dp; màn Request còn câu "Inspect Oink to discover each task."; câu "Oink is all clean!" không hiện vì bước cuối chuyển thẳng sang DIY.
- Ghi nhận: lúc đầu phiên có một Unity Editor khác mở project `uc1---prank-card-game`; sau lượt Builder thì tiến trình đó không còn. Builder báo không chạm tiến trình Unity nào ngoài của mình; Utroll không xác định được ai đóng.
- Còn dở: chủ dự án chơi thử 0.3.0 và trả lời C1–C3; commit mã (nhánh `oink-v0.3`) và tài liệu khi chủ dự án cho phép; art đồ dùng mới.

## 04/12/2026 · Utroll chơi thử 0.3.0 bằng chuột, ba vòng sửa (B02–B04)

- Chủ dự án cho phép Utroll mượn chuột để kiểm hình ảnh, và cho phép mượn lại sau mỗi lần sửa mà không cần hỏi. Utroll viết một script PowerShell tạm (ngoài repo) dùng `state.json` của chế độ `--salon-qa-dir` để bấm nút, kéo chuột và chụp cửa sổ game; không cài thêm gói nào.
- Vòng 1 (bản B01): giao diện, ngăn kéo, xoay, cầm vòi, đồ sai, booster "It's right here!" đều đúng. Lỗi chặn: nhìn từ dưới, tia nước vẽ ngang qua mảng bùn mà không rửa, bước 1 kẹt ở 98,7%; tia quá ngắn; vòi lúc chờ nhỏ.
- B02: Builder dựng lại tia trong mặt phẳng nhìn, điểm rửa là chỗ tia đè lên pet trên màn hình. Vòng 2: bước 1 hoàn thành (134 giây quét tự động), sang bước 2 đúng lời nhắc, đồ giữ qua bước. Lỗi mới: tia không còn được vẽ; đầu vòi bị bệ che; ống dây vắt qua pet; vòi lọt mép phải.
- B03: sửa đủ bốn lỗi. Builder thêm chế độ tự kiểm `--oink-visual-audit` (chụp 97 ảnh cho cả 5 bước, không cần chuột) và `--oink-reach-audit`. Vòng 3: Utroll xác nhận tia hiện ở năm vị trí cầm vòi. Lỗi mới: đóng game từ màn chăm sóc thì crash trong `D3D12Core.dll` (0xc0000005) lúc thoát; save vẫn ghi trước đó.
- B04: nguyên nhân là material thứ hai (ZTest Always) dùng để vẽ tia; Builder bỏ material đó và dời tia ra trước theo trục camera. Builder chạy 27 lần thoát không crash. Vòng 4: Utroll chơi và đóng game hai lần (19:21, 19:22), không có sự kiện crash, tia vẫn hiện.
- Kết quả cuối do Utroll tự chạy: FlowChecks `PASS combinations=3086 levels=11 tasks=66`; `Build.ps1` thành công. Ảnh các vòng ở `Cozy Wash - Build\Builds\QA-0.3.0-pass1..4` và `QA-0.3.0-audit` (thư mục `Builds` không vào Git).
- Utroll tự chơi bằng chuột tới cuối bước 2 (98,8%). Bước 3–5, bảng mua booster và lời nhắc từng bước chỉ được xác nhận qua ảnh audit của Builder (Utroll đã xem ảnh bảng mua, bọt biển bước 3, khăn bước 5). Chưa ai thử: booster khi chỗ bẩn bị khuất (trừ lượt và tự quay) trên bản thật, mua booster bằng xu, video mô phỏng, DIY sau ca, lưu và mở lại giữa bước.
- Quan sát để chủ dự án quyết: kéo góc nhìn xuống dưới 0° thì phòng và bệ biến mất (cơ chế cũ); lớp dầu gội ở bước 2 rất mờ (cơ chế cũ); mỗi bước mất hơn 2 phút khi quét tự động.
- Bài học làm việc: Builder không nhìn được game nên sửa hình ảnh dễ gây lỗi mới. Từ B03 Builder phải tự chụp và xem ảnh trước khi trả bài; nên giữ chế độ audit này cho các story sau.
- Còn dở: chủ dự án chơi thử và trả lời C1–C3; commit mã ở nhánh `oink-v0.3` và tài liệu ở checkout chính khi chủ dự án cho phép; bỏ hoặc giữ các file QA (`OinkVisualAudit.cs`, `OinkReachAudit.cs`) khi gộp; viết lại hai bài PlayMode Oink; art đồ dùng mới.

## 05/12/2026 · Commit Grooming v0.3 vào nhánh `oink-v0.3`

Chủ dự án bấm "Commit vào nhánh" (commit trên máy, không push).

- Chép tài liệu chưa commit từ checkout chính sang worktree `Cozy Wash - Build` rồi commit ở đó, vì Editor của chủ dự án đang mở checkout chính.
- Ba commit trên nhánh `oink-v0.3`, gốc `519cd06`:
  - `9af2935` Designer Main thành subagent `game-designer`, Builder dùng opus.
  - `6750ba0` Đề xuất Camera Director v0.1 (không được duyệt).
  - `9ae11b0` Grooming v0.3 cho ca Ủn: tài liệu `Docs/Grooming-v0.3`, mã, FlowChecks, bản 0.3.0.
- Trước khi commit: chạy lại FlowChecks, `PASS combinations=3086 levels=11 tasks=66`. Sửa dòng trạng thái "Chưa build" trong GDD và phiếu v0.3 thành đã build 0.3.0, thêm mục nhánh `oink-v0.3` vào `PROJECT-STATE.md`.
- Chưa push. Chưa gộp vào `master`.

Việc còn dở:

- Checkout chính (`master`) vẫn giữ các bản tài liệu chưa commit, nội dung giống hệt bản đã commit ở nhánh. Khi gộp `oink-v0.3` vào `master` tại checkout đó, Git sẽ chặn vì các tệp chưa theo dõi trùng tên; cần bỏ các bản đó trước (hỏi chủ dự án). `PROJECT-STATE.md` ở checkout chính chưa có mục nhánh mới.
- Chủ dự án chưa chơi thử bản 0.3.0 đã sửa; C1–C3 và MĐ-01…19 còn chờ.

## 05/12/2026 · Vòi nước của Ủn: hướng bắn cố định (GR-03-B05, B06)

Chủ dự án chơi bản 0.3.0 và báo: cầm vòi không tự nhiên, kéo sang trái hay sang phải thì vòi vẫn bị ghim vào một chỗ trên Ủn.

- Nguyên nhân (đọc mã): từ B02, `AimArc` trong `OinkWaterArc.cs` cho đầu vòi luôn xoay về giữa thân Ủn. Lệch với GDD 5.4 mà Utroll đã không bắt được ở bốn vòng chơi thử trước.
- Sửa tài liệu trước: thêm vào GDD 5.4 câu "hướng đầu vòi cố định trên màn hình"; thêm vào mục 8 các số đã làm và giới hạn độ cong.
- B05: hướng bắn cố định 68°, nghiêng trái. Utroll xem ảnh tự chụp và trả lại vì ba lỗi: vòi đặt trên lưng mà không rửa, đầu vòi khựng trước mép phải nên không tới mõm, tia hụt dừng lơ lửng.
- B06: sửa cả ba. Hằng số cuối: tốc độ 1,45 H/s, trọng lực 3,4 H/s², cản 0,6/s, bay tối đa 3 s. Ở hai mép chỉ kẹp đầu vòi, cán và ống được chạy ra ngoài màn hình.
- Đã kiểm: FlowChecks `PASS combinations=2575 levels=11 tasks=66` (Utroll tự chạy lại). Reach audit của Builder: 0,000% vùng bùn không rửa được qua mọi góc; ở góc mặc định phần thấy mà không với tới còn 0,011%. Utroll kéo vòi bằng chuột trên bản build 12:48: vòi theo tay sang trái, phải, lên, xuống; tiến độ bước 1 lên 41% sau một lượt quét; đóng game không có sự kiện crash. Ảnh ở `Builds\QA-0.3.0-pass5`.
- Chưa commit: 8 tệp đổi trong worktree `Cozy Wash - Build` sau commit `9ae11b0`.

Còn lại:

- Tia trúng bụng gần như thẳng (cong 2–3%); chỉ tia hụt mới cong rõ. Chờ chủ dự án xem.
- Khi đầu vòi ở phía trên lưng, ống dây chạy ngang qua thân Ủn.
- Chủ dự án cần đóng cửa sổ game đang mở rồi mở lại mới thấy bản sửa.

Bài học cho Utroll: khi chơi thử phải thử đúng động tác người chơi sẽ làm (rê đồ qua lại trên pet), không chỉ kiểm "có rửa được hết không".

## 05/12/2026 · Grooming v0.4 cho ca Ủn: tinh chỉnh cảm giác (GR-04-D01, B01, B02)

Chủ dự án nói các bước đã ổn và giao sáu ý: FX nước như game tham chiếu, đồ theo tay có độ trễ nhẹ, bùn đậm và tan nhanh, sáng hơn kèm bản thử đồ 2D, bỏ đồ 3D xung quanh và xoay tròn pet, thay bốn chấm bằng tâm ngắm 2D.

- Designer viết `Docs/Grooming-v0.4/` (MĐ-20…36, bốn câu hỏi C1–C4), đã commit ở nhánh `oink-v0.3` (`ca6d28c`).
- B01: Builder làm cả sáu ý, đổi phiên bản thành 0.4.0. Utroll chơi bằng chuột và trả lại vì: splash chỉ 1–2 px gần như không thấy, bước xả bọt kẹt ở 99,5% vì chút bọt ở móng, chai dầu gội nhìn thành khối tròn hồng, vùng bấm cầm đồ nhỏ.
- B02: giọt splash to gấp ba, thêm chớp va chạm và giọt bùn văng; phần sót tự tan khi xong bước; ngưỡng xả bọt còn ≤ 3%; chai nằm nghiêng đúng dáng; vùng cầm đồ rộng hơn; sửa lỗi kẹt bước khi xong đúng lúc cầm đồ sai.
- Đã kiểm: FlowChecks `PASS combinations=3343 levels=11 tasks=66` (Utroll tự chạy). Utroll chơi trọn năm bước bằng chuột trên bản build 16:45 tới màn trang trí; bấm lệch tâm 43 px vẫn cầm được bọt biển và khăn; đóng game 0 sự kiện crash. Bước 1 xong sau khoảng 17–19 s quét (bản cũ 83–90 s).
- Chưa đạt theo đặc tả, đã ghi ở mục 11 của GDD v0.4: độ chênh bùn với da (29–38, cần 40), góc tối chỉ sáng thêm 4,6 L* (cần 12), bước 4 giảm 34–65% (cần 50%).
- Chưa kiểm bằng tay: độ trễ theo tay (chỉ có số đo tự động), booster, Reduced Motion.
- Mã v0.4 chưa commit; chờ chủ dự án chơi và cho phép.

Bài học cho Utroll: số trong đặc tả đạt chưa chắc mắt thấy đạt (giọt đúng số nhưng chỉ 1–2 px). Với hiệu ứng hình ảnh, phải phóng to ảnh thật ở đúng cỡ màn chơi trước khi nhận.

## 05–06/12/2026 · MVP v0.5: 11 ca kiểu Ủn, farm lobby 3D, nâng cấp đồ (GR-05, LB-05, EC-05)

Chủ dự án duyệt Grooming v0.4 (chọn đồ 2D), dặn project phải push lên git công ty, bộ não là phần riêng. Sau đó giao một chỉ đạo lớn cho MVP: năm điểm sửa màn chơi, cho mọi thú chơi như Ủn, đổi lobby 2D sang 3D, làm lại toàn bộ UI bằng placeholder để duyệt vị trí, tab Shop – House – Upgrade, nút video cho thưởng ngay, bỏ lưu bước. Chủ dự án vắng mặt và dặn "cứ làm lần lượt cho đến hết". Lời chỉ đạo lưu nguyên văn ở `Docs/MVP-v0.5/Chi-dao-05-12-2026.md`.

- Tài liệu trước: ba GDD trong `Docs/MVP-v0.5/` (màn chơi MĐ-40…69, lobby và UI MĐ-70…109, kinh tế MĐ-110…134) và phiếu `Phe-duyet-v0.5.md`. Ba tệp lệch nhau ở sức chứa farm, mã tham chiếu, thanh chỉ số; Utroll giao Designer khớp lại và ghi 9 quyết định khớp ở phần D của phiếu.
- Chạy hai đường song song: màn chơi trên `oink-v0.3`, lobby trên nhánh tạm `mvp-lobby` trong một worktree riêng. Builder lobby gộp mốc của màn chơi về sau mỗi pha; cuối cùng gộp `mvp-lobby` vào `oink-v0.3`, không xung đột chữ, một lỗi biên dịch do trùng tên lớp.
- Màn chơi qua năm vòng: gel dầu gội lúc đầu trắng đục, rồi xám bầm, cuối cùng xanh ngọc hơi trong; da ướt lúc đầu lấm tấm dày, sau thưa và ngẫu nhiên; khăn và máy sấy chậm 65–153 s, nhân tốc độ gốc lên còn 30–50 s.
- Builder màn chơi hết ngữ cảnh giữa pha 3; Utroll commit phần đã xong rồi mở Builder mới với brief tự đủ.
- Utroll tự chơi bằng chuột trên bản gộp: trọn ca 1 (Ủn) và ca 2 (Mận), chọn sai đồ, kính lúp, màn trang trí, nhận Welcome Week ×2, mua vòi cấp 2, mua decor, popup mở khu, popup nâng Tiệm, thẻ thông tin thú. Không crash.
- Khi chơi tay, thanh tiến độ hay dừng ở 89–91% dù kịch bản tự chơi của Builder qua hết. Utroll hạ ngưỡng tự hoàn thành từ 92% xuống 90% (vẫn trong khoảng 90–95% chủ dự án nêu), build lại, ghi vào phiếu D9.
- Đã kiểm: FlowChecks `PASS combinations=3753 levels=11 tasks=66` (Utroll tự chạy). Trên bản ngưỡng 90% (DLL 01:20 ngày 06/12), Utroll chạy lại kịch bản đủ 11 ca: cả 11 ca xong, 98–170 s mỗi ca, 269 lần chọn đồ bằng chạm trên toolbar, 0 lần phải gọi tắt. Vòng dài 11 ca + REPLAY, thoát giữa ca và ba tỉ lệ màn là số của Builder trên bản 92%.
- Gói cho Codex vẽ UI: `Docs/MVP-v0.5/UI-Art-Brief/` (ảnh mọi màn, toạ độ JSON, `README-CODEX.md`). Chưa chạy Codex vì Codex phải hỏi chủ dự án về phong cách và chủ dự án phải duyệt vị trí UI trước.
- Chưa làm: model 3D bằng Blender (máy chưa cài Blender), APK/AAB, kiểm trên Galaxy A50.
- Mở bản demo: `Cozy Wash - Build\Builds\Windows\Choi-MVP.cmd`.
- Project: commit `fd0c993` trên `oink-v0.3`, đã push lên git công ty ngày 06/12/2026. Worktree tạm của nhánh lobby đã gỡ.

Còn yếu, đã ghi ở phần E của phiếu: lớp ướt khi lau khăn còn nhẹ, vệt gió máy sấy nhạt, vòi cấp 2 chỉ mạnh hơn 7%, chữ lẫn Anh – Việt, vài chỗ UI chồng nhau ở lobby.

Bài học cho Utroll:

- Kịch bản tự chơi biết chỗ sót nên luôn qua bước; tay người thì không. Ngưỡng hoàn thành phải thử bằng tay với kiểu quét "ngốc" (quét hai mặt bên) trước khi tin số của Builder.
- Khi hai Builder chạy song song, đừng mượn chuột chơi thử: cửa sổ kiểm thử của Builder giành focus và game tự tạm dừng. Chờ mọi Builder nghỉ rồi mới chơi.
- Brief cho Builder mới phải tự đủ (nhánh, commit, việc đã xong, việc còn lại), vì Builder cũ có thể hết ngữ cảnh giữa chừng.

### 06/12/2026 · Chủ dự án xem bản MVP v0.5: đổi chỗ nút Play

Chủ dự án gửi ảnh lobby (đã chơi tới level 5) và bảo: nút Play sang phải, thông tin pet sang trái.

- Sửa `HouseBar` trong `SalonHudLobby.cs`; ghi vào MĐ-99, đóng câu hỏi C8 của phiếu v0.5 (C2 của tệp lobby).
- Cửa sổ game của chủ dự án đang mở nên build sang `Builds\Windows-next`. `--farm-audit` trên bản đó: 44 ảnh, 0 FAIL; ảnh lobby cho thấy đúng vị trí mới. FlowChecks PASS 3753.
- Ảnh và JSON lobby trong `UI-Art-Brief` đã chụp lại.
- Project: commit trên `oink-v0.3`, đã push lên git công ty.

### 06/12/2026 · Chủ dự án trả lời phần C của phiếu v0.5; đóng gói gửi Codex

Chủ dự án trả lời 18 câu hỏi và chỉ đạo thêm về thang xu. Nguyên văn ở `Docs/MVP-v0.5/Tra-loi-06-12-2026.md`; cách hiểu và việc phải làm ở phần F của `Phe-duyet-v0.5.md`.

- Đã quyết: dùng 11 thú đang có; giữ sức chứa theo khu nhưng **khôi phục chỉ số no và minh mẫn cho từng thú**, có danh sách thú; ngưỡng tự hoàn thành **95%**; subscription theo Designer; bánh răng sát phải; có banner ở màn chăm sóc; khoá bậc đồ theo cấp Tiệm; **toàn bộ game tiếng Anh**; vòi và máy sấy sang 2D khi có art.
- Thang xu: chia mọi số cho 100 (về vài chục, vài trăm); từ 10.000 viết gọn `10.1k`.
- Còn mở: phương án tăng trưởng (chủ dự án lo chơi 12 giờ là đủ thú, đang nghĩ mở số thú tối đa theo level, bản phát hành khoảng 50 level; hỏi Utroll sáng kiến); banner "200 dps" cần hỏi lại; câu trần video chủ dự án chưa hiểu; nút "thông tin" chưa trả lời.
- Chủ dự án bảo **tạm dừng** trước khi Utroll kịp giao Designer và Builder: chưa sửa mã nào theo các câu trả lời trên.
- **Codex không chạy trên máy này mà ở máy khác.** Utroll đóng gói tự đủ để chủ dự án gửi đi: `Cozy Wash - Build\Builds\Goi-Codex-UI-2026-12-06` và tệp `.zip` cùng tên (117 tệp, 10,2 MB): `README-CODEX.md`, ảnh lobby và màn chơi, hai tệp JSON toạ độ, `current-art/` (ảnh UI tạm), `tai-lieu/` (hai GDD UI), `art-out/` trống. README có mục 2.1 liệt kê thay đổi đã quyết nhưng chưa có trong ảnh chụp.
- Project: commit `f50a5f3` (chỉ tài liệu) trên `oink-v0.3`, đã push lên git công ty.

### 06–07/12/2026 · Làm theo trả lời của chủ dự án: 9 thú chính thức, farm Blender, bộ sprite UI

Chủ dự án bảo làm tiếp, gửi bộ sprite UI của Codex (161 PNG) và 9 model thú có xương và anim, bảo dựng lại farm bằng Blender, rồi dặn: "Không cần chờ tôi duyệt, xong bước nào làm tiếp bước tiếp theo". Nguyên văn các lời chỉ đạo ở `Docs/MVP-v0.5/Tra-loi-06-12-2026.md`.

- **Đợt 1 và 2 (theo phần F của phiếu):** ngưỡng 95%, banner màn chăm sóc, toàn bộ chữ tiếng Anh, thang xu chia 100 và số gọn `10.1k`; khoá bậc đồ theo cấp Tiệm, chỉ số no và minh mẫn từng thú, thẻ thông tin thú, danh sách thú. Designer viết `Phieu-bo-sung-06-12.md` trước, Builder làm sau.
- **Blender:** chủ dự án cho tải Blender portable 5.3.0 về `D:\TrungNN\Blender` (kiểm SHA-256 với trang blender.org). Phiên này không có Blender MCP nên chạy không giao diện bằng script. Một sub-agent dựng 42 model farm; Utroll gửi ảnh xem trước, chủ dự án nói "Farm oke rồi".
- **Ba nhánh song song, mỗi nhánh một worktree:** gắn sprite UI (nhánh chính), 9 thú (`pets-9`), farm vào game (`farm-3d`). Gộp farm sạch; gộp 9 thú vướng hai tệp chữ và nhiều chỗ lệch nghĩa (bảng giá và phép kiểm còn tính 11 thú). Utroll gỡ xung đột chữ, giao một Builder khớp nối phần còn lại.
- **Utroll tự quyết, ghi ở phần G của phiếu để chủ dự án đổi lại:** gợi ý chỗ sót MĐ-150 (thanh từ 85% đứng 5 giây thì hiện vòng ngắm miễn phí); giá cho 9 thú (decor và đồ nhân 0,85, MĐ-152); ảnh đại diện 3D tạm cho 5 loài Codex chưa vẽ; tên 5 thú mới.
- **Lỗi cũ lộ ra:** mọi bản build trước đó chạy bằng bảng giá dự phòng trong mã, không đọc `Economy.json`, vì HUD đọc bảng giá lúc Unity còn đang nạp scene. Dòng log "Economy.json missing resource" có ở mọi bản build nhưng không ai lần theo cho tới khi cần đổi giá.
- **Utroll chơi tay bằng chuột** trên bản gộp: các popup lobby, trọn ca Oink, đeo và tháo phụ kiện, mua decor và cấp đồ. Tìm ra bốn lỗi mà mọi kịch bản tự kiểm đều cho qua: ô ảnh lợn mặc định bị khoá ở Profile khi mới chơi; phông màn trang trí tối đi khi xoay thú quá 90°; phụ kiện đổi màu vì màu lấy theo vị trí trong danh sách thú (danh sách vừa đổi thứ tự); chạm biển khoá của khu không mở popup. Builder sửa, Utroll kiểm lại.
- **Đã kiểm:** FlowChecks `PASS combinations=3680 levels=9 tasks=56` (Utroll tự chạy). Kịch bản tự chơi đủ 9 ca (97–298 s mỗi ca), tầm với tia nước 0% chỗ không rửa tới, vòng dài 9 ca + chơi lại, kiểm thử lobby và thẻ thú 0 lỗi là số của Builder.
- **Còn yếu:** tia nước rơi cao hơn ngón khoảng 100 px, quét ngang không ngắm thì dừng ở 82–88%; ảnh đại diện hai kiểu; thú ở màn chăm sóc nhỏ hơn ảnh duyệt; gợi ý chỗ sót không hiện ở 4 trong 24 bước bị đứng. Chưa kiểm Galaxy A50, cảm ứng thật, APK; 8 ca còn lại chưa chơi tay.
- **Giao cho chủ dự án:** `Builds\Windows-v05\Choi-MVP.cmd`, tệp nén `Builds\CozyPetWash-Windows-v05-2026-12-07.zip`, bốn cặp so sánh với ảnh đã duyệt ở `Builds\QA-v05\compare`, ảnh mọi màn ở `Builds\QA-v05\captures`.
- Project: nhánh `oink-v0.3`, commit `e409f9e`, hơn remote 27 commit, chưa push (chủ dự án nói sẽ tự push). Worktree tạm đã gỡ.

Bài học cho Utroll:

- Dòng cảnh báo lặp lại trong log của mọi bản build không phải là "có sẵn từ trước nên bỏ qua". Ba Builder cùng báo dòng "missing resource" là "có từ trước"; lần theo thì ra game chưa từng đọc tệp giá. Thấy cảnh báo lặp thì giao lần nguyên nhân ngay.
- Khi đổi thứ tự một danh sách (thú, đồ), tìm mọi chỗ lấy dữ liệu theo vị trí trong danh sách đó. Màu phụ kiện đổi mà không phép kiểm nào báo.
- Kịch bản tự chơi và phép kiểm ảnh không thay được một lượt chơi tay: bốn lỗi trên chỉ lộ khi bấm như người chơi (hồ sơ mới tinh, xoay thú, chạm vào vật trông như bấm được).
- Trong phiên này không gọi được sub-agent theo tên `unity-builder` hay `game-designer`; dùng loại `general-purpose` với model opus và bảo nó đọc tệp vai trò trong `.claude/agents/`.
- Git Bash trên máy này tự đổi đối số trông giống đường dẫn Windows (`D:...`, dấu `\`) trước khi tới perl. Sửa tài liệu có đường dẫn thì viết lệnh vào tệp script rồi chạy tệp đó.
- Gộp nhánh xong mà hai bên cùng đổi "số lượng" của một thứ (11 thành 9 thú) thì xung đột chữ chỉ là phần nhỏ; phải chạy lại phép kiểm ngay sau khi gộp và dành riêng một lượt khớp nối.

### 07/12/2026 · Tệp Reset-Data.cmd để xoá dữ liệu chơi trên Windows

Chủ dự án hỏi cách reset data rồi bảo thêm tệp cạnh `Choi-MVP.cmd`.

- Dữ liệu chơi bản Windows chỉ nằm ở `%USERPROFILE%\AppData\LocalLow\Utroll\Cozy Pet Wash\Salon` (game không dùng PlayerPrefs).
- Thêm `Tools/Windows/Reset-Data.cmd`; `Build.ps1` chép nó vào thư mục build cùng `Choi-MVP.cmd`. Đã chép tay vào `Builds\Windows-v05`.
- Tệp hỏi Y/N, từ chối khi game đang chạy, rồi đổi tên `Salon` thành `Salon-backup` (chỉ giữ một bản, đè bản trước).
- Đã kiểm trên hồ sơ giả (đổi `USERPROFILE` sang thư mục tạm): trả lời N, trả lời Y, không có save, Y khi đã có backup cũ đều đúng. Chưa kiểm nhánh "game đang chạy" và chưa chạy trên hồ sơ thật.
- Project: thay đổi ở `oink-v0.3` chưa commit.

### 07/12/2026 · MVP v0.6: 12 mục chỉ đạo, gói UI cho Codex, style 3D mới, vòi sen

Chủ dự án chơi bản v0.5 rồi gửi 12 mục sửa, dặn làm gói ảnh và prompt cho Codex trước. Trong ngày thêm năm lời bổ sung. Nguyên văn tất cả ở `Docs/MVP-v0.6/Chi-dao-07-12-2026.md`. Đặc tả: `GDD-MVP-v0.6-DRAFT.md` (13 mục, MĐ-153…193) và phiếu `Phe-duyet-v0.6.md` (5 câu hỏi chờ chủ dự án).

- **Gói cho Codex (mục 6, 8):** `Builds\Goi-Codex-UI-2026-12-07` và zip (114 màn ở hai cỡ, ảnh chú thích vị trí, hai JSON toạ độ, 172 ảnh UI hiện có, prompt `README-CODEX.md`). Dựng lại bằng `Tools/UiPack/Make-UiPack.ps1`. Chủ dự án tự mô tả style cho Codex.
- **Codex trả về cùng ngày:** `Cozy-Pet-Wash-UI-Claude.zip`, giải nén ở `Builds\Codex-UI-in-2026-12-07` (255 sprite, 114 ảnh màn chủ dự án đã duyệt với Codex, `layout/approved-overrides.json`, 60 icon đồ theo cấp, sprite tutorial, font Nunito). Bố cục đã duyệt khác bản đang chạy: cột nút nhanh nằm bên phải, nút Play thay thanh House, bỏ nút Winter, nav ba tab.
- **Đã vào nhánh `oink-v0.3`:**
  - Mục 6: hàng nút nhanh có nền, thu vào được (chủ dự án bảo đổi từ cột dọc sang hàng ngang); vòng nét đứt luôn hiện ở chỗ chờ.
  - Mục 5: lỗi đổi đồ rồi cầm nhanh. Nguyên nhân thật: kéo nút đồ lên khỏi toolbar thì tay cầm model cũ. Sau sửa đo 0 khung lệch trên 60 lượt.
  - Mục 1, 2: đồ 3D trở lại; 60 model và 60 icon (6 đồ × 10 cấp) dựng bằng Blender ở `D:\TrungNN\Blender\cozy-tools\`; popup `New look!` ở cấp 4, 7, 10.
  - Mục 4: tự hoàn thành ở 98%.
  - Mục 3: tầm theo cấp 0,80 … 1,00 (Designer chốt 0,75, Builder nâng một nấc theo luật trần thời gian).
  - Mục 11, 8: popup mở 0,25 s, đóng 0,20 s theo số của Halloween Smash; nền sau popup là ảnh sọc chéo lặp.
  - Mục 9, 7: bọt dày gấp 2,2 lần, hai cỡ bong bóng, đung đưa; luật Sway (thú có clip Sway thì đung đưa khi vòi, lược, máy sấy chạm thân; còn lại Idle). Chín thú hiện có chưa có Sway nên vẫn lắc đầu.
  - Skill `add-new-pet` ở `.claude/skills/add-new-pet/SKILL.md` của repo project (12 bước).
- **Mục 10, shader:** thử OmniShade và Toony Colors Pro 2 trên farm ở nhánh `shader-farm` (worktree `Cozy Wash - Shader`), bật bằng `--farm-look base|omni|toony|mix`. Utroll đề nghị `mix`. Chưa gộp, chờ chủ dự án chọn. Hai gói này là gói trả tiền, chỉ được nằm trong repo công ty.
- **Style 3D mới:** chủ dự án gửi ảnh mẫu (hình phồng, bo tròn, màu chuyển mượt), xem bản thử rồi chọn style này. Cách làm: Blender, ánh sáng và AO nướng vào một texture, trong game vẽ unlit. Đã dựng 4 mẫu Tiệm (4 cấp); chủ dự án chê mái, Utroll làm lại (mái hông mềm có hàng ngói). **Chờ chủ dự án duyệt 4 mẫu rồi mới làm 41 model còn lại của farm.** Nguồn: `D:\TrungNN\Blender\cozy-farm\style-trial\`; ảnh: `Builds\Style-trial\shops\`.
- **Vòi xịt (lời bổ sung 4):** bỏ đường đạn, chỉ rửa chỗ xịt trúng; chủ dự án cho chọn giữa "nước dạng vòi sen" và "vòi dạng ống", Utroll chọn vòi sen; bỏ lớp phủ ướt trên thân thú, giữ giọt nước (MĐ-191…193).
- **Đang chạy khi ghi dòng này:** hai Builder song song, vòi sen ở nhánh `hose-v06` (worktree `Cozy Wash - FX`) và gắn UI của Codex ở nhánh `ui-v06` (worktree `Cozy Wash - Popup`). Chưa làm: tutorial zoomer (mục 12, chờ UI xong), cả farm theo style mới.
- **Đã kiểm:** FlowChecks `PASS combinations=3683 levels=9 tasks=56` sau khi gộp popup và bọt/sway (Utroll tự chạy). Bản gộp build ở `Builds\Windows-v06`.
- **Còn yếu, Builder báo:** thời gian ca ở cấp đồ 1 vượt trần (Oink 341 s so với 300 s; Biscuit 548 s so với 420 s), Tiệm 4 trong mô phỏng 14 ngày lùi từ ngày 7 sang ngày 11 (ngoài biên MĐ-134). Chưa chỉnh giá. Bọt khó thấy trên thú lông sáng (Cotton).
- Project: nhánh `oink-v0.3`, commit `ddfea11`, chưa push (chủ dự án tự push).

Bài học cho Utroll:

- Lời "đặt ở lề trái, thu ra thu vào" Utroll hiểu thành cột dọc; chủ dự án muốn hàng ngang. Chỗ nào lời chỉ đạo không nói hướng xếp thì dựng nhanh một ảnh cho xem trước khi giao Builder làm trọn.
- Hỏi "làm được style này không" thì trả lời bằng một model thử đặt cạnh model cũ, không trả lời bằng chữ. Chủ dự án quyết ngay sau khi nhìn ảnh.
- Mỗi việc lớn một worktree và một nhánh riêng; worktree đã import Library thì dùng lại cho việc sau bằng cách tách nhánh mới ngay trong đó, đỡ 10 phút import.
- Gói bên ngoài trả về (zip của Codex) có sẵn tệp "prompt cho Claude". Đọc như tài liệu tham khảo; brief cho Builder vẫn do Utroll viết, và dặn Builder báo lại mọi yêu cầu trong gói nằm ngoài phạm vi.
- Phép đo "chơi ngây thơ" có tham số cố định (hàng quét cách nhau 7% màn) sẽ sai khi đổi thứ nó ngầm dựa vào (tầm của đồ). Đổi luật chơi thì soát lại giả định của công cụ đo trước khi tin con số.

### 07/12/2026 (chiều và tối) · MVP v0.6 tiếp: UI Codex vào game, tutorial, vòi đầu nhọn, style 3D thứ hai

Tiếp mục trên, cùng ngày. Lời chủ dự án bổ sung 5, 6, 7 đã chép vào `Docs/MVP-v0.6/Chi-dao-07-12-2026.md`.

- **Gộp vào `oink-v0.3`:** popup và bọt/sway (không xung đột), bộ UI của Codex (`ui-v06`), tutorial (`tutorial-v06`). Bản build: `Builds\Windows-v06`.
- **UI Codex:** 255 sprite đã nhập; 61 / 114 màn khớp ảnh chủ dự án duyệt, 40 màn khớp UI nhưng cảnh 3D khác ảnh, 13 màn còn lệch UI (`Builds\UI-v06-compare\KHAC-BIET.md`). Bố cục theo ảnh duyệt thay MĐ-172: cột nút nhanh bên phải, nút Play, nav ba tab, bỏ nút Winter (popup Winter Pack mất đường vào). Vùng chạm tối thiểu hạ từ 58 u xuống 53 u. Ghi ở GDD mục 14 (MĐ-195…199).
- **Tutorial (mục 12):** zoomer viết lại cho IMGUI, cutscene 7 s, bước T0–T6, lưu `tutorialStage` trong ledger. Dưới `--salon-qa-dir` tutorial tắt; bật bằng `--qa-tutorial`; kịch bản `--tutorial-audit` và `Tools/Windows/TutorialAudit.ps1`. Hồ sơ cũ không thấy tutorial; muốn xem phải chạy `Reset-Data.cmd`.
- **Vòi:** chủ dự án bỏ phương án vòi sen ("sửa lại cơ chế xịt nước như cũ nhưng dùng đầu vòi nhọn"), rồi chốt "Chỉ rửa chỗ trúng" khi Utroll hỏi lại. 10 model vòi dựng lại thành đầu nhọn (MĐ-194). Nhánh `hose-v06` vòng đầu: tia ra từ mũi vòi, không còn lớp phủ ướt, nhưng bước rửa bùn dừng ở 84–87% khi quét ngang và ca dài gấp đôi (Oink cấp 1: 692 s, trần 300 s). Utroll giao vòng hai: vết rửa là một đĩa trên màn, tia dừng ở chỗ gặp thân. Chưa gộp khi ghi dòng này.
- **Style 3D thứ hai:** chủ dự án gửi một ảnh Pinterest (cảnh nhìn chéo từ trên, bề mặt như vẽ tay) và bảo tách nhánh dựng thử, chỉ art 3D. Lát cắt farm 14 model ở `D:\TrungNN\Blender\cozy-farm\style-iso\`; đã vào game ở nhánh `style-iso` (worktree `Cozy Wash - Shader`), bật bằng `--farm-style iso` và `--farm-cam iso`, build ở `Cozy Wash - Shader\Builds\Windows-iso\` (ba tệp cmd). Chưa gộp. Chủ dự án chưa chọn giữa style này và style "phồng".
- **Skill `add-new-pet`** đã có ở `.claude/skills/add-new-pet/SKILL.md` của repo project.
- **Đã kiểm trên bản có UI mới (Utroll tự chạy):** farm audit 133 PASS / 0 FAIL, popup audit 0 FAIL, đổi đồ 50 lượt 0 lệch. Bài đổi đồ trước đó có 1 lượt trên 200 kéo nút không cầm được đồ; Builder chạy thêm 600 lượt không lặp lại, nghi do cửa sổ mất focus lúc đo.
- **Chưa kiểm:** chơi tay tutorial, máy thật, 9 ca tự động trên bản có tutorial.
- Project: nhánh `oink-v0.3`, commit `f152ab9`, chưa push.

Bài học cho Utroll:

- Khi chủ dự án cho hai phương án và Utroll tự chọn một, nói rõ phương án đã chọn ngay trong câu trả lời đầu. Phương án vòi sen được làm gần xong mới bị bỏ.
- Câu "như cũ" có thể rút lại hoặc không rút lại lời trước đó. Hỏi lại bằng một câu hai lựa chọn thì chủ dự án trả lời trong vài giây; đoán sai thì mất một vòng Builder.
- Luật chơi mới nghe đơn giản ("chỉ rửa chỗ trúng") có thể làm mất những trợ giúp ngầm của luật cũ (nước chảy xuống, đường rơi trúng mép thân). Giao Builder đo tiến độ và thời gian ca ngay trong vòng đầu, đừng chờ tới lúc chơi thử.
- Bản thử style trong game cần hai cờ tách rời (hình và camera) và ba tệp mở cạnh nhau; chủ dự án so được ngay mà bản chính không đổi.

### 07–08/12/2026 (đêm) · MVP v0.6: farm nhìn chéo hai bên đường, tia nước kiểu v0.5, sửa UI

Chủ dự án xem bản thử style thứ hai trong game rồi chọn: "tôi rất ưng đồ họa và kiểu di chuyển chéo này", kèm yêu cầu xếp farm hai bên đường, thêm ô Coming soon, đường có ngã rẽ, decor hợp góc nhìn chéo. Tối cùng ngày, khi nhìn các lượt chạy thử của sub-agent trên máy, anh nói tia nước mới "ngắn và không còn được như v05" và dặn làm liên tục qua đêm, sáng 08/12 quay lại chơi thử. Lời 8 và 9 ở `Docs/MVP-v0.6/Chi-dao-07-12-2026.md`.

- **Farm chéo đã vào `oink-v0.3` và là mặc định:** đặc tả `Docs/MVP-v0.6/GDD-Farm-Iso-v0.6-DRAFT.md` (MĐ-200…218). Đường chính dọc x với ngã tư ở cửa Tiệm, hai ngã ba, một góc rẽ cuối đường; phía sau đường có Tiệm, CS-1, Khu 3 Sun Lawn, CS-3; phía trước có Khu 1 Pet Pen, Khu 2 Playground, CS-2. Chủ dự án trả lời "Được" cho việc Pet Pen sang bên kia đường. 68 model và 9 texture (4 atlas 2048) dựng bằng Blender ở `D:\TrungNN\Blender\cozy-farm\style-iso\`; toạ độ trong game ở `Assets/Salon/Resources/FarmModelsIso/farm-iso-layout.txt` (FlowChecks đọc cùng tệp). Camera cũ còn sau cờ QA `--farm-cam old`. Style "phồng" dừng.
- **Tia nước:** vòng hai (đĩa rửa trên màn, tia thẳng ngắn) bị chủ dự án chê; vòng ba lấy lại hình và độ bám tay của v0.5 (đo được giống hệt), vẫn chỉ rửa chỗ trúng, đích ra xa thú thì tắt nước và ngửa vòi, vòng bắn toé hơn, tia to dần theo cấp (×1,7 ở cấp 10). GDD mục 13.3 (MĐ-219…222). Chủ dự án chấp nhận mức dừng 97% khi không xoay thú.
- **UI:** vòng sửa nâng số màn khớp ảnh duyệt từ 61 lên 85 trên 114. Chữ HUD "đen đặc" là do IMGUI trong project linear vẽ giá trị linear của màu; sửa xong đo đúng `#442C36`. Vòng nét đứt của Codex bị thay bằng tệp tự sinh (`Tools/UiPack/make-rest-ring.py`). Nền màn chăm sóc sang hồng tím.
- **Hai vòng chờ mồ côi** của Builder bọt/Sway treo hơn 7 tiếng (chờ một tệp kết quả không bao giờ được ghi); chủ dự án hỏi, Utroll lần ra và dừng.
- **Còn mở:** thời gian ca ở cấp đồ 1 vượt trần MĐ-167 trong phép đo naive, do các bước đồ chạm (dầu gội, bọt biển, khăn) dừng ở 83–93%; tên Tiệm người chơi đặt chưa hiện trên biển (đang sửa); 6 màn UI chờ chủ dự án quyết; Codex cần vẽ 10 icon vòi đầu nhọn, 5 chân dung, hình cửa hàng.
- **Đã kiểm trên nhánh farm (Builder):** FlowChecks PASS (9232), farm audit 0 FAIL, popup 0 FAIL, tutorial 70/70, 9 ca tự động + chơi lại đúng tiền công, 72–80 draw call lobby. Bản ghép đủ mọi nhánh: Utroll tự chạy FlowChecks PASS; các bài còn lại đang chạy khi ghi dòng này.
- Project: nhánh `oink-v0.3`, commit `bfb6d26`, chưa push.

Bài học cho Utroll:

- Chủ dự án nhìn thấy cửa sổ game của mọi lượt kiểm tự động. Bài 9 ca (một tiếng) mà nhánh nào cũng chạy thì máy anh ấy bị chiếm cả ngày: chỉ chạy bài dài một lần trên bản ghép, các nhánh chạy bài ngắn.
- Sub-agent để lại vòng `while` chờ tệp không có điểm dừng. Dặn mọi lệnh chờ phải có thời hạn, và cuối phiên soát danh sách tác vụ nền còn sống.
- Scratchpad dùng chung giữa các sub-agent: hai phiên đã ghi đè script của nhau. Mỗi agent một tiền tố tên tệp riêng.
- Khi đặc tả một luật mới thay cho thứ chủ dự án đang thấy ổn (tia nước v0.5), ghi rõ phần nào của cái cũ phải giữ (hình, độ dài, độ bám tay) và bắt đo so với bản cũ. Utroll chỉ tả luật rửa nên Builder làm một tia khác hẳn.
- Bản thử nên đưa vào game sớm: ảnh Blender được khen vừa phải, ảnh trong game mới khiến chủ dự án quyết ngay.
- Màu trong IMGUI của project linear phải kiểm bằng cách đo điểm ảnh trên ảnh chụp, không tin mã màu trong code.

### 08/12/2026 (rạng sáng) · Bản ghép MVP v0.6 xong

- Mọi nhánh của đợt v0.6 đã gộp vào `oink-v0.3` (commit `6bb457d`, hơn remote 101 commit, chưa push): `popup-v06`, `fx-v06`, `ui-v06`, `tutorial-v06`, `hose-v06` (ba vòng), `ui-polish-v06`, `style-iso` (hai vòng). Chưa gộp: `shader-farm`.
- Bản chơi: `Cozy Wash - Build\Builds\Windows-v06\Choi-MVP.cmd`; tệp nén `Builds\CozyPetWash-Windows-v06-2026-12-08.zip`.
- Phiếu kết quả cho chủ dự án: `Docs/MVP-v0.6/Ket-qua-v0.6-08-12-2026.md` (có gì, đã kiểm gì, chưa kiểm gì, nên bấm thử gì trước, chỗ yếu, việc chờ anh quyết). `PROJECT-STATE.md` đã thêm mục v0.6.
- Vòng chỉnh farm cuối: tên Tiệm người chơi đặt hiện lại trên biển; ô Carrot Patch, máng nước và cổng Pet Pen dời để đạt ở 9:16; ô decor trống có dấu "+" và giá đọc được; rải 21 cụm thấp. Toạ độ đã đổi ghi ở mục 14 của `GDD-Farm-Iso-v0.6-DRAFT.md`.
- **Utroll tự chạy trên bản cuối:** FlowChecks PASS (9232); farm audit 52 ảnh 0 FAIL; popup 0 FAIL; đổi đồ 50 lượt 0 lệch; tutorial 77 phép kiểm 0 FAIL. Bài 9 ca + chơi lại chạy trên bản ghép ngay trước vòng chỉnh farm: 10/10 đúng tiền công, Oink 288 s, rửa bùn 18–25 s mỗi ca.
- **Chưa kiểm:** chưa ai chơi bằng chuột thật; âm thanh cutscene; máy thật; hồ sơ v0.5 thật với farm mới.
- Chủ dự án sẽ chơi thử sáng 08/12 và chỉnh tiếp.

### 08/12/2026 (sáng tới chiều) · MVP v0.6: chỉnh sau buổi chơi thử của chủ dự án

- Chủ dự án chơi bản ghép và giao thêm (nguyên văn ở `Docs/MVP-v0.6/Chi-dao-07-12-2026.md`, lời bổ sung 10–14): camera farm kéo được ngang đường; các bước không dùng vòi tự xong ở 92%; vòi hay mất nước, bỏ đường cong, cầm là xịt vào thú; thú to như nhau ở mọi góc nhìn; màn trang trí thêm đồ, bỏ dòng mô tả, căn chữ; một món đồ dùng cho nhiều thú để tiết kiệm; demo lại người và map cảnh khách dắt thú theo style farm.
- Đã vào `oink-v0.3` (commit `1d4b060`, chưa push): MĐ-223 camera farm hai chiều, biên ngang hẹp theo vị trí dọc đường; MĐ-224 ngưỡng 98% cho hai bước vòi, 92% cho bước khác; MĐ-225 tia thẳng luôn bật, điểm trúng kẹp vào thân, tia không ngắn hơn 0,03 H; MĐ-226 zoom theo hình bóng thú ở từng góc; sửa chữ màn trang trí; MĐ-227…239 bộ 20 món đồ dùng chung model, tủ đồ 4 tab, sở hữu chung, quà của khách, save schema 6. Đặc tả: `GDD-MVP-v0.6-DRAFT.md` mục 16 và `GDD-DIY-v0.6-DRAFT.md`.
- Nguyên nhân mất nước (Builder đo từng khung): 91% do chính luật "ra xa thú thì tắt nước" (MĐ-220) Utroll cho làm đêm trước; tia chỉ hiện 46,7% số khung cầm vòi. Sau sửa: 0 khung mất trên các lượt đo.
- Bản chơi theo thứ tự: `Builds\Windows-v06b` (farm, vòi, 92%), `v06c` (thêm zoom), `v06d` (thêm sửa chữ và sửa tia dài 0), `v06e` (thêm 20 món đồ). Bản `Windows-v06` cũ không bị ghi đè vì chủ dự án đang mở.
- Chưa ghép: nhánh `arrival-style-v06` (worktree `Cozy Wash - Arrival`), demo cảnh khách dắt thú dựng lại bằng farm và người Blender; chờ chủ dự án chọn khung rộng hay cận. Nguồn Blender: `D:\TrungNN\Blender\cozy-arrival\`, đồ trang trí: `D:\TrungNN\Blender\cozy-diy\`.
- Còn yếu ở bộ đồ: kính đứng xa mặt (mèo, lừa), vòng cổ mèo hơi rộng, 9 cặp thú × món bị loại; mua hết đồ (1.800 xu) làm mốc đủ đồ nghề lùi 15 → 16 ngày, ngoài biên, chưa đổi giá. Chưa thử save thật của chủ dự án với schema 6.
- Giữa buổi hết giới hạn 5 giờ, hai Builder bị dừng rồi chạy tiếp được bằng SendMessage. Chủ dự án dặn giảm số lần test để tiết kiệm quota (đã lưu ghi nhớ).
- Bài học: (1) luật thêm vào theo lời chủ dự án cũng phải đo tác dụng phụ trước khi giao, luật tắt nước đã phá chính cảm giác anh muốn giữ; (2) giao nhiều Builder song song thì mỗi người kiểm gọn, một build, lấy mẫu, nếu không quota cạn giữa chừng; (3) dặn Builder dùng đường dẫn tuyệt đối, một lệnh đường dẫn tương đối đã ghi nhầm sang worktree khác; (4) việc dài thì bắt Builder commit từng mốc và ghi tệp tiến độ, nhờ vậy lúc bị dừng không mất gì.

### 08/12/2026 (chiều) · Bản v0.7: 15 thú, thứ tự level của chủ dự án, splash, máy sấy

- Chủ dự án giao thêm trong buổi chiều (lời bổ sung 15–25 ở `Docs/MVP-v0.6/Chi-dao-07-12-2026.md`): bọt toon hơn; gói 15 model của artist (có clip nghỉ) và 6 level mới; icon thú; đổi thứ tự level (anh đánh số tay trên tờ icon); bỏ bước tháo/đeo vòng cổ; lắc đầu thường hơn, máy sấy cầm đúng hướng, luồng gió; splash từ gói Codex với luật thanh tải 90% trong 4 giây. Anh gọi bản ghép này là v0.7 và cần APK sau khi tự chơi và chỉnh.
- Đã vào `oink-v0.3` (commit `80e4eae`, chưa push): MĐ-240 bọt toon (`_FoamToon` 0,6); MĐ-241 thú nghỉ ở farm; 15 thú, 15 level theo thứ tự corgi, mèo, cáo, chinchilla, sóc, chuột lang, capybara, gấu mèo, lợn (VIP), wombat, gà, dê, cừu, lừa, tê giác; ca theo vị trí level; MĐ-261 không còn bước vòng cổ; icon dựng từ model cho 15 thú; save schema 8 (tiến độ theo con thú); Pet Book cuộn; farm giữ 12 thú chăm gần nhất; MĐ-258…260 lắc đầu, máy sấy, gió; scene `Splash.unity` đứng đầu; phiên bản 0.7.0, versionCode 13.
- Bản chơi: `Cozy Wash - Build\Builds\Windows-v07c\Choi-MVP.cmd` (đủ mọi phần). Utroll tự chạy trên các bản v0.7: FlowChecks PASS (15 level, 101 bước), tutorial đầy đủ với corgi 70/0 (trên `v07b`), chụp splash trên `v07c` không lỗi.
- Skill `add-new-pet` đã cập nhật: clip Rest, cách dựng anim quay đầu, nguồn ở `D:\TrungNN\Blender\cozy-pets\src\pets15-0812\`, bảng `SalonRoster`, bộ khớp đồ `cozy-diy`, icon bằng `cozy-pets\icons\render_icons.py` + `post_icons.py`, 11 việc (không vòng cổ), số level đọc từ `Catalog.json`.
- Gói gửi Codex vẽ avatar: `Builds\Codex-pet-icons-out-2026-12-08.zip`.
- Còn mở: ca của gà (level 11) dài 559 s và bước lau khăn kẹt ở 91%; kinh tế 15 thú lệch biên (mốc tới sớm), chưa đổi giá; farm 12 thú 224,8 nghìn tam giác (trần 220); lời khách level 4–13 do Builder tự viết; nhánh `arrival-style-v06` chưa ghép; APK chưa build lần nào trên nhánh này (đường build đã sửa để gồm splash).
- Bài học: (1) khi chủ dự án đổi hướng liên tục trong lúc Builder đang chạy, tách nhánh mới từ nhánh đang làm và nhắn thẳng Builder đang giữ đúng tệp, đừng chờ; (2) việc gấp thì đưa bản chơi được trước (v07, v07b, v07c), phần chưa xong ghép sau; (3) Builder dài hơi (trên 300 lượt công cụ) tốn quota và chậm báo cáo, nên chia việc thành các Builder ngắn với phạm vi hẹp.
- 17:37 ngày 08/12: APK v0.7.0 build xong sau 8 phút bằng `Unity -batchmode -buildTarget Android -executeMethod SalonBuild.Android` trong worktree Build (commit `2919dd9`; lệnh build trước đó ghi cứng 0.2.2/12, đã sửa thành 0.7.0/13). Tệp: `Cozy Wash - Build\Builds\Android\CozyPetWash-v0.7.0-2026-12-08.apk`, 94 MB, gói `com.utroll.cozypetwash.mvp`, arm64-v8a + x86_64, ký bằng khoá debug. Chưa cài lên máy thật. Lệnh build ghi lại `Salon.unity` và `Splash.unity`; đã trả về bản commit.

## 08/12/2026 · v07d, texture và tutorial sau level 1

- Nhánh `oink-v0.3`, commit `db32336` và `b69bf5c`. Tái hiện cáo đen ở level 3 trên Galaxy S21+. Giữ texture 3D của bùn và bọt qua chuyển cảnh splash, gắn atlas da lông trực tiếp lên material của từng renderer. Đã xác nhận bọt nổi tại vùng chà bằng thao tác cảm ứng trên corgi.
- Theo yêu cầu mới, nhận thưởng level 1 xong, corgi xuất hiện sẵn ở điểm hướng dẫn trong chuồng. Trên Windows, đích chạm sẵn sàng sau 1 khung hình của lobby; bài tutorial 70/70. Trên Galaxy S21+, log từ stage 4 tới PetTap là 0,382 giây; chạm corgi mở PetSheet.
- Kiểm ảnh ở ba trạng thái bùn/lông sạch/bọt trên cả 15 level trên Android OpenGLES3 Mali-G78 và Windows Direct3D12. FlowChecks đạt 305.172 tổ hợp, 101 bước. Bản Windows ở `Builds/Windows-v07d`; APK ở `Builds/Android/CozyPetWash-v07d.apk`, 0.7.0, versionCode 15; mã SHA-256 APK cài trên máy khớp bản giao. Các hồ sơ QA tách riêng.

### 09/12/2026 · Sau APK v0.7.0: sáu điểm chỉnh, chuyển máy làm tiếp

- Chủ dự án chơi APK v0.7.0 ("tương đối ổn") và giao sáu điểm (nguyên văn và quyết định MĐ-262…267 ở `Docs/MVP-v0.7/Chi-dao-09-12-2026.md` trong project): (1) vòi xịt phải xoá sạch bùn và bọt; (2) camera farm: vùng kéo hình chữ nhật theo trục map, zoom hai ngón; (3) mở thẻ thú thì zoom vào thú; (4) màn nhận thú dựng lại theo style iso, phòng cầu kỳ hơn, người dựng lại; (5) dữ liệu vị trí đồ trang trí riêng từng thú + app .exe để anh kéo thả rồi xuất JSON; (6) đồ trang trí mua riêng cho từng thú.
- Đã giao bốn Builder, mỗi người một nhánh và một worktree trên máy cũ; **lúc ghi dòng này cả bốn mới bắt đầu, chưa có kết quả nào được kiểm**:
  - `hose-v06` (worktree `Cozy Wash - FX`): MĐ-262.
  - `farmcam-v07` (worktree `Cozy Wash - Shader`): MĐ-263, MĐ-264.
  - `arrival-style-v06` (worktree `Cozy Wash - Arrival`): MĐ-265; nhánh này đang dở một lượt merge `oink-v0.3` có xung đột ở `Tools/FlowChecks/Program.cs` và `FlowChecks.csproj`.
  - `diyfit-v07` (worktree `Cozy Wash - Popup`): MĐ-266, MĐ-267; app ra `Builds\Fit-Tool\CozyFitTool.exe`, tệp ghi đè `FitOverrides.json`, save schema 9.
- Chủ dự án bảo đẩy não bộ và project lên git để sang nơi khác làm tiếp (hết quota ở máy này). Nhánh chính của project: `oink-v0.3` (bản v0.7.0, APK build từ commit `2919dd9`).
- **Làm tiếp ở máy khác cần biết:** (a) mã và tài liệu nằm trong git của project; các nhánh việc dở chỉ có trên remote nếu đã được đẩy (xem `git branch -r`); (b) **không nằm trong git**: thư mục `Builds\` (APK, bản Windows, ảnh bằng chứng, gói Codex), nguồn Blender `D:\TrungNN\Blender\` (`cozy-pets`, `cozy-farm\style-iso`, `cozy-tools`, `cozy-diy`, `cozy-arrival`, bản Blender 5.3 portable) và gói model artist `Export_Unity`; thiếu chúng thì vẫn build và sửa game được, nhưng không dựng lại được model/icon/bảng khớp; (c) ghi nhớ riêng của Claude Code trên máy cũ (`~/.claude/projects/.../memory`) không đi theo: ba điều cần giữ là project đẩy lên git công ty còn não bộ lên GitHub cá nhân và không trộn, làm liền mạch không chờ duyệt từng bước, và kiểm gọn để tiết kiệm quota; (d) lệnh build APK: `Unity -batchmode -nographics -quit -projectPath <checkout> -buildTarget Android -executeMethod SalonBuild.Android`, ra `Builds/Android/Cozy-Pet-Wash-MVP.apk`.
- Việc còn mở từ v0.7.0: ca của gà (level 11) dài và bước lau khăn có thể kẹt ở 91%; kinh tế 15 thú lệch biên; lời khách level 4–13 chưa được chủ dự án đọc lại; luồng gió máy sấy còn nhạt; APK chưa được Utroll cài thử trên máy thật.
- Cập nhật cuối ngày 09/12: cả sáu điểm đã vào `oink-v0.3` (commit `5106b61`, **đã push** lên git công ty cùng các nhánh `hose-v06`, `farmcam-v07`, `arrival-style-v06`, `diyfit-v07`). Bản Windows `Builds\Windows-v07d` build từ commit này; FlowChecks PASS; splash và lobby chụp trực tiếp không lỗi. **Chưa build APK** cho các phần này. App chỉnh đồ: `Builds\Fit-Tool\CozyFitTool.exe` (dựng lại bằng `Tools\Windows\BuildFitTool.ps1`), xuất `FitOverrides.json`, nạp bằng `Tools\Windows\ImportFit.ps1`. Save schema 9.
- Chờ chủ dự án quyết: (a) bước lau mặt/lau chân đang bôi lại bùn sau khi vòi đã rửa sạch (đề xuất: bùn mặt/chân có từ đầu, vòi không xoá vùng đó); (b) đồ mua riêng từng thú làm kinh tế lệch mạnh (mua hết 38.415 xu; đủ đồ nghề lùi từ ngày 12 sang 24); (c) `--farm-audit` còn 4 FAIL ngoài phần camera (tam giác 231–240 nghìn so với trần 220 nghìn; thanh level sau ca chăm lại, chưa rõ là bài kiểm cũ hay lỗi thật).
- Bài học: sub-agent không được push khi lệnh push chỉ đến từ tin của Quản lý; việc push do phiên chính làm theo lời trực tiếp của chủ dự án. Tờ ảnh ghép của Builder có thể nhạt màu do cách ghép, phải chụp thẳng từ bản build để kết luận.
- Tối 09/12, thêm theo lời chủ dự án (MĐ-268…270, cùng tệp `Docs/MVP-v0.7/Chi-dao-09-12-2026.md`): diễn hoạt khói + búa khi nâng Tiệm, mở khu, mua decor (`FarmWorldBuildFx.cs`); pháo hoa và confetti ở màn kết quả; FX theo từng việc ở màn tắm (`WashFx.cs`, một lưới, một vật liệu). Đã ghép vào `oink-v0.3` và **đã push**; bản Windows `Builds\Windows-v07f`. Chưa build APK cho các phần sau v0.7.0.
- Project `D:\TrungNN\FX Library` (chủ dự án gợi ý lấy FX) dùng URP và có tệp đánh dấu của một trang chia sẻ lại gói Asset Store: Utroll không chép tệp nào từ đó, FX dựng mới trong game; chờ chủ dự án xác nhận giấy phép từng gói nếu muốn dùng thẳng.
- Còn yếu: cục bùn khi rửa gần như không hiện (nghi ngưỡng `ContactMud`), vệt lau, lông tơ khi sấy, sợi lông khi chải, vòng bụp khi nhặt lá còn mờ; `FarmAuditIso` khối nâng Tiệm cần sửa theo diễn hoạt mới.

### 09/12/2026 (chiều tới đêm) · v0.7 sau APK: chỉnh lớn theo buổi chơi của chủ dự án, tạm dừng để chuyển sang tài khoản thứ hai

**Trạng thái khi tạm dừng** (chủ dự án bảo cập nhật bộ nhớ, dừng mọi task, sẽ tiếp tục bằng `claude2` trên cùng máy). Nhánh chính `oink-v0.3` ở commit `5f8af15`, **đã push**; không còn Builder hay tiến trình kiểm nào của Utroll chạy. Lời chủ dự án nguyên văn và mọi quyết định MĐ-262…284 nằm ở `Cozy Wash - Build\Docs\MVP-v0.7\Chi-dao-09-12-2026.md`.

Đã vào `oink-v0.3` trong ngày 09/12 (mỗi phần mới được kiểm lấy mẫu trên nhánh riêng; **chưa có bản build Windows hay APK nào từ commit hiện tại**, bản Windows gần nhất là `Builds\Windows-v07f`, trước các mục có dấu *):
- Sáu điểm sau APK: vòi xoá sạch bùn/bọt (MĐ-262), camera farm vùng chữ nhật + zoom hai ngón + zoom khi mở thẻ thú (MĐ-263/264), màn nhận thú phòng iso và 15 chủ thú dựng lại (MĐ-265), app Fit Tool + `FitOverrides.json` (MĐ-266), đồ mua riêng từng thú, save schema 9 (MĐ-267).
- Diễn hoạt khói + búa ở farm (MĐ-268), pháo hoa và FX màn tắm (MĐ-269/270).
- * 32 món đồ trang trí dựng lại, shader `Salon/DiyToon`, tủ đồ cuộn ngang (MĐ-271…273); app Fit Tool mới ở `Builds\Fit-Tool-v2` (đã chép tệp vị trí chủ dự án chỉnh lúc 14:47, 18 bản ghi; **chưa nạp vào game**).
- * Hạng cỡ thú S/M/L/XL, camera trượt trên lừa và tê giác (MĐ-279).
- * Hạt nước bám trên thú bóng kiểu matcap, bớt đều (MĐ-281). * Lớp xà bông: gel và bọt bóng ướt hơn (MĐ-282).

Việc dở, mỗi việc một nhánh đã push, worktree còn nguyên trên máy:
- `hose-v06` (worktree `Cozy Wash - FX`, commit `cb9bb19`, hơn nhánh chính 7 commit, **chưa ghép**): đầu vòi kiểu súng tưới vườn 10 cấp tô style iso (có ba phương án màu chờ chủ dự án chọn), ống dây mềm chuỗi đốt, dòng nước là tia áp lực trắng xanh nhạt (chủ dự án đã nói "đường nước oke", đã bỏ hai tia phụ), gió máy sấy mạnh hơn, splash vỡ kiểu cũ đưa lại theo style mới (mốc 7). Còn lại: mốc 8 (water audit nhanh, switch audit, g6 level 1) đang chạy thì bị dừng; Utroll chưa xem `Builds\Hose5-v07\water-sheet.png`, `nozzle-levels.png`, `nozzle-color-options.png`; chưa gửi chủ dự án. Tiến độ: `Builds\Hose5-v07\TIEN-DO.txt`.
- `pets20-v07` (worktree `Cozy Wash - Popup`, commit `c8975cb`): 5 thú mới level 16–20 (mèo Anh lông ngắn Sesame, mèo Ba Tư Pumpkin, Labrador Butter, Golden Honey, Husky Pepper), theo skill `add-new-pet`. Xong tới nhập Unity, mặt nạ bẩn, bảng mã và ca; đang chạy g6 level 16–20 thì bị dừng (level 16 xong, 420 s, trả 500). Còn: kinh tế 20 thú, bảng khớp đồ, icon, người ở màn nhận thú, kiểm, tờ ảnh. Tiến độ: `Builds\Pets20-v07\TIEN-DO.txt`.
- `tweezers-v07` (worktree `Cozy Wash - Arrival`, commit WIP `8e4ee18`): kìm gắp là đồ nghề thứ 7, vòng đầy dần `HoldRing`, đồ dính ba cấp (MĐ-283). Model kìm 10 cấp, icon, 6 món đồ dính đã có; mã game làm dở (còn: lung lay món trong `UpdateDebrisPose`, các chỗ reset, audit, build, kiểm). Builder này từng ghi nhầm vào worktree Build rồi đã tự chuyển về; worktree Build hiện sạch.
- Chưa bắt đầu, chờ `hose-v06` ghép xong vì sửa cùng tệp: vòi nhỏ lại (MĐ-277: bán kính đĩa rửa cấp 1 khoảng 26 u, cấp 10 khoảng 36 u, lực 1,0→2,0), mảng bùn cứng từ level 4 có vòng đầy dần (MĐ-278, MĐ-284), rồi đo thời gian ca theo mục tiêu MĐ-280 (level 1: 2,5–3 phút; level 15: 4,5–5 phút; số đo sau hạng cỡ: mèo 161 s, lợn 291 s, tê giác 355 s).

Chờ chủ dự án quyết: phương án màu đầu vòi; bước lau mặt/chân bôi lại bùn sau khi vòi rửa sạch (anh chọn giữ nguyên các bước, việc bôi lại vẫn còn); giá đồ trang trí khi mua riêng từng thú (mua hết 38.415 xu, kinh tế lệch mạnh); 5 thú mới để ở level 16–20 hay đưa lên đầu; farm vượt trần tam giác; áo choàng và vài món cần chỉnh vị trí bằng Fit Tool; 5 FX màn tắm còn mờ; có dùng thẳng gói trong `D:\TrungNN\FX Library` không (Utroll không chép vì URP và chưa rõ giấy phép).

Gói đã giao: `Builds\Man-hinh-v07-2026-12-09.zip` (582 ảnh màn hình bản v07f cho artist; màn trang trí và vòi trong đó là bản cũ), `Builds\Codex-pet-icons-out-2026-12-08.zip`.

Tài khoản thứ hai: lệnh `claude2` (`C:\Users\TrungNN\.local\bin\claude2.cmd`, cấu hình ở `C:\Users\TrungNN\.claude-tk2`, chủ dự án đã đăng nhập). Chạy từ `D:\TrungNN\Cozy Wash`.

Bài học của buổi này:
- Sub-agent hay bị buộc trả báo cáo giữa chừng và hay ngồi chờ tác vụ nền: bắt commit từng mốc, ghi `TIEN-DO.txt`, và Quản lý tự chạy nốt các bước cơ học (gộp, nhập, build, chụp) bằng một script nền thay vì gọi lại agent đã dùng nhiều ngữ cảnh.
- Hai lần sub-agent ghi nhầm worktree: brief phải bắt dùng đường dẫn tuyệt đối và kiểm `git -C <worktree> status` trước mỗi lần build, commit; Quản lý kiểm `git status` của worktree chính trước khi ghép.
- Gợi ý hình cụ thể của Quản lý có thể sai hướng (vành nước "hình vương miện" thành bông tuyết): khi chủ dự án đã có bản cũ ưng ý thì lấy lại từ git thay vì mô tả lại.
- Tờ ảnh ghép của agent có thể nhạt màu hoặc ghép lỗi: kết luận về màu phải dựa trên ảnh chụp thẳng từ bản build.
- Trước khi sửa cân bằng (kích thước vòi, cỡ thú), chủ dự án muốn Designer đưa phương án có số rồi anh chọn; dùng câu hỏi nhiều lựa chọn để lấy quyết định nhanh.

### 09/12/2026 (tối, phiên `claude2`) · Làm tiếp các việc dở, chủ dự án trả lời sáu việc chờ quyết

- Chủ dự án trả lời lúc 18:45 (nguyên văn và MĐ-285…288 ở cuối `Docs/MVP-v0.7/Chi-dao-09-12-2026.md`): Utroll tự chốt màu vòi theo theme các đồ khác; **bỏ bước lau mặt và lau chân**; giá đồ trang trí giữ nguyên (người chơi chỉ mua 1–2 món mỗi thú; sắp tới thú ở farm phải tắm lại, chưa đặc tả); **thú mới luôn xuống cuối danh sách level**; trần tam giác farm nhắc lại ngày 10/12; FX Library "dùng được thì dùng".
- FX Library: các gói trong đó chưa rõ giấy phép (chi tiết trong tệp chỉ đạo của project). Utroll không chép tệp từ đó, đã báo chủ dự án lý do; FX vẫn dựng mới, lấy gói làm tham chiếu hình. Chờ chủ dự án báo nếu công ty có giấy phép.
- Đã ghép vào `oink-v0.3` (chưa push), FlowChecks trên bản ghép PASS (15 level, **83 bước**):
  - `nowipe-v07` (`4683159`): rút `wipe_face`/`clean_paws` khỏi 15 ca, sửa lời khách VI/EN, catalog có hai việc này bị từ chối, save cũ đứng ở bước cuối cũ không còn bị coi là hỏng (`SalonFlowSave.FitSteps`). Ca trung bình theo mô phỏng 333 → 301 s.
  - `tweezers-v07` (`e5a7f3b`): kìm gắp là đồ thứ 7, `HoldRing` dùng chung (`Docs/MVP-v0.7/HoldRing.md`), đồ dính ba cấp 0,4/0,9/1,6 s; giá nâng cấp kìm tổng 2.325 xu.
  - `hose-v06` (`3ce838d`): vòi súng tưới vườn tô theo bậc màu đồ nghề (MĐ-285), ống dây mềm, tia áp lực, splash, vòi nhỏ lại (MĐ-277: đĩa rửa 26 u → 36 u), `SalonFlow.HoseForce` 1,0→2,0. Thu nhỏ áp dụng cả bước xả bọt (21 → 32 s ở level 1); chờ chủ dự án nói nếu chỉ muốn thu nhỏ ở bước rửa bùn.
- Bản Windows `Builds\Windows-v07g` build từ `3ce838d`. Utroll chạy `--oink-tweezers-audit --level 4` trên bản này: PASS, ảnh cho thấy ca chinchilla còn 4 bước, kìm và icon vòi mới trên thanh đồ. Chưa chơi tay, chưa build APK.
- Bài học: (1) gộp nhánh bị xung đột cả tệp do CRLF/LF: gộp lại với `-Xignore-cr-at-eol`, giải tay phần còn lại và giữ kiểu xuống dòng của HEAD; (2) Builder hay kết thúc lượt khi còn tác vụ nền: báo cáo vẫn tới qua hand-back, Quản lý cứ ghép các nhánh đã xong trước, không chờ cả đợt.
- Cuối buổi (21:30): ghép thêm `pets20-v07` (`7a6bcf6`: 5 thú level 16–20, Sesame, Pumpkin, Butter, Honey, Pepper; FlowChecks 20 level, 117 bước) và `hardmud-v07` (`6de1b02`: mảng bùn cứng từ level 4 vẽ trong shader `MudWet`, luật ở `HardMudRules.cs`, vòng `HoldRing` riêng, audit `--oink-hardmud-audit`). **`oink-v0.3` ở `6de1b02`, chưa push.** Bản Windows `Builds\Windows-v07g` build lại từ commit này; Utroll chỉ xem ảnh tổng quan mảng cứng level 4–16 từ bản này (bài audit đủ 17 level dài hơn 400 s, đã ngắt), bài đủ PASS là trên bản của Builder trước khi ghép. Chưa chơi tay, chưa build APK.
- Đợt kiểm bùn 12 level của `nowipe-v07`: PASS cả 12. Ở level 11 (gà) bước dầu gội của bot dừng 80,6%, chưa rõ lỗi thật hay do bot.
- Thời gian ca đo bằng bot g6, đồ cấp 1, sau mọi thay đổi: L1 253 s · L4 159 s · L8 234 s · L12 382 s · L15 320 s · L16 411 s · L20 395 s. Mục tiêu MĐ-280 là L1 150–180 s, L15 270–300 s: **đang vượt và không tăng đều**. Chỗ chậm là chà bọt (77–101 s) và chải (90–121 s), không phải mảng cứng (thêm 10–30 s). Chưa chỉnh; chờ chủ dự án chọn hướng (tăng tốc chà bọt/chải, hay đo lại bằng người chơi thật).
- Kinh tế 20 thú lệch biên sớm (Tiệm cấp 4 ngày 4, đủ đồ nghề ngày 11; 14 ngày thu 54.948 xu). Chưa đổi giá.
- Nhắc chủ dự án ngày 10/12: trần tam giác ở farm (anh chưa hiểu khái niệm, cần giải thích bằng lời thường).
- Worktree sau buổi này: `Build` (oink-v0.3), `FX` (hardmud-v07), `Popup` (pets20-v07), `Arrival` (tweezers-v07), `Shader` (nowipe-v07); bốn nhánh sau đã ghép, dùng lại được.

### 09/12/2026 (đêm, phiên `claude2`) · Chủ dự án xem v07g, năm điểm mới (MĐ-289…300)

- Lời chủ dự án lúc 21:40 (nguyên văn ở cuối `Docs/MVP-v0.7/Chi-dao-09-12-2026.md`): vòi xấu và không thẳng hàng với tia; làm lại toàn bộ đồ nghề và các cấp theo style 3D iso, shader chất liệu, mỗi đồ màu riêng, nâng cấp phải thấy rõ, viền trắng khi cầm; kìm kẹp và rung; dầu gội nắp bật, lắc, chảy gel; bọt biển đổi thành bông tắm; khăn mềm ba dáng; thú ở farm đeo đồ; màn nhận thú góc chính diện; màn hoá đơn kết ca có dấu đỏ, nút nhận tiền và ads ×2.
- Năm Builder song song, cả năm đã ghép vào `oink-v0.3` (**`f08cc11`, chưa push**), FlowChecks PASS (20 level, 117 bước):
  - `tools2-hose`: shader `Salon/ToolMaterial` (slot `mat_*`, ghi chú `Docs/MVP-v0.7/ToolMaterials.md`), viền `SalonHeldOutline`, vòi v2 đầu sen tròn, tia thẳng, vòi nghỉ giữa vòng nét đứt, splash cùng màu dòng nước. Vòi 5,5–10 nghìn tam giác (chưa đo máy yếu).
  - `tools2-a`: kìm v2 (kẹp, rung, giật), dầu gội nắp bật có gel chảy, bông tắm "Bath Pouf" (mã `sponge` giữ). Sửa lỗi cũ `GroomingDebris.cs` (tạo `MaterialPropertyBlock` lúc khai báo làm `SalonBuild` ném lỗi, có thể lưu `toolProfiles` rỗng).
  - `tools2-b`: khăn ba dáng (`SalonTowelShapes.cs`: gấp, rũ, lau), máy sấy rung + gió trắng xanh, lược nghiêng + lấp lánh.
  - `arrival-front-v07`: camera phối cảnh ngang tầm mắt (cao 1,0 m, FOV 42°), phòng dựng lại; cờ `--arrival-iso` trả góc cũ. Thú ở farm đeo đồ riêng (một mesh, +1 draw call, 242k → 253k tam giác).
  - `bill-v07`: hoá đơn thay thẻ Result (mã màn vẫn `"Result"`), sprite tạm ở `Resources/SalonUI/Bill/`, danh sách cho artist `Docs/MVP-v0.7/Bill-art-list.md`. **Nút ×2 giờ nhân đôi tổng hoá đơn** (trước +50 xu cố định; `video.resultMultiplier` trong `Economy.json`): chờ chủ dự án xác nhận.
- Mỗi đồ 10 cấp chia 4 đời (1–3, 4–6, 7–9, 10) theo chất liệu; mỗi cấp thêm một bộ phận. Ảnh từng đồ: `Builds\Tools2-v07\{hose,a,b}\`; hoá đơn `Builds\Bill-v07\bill-sheet.png`; nhận thú và farm `Builds\ArrivalFront-v07\sheet.png`.
- Bản Windows: `Builds\Windows-v07i` (đủ năm việc). Utroll đã xem tờ ảnh của từng Builder (chụp từ bản build của nhánh). Chưa chơi tay, chưa build APK.
- Điểm yếu đã thấy: khăn rũ còn hơi góc cạnh và khi lau thì trong mờ; bông lưới hơi phẳng; kìm nhỏ trong icon; giọt gel nhỏ; thú cỡ S lẫn vào nền ở màn nhận thú; lời chào dài bị cắt dòng (lỗi có từ v07g); đồ ở farm rất nhỏ (5–15 px).
- Worktree thêm: `Cozy Wash - Bill` (bill-v07).
- Bài học: (1) chia việc đồ nghề cho ba Builder được nhờ "hợp đồng" nêu trước trong brief (ai giữ shader, tên slot vật liệu, mỗi người thư mục script riêng) và ghép nhánh hạ tầng trước rồi nhắn hai nhánh kia gộp lại; (2) dòng attribution: Builder chạy model opus ghi tên model của nó, không ép theo dòng của phiên chính.

### 10/12/2026 (sáng, phiên `claude2`) · MĐ-301…307, bản v07j

- Lời chủ dự án và quyết định: `Docs/MVP-v0.7/Chi-dao-10-12-2026.md` trong project. Anh duyệt màn hoá đơn, xác nhận ×2 là nhân đôi tiền ca; đặt hạn 11:00 cho năm việc; sau đó hai bên sẽ cập nhật nhanh UI (đổi sprite, vị trí UX).
- Năm Builder song song từ 09:50, cả năm trả bài trước 10:10, đã ghép vào `oink-v0.3` (**`7ba6899`, chưa push**), FlowChecks trên bản ghép PASS:
  - `layout-v07` (MĐ-303): banner ở Play và Decorate; thú nằm giữa vùng trống thật (sửa trong `ZoomSolve.Solve` và `KeepPetInBand`).
  - `navlayer-v07` (MĐ-304): `ModalLayer` trong `BeginPopup`; popup lobby phủ kín cả thanh điều hướng (trừ banner), chạm nền = đóng; ba tab nằm dưới thanh. Thẻ thú giữ không nền mờ, chỉ khoá thanh (chờ chủ dự án).
  - `feel-v07` (MĐ-302, 305): bỏ gel nhỏ giọt ở chai; `HoldRing` có sự kiện `Appeared/Ticked/Completed`, nảy, đập, rung máy 280 → 90 ms; vòng nghỉ nảy khi đặt đồ.
  - `audio-v07` (MĐ-306): 31 âm tổng hợp bằng `Tools/Audio/make_audio.py` (26 SFX, 4 tiếng thú, `music-lobby` 80 s), `SalonSfx`, hai công tắc Music/Sound (`ledger.music`, schema vẫn 9), danh sách `Docs/MVP-v0.7/Audio-list.md`. Chưa ai nghe bằng tai. Tiếng thú nghe giả, cần âm thật.
  - `daynight-v07` (MĐ-307): ngày ảo 720 s (ngày 7 phút, hoàng hôn 1, đêm 3, bình minh 1), `_FarmNight`, 10 đèn lồng, zzZ; cờ `--farm-clock`, `--farm-clock-speed`, `--farm-daynight-shots <dir>`. Đêm sáng 71% so với trưa, +3 draw call.
- Bản Windows `Builds\Windows-v07j` từ `7ba6899`. Utroll chạy trên bản này: `--farm-daynight-shots` (fails=0) và `--oink-tweezers-audit --level 4` (PASS); xem ảnh màn Upgrade và vòng giữ. Chưa chơi tay, chưa build APK.
- Còn mở: thú ban đêm ngủ dồn đống ở cổng chuồng 1, zzZ chồng nhau; đồ trang trí thú đeo không bị tô đêm; ảnh lobby của `--ui-pack` có farm bị nhoè chồng hình (nghi do chụp lúc camera chạy, chưa xác nhận); banner lobby vẫn ẩn lúc hướng dẫn; chưa có nhạc riêng cho gameplay, chưa có thanh trượt âm lượng; các mục mở từ tối 09/12 (thời gian ca, kinh tế 20 thú, trần tam giác farm chưa giải thích cho chủ dự án, giấy phép FX Library).
- Âm thanh: phiên này không có model sinh âm; connector ElevenLabs có nhưng chưa đăng nhập. Chủ dự án đăng nhập thì thay âm tổng hợp bằng âm thật.
- Bài học: với hạn sát giờ, ghi hạn cứng và giờ dừng mở rộng ngay đầu brief, bắt commit phần cốt lõi trước; năm việc nhỏ chia năm Builder xong trong 20 phút.
- 10/12 trưa: chủ dự án bảo push cả hai repo. Đã push `oink-v0.3` lên git công ty và bộ não lên GitHub. Quyết thêm: thẻ thú giữ như v07j (MĐ-308); farm giữ khoảng 253 nghìn tam giác, anh tự thử máy yếu rồi tối ưu sau (MĐ-309). ElevenLabs: anh đã có gói Starter; connector trong Claude Code cần anh tự chạy `/mcp` rồi chọn "claude.ai ElevenLabs" để cấp quyền, phiên này chưa nối được.
- 10/12 trưa (tiếp): ElevenLabs đã nối. Cài bằng `claude plugin marketplace add elevenlabs/plugin` + `claude plugin install elevenlabs@elevenlabs` (tài khoản `claude2`); đăng nhập MCP phải do chủ dự án làm ở terminal tương tác hoặc `/mcp` (lệnh `claude mcp login` chạy từ phiên không nhận được callback). Gói Starter 40.000 credit/tháng; một SFX 4 bản khoảng 67 credit. Đã sinh bốn tiếng thú (model `eleven_text_to_sound_v3`, node `sfx` qua `creative_generate_in_flow`), lấy bản đầu của mỗi con, thay `animal-*.wav` bằng `animal-*.mp3`; commit `oink-v0.3` chưa push; bản Windows `Builds\Windows-v07k`. Các bản khác để chủ dự án nghe chọn nằm trên flow "Cozy farm animal voices" trong tài khoản ElevenLabs của anh; bản đã tải ở `Builds\Audio-v07\elevenlabs\`. Utroll không nghe được âm: chọn bản là chọn mù, chờ chủ dự án nghe.
- 10/12 trưa (tiếp): chủ dự án bảo thay luôn âm tổng hợp bằng ElevenLabs. Nhánh `audio2-v07` đã ghép vào `oink-v0.3` (`e331694`, chưa push): `music-lobby` (73,5 s) và `music-care` (66,5 s, màn tắm/trang trí/hoá đơn) crossfade 0,8 s trong `SalonSound`; cả 26 SFX thay bằng âm sinh, mỗi âm sinh một bản; xử lý bằng `Tools/Audio/import_generated.py` (cắt lặng đầu, cắt đuôi theo bảng, chuẩn hoá; cần ffmpeg qua `$FFMPEG` hoặc gói `imageio_ffmpeg` trong venv tạm, vì Python trên máy do uv quản lý nên `pip --user` không cài được). Dùng 2.403 credit (nhạc 2.325; SFX khoảng 78); tài khoản còn khoảng 37.300/40.000. Flow "Cozy Pet Wash audio" trong tài khoản ElevenLabs của chủ dự án. FlowChecks PASS, bản Windows `Builds\Windows-v07k` build lại. **Chưa ai nghe âm nào**; nghe thử ở `Builds\Audio-v07\elevenlabs\nghe-thu\`. Cần nghe: build, bill-stamp, bill-total, mud-break, pluck nhỏ hơn bản cũ 4–8 dB dù đã đẩy tối đa; `build` có quãng lặng 0,5 s giữa hai tiếng; mối nối lặp của hai bản nhạc.
- Bài học: việc sinh qua MCP có kết quả poll rất dài, nên giao cho Builder chạy nền, đặt trần credit và cấm sinh lại trong brief.
- 10/12 chiều: chủ dự án chê một số thú quá chói. Nguyên nhân: ở look v0.5, ánh nền + đèn chính + đèn phụ cộng tới khoảng 2,2 lần albedo, lông sáng màu cháy trắng. Sửa trong `MudWet.shader` (MĐ-310): nén mềm vùng trên .78 của kênh sáng nhất, giữ sắc. Utroll tự sửa, build `Builds\Windows-v07l`, chụp so cừu và corgi trước/sau (`Builds\Glare-v07\`): cừu hiện lại khối lông, ngả kem hơn trước. Commit `oink-v0.3` chưa push. Farm và màn nhận thú dùng shader khác, chưa đổi.
- 10/12 chiều: chủ dự án giao bốn việc (MĐ-311…315 trong `Chi-dao-10-12-2026.md`): bỏ lừa và tê giác (còn 18 thú), nạp `Builds\Fit-Tool-v2\FitOverrides.json` anh chỉnh tay, Fit Tool có 5 thú mới, và dựng lại UI theo bộ ảnh của artist (62 sprite + 8 ảnh demo, bản sao ở `Builds\UIArt-artist\`). Ba Builder đang chạy: `pets18-v07`, `uiart-a` (nền dùng chung, Lobby, popup), `uiart-b` (Ingame, quà 7/30 ngày). Lúc ghi dòng này chưa có kết quả.
- Sinh ảnh minh hoạ cùng style: ElevenLabs 500–1.000 credit mỗi ảnh (quá đắt cho cả bộ); gọi Codex CLI bị chặn quyền vì gửi ảnh artist ra ngoài, và Codex của anh hết token. Chủ dự án dùng Antigravity ở máy khác: gói gửi đi ở `Builds\Goi-Antigravity-UI-2026-12-10` (+ .zip), đề bài `PROMPT.md`, 110 ảnh chia năm nhóm (nút, 28 icon đồ nghề, 18 chân dung thú, 32 đồ đeo, 19 icon lobby/shop); kết quả trả về trong thư mục `Out\`.
- Bài học: không tải ảnh của artist/chủ dự án lên dịch vụ ngoài khi chưa hỏi (Utroll đã lỡ tải 3 icon lên ElevenLabs của anh để ước giá, đã báo lại).
- 10/12 tối: đã ghép vào `oink-v0.3` (`202c125`, chưa push): `uiart-a` (bộ sprite artist `SalonUI/Artist/`, `SalonArt.cs`, font Fredoka + Lilita One, Lobby và popup lobby theo demo), `uiart-b` (HUD màn chăm sóc, Welcome Week, Daily Gift 30 ngày theo demo; nền phòng tắm bị chủ dự án bỏ, MĐ-316; lời nhắc dạng hình với icon đồ thay tên, MĐ-318, hàm `RichLine` với mã `{tool:...}`), `pets18-v07` (bỏ lừa và tê giác: 18 thú, 18 level, 105 bước, save schema 10 chuyển theo mã thú; nạp 347 vị trí đồ của chủ dự án; Fit Tool mới ở `Builds\Fit-Tool-v3`, 5 thú mới chưa có vị trí chỉnh tay). Bản Windows `Builds\Windows-v07n`; FlowChecks PASS, TutorialAudit full PASS 70/0 trên bản này. Chưa chơi tay.
- Antigravity trả về 110 ảnh đúng style (bản sao `Builds\UIArt-antigravity\Out`); Builder `uiart-c` đang đưa vào game (MĐ-319). FX ăn mừng (`celebrate-v07`, MĐ-317) vòng một quá nhạt, đang làm vòng hai; chưa ghép.
- Chờ chủ dự án: dấu tích xanh trong khay đặt ở món đang chọn hay món đúng bước; font thật của artist; công bằng AI farm (bài NF10: với 18 thú, 6/12 seed có một thú không tới món trang trí nào trong 10 phút); khung Gold cần 9 thú đã chăm nên vài save cũ thấy khoá lại.
- Bài học: gói đề bài cho công cụ sinh ảnh ngoài (Antigravity) gồm ảnh style của artist + ảnh chủ thể từ game + bảng tên tệp/kích thước/thứ tự ưu tiên + yêu cầu tờ so sánh cạnh sprite artist: kết quả dùng được ngay.
- 10/12 khuya: ghép thêm `celebrate-v07` (MĐ-317: FX ăn mừng mới, đợt lớn bay trước hoá đơn lúc dấu PAID đóng, đỉnh 230 hạt, +1 lần vẽ; màu vòng một bị bạc do không gian màu linear không chuyển màu đỉnh mesh) và `uiart-c` (MĐ-319: 110 ảnh Antigravity vào `SalonUI/Art2/`, ánh xạ khoá cũ → ảnh mới ở `SalonHudArt2.cs`; icon đồ nghề 4 đời, chân dung 18 thú, 32 đồ đeo, icon shop/lobby; gỡ 283 tệp cũ). `oink-v0.3` ở `41be07f`, **chưa push**. Bản Windows `Builds\Windows-v07o`: FlowChecks PASS (18 level, 105 bước), TutorialAudit full PASS 70/0. Chưa chơi tay, chưa build APK.
- Còn style cũ (liệt kê ở `Docs/MVP-v0.7/UI-art-missing.md`): hình tutorial (bàn tay, bong bóng, Skip), các nhãn nổi trên farm 3D, toast, huy hiệu MAX/BEST VALUE/DEMO, 10 món decor và 2 khu, ba khung avatar, vài hình phụ trong lời nhắc. `decor_bench`, `decor_lamp`, `label_level`, `icon_plus` chưa dùng.
- Việc tồn: ảnh lobby của `--ui-pack` có nền farm chồng mờ (hai Builder cùng thấy, chưa rõ nguyên nhân); game đôi khi thoát mã 0xC0000005 sau khi bài QA đã xong; màu confetti hơi gắt so với bảng màu pastel.

### 11/12/2026 · Bản Windows v0.8

- Chủ dự án bảo build bản v0.8, chỉ Windows. Nâng số phiên bản lên 0.8.0, mã Android 16 (`SalonBuild.cs` và `ProjectSettings.asset`), commit `33e0c14` trên `oink-v0.3`, **chưa push** (hơn remote 36 commit). Nội dung game giống v07o (`41be07f`).
- Bản build: `Cozy Wash - Build\Builds\Windows-v08` (mở bằng `Choi-MVP.cmd`). Đã kiểm trên bản này: build log Success, FlowChecks PASS (18 level, 105 bước), `--oink-quit-test lobby` thoát mã 0. Chưa chơi tay, chưa build APK 0.8.0.

### 11/12/2026 · Hoàn tất 8 điểm sửa gấp UI (MĐ-320…328), bản Windows-v08b

- Tiếp quản ba nhánh Builder bị ngắt do hết giới hạn 5 giờ ở phiên `claude-tk3` (đặc tả: `Docs/MVP-v0.8/Chi-dao-11-12-2026.md`, commit `7a3235f`):
  - `ui8-fx` (commit `72a10b4`, worktree `Cozy Wash - FX`): FX ăn mừng 2D phẳng kiểu hình dán ở màn hoá đơn (MĐ-328). Đã xem `Builds\Ui8-fx\sheet.png` và `celebrate-shots.txt`: đỉnh 173/260 hạt (Reduced Motion 19), phẳng 2D màu pastel, không còn xoay lật 3D hay phát sáng cộng màu.
  - `ui8-care` (commit `f6a7417`, worktree `Cozy Wash - Shader`): nút ×2 hoá đơn dùng bộ nút video của game (MĐ-320), popup nhận ca nằm gọn trong lòng khung kể cả lời dài và `1.2M` xu (MĐ-324), icon gợi ý + thanh nhắc bước vừa khung có lề (MĐ-325), hàng tab màn trang trí gọn trong khung + khôi phục icon tab Back (MĐ-326), bỏ vạch trắng ngưỡng trên thanh bước (MĐ-327). Đã xem ảnh trước/sau ở `Builds\Ui8-care\shots\after\`, chạy FlowChecks PASS (`306.804` tổ hợp, 18 level, 105 bước) và commit.
  - `ui8-lists` (commit `cca1fb5`, worktree `Cozy Wash - Bill`): icon bánh răng Setting căn giữa, chữ "On" trắng có viền, nút Off xám cùng sprite (MĐ-321); cắt mọi danh sách cuộn (Shop, Upgrade, My Farm, Pet Book) theo lòng khung nền (MĐ-322); cuộn đàn hồi kiểu ScrollRect có lực cản kéo quá mép, bật về mềm và quán tính vuốt (MĐ-323). Đã xem ảnh ở `Builds\Ui8-lists\shots\` và `ui8-lists.txt` (`done fails=0`, PASS MĐ-323 cả 3 danh sách), chạy FlowChecks PASS và commit.
- Đã ghép sạch không xung đột cả ba nhánh vào `oink-v0.3` (`46c1511`, `5633ba8`, `8fac1c7`, chưa push, hơn remote 43 commit). Worktree `Build`, `FX`, `Shader`, `Bill` đều sạch.
- Bản chơi mới: `Cozy Wash - Build\Builds\Windows-v08b\Choi-MVP.cmd`. Đã kiểm trên bản ghép: FlowChecks PASS (`306.804` tổ hợp, 18 level, 105 bước), `--oink-quit-test lobby` thoát mã 0, `--celebrate-shots` (`Builds\QA-v08b`) thoát mã 0 và đã xem ảnh xác nhận nút ×2 mới + FX 2D mới chạy chung sạch đẹp.
- Chưa kiểm: chơi tay bằng chuột toàn bộ 8 điểm trên `Windows-v08b` (đặc biệt cảm giác kéo cuộn đàn hồi thực tế), chưa build APK 0.8.0.

### 11/12/2026 · Tinh chỉnh 6 điểm UI sau v0.8b và đổi tên khách tiếng Anh (MĐ-329…334), bản Windows-v08c

- Chủ dự án chơi thử `Windows-v08b`, gửi 5 ảnh chụp góp ý và yêu cầu đổi tên khách hàng sang tên tiếng Anh tự nhiên. Đã ghi bổ sung vào `Docs/MVP-v0.8/Chi-dao-11-12-2026.md` (MĐ-329…334) trước khi sửa mã.
- Đã làm và commit vào `oink-v0.3` (`4aec291`, chưa push, hơn remote 44 commit):
  - **MĐ-329 (siết mask scroll view):** tăng `FrameLipPx` của `frame_pop_up_info` (`54, 62, 54, 92`) và `frame_pop_up_item` (`52, 210, 52, 78`) qua hết phần vát cong của viền; cắt dải thẻ ngang màn trang trí (`SalonHudDecoration.cs`) theo `FrameInner` hai bên trái/phải.
  - **MĐ-330 (căn icon tool & icon xu):** đẩy ô icon đồ nghề ở thẻ Upgrade từ `+6 u` sang `+14 u`; nâng icon xu lên ngang tâm chữ ở nút Upgrade, thẻ giá trang trí (`CardPrice`), `Btn` và `UButton`.
  - **MĐ-331 (nút Back/Setting màn nhận ca):** đổi cả hai nút góc trên ở `SalonHudArrival.cs` sang nền vuông kem artist `frame_btn_setting` đúng tỉ lệ, tâm `SquareFaceCentre`, dùng `GearButton` và `BackButton` (tạo mới `Artist/Derived/btn_back_icon.png`).
  - **MĐ-332 (nút đang chọn ở màn trang trí):** tạo `Artist/Derived/frame_farm_pet_selected.png` dẫn xuất nguyên dáng/viền/bóng/9-slice từ `frame_farm_pet.png` sang màu xanh dịu; áp cho tab đang chọn và thẻ món đang chọn (`decor-selected`).
  - **MĐ-333 (bỏ đổ bóng text, làm lại nút x2 hoá đơn):** đặt `shadowK = 0` cho toàn bộ style chữ trong `SalonArt.cs` (chỉ giữ outline). Tạo `Bill/bill-btn-ad.png` & `-pressed.png` dẫn xuất từ `btn-primary-pink*.png` (cùng dáng nút `Collect`) màu xanh lá nổi bật, kèm icon ads 4:3 `Bill/bill-icon-ads.png` (không méo); bỏ icon xu và số `+tiền`, đổi chữ thành `x2 Reward`; sửa tỉ lệ `CareVideoTag` ở popup quà (`34×23`).
  - **MĐ-334 (tên khách hàng tiếng Anh):** đổi cả 18 khách trong `CustomersEN.json`, `SalonFlowLobbyEnglish.cs`, `FlowChecks` và `LevelOrderShots.cs` sang tên tiếng Anh (`Mr. Oliver`, `Mr. Henry`, `Mr. Lucas`, `Ms. Grace`, `Mr. Owen`, `Ms. Clara`...), giữ nguyên `ProfileId` để không hỏng save cũ.
- Bản chơi mới: `Cozy Wash - Build\Builds\Windows-v08c\Choi-MVP.cmd`.
- Đã kiểm trên `Windows-v08c`: `FlowChecks` PASS (`306.804` tổ hợp, 18 level, 105 bước); `--ui8-lists` (`Builds\QA-v08c\lists`, `done fails=0`, PASS MĐ-323 cả 3 danh sách); `--arrival-shots`, `--dressup-audit` (mọi nhãn text PASS khoảng lề `>= 6 u`; thẻ thứ 5 ở mép phải bị cắt một phần nên có bề rộng hiển thị `46.8 u`), `--celebrate-shots`. Đã xem trực tiếp 8 ảnh chụp (Shop, Upgrade, Arrival, Deco, Bill, Settings) xác nhận đạt cả 6 điểm.
- Chưa kiểm: chơi tay bằng chuột toàn bộ màn trên `Windows-v08c`, chưa build APK `0.8.0`.

### 10/12/2026 (18:30, phiên `claude2` sau khi hết giới hạn) · Demo Shop/Upgrade và tiếp quản 10 thú mới

- Phiên này bị giới hạn 5 giờ từ khoảng 15:40 tới 18:10; trong lúc đó phiên khác và Antigravity đã làm v0.8, MĐ-320…334 (hai mục phía trên). Khi quay lại, worktree Build có 136 tệp chưa commit: phần thêm 10 thú mới Antigravity làm dở (hết token).
- Chủ dự án nhắn qua phiên Builder: sửa tab Shop và Upgrade theo demo mới (`Downloads\Shop-…`, `Downloads\Tool_Upgrade-…`, bản sao ở `Builds\UIArt-artist\Export2\`); Antigravity dở việc ghép pet mới. Ghi thành MĐ-335, MĐ-336 trong `Docs/MVP-v0.8/Chi-dao-11-12-2026.md` (commit `8943c4f`; ban đầu Utroll ghi nhầm số MĐ-320 vào tệp 10/12, đã chuyển).
- Phần dở của Antigravity cất nguyên trạng thành commit WIP `9f32c33` trên nhánh mới `pets28-v08`; worktree Build về sạch ở `oink-v0.3` `8943c4f`.
- Đang chạy (chưa có kết quả): Builder `uiart-d` (worktree Bill, MĐ-335) và Builder `pets28-v08` (worktree Popup, MĐ-336: cavy, boston, dachshund, hollandlop, pug, ragdoll, samoyed, blacksheep, shiba, siamese ở level 19–28; Fit Tool mới sẽ ra `Builds\Fit-Tool-v4`).
- Bài học: vào lại sau một quãng nghỉ phải đọc lại `git log`, `git status` của worktree chính và cuối nhật ký trước khi ghi tài liệu hay ghép nhánh: phiên khác có thể đã đi tiếp (số MĐ, phiên bản, tệp dở).
- 10/12 19:30: `uiart-d` (MĐ-335: tab Shop và Upgrade theo demo mới, mã ở `SalonHudLobbyPages.cs`, sprite `Artist/Shop`, `Artist/Tool_Upgrade`, cờ chụp `--uiart-d <dir>`) đã ghép vào `oink-v0.3` (`2a079ef`, chưa push). FlowChecks PASS trên bản ghép; bản Windows `Builds\Windows-v08d` build không lỗi (chưa chạy bài nào trên bản này, bài tutorial/cuộn PASS là trên bản của Builder). Hai tab không còn khung trang: danh sách cắt ở mái hiên/dòng phụ và mép thanh điều hướng (thay luật cắt theo lòng khung MĐ-322/329 ở hai tab này). Chờ chủ dự án: "Width" hay "Reach", có hiện "→ cấp sau" không; icon Upgrade mới ở thanh điều hướng chưa có ảnh. `pets28-v08` còn đang chạy.
- 10/12 tối: `pets28-v08` (MĐ-336, Builder tiếp quản phần dở của Antigravity) đã ghép vào `oink-v0.3` (`eea88fd`, chưa push, hơn remote 55 commit). 10 thú mới ở level 19–28: cavy, boston, dachshund, hollandlop, pug, ragdoll, samoyed, blacksheep, shiba, siamese; tiền công 560…650 (sàn +10 theo MĐ-245, WIP để sai +20). FlowChecks trên bản ghép: PASS `levels=28 tasks=170`. Bản Windows `Builds\Windows-v08e` build không lỗi; chưa chạy bài nào trên bản này, chưa chơi tay (g6 10/10 level, tutorial 70/0 là trên bản của Builder, trước khi ghép với `uiart-d`). Save 18 thú đã chăm hết mở ra ở level 19.
  - Builder tìm thấy WIP sai/thiếu: lời khách chưa có, tiền công sai, `diylib.py` mất bộ lọc thú đã gỡ, chân dung chủ chép sai giới, mốc đỉnh đầu samoyed sai. Đã sửa hết.
  - Builder đã sửa bộ công cụ ngoài repo `D:\TrungNN\Blender\cozy-diy` (`landmarks.py`, `fit_diy.py`, `check_diy.py`, `diylib.py`): ngoài phạm vi ghi đã giao, cần biết khi chạy lại.
  - Fit Tool v4 ở `Builds\Fit-Tool-v4` (28 thú, 347 vị trí của chủ dự án giữ nguyên). Kính lệch ra trước mặt ở cả 10 thú mới, chờ chủ dự án chỉnh tay.
  - Còn thiếu: tranh artist cho chân dung 10 thú (hiện 256 px, nửa thân nghiêng, lệch style) và 10 chủ `customer-20..29` (ảnh lật tạm). Chưa kiểm: vị trí đồ đeo trong game của 7/10 thú (3 thú đã đo: 13 FAIL/85, chủ yếu kẹp tai nhỏ ở shiba/siamese); reach, naive, Sway audit; hình 3D Ms. Violet và Ms. Iris trông giống nam; chữ "American Guinea Pig" chạm mép thẻ Pet Book.
  - Kinh tế với 28 level chưa cân lại: nhiều mốc ngoài biên MĐ-134 (người chơi C không mở khu 2 trong 30 ngày).
  - Tệp lạc `D:\pets28-sheet.png` do Builder ghi nhầm, lệnh xoá bị chặn: chờ chủ dự án xoá tay.

### 10/12/2026 (22:00, phiên `claude-tk3`) · Tiếp quản việc Antigravity làm dở: Dress up, Album Before/After, hoá đơn (MĐ-337…339)

- Lưu ý ngày: các mục ghi "11/12/2026" phía trên thực ra làm trong ngày 10/12 (phiên này ghi nhầm ngày); tệp `Docs/MVP-v0.8/Chi-dao-11-12-2026.md` giữ tên cũ.
- Chủ dự án bảo làm tiếp việc Antigravity đang dở (Antigravity hết hạn mức 21:31, mở lại khoảng 00:07). Việc đó là lời anh nhắn Antigravity kèm hai ảnh demo: màn Dress up mới, thêm bước Album Before/After giữa chụp ảnh và hoá đơn (nút X đổi thành mũi tên xanh), làm lại màn hoá đơn. Nguyên văn và quyết định: cuối tệp chỉ đạo trên, MĐ-337…339 (commit `ffc9445` trên `oink-v0.3`). Ảnh demo: `Builds\UIArt-artist\Demo3\`.
- Phần dở (12 tệp mã, 5 ảnh, chưa từng biên dịch) nằm chưa commit trong worktree Build: đã cất thành commit WIP `5442d54` trên nhánh `album-v08`; Build về sạch ở `oink-v0.3`. Builder đang làm tiếp ở worktree `Cozy Wash - Shader` (nhánh `album-v08`, bản build `Builds\Album-v08`). Lúc ghi dòng này chưa có kết quả.
- Cách tìm việc dở của Antigravity: hội thoại ở `C:\Users\TrungNN\.gemini\antigravity\conversations\<id>.db` (SQLite; bảng `steps`, `step_type` 14 là lời người dùng, đọc chuỗi UTF-8 trong `step_payload`), ảnh người dùng gửi ở `brain\<id>\.user_uploaded\`, script nháp ở `brain\<id>\scratch\`. Mở chỉ đọc.
- 10/12 22:40: Builder trả bài `album-v08` (`1820bf0`), đã ghép vào `oink-v0.3` (`113e682`, chưa push). Bản Windows `Builds\Windows-v08f`. Trên bản ghép: FlowChecks PASS (28 level, 170 bước, có `AlbumStepChecks`); `--album-shots` trên v08f `done fails=0` (ảnh ở `Builds\QA-v08f\album`). TutorialAudit full/reduced/resume 0 FAIL là trên bản của Builder. Utroll đã xem ba ảnh (Dress up, Album, hoá đơn) của Builder. Chưa chơi tay.
  - WIP của Antigravity có một lỗi biên dịch (`WardrobeH`), nút "Back to farm" ở pause Dress up không chạy, cờ nền phòng không tắt khi rời hoá đơn; Builder đã sửa. Cờ chụp mới: `--album-shots <dir>`, `--album-stop-at-album`.
  - Lệch demo, chờ chủ dự án (ghi ở `Docs/MVP-v0.8/Ghi-chu-MD-337-339.md`): giữ 4 tab Head/Face/Neck/Back; thẻ đang thử nền xanh; thẻ và tên món nhỏ hơn demo, thú to hơn, bục mỏng hơn; nền phòng `decor_room_bg.png` là ảnh AI của Antigravity; pause ở Dress up bỏ "Back to farm" và "Restart level" (ca đã trả xu).
  - Chưa kiểm: `--dressup-audit` chưa viết lại cho bố cục mới; khung khác 432×768; save trước v0.8 bằng hồ sơ thật.
  - Build bằng `powershell -File Build.ps1` từ Bash bị chặn bởi execution policy; gọi bằng công cụ PowerShell (`& "…\Build.ps1" …`) thì chạy.

### 11/12/2026 (00:30, phiên `claude-tk3`) · Tủ đồ có khung và tab icon, phòng tắm 3D, màn nhận thú không người (MĐ-340…345), bản v08g

- Lời chủ dự án lúc 23:00 ngày 10/12 và quyết định: cuối `Docs/MVP-v0.8/Chi-dao-11-12-2026.md` (MĐ-340…345). Anh xác nhận thêm: "bỏ icon tiền" là ô số dư xu dưới bục; giữ popup nhận ca; phòng đứng yên chỉ thú xoay; **anh đang tìm cách gen model người có anim đẹp, sẽ thêm người vào màn nhận thú sau**.
- Hai Builder song song, đã ghép vào `oink-v0.3` (**`738c556`, chưa push**):
  - `dressui-v08` (`e7ecefc`): bỏ ô xu ở Dress up; dải thẻ trong khung `frame_pop_up_item`, tiêu đề "<Pet>'s Wardrobe" trên dải cam; 4 tab icon nhô lên từ sau khung, tab chọn nở ra có tên (sprite `Artist/Derived/tab_*`, script `Tools/UiArt/derive_tabs.py`); mũi tên Album đứng yên.
  - `room3d-v08` (`bb3525a`): phòng tắm 3D dựng bằng Blender (`D:\TrungNN\Blender\cozy-room\`, xuất `Resources/SalonRoom/room_bath.bytes`), shader `Salon/RoomSoft` + `Salon/RoomBeam`, 39.428 tam giác, 3 renderer, không texture; dùng ở Dress up, ảnh After, hoá đơn, màn nhận thú. Màn nhận thú: thú lấm bùn nhảy lên bục, không còn người; neo cho người sau này `SalonRoom3D.GuestSpot`/`GuestYaw`, `AnimalWashGallery.ArrivalGuest`. Đã gỡ `SalonArrivalStage`, `Resources/ArrivalIso/`, shader `ArrivalPerson`/`ArrivalPetCoat`, `decor_room_bg.png`, `Tools/Arrival/`, các cờ `--arrival-iso/old/front`. Ghi chú: `Docs/MVP-v0.8/Ghi-chu-MD-344-345.md`.
- Ghép có xung đột ở `AlbumShots.cs` (cả tệp, do kiểu xuống dòng) và `SalonArt.cs`: chuẩn hoá LF cả ba bản rồi `git merge-file`, ghi lại CRLF.
- Bản Windows `Builds\Windows-v08g`. Trên bản này: FlowChecks PASS (28 level, 170 bước); `--album-shots` `done fails=0` (33 ảnh, `Builds\QA-v08g\album`); `--arrival-shots` level 1 `errors=0`. Utroll đã xem ảnh Dress up và màn nhận thú của v08g. TutorialAudit full 70/0 là trên bản của Builder `room3d-v08`, chưa chạy lại trên bản ghép. Chưa chơi tay.
- Điểm yếu đã thấy: phòng 3D phẳng và nhạt hơn ảnh AI (nắng ấm, quầng sáng chưa có); ở Dress up camera gần nên cửa sổ bị thanh tiêu đề che, bồn cắt mép trái; khi xoay phòng dịch ngang khoảng 15 px; hoạt cảnh đổi tab nhanh; icon kính tim chìm trên tab kem; chữ "Drag to rotate" đè mép bục; popup nhận ca không có chân dung 2D (vốn không có).
- Việc tồn: lỗi `IndexOutOfRange` ở `SalonFlow.LobbyGuest` (gọi từ `SalonHud.Album`) khi đóng Album của sổ thú trong album-shots, chưa xác định cũ hay mới; `--dressup-audit` chưa viết lại cho bố cục mới.

### 11/12/2026 (09:20, phiên tài khoản đầu) · Bốn sửa sau v08g, màn bill theo demo, APK v08h

- Lời chủ dự án và quyết định MĐ-346…349: cuối `Docs/MVP-v0.8/Chi-dao-11-12-2026.md`. Thú đứng đúng tâm bục ở màn nhận thú (bục lấy tâm vết chân, không lấy tâm hộp bao); bước kẹp thêm 1–2 lá và mọi món to gấp 1,3; popup Paused chỉ còn "Level N"; ảnh Before chụp trong phòng tắm 3D như ảnh After.
- Màn bill làm lại theo ảnh demo của chủ dự án (tấm giấy răng cưa `Bill/bill-paper.png`, polaroid nghiêng, bảng SERVICE/COINS, CLAIM và CLAIM x2). CLAIM x2 gọi `RewardedAds.Show` (stub, trả thưởng ngay), TOTAL đếm lên gấp đôi, xu bay, tự về lobby. Ảnh tham chiếu: `Builds\Bill-ref\`.
- Ghép `fix4-v08` vào `oink-v0.3` (`c1957b6`, **chưa push**). FlowChecks PASS (28 level, 170 bước) trên nhánh ghép.
- APK: `Builds\Android\CozyPetWash-v08h-2026-12-11.apk` (151 MB, 0.8.0, mã 16, khoá debug), build 09:19. Bản dự phòng trước các sửa này: `CozyPetWash-v08g-du-phong-2026-12-11.apk`. Chưa cài thử trên máy thật; chưa build Windows từ commit này.
- Còn mở: pháo hoa đè tiêu đề bill trong giây đầu; lỗi `IndexOutOfRange` ở `SalonFlow.LobbyGuest` vẫn có trong log album-shots; màn nhận thú chưa chụp thú hạng S và XL; tiền công ca level 12 chưa xác nhận qua g6.
- Cùng sáng 11/12, tiếp theo lời chủ dự án khi thử APK trên điện thoại (MĐ-350…356 ở cuối `Docs/MVP-v0.8/Chi-dao-11-12-2026.md`): camera màn nhận thú, Dress up và ảnh Before/After ngắm tâm bục (MĐ-350); zoom hai ngón/lăn chuột 1,0–2,0 ở màn chăm sóc, hạng S lên 0,95, chữ STEP trắng viền xám (MĐ-351/352); trạng thái đã nhận/đã mua chỉ còn chữ, thẻ Best Value và nút giá xu căn lại, kính lúp to hơn 18% (MĐ-353…356); tiếng `tool-pick` khi chạm icon đồ nghề hoặc cầm đồ lên (trước đây thanh đồ không gọi `SalonSfx`). Tất cả đã ghép vào `oink-v0.3`, **chưa push**. APK lần lượt: v08i, v08j, v08k, **v08l mới nhất** (`Builds\Android\CozyPetWash-v08l-2026-12-11.apk`). Chưa kiểm: cảm ứng thật cho zoom, âm thanh bằng tai; phép đo vùng rửa khi zoom trong `--oink-pinch-audit` còn yếu (FAIL giả ở level 6).
- 11/12 trưa: màn Loading chuyển cảnh (Corgi tắm bồn, bộ asset `D:\TrungNN\Cozy Wash\LoadingPack\`, đặc tả `Docs/MVP-v0.8/Loading-spec-11-12.md`, MĐ-357) gắn ở hai chỗ chủ dự án nêu: sau Play (cả Care again, mở ca từ sổ thú, ca VIP) và sau xu bay ở màn bill về farm. Mỗi lần khoảng 4,5 s vì năm nhịp diễn hoạt. Tệp `SalonHudLoading.cs`, cờ `--loading`, `--loading-shots`, `--loading-slow`. Đã ghép vào `oink-v0.3` (chưa push); APK `Builds\Android\CozyPetWash-v08m-2026-12-11.apk`. Chưa thử Android, máy yếu, Reduced Motion.
- 11/12 trưa (tiếp): theo lời chủ dự án khi thử APK, MĐ-358…370 ở cuối `Docs/MVP-v0.8/Chi-dao-11-12-2026.md`: camera màn nhận thú gần hơn 28%; phòng lỗi nút Play mất hình trên Android (vẽ lại ảnh nút vẽ sẵn; mới là giả thuyết, chưa xác nhận trên máy); loading ở Restart level/Back to farm; nút Caring ở My Farm, popup thú có "N coin/h", mũi tên đỏ, nút Feed; **xu idle chu kỳ 1 giờ, giữ nguyên con số** (thu nhập gấp ba, chủ dự án chốt; nhịp kinh tế lệch: shop 4 ngày 11→4, tiêu/kiếm ngày 14 còn 44%); ô giá Wardrobe không nền xanh; popup Profile; âm shampoo/pouf tổng hợp bằng `Tools/Audio/make_wash_loops.py` (pouf và shampoo bản 5 đã được duyệt bằng tai); popup Setting, Paused, More Finders, VIP Visit theo demo, tiêu đề popup viết hoa; nền sau popup trong ca là gradient xanh với icon bồn tắm trôi. Đã ghép hết vào `oink-v0.3`, **chưa push**. APK mới nhất `Builds\Android\CozyPetWash-v08q-2026-12-11.apk`. Còn mở: `--farm-audit` 18 FAIL và `--pet-audit` 46 FAIL chưa đối chiếu bản gốc; Designer chưa cân lại giá sau khi thu nhập idle gấp ba.
- 11/12 đầu giờ chiều: MĐ-371…375: nền sau **mọi** popup là gradient xanh sáng đứng yên cộng một tấm hoạ tiết trôi (sọc chéo, sao bốn cánh, bồn tắm có bong bóng; `Tools/UiArt/derive_bath_tile.py`), trừ popup thông tin thú ở farm (giữ để thấy thú 3D, chờ chủ dự án quyết); căn icon tab Tool Upgrade; vạch ngăn thanh điều hướng; con dấu đỏ Corgi trong bồn ở màn bill (`derive_bill_stamp.py`, vị trí do Builder chọn vì demo không có dấu). Đã ghép vào `oink-v0.3`, **chưa push**. APK mới nhất `Builds\Android\CozyPetWash-v08s-2026-12-11.apk`.
- 11/12 khoảng 12:30–13:00: checklist kiểm thử cho tester `Builds\QA\CozyPetWash-Checklist-Test-v08s.xlsx` (123 dòng, 22 khu vực; công thức tab Tổng hợp chưa được mở thử vì máy không có Excel/LibreOffice). MĐ-376: hai loop shampoo/pouf phát to hơn ~4 dB (volume 0,56 → 0,90 trong `SalonSound.cs`). MĐ-377: chữ nâu và viền của chữ trắng đậm hơn một tông (`SalonArt.Deeper`, độ sáng ×0,85; đổi một hệ số nếu chủ dự án muốn đậm nữa). Đã ghép vào `oink-v0.3`, **chưa push**. APK mới nhất `Builds\Android\CozyPetWash-v08t-2026-12-11.apk`.
