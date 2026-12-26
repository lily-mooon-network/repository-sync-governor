# Lịch sử phiên bản — LILY Repository Sync Governor

Tóm tắt những gì người dùng thấy khác đi ở mỗi bản. The English text follows each version.

## 3.3.1 — 2026-12-26
- **Nên cập nhật nếu Bạn dùng 3.3.0 trở về trước qua công cụ MCP.** Các bản đó có thể đẩy nhầm sang kho khác của Bạn khi kho kia chưa có nhánh, và có thể kéo mã từ một địa chỉ khác với repo của thư mục đang mở. Cập nhật xong thì mở lại nền tảng AI và lập lại các kế hoạch cũ.
- Kế hoạch ghi luôn repo, địa chỉ và nhánh đích; đẩy hoặc kéo lệch đích thì dừng, không gửi và không kéo gì, kèm câu tiếng Việt nói rõ lệch ở đâu.
- Công cụ MCP từ chối cấu hình Git chạy lệnh lạ, đổi đường mạng và thư mục có hook, giống dòng lệnh.
- Đẩy được repo công khai tên ngắn (như `my-tool`) trong tổ chức công khai đã khai cho một sản phẩm.
- Các lệnh in tiếng Việt chạy được trên mọi máy Windows, không cần chỉnh bảng mã.
- *EN: **update if you use 3.3.0 or earlier through the MCP tools.** Those versions could push to another of your repositories when it had no branch yet, and could pull code from an address other than the open folder's repository. After updating, reopen your AI platform and recreate old plans. Plans now record the target repository, address and branch; a push or pull that does not match stops, sends and pulls nothing, and says what differs. The MCP tools refuse Git settings that run unknown commands or redirect traffic, and folders with hooks, as the command line does. Short-named public repositories (such as `my-tool`) can be pushed in a public organization declared for a product. Commands that print Vietnamese now work on any Windows PC without changing the code page.*

## 3.3.0 — 2026-12-25
- Biết tổ chức GitHub: khai tổ chức của Bạn một lần; kiểm kho đọc cả repo trong tổ chức; bảng Google Sheet có thêm dòng cho từng tổ chức.
- Kiểm trước khi công khai hỏi Bạn đặt repo vào tổ chức nào, kèm kiến nghị, không tự chọn.
- *EN: GitHub organization support: declare your organizations once; the audit also reads repositories in those organizations; the Google Sheet gains a row for each organization. The pre-publish check asks which organization to use, with a recommendation, and never chooses for you.*

## 3.2.2 — 2026-12-23
- Quét trước khi đẩy nhanh hơn nhiều (kho 100 commit: từ hơn 15 phút còn khoảng 30 giây); đẩy nhánh mới không quét lại toàn bộ lịch sử.
- Bị chặn thì báo đúng tệp, lý do và cách xử lý; báo cáo trước khi đẩy tự điền kết quả quét.
- Thư mục dữ liệu và bản dựng (`data`, `build`, `dist`…) chuyển thành cảnh báo; tệp bí mật vẫn chặn cứng.
- Lệnh đổi tên repo an toàn (xem trước, đổi trên GitHub, cập nhật sổ); giữ chỗ số sản phẩm.
- *EN: much faster pre-push scan (a 100-commit repository: from over 15 minutes to about 30 seconds), and pushing a new branch no longer rescans the whole history. Block messages name the file, the reason and the fix; the pre-push report fills in scan results by itself. Data and build folders (`data`, `build`, `dist`…) are now warnings; secret files are still blocked. Safe repository rename (preview, rename on GitHub, update the register); reserved product numbers.*

## 3.2.1 — 2026-12-16
- Kiểm kho có mục danh sách skill: so từng skill trên GitHub với trên máy.
- *EN: the repository audit has a skill list section: compares each skill on GitHub with the one on your machine.*

## 3.2.0 — 2026-12-16
- Số sản phẩm theo dải từng loại, phần đi kèm mang chữ (`0027A`); lệnh kiểm kho vẽ cây kho và chỗ lệch.
- Dữ liệu người dùng gom về một thư mục riêng trên máy.
- *EN: product numbers by type range, with a letter for add-ons (`0027A`); the audit command draws the vault tree and mismatches. User data is gathered in one separate folder on your machine.*

## 3.1.x — 2026-12-10 đến 2026-12-14
- Quy trình đẩy GitHub 8 bước có báo cáo trước khi đẩy và chờ Bạn đồng ý; máy chủ MCP cho 3 nền tảng AI.
- *EN: 8-step GitHub push workflow with a pre-push report that waits for your approval; MCP server for 3 AI platforms.*

## 3.0.x — 2026-12-07 đến 2026-12-10
- Bản thương mại đầu tiên: kiểm máy, cây kho, số sản phẩm, đồng bộ an toàn, bảng Google Sheet, kiểm trước khi công khai, đóng gói zip kèm SHA-256.
- *EN: first commercial release: machine check, vault tree, product numbers, safe sync, Google Sheet, pre-publish check, zip packaging with SHA-256.*
