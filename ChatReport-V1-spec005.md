# ChatReport-V1-spec005.md
Thay thế `spec004` (các bản cũ chỉ tham khảo, không dùng để code).

## 1. Tổng quan & Phạm vi V1
- Sản phẩm: Web app 1 file HTML duy nhất (`dj-ope-report.html`), chạy trên trình duyệt di động (Safari/Chrome) qua HTTPS tĩnh (GitHub Pages/Cloudflare Pages), không backend, không CSDL, không dùng `file://` trên iOS.
- Luồng chính: Chọn xe (≥1, thứ tự đầu là xe báo cáo chính) + chọn/thêm địa điểm (≥1) + bật/tắt báo cáo coordinator -> xem tóm tắt xác nhận -> bấm **作成** (Create)-> app sinh các đoạn báo cáo **tiếng Nhật** -> copy 1 chạm từng đoạn dán vào Google Chat.
- Ngôn ngữ: Giao diện app **tiếng Nhật** (cố định trong HTML); nội dung báo cáo **tiếng Nhật** (chỉnh sửa được qua template). Không làm i18n/đa ngôn ngữ.
- Ngoài phạm vi V1: Offline (`sw.js`), gửi thẳng Google Chat API/Webhook, đồng bộ nhiều người dùng, tách đoàn giữa chuyến, app tự chèn điểm dừng giữa chặng, sửa lộ trình sau khi 作成, chèn giờ `{time}`.

## 2. Mô hình dữ liệu (`localStorage` & `.json`)
- `schemaVersion`: Số nguyên quản lý phiên bản cấu trúc dữ liệu.
- `vehicles`: Mảng chuỗi đúng 4 chữ số duy nhất (VD: `["4253", "4079"]`).
- `locations`: Mảng `{ full_name, short_name }`. Dùng `short_name` nếu có, không thì `full_name`. Nhắc (không chặn) nếu `short_name` > 8 ký tự (đếm theo ký tự Nhật, không đếm byte).
- `templates`: 7 template theo đoạn (nhiều dòng) + 1 chuỗi `coordinator_line`.
- `lastSelection`: `{ vehicles, locations, notifyCoordinator }` của lần chạy trước.
- `trip` *(chỉ lưu `localStorage`, không xuất ra `.json`)*: Xe đã chọn (giữ thứ tự), lộ trình (gắn cờ `isPlaceholder` nếu điểm B giả lập), cờ coordinator, tùy chọn xăng/rửa xe/bảo dưỡng, danh sách đoạn đã sinh, bản sửa tay từng đoạn và trạng thái đã copy.

## 3. Biến giữ chỗ & Hằng số điều khiển
- `{plate}`: Biển số nối bằng `, ` (VD: `4253, 4079`) cho các đoạn 1 → đến điểm trả; **chỉ biển số xe đầu tiên** (xe báo cáo chính) cho 2 đoạn cuối (`at_office`, `maintenance_done`).
- `{place}` / `{next_place}`: Địa điểm hiện tại / kế tiếp.
- Các hằng số chọn nhanh khi về bãi (tài xế chọn trực tiếp trên giao diện khi về bãi, không sửa qua template):
  - `{fuel}`: `1/4`, `2/4` *(mặc định)*, `3/4`, `満タン` (kèm công tắc `弱`, `強` -> VD: `弱２／４`).
  - `{carwash}`: `洗車` *(mặc định)*   (kèm công tắc `要`, `不要` -> VD: `弱２／４`;tài xế đánh giá mức độ sạch của xe sau khi về để chọn).
  - `{maintenance}`: `メンテナンス` *(mặc định)* / `車内メンテナンス` (tài xế chọn theo tình trạng xe khi về bãi; áp dụng đồng bộ cho cả `at_office` và `maintenance_done`).

## 4. Quy tắc sinh đoạn & Template mặc định (Tiếng Nhật)
- Công thức: Với `n ≥ 2` địa điểm -> sinh `2n + 3` đoạn (`n = 2` -> 7 đoạn). Nếu `n = 1` (chỉ chọn `A`) -> coi như `n = 2` với điểm cuối là `B` (`isPlaceholder = true`), vẫn sinh 7 đoạn. Điểm cuối là điểm trả khách; mọi điểm trước đó là điểm đón.
- Dòng coordinator: Nếu bật, nối `coordinator_line` vào cuối 3 loại đoạn: `arrive_pickup`, `onboard_depart`, `arrive_dropoff`.

| # | Key | Xe | Coordinator | Nội dung mặc định (Tiếng Nhật) |
|---|---|---|---|---|
| 1 | `inspection_start` | Cả đoàn | Không | `{plate}`<br>`日常点検開始` |
| 2 | `inspection_done` | Cả đoàn | Không | `{plate}`<br>`日常点検完了`<br>`{place}へ向かいます` |
| Lặp | `arrive_pickup` | Cả đoàn | Có | `{plate}`<br>`{place}に到着`<br>`待機する` |
| Lặp | `onboard_depart` | Cả đoàn | Có | `{plate}`<br>`お客様乗車`<br>`{next_place}へ向かいます` |
| Cuối | `arrive_dropoff` | Cả đoàn | Có | `{plate}`<br>`{place}に到着`<br>`お客様下車`<br>`忘れ物なし`<br>`営業所に戻ります` |
| +1 | `at_office` | Xe chính | Không | `{plate}`<br>`帰庫`<br>`ガス： {fuel}`<br>`{carwash}`<br>`{maintenance}入ります` |
| +2 | `maintenance_done` | Xe chính | Không | `{plate}`<br>`{maintenance}完了` |
| - | `coordinator_line` | - | - | `ハンドリング者に報告済み` |

## 5. UX, Hành vi màn hình & Lưu trữ
- Màn hình thiết lập: Đặt ô thêm địa điểm lên trên cùng; hỗ trợ tìm kiếm, ưu tiên mục dùng gần nhất, dán nhiều dòng (`full_name | short_name`), lặp địa điểm (`A -> B -> A`). Đặt quản lý biển số (`inputmode="numeric"`, 4 chữ số) gọn trong cài đặt; đổi thứ tự xe bằng `↑↓`.
- Xác nhận & Khóa lộ trình: Hiện tóm tắt (xe, xe chính, lộ trình, coordinator) trước khi Create. Sau Create khóa xe và lộ trình; muốn đổi phải tạo chuyến mới (có xác nhận).
- Màn hình kết quả:
  - Copy tự do không khóa thứ tự; tô sáng đoạn kế tiếp chưa copy, đổi màu đoạn đã copy. Dùng `navigator.clipboard` + dự phòng `execCommand('copy')` qua `<textarea>` ẩn.
  - Chọn nhanh khi về bãi: có nút/chọn nhanh cho `{fuel}` (`1/4`, `2/4`, `3/4`, `Full` + `almost`), `{carwash}` (`要洗車` / `不要洗車`) và `{maintenance}` (`メンテナンス` / `車内メンテナンス`) để cập nhật ngay đoạn `at_office` và `maintenance_done` trước khi copy.
  - Sửa trực tiếp từng đoạn trong ô xem trước: lưu vào `trip` tới khi copy (không đổi template gốc). Nếu đổi tùy chọn xăng/rửa xe/bảo dưỡng sau khi đã sửa tay đoạn đó, hỏi xác nhận ghi đè.
  - Đoạn còn điểm `B` giữ chỗ (`isPlaceholder && chưa sửa tay`): viền vàng và cảnh báo (không chặn) khi bấm Copy.
  - Luôn có nút **Cancel trip** (có xác nhận); copy xong đoạn cuối hiện nút **New trip**.
- Template & Backup: Sửa trực tiếp bằng `textarea` xuống dòng thật (tự chuyển `\n` khi nhập JSON), lưu ngay, cảnh báo nếu thiếu `{plate}` hoặc có biến lạ, có nút khôi phục mặc định. Xuất/nhập `.json` (kiểm tra cấu trúc, hỏi **Ghi đè** hoặc **Gộp**).
- Ràng buộc kỹ thuật & iOS: Nút cao ≥ `44px`; xác nhận khi xóa; không tải thư viện/font/ảnh ngoài để sẵn sàng cho `sw.js` sau này; có meta `apple-mobile-web-app-capable`, `viewport-fit=cover` và icon nhúng sẵn. Ghi chú trong app: nên *Add to Home Screen* trước rồi mới nhập dữ liệu vì Safari và Web App tách biệt `localStorage`.
```[cite: 1, 2, 3, 4]

---

## Phần 2: Có cần xóa file cũ hay tạo project / notebook mới khi tạo code?

* **Không bắt buộc tạo project hay notebook mới:** Bạn có thể giữ nguyên không gian hiện tại (hoặc tạo thư mục/project code riêng cho `dj-ope-report.html` trên máy/repo Git) miễn là **khi cấp ngữ cảnh để viết code, chỉ đưa `ChatReport-V1-spec005.md`** để tiết kiệm token và tránh bị nhiễu bởi các bản nháp cũ[cite: 1, 2].
* **Không cần xóa hết file trong kho tài liệu nguồn nếu còn dùng để tra cứu:** Các file trước đó đóng vai trò lịch sử tham khảo; tuy nhiên, **không nên đính kèm đồng thời `spec001`–`spec004` cùng lúc khi code** vì dễ gây xung đột quy ước cũ với `spec005`[cite: 1, 2].
* **Cách làm gọn và sạch nhất khi chuyển sang bước code:**
  1. Lưu nội dung ở Phần 1 thành file `ChatReport-V1-spec005.md` trong thư mục dự án của bạn (ví dụ cùng thư mục sẽ chứa `dj-ope-report.html`)[cite: 1, 2].
  2. Khi mở phiên mới để lập trình (hoặc chạy công cụ code), chỉ đính kèm/đưa `ChatReport-V1-spec005.md` và yêu cầu sinh file `dj-ope-report.html` theo từng bước nhỏ[cite: 1, 2].

Bạn muốn mình viết luôn **prompt chuẩn để đưa `spec005` vào phiên code** (lập kế hoạch cấu trúc file `dj-ope-report.html` trước rồi mới code), hay bạn muốn rà soát thêm chi tiết nào nữa trước khi bắt đầu?