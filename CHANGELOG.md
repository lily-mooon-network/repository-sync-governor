# Lịch sử phiên bản — LILY Repository Sync Governor

Tóm tắt những gì người dùng thấy khác đi ở mỗi bản. English summary below each version.

## 3.3.0 — 2026-12-25
- Biết tổ chức GitHub: khai tổ chức của Bạn một lần; kiểm kho đọc cả repo trong tổ chức; bảng Google Sheet có thêm dòng cho từng tổ chức.
- Kiểm trước khi công khai hỏi Bạn đặt repo vào tổ chức nào, kèm kiến nghị, không tự chọn.
- *EN: GitHub organization support — audit reads organization repositories; the pre-publish check asks which organization to use.*

## 3.2.2 — 2026-12-23
- Quét trước khi đẩy nhanh hơn nhiều (kho 100 commit: từ hơn 15 phút còn khoảng 30 giây); đẩy nhánh mới không quét lại toàn bộ lịch sử.
- Bị chặn thì báo đúng tệp, lý do và cách xử lý; báo cáo trước khi đẩy tự điền kết quả quét.
- Thư mục dữ liệu và bản dựng (`data`, `build`, `dist`…) chuyển thành cảnh báo; tệp bí mật vẫn chặn cứng.
- Lệnh đổi tên repo an toàn (xem trước, đổi trên GitHub, cập nhật sổ); giữ chỗ số sản phẩm.
- *EN: much faster pre-push scan, clearer block messages, safe repository rename, reserved product numbers.*

## 3.2.1 — 2026-12-16
- Kiểm kho có mục danh sách skill: so từng skill trên GitHub với trên máy.
- *EN: skill list section in the repository audit.*

## 3.2.0 — 2026-12-16
- Số sản phẩm theo dải từng loại, phần đi kèm mang chữ (`0027A`); lệnh kiểm kho vẽ cây kho và chỗ lệch.
- Dữ liệu người dùng gom về một thư mục riêng trên máy.
- *EN: numbering by type range, repository audit, single user-data folder.*

## 3.1.x — 2026-12-10 đến 2026-12-14
- Quy trình đẩy GitHub 8 bước có báo cáo trước khi đẩy và chờ Bạn đồng ý; máy chủ MCP cho 3 nền tảng AI.
- *EN: mandatory 8-step push workflow with approval; MCP server.*

## 3.0.x — 2026-12-07 đến 2026-12-10
- Bản thương mại đầu tiên: kiểm máy, cây kho, số sản phẩm, đồng bộ an toàn, bảng Google Sheet, kiểm trước khi công khai, đóng gói zip kèm SHA-256.
- *EN: first commercial release.*
