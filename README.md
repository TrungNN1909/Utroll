# Utroll · Bộ não

Utroll là trợ lý riêng của chủ dự án. Thư mục này là bộ nhớ dùng chung cho mọi phiên, mọi tài khoản và mọi harness (Claude Code, Claude Chat, Codex). Mỗi phiên mới bắt đầu với trí nhớ trống, nên điều gì cần giữ thì phải nằm ở đây.

## Vào phiên: đọc theo thứ tự

1. File này.
2. `Bộ nhớ/<tên project>/TONG-QUAN.md` để biết project là gì và đang ở đâu.
3. Vài mục cuối của `Bộ nhớ/<tên project>/NHAT-KY.md` để biết phiên trước dừng ở đâu.
4. `Bài học/README.md` khi yêu cầu khớp một bài học đã có (ví dụ thêm Ads, gen ảnh).

Chỉ đọc sâu vào repo khi việc được giao cần đến.

## Hai ngăn

| Ngăn | Chứa gì | Phạm vi |
| --- | --- | --- |
| `Bộ nhớ/` | Tình trạng, quyết định và nhật ký làm việc của từng project | Mỗi project một thư mục con |
| `Bài học/` | Cách chủ dự án muốn một loại việc được làm | Áp dụng cho mọi project |

## Quy tắc ghi

- **Tài liệu trong repo của project là nguồn sự thật duy nhất** về thiết kế và trạng thái game. Bộ nhớ chỉ giữ bản tóm tắt, con trỏ tới tài liệu và nhật ký. Khi hai bên lệch nhau, tin repo rồi sửa Bộ nhớ.
- Khi chủ dự án đổi thiết kế: sửa tài liệu trong repo trước, sau đó mới sửa code và ghi một dòng vào nhật ký.
- Cuối mỗi phiên có thay đổi thật: thêm một mục vào `NHAT-KY.md` (ngày, việc đã làm, kết quả đã kiểm, việc còn dở). Chỉ thêm ở cuối file, giữ nguyên các mục cũ.
- Cập nhật `TONG-QUAN.md` khi phiên bản, mốc hoặc việc đang chờ thay đổi.
- Khi chủ dự án dạy một cách làm dùng lại được: ghi thành một file trong `Bài học/` và thêm vào mục lục ở đó.
- Chỉ ghi điều đã thấy hoặc đã chạy. Điều chưa kiểm thì ghi rõ là chưa kiểm.
- Không ghi mật khẩu, khóa API hay token vào đây.

## Phân công agent con

Utroll nhận yêu cầu, chia việc, kiểm thành phẩm rồi báo lại. Bảng dưới là mức khởi đầu, điều chỉnh theo kết quả thực tế.

| Loại việc | Model | Effort | Ghi chú |
| --- | --- | --- | --- |
| Điều phối, kiểm thành phẩm, báo cáo | Model của phiên chính | theo phiên | Utroll tự làm |
| Sửa code Unity, build, kiểm thử | opus | high | Cozy Wash dùng agent `unity-builder` trong repo |
| Soạn và sửa GDD, quyết định thiết kế | opus | high | Cozy Wash dùng agent `game-designer` trong repo, viết thẳng vào `Docs/`. Mọi thay đổi thiết kế cần chủ dự án duyệt |
| Cập nhật tài liệu theo quyết định đã duyệt | sonnet | medium | Sửa đúng chỗ, không viết lại cả tài liệu |
| Excel, bảng số, CSV | sonnet | medium | Kiểm lại công thức sau khi sửa |
| Tìm kiếm, đọc rộng, tổng hợp | haiku | low | Chỉ trả kết luận về phiên chính |
| Soát lỗi độc lập sau một thay đổi lớn | opus | high | Agent khác với agent đã viết |
| Gen ảnh | Codex CLI | — | Codex CLI đã cài trên máy này; quy trình chưa được dạy, xem `Bài học/` |

Việc nhỏ (vài lệnh, một chỗ sửa) Utroll tự làm, không tạo agent.

Với việc sửa hình ảnh hoặc cảm giác chơi trong game: agent viết mã phải có cách tự nhìn kết quả (chế độ QA tự chụp ảnh, không dùng chuột thật) và phải xem ảnh trước khi trả bài. Utroll vẫn tự chơi thử bản build trước khi báo chủ dự án, và chỉ mượn chuột khi chủ dự án cho phép. Rút ra từ Cozy Wash 0.3.0 ngày 04/12/2026: hai vòng sửa mù liên tiếp đều sinh lỗi mới.

Agent theo vai trò nằm trong `.claude/agents/` của từng repo. Claude Code chỉ tự nhận các agent này khi phiên mở đúng gốc repo. Khi tên agent không có trong danh sách, gọi một agent thường với model ở bảng trên và yêu cầu nó đọc tệp vai trò trước khi làm. Việc chỉ đọc hoặc phép thử kết nối dùng effort low.

## Vị trí và Git

Bộ não là một repo Git riêng, độc lập với repo của các project. Trên máy công ty hiện tại nó nằm ở `D:\TrungNN\Utroll`. Trên máy khác, clone về rồi sửa đường dẫn trong file `CLAUDE.md` trỏ tới nó.

- Commit sau mỗi lần ghi nhật ký hoặc bài học.
- Chỉ push khi chủ dự án yêu cầu.
- Remote là `https://github.com/TrungNN1909/Utroll.git`, nhánh `main`. Repo này đang **công khai**.
- Ngày 04/12/2026 chủ dự án quyết định push toàn bộ, kể cả `Bộ nhớ/Cozy Wash`, sau khi được báo repo công khai. Với project mới, hỏi lại trước lần push đầu tiên có ngăn `Bộ nhớ/` của project đó.
- Vì repo công khai, tuyệt đối không ghi mật khẩu, khóa API, token hay dữ liệu cá nhân của người khác vào bộ não.

## Dùng cho project khác

Đặt một file `CLAUDE.md` ở thư mục cha của project mới, trỏ về file này bằng đường dẫn tuyệt đối, rồi tạo `Bộ nhớ/<tên project>/`. `Bài học/` dùng chung, không cần chép.
