# LILY Repository Sync Governor

Trợ lý AI giữ cho mọi kho mã của Bạn có tên thống nhất, đồng bộ an toàn với GitHub và sẵn sàng công khai hay bán khi Bạn muốn.

![Phiên bản](https://img.shields.io/badge/phi%C3%AAn%20b%E1%BA%A3n-3.3.1-blue) ![Nền tảng](https://img.shields.io/badge/Windows-10%20%7C%2011-informational) ![Giấy phép](https://img.shields.io/badge/gi%E1%BA%A5y%20ph%C3%A9p-th%C6%B0%C6%A1ng%20m%E1%BA%A1i-lightgrey)

> Đây là trang giới thiệu. Repo này **không chứa mã nguồn** và không có tệp cài đặt. English: [README.en.md](README.en.md)

## Skill này làm gì

Bạn chat với AI (Claude, OpenAI Codex hoặc Google Antigravity), skill chạy các lệnh Git và GitHub thay Bạn, theo luật rõ ràng:

- **Kiểm máy:** Python, Git, GitHub CLI; mở cửa sổ đăng nhập GitHub cho Bạn tự đăng nhập.
- **Cây kho theo thương hiệu:** 6 kho mẫu (thương mại, nội bộ, server, tài nguyên, lưu trữ…), kiến nghị nên để tài sản vào kho nào.
- **Số sản phẩm không trùng:** cấp số theo dải từng loại (skill, tool, kit, server), tên repo thống nhất `[<NHÃN>_]<BRAND>_<STT>_<Tên>`.
- **Đồng bộ an toàn Local ↔ GitHub:** kiểm tra → lập kế hoạch → thực thi; không force push; quét secret, tệp quá cỡ và thư mục rác trước khi đẩy.
- **Chốt đích đẩy và kéo:** kế hoạch lập cho repo nào chỉ đẩy được lên repo đó; kéo về chỉ từ đúng repo của thư mục đang mở. Lệch thì dừng, không gửi và không kéo gì, và nói rõ lệch ở đâu.
- **Repo công khai tên ngắn:** đẩy được repo kiểu `my-tool` trong tổ chức công khai Bạn đã khai cho một sản phẩm.
- **Báo cáo trước khi đẩy:** AI trình bảng "sẽ đẩy gì, kiểm gì, quay lại thế nào" và chỉ đẩy khi Bạn đồng ý.
- **Kiểm kho:** đọc toàn bộ GitHub của Bạn (cả các tổ chức Bạn khai), vẽ cây kho, danh mục, chỗ lệch và cảnh báo.
- **Bảng theo dõi Google Sheet:** 8 tab ghi trên tài khoản Google của chính Bạn, hoặc xuất CSV mở bằng Excel.
- **Kiểm trước khi công khai:** quét lịch sử repo theo 3 cách công khai, chỉ in lệnh để Bạn tự bấm; không tự công khai repo nào.

## Dành cho ai

- Người làm sản phẩm số (skill AI, tool, web) có nhiều repo cần quản lý gọn.
- Người muốn chat để AI làm thay các lệnh Git, nhưng vẫn phải được hỏi trước mỗi lần đẩy.

## Yêu cầu máy

- Windows 10/11 (đã chạy thử). macOS và Linux chưa được kiểm chính thức.
- Python 3.12 trở lên, Git, GitHub CLI (`gh`).
- Không cần cài thư viện Python. Chỉ khi ghi Google Sheet trực tiếp mới cần thư viện Google.
- Một trong các nền tảng AI: Claude, OpenAI Codex, Google Antigravity.

## Cách mua và cài đặt

1. Mua gói: nhắn nhà phát hành qua kênh trong [SUPPORT.md](SUPPORT.md) để nhận báo giá và hướng dẫn thanh toán.
2. Bạn nhận tệp `AGT_032_LILY_Repository_Sync_Governor_TM_v<phiên bản>.zip` kèm tệp `.sha256`.
3. Kiểm tệp sạch trước khi giải nén (xem [SECURITY.md](SECURITY.md)).
4. Giải nén vào thư mục skill của nền tảng AI, mở lại phiên chat, gõ `bắt đầu`.

## Bảng giá

| Gói | Quyền dùng | Cập nhật và hỗ trợ | Giá |
|---|---|---|---|
| Thương mại (TM) | 1 người mua, trên các máy người đó tự quản lý | 12 tháng | Liên hệ |

## An toàn dữ liệu

- Dữ liệu của Bạn (cấu hình, sổ sản phẩm, nhật ký) nằm trên máy Bạn, ngoài gói skill.
- Skill không đọc, không in và không đẩy tệp bí mật (`.env`, khóa, token).
- Skill không force push, không tự công khai repo, không tự xóa dữ liệu khi chưa hỏi.
- Google Sheet được tạo trên tài khoản Google của chính Bạn; nhà phát hành không truy cập.

## Hỗ trợ

Xem [SUPPORT.md](SUPPORT.md). Lịch sử phiên bản: [CHANGELOG.md](CHANGELOG.md).

---

Phần mềm thương mại, mã nguồn đóng. Điều khoản sử dụng: [EULA.md](EULA.md) · [LICENSE](LICENSE).
© 2026 LILY MOOON NETWORK.
