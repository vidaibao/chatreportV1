# ChatReport-V1-spec002.md

Bản gộp của `ChatReportV1.md` (spec gốc) và `ChatReportV1-spec01.md` (luồng báo cáo theo hành trình), đã chốt các điểm còn mở ở mục 9.
Khi hai file gốc mâu thuẫn, spec01 được ưu tiên vì mô tả cách dùng thực tế. Mục ghi **[Đề xuất]** là đề xuất kỹ thuật chưa được chủ dự án xác nhận riêng.

## 1. Tổng quan và người dùng

- **Ứng dụng:** Web app một file HTML (`dj-ope-report.html`) tạo văn bản báo cáo hành trình để copy và dán vào Google Chat. Chạy trực tiếp trên trình duyệt (Safari, Chrome trên điện thoại), không backend, không cần cài qua cửa hàng ứng dụng.
- **Người dùng chính:** Tài xế hoặc nhân viên điều phối cần gửi cập nhật trạng thái hành trình liên tục và nhanh.
- **Luồng cốt lõi:** Chọn xe (1 hoặc nhiều) + chọn/thêm địa điểm + chọn có/không thông báo điều phối -> bấm **Create** -> app sinh ra nhiều đoạn text theo thứ tự hành trình -> mỗi lần chỉ copy 1 đoạn (bắt đầu bằng số xe) và dán vào Google Chat.

## 2. Phạm vi

**Làm trong v1**
- Quản lý biển số xe (4 chữ số): thêm, xóa.
- Chọn 1 hoặc nhiều xe trong một chuyến (đoàn xe).
- Địa điểm: ưu tiên thêm mới nhanh; chọn lại từ danh sách cũ; thêm/xóa; dán nhiều dòng; tên rút gọn.
- Sinh chuỗi đoạn text theo các bước cố định của hành trình (mục 4).
- Nút Copy 1 chạm cho từng đoạn, có thông báo đã copy.
- Template của từng bước sửa được, lưu ngay, có nút khôi phục mặc định.
- Lưu tự động bằng `localStorage`; xuất/nhập cấu hình JSON.

**Để giai đoạn sau (không làm ở v1)**
- Đồng bộ thời gian thực nhiều người dùng qua máy chủ/CSDL.
- Tự gửi vào Google Chat qua webhook/API.
- Phân quyền phức tạp, quản lý tour nhiều chặng tự động.
- Xe trong đoàn tách ra giữa chuyến.
- Điểm dừng giữa hành trình do app sinh (v1 người dùng tự thêm bằng tay vào đoạn text).
- Sửa lộ trình sau khi đã bấm Create.
- Giờ (`{time}`) trong báo cáo.

## 3. Mô hình dữ liệu

- **`vehicles`:** danh sách chuỗi đúng 4 chữ số (ví dụ `"4253"`, `"4079"`), ít thay đổi. Không trùng.
- **`locations`:** danh sách địa điểm, thêm/xóa thường xuyên. Mỗi mục:
  - `full_name`: tên đầy đủ.
  - `short_name`: tên rút gọn dùng trong câu báo cáo. Khuyến nghị tối đa 8 ký tự khi tên đầy đủ dài hơn 8 ký tự; tự đặt được. Tên Nhật đếm theo ký tự, không theo byte.
  - Câu báo cáo dùng `short_name` nếu có, không thì `full_name`.
- **`steps`** (thay cho `actions` và `templates` rời của spec gốc): các bước cố định của hành trình, mỗi bước có template sửa được và cờ có/không dòng điều phối. Biến giữ chỗ: `{plate}`, `{place}`, `{next_place}`. **[Đề xuất]**
- **`trip` (chuyến đang chạy):** xe đã chọn (thứ tự quan trọng, xe đầu là xe báo cáo chính), lộ trình địa điểm theo thứ tự (cố định sau khi Create), cờ thông báo điều phối, danh sách đoạn đã sinh và đoạn nào đã copy. **[Đề xuất]**
- **`lastSelection`:** lựa chọn lần trước (xe, địa điểm, cờ điều phối).

## 4. Quy tắc sinh chuỗi đoạn text

Chọn nhiều xe thì nối biển số bằng `, ` (ví dụ `4253, 4079`). **Xe đầu tiên là xe báo cáo chính** (đổi thứ tự bằng nút ↑↓); chỉ cần 1 xe báo cáo cho cả đoàn.

Với n địa điểm, số đoạn = **2n + 3** (khớp ví dụ 1 và 2: n=2 ra 7 đoạn).

| # | Đoạn | Biển số | Dòng điều phối (nếu bật) |
|---|---|---|---|
| 1 | Inspection started | cả đoàn | không |
| 2 | Inspection completed + Departing for L1 | cả đoàn | không |
| lặp | Arrived at Li + Standing by | cả đoàn | có |
| lặp | Passengers on board + Departing for L(i+1) | cả đoàn | có |
| cuối | Arrived at Ln + Passengers dropped off + Nothing was forgotten + Returning to DJ office | cả đoàn | có |
| +1 | At DJ office + Gasoline + Car wash + Maintenance started | chỉ xe báo cáo chính | không |
| +2 | Maintenance completed | chỉ xe báo cáo chính | không |

Quy ước đã chốt:
- **Điểm cuối là điểm trả khách.** Các điểm trước điểm cuối là điểm đón (Arrived + Standing by).
- **Không có tùy chọn "thêm địa điểm giữa hành trình".** Cần điểm dừng giữa chuyến thì người dùng tự thêm bằng tay: sửa trong ô xem trước trước khi copy (sửa chỉ áp dụng cho lần copy đó).
- **Chỉ chọn 1 địa điểm A:** vẫn sinh 7 đoạn như có thêm điểm B (chữ `B` là chỗ giữ chỗ), người dùng sửa `B` bằng tay trong ô xem trước.
- **Nhiều xe:** đến DJ office các xe không bắt buộc về cùng nhau, nên mỗi xe tự thông báo. App chỉ sinh đoạn #+1 và #+2 cho xe báo cáo chính; các xe còn lại tự tạo chuyến riêng trên máy của mình (chỉ chọn biển số của mình).
- **Dòng điều phối:** bật thì thêm dòng `Connected to the dispatcher`; tắt thì không thêm gì.
- **Không sửa lộ trình giữa chuyến.** Sau khi Create, danh sách xe và địa điểm bị khóa. Muốn đổi thì bấm tạo chuyến mới (có xác nhận, vì các đoạn đã copy sẽ mất).
- **Không có giờ** trong báo cáo, không có biến `{time}`.

Phần chọn nhanh trên đoạn "At DJ office" (text đổi theo trước khi copy):
- Gasoline: `1/4`, `2/4`, `3/4`, `Full`; có công tắc thêm `almost` phía trước (ví dụ `Gasoline: almost 2/4`). Mặc định `Gasoline: 2/4`.
- Car wash: `Car wash needed` (mặc định) hoặc `Car wash not needed`.
- Maintenance: mặc định `Maintenance started` / `Maintenance completed`; tùy chọn `Interior maintenance started` / `Interior maintenance completed`.

## 5. Câu chữ chuẩn (tiếng Anh đúng ngữ pháp)

Các câu dưới đây là mặc định của template, thay cho các câu chưa chuẩn ở spec01 (`Depart to`, `Forgotten nothing`, `Backing to`, `Passengers drop off`). Template vẫn sửa được và có nút khôi phục mặc định.

| Bước | Câu mặc định |
|---|---|
| Bắt đầu kiểm tra | `Inspection started` |
| Kiểm tra xong, xuất phát | `Inspection completed` / `Departing for {place}` |
| Đến điểm đón | `Arrived at {place}` / `Standing by` |
| Đã đón khách, đi tiếp | `Passengers on board` / `Departing for {next_place}` |
| Đến điểm trả | `Arrived at {place}` / `Passengers dropped off` / `Nothing was forgotten` / `Returning to DJ office` |
| Dòng điều phối | `Connected to the dispatcher` |
| Về bãi | `At DJ office` / `Gasoline: 2/4` / `Car wash needed` / `Maintenance started` |
| Bảo dưỡng xong | `Maintenance completed` |

Mỗi đoạn bắt đầu bằng `{plate}` (ví dụ `4253` hoặc `4253, 4079`) rồi xuống dòng.

## 6. Ví dụ chuẩn (theo câu chữ ở mục 5)

**Ví dụ 1:** 1 xe 4253, thêm 2 địa điểm A và B, có thông báo điều phối -> 7 đoạn.

```
4253
Inspection started

4253
Inspection completed
Departing for A

4253
Arrived at A
Standing by
Connected to the dispatcher

4253
Passengers on board
Departing for B
Connected to the dispatcher

4253
Arrived at B
Passengers dropped off
Nothing was forgotten
Returning to DJ office
Connected to the dispatcher

4253
At DJ office
Gasoline: 2/4
Car wash needed
Maintenance started

4253
Maintenance completed
```

**Ví dụ 2:** 2 xe 4253 và 4079, thêm A, chọn B từ danh sách cũ, không thông báo điều phối -> 7 đoạn. Đoạn "At DJ office" và "Maintenance completed" chỉ ra cho 4253.

```
4253, 4079
Inspection started

4253, 4079
Inspection completed
Departing for A

4253, 4079
Arrived at A
Standing by

4253, 4079
Passengers on board
Departing for B

4253, 4079
Arrived at B
Passengers dropped off
Nothing was forgotten
Returning to DJ office

4253
At DJ office
Gasoline: 2/4
Car wash needed
Maintenance started

4253
Maintenance completed
```

**Ví dụ 3:** 1 xe 4253, thêm 1 địa điểm A, không thông báo điều phối -> vẫn 7 đoạn, giống ví dụ 2 nhưng chỉ có 1 xe và điểm cuối là `B` giữ chỗ (người dùng sửa tay).

## 7. Giao diện và thao tác

- **Địa điểm:** ô thêm mới đặt trên cùng. Danh sách cũ phải dễ tìm, dễ chọn (có ô tìm kiếm, mục dùng gần nhất lên đầu). Thêm nhanh, xóa từng mục, dán nhiều dòng theo dạng 1 dòng 1 địa điểm, có thể dùng `Tên đầy đủ | Tên rút gọn`.
- **Biển số:** đặt gọn trong khu vực cài đặt/quản lý để không rối màn hình chính; bàn phím số (`inputmode="numeric"`), đúng 4 chữ số, chặn trùng.
- **Template:** ô chỉnh sửa trực tiếp từng câu, bấm Lưu để áp dụng ngay. Dùng textarea xuống dòng thật; khi nhập từ JSON cũ có `\n` thì tự đổi thành xuống dòng. Cảnh báo khi lưu nếu template thiếu `{plate}` hoặc có biến lạ (ví dụ `{plce}`). **[Đề xuất]**
- **Xem trước:** cho sửa nhanh trước khi copy; sửa chỉ áp dụng cho lần copy đó, không ghi đè template.
- **Tên rút gọn:** nhắc (không chặn cứng) khi quá 8 ký tự.

## 8. Tính năng tiết kiệm thao tác (đưa vào v1)

1. Nhớ lựa chọn lần trước (xe, địa điểm, cờ điều phối): tài xế báo cáo liên tục nên đây là tính năng tiết kiệm thao tác nhất.
2. Xóa có xác nhận hoặc có nút Hoàn tác, vì bấm nhầm trên điện thoại rất dễ.
3. Nút "Khôi phục mặc định" cho template và các bước.
4. Đánh dấu đoạn đã copy (đổi màu nút), tránh dán trùng hoặc sót.
5. Sửa xem trước chỉ áp dụng cho lần copy đó.
6. Biển số: bàn phím số, đúng 4 chữ số, chặn trùng.
7. Dán nhiều dòng để thêm địa điểm.
8. Nhắc khi tên rút gọn quá 8 ký tự.
9. Nút bấm cao tối thiểu 44px.

## 9. Lưu trữ, triển khai và tiêu chí kiểm tra

**Lưu trữ**
- `localStorage` tự động: danh sách xe, địa điểm, template/bước, lựa chọn lần trước, chuyến đang chạy (đoạn nào đã copy), để reload hay Safari dọn tab không mất tiến độ. **[Đề xuất: bắt buộc, vì chuyến kéo dài nhiều giờ]**
- Xuất/nhập `.json`. Nhập phải kiểm tra cấu trúc và hỏi "Ghi đè hay gộp". Có nút Xuất nổi bật vì Safari có thể xóa dữ liệu web nếu lâu không dùng. **[Đề xuất]**

**Triển khai**
- Spec01 ghi mở `dj-ope-report.html` trong browser (kiểu `file://`), spec gốc yêu cầu chạy trên Safari/Chrome điện thoại và Add to Home Screen. `file://` trên iPhone hầu như không dùng được ổn định (clipboard, localStorage).
- **[Đề xuất]** Một file HTML duy nhất, không thư viện, host miễn phí qua GitHub Pages hoặc Cloudflare Pages (HTTPS). Giữ tên `dj-ope-report.html`.
- Nút Copy: dùng `navigator.clipboard`, dự phòng `execCommand('copy')` qua textarea ẩn. **[Đề xuất]**
- Thêm meta `apple-mobile-web-app-capable`, `viewport-fit=cover` và icon nhúng sẵn. Chưa làm offline (service worker). **[Đề xuất]**

**Tiêu chí kiểm tra v1**
- Chọn xe, địa điểm, tùy chọn điều phối; bấm Create ra đúng chuỗi như các ví dụ ở mục 6.
- Nút Copy chạy ổn trên Safari (iPhone/iPad) và Chrome, có báo trạng thái đã copy.
- Thêm/xóa địa điểm, sửa template, chuyến đang chạy vẫn còn sau khi reload.
- Giao diện dễ bấm trên điện thoại, thêm được vào Màn hình chính.

## 10. Các quyết định đã chốt

| # | Vấn đề | Quyết định |
|---|---|---|
| 1 | Thêm địa điểm giữa hành trình | Không có tùy chọn; người dùng tự thêm bằng tay. Điểm cuối là điểm trả khách |
| 2 | Chỉ 1 địa điểm | Sinh 7 đoạn như có điểm `B` giữ chỗ, sửa tay |
| 3 | Câu chữ khác nhau giữa các ví dụ | Dùng tiếng Anh đúng ngữ pháp (mục 5) |
| 4 | Thứ tự xe | Xe đầu là xe báo cáo chính; đổi thứ tự bằng nút ↑↓ |
| 5 | Giờ `{time}` | Không thêm |
| 6 | Sửa lộ trình giữa chuyến | Không hỗ trợ; muốn đổi thì tạo chuyến mới |
| 7 | Câu có lỗi ngữ pháp | Sửa theo mục 5 |

## 11. Lịch sử

- spec002: gộp `ChatReportV1.md` + `ChatReportV1-spec01.md`. Thay mô hình "chọn 1 mẫu + 1 action" bằng "chuỗi bước hành trình có template sửa được". Bỏ `{action1..3}`.
- spec002 (bản chốt): bỏ tùy chọn điểm giữa hành trình, khóa lộ trình sau Create, bỏ giờ, chuẩn hóa câu tiếng Anh, chốt xe báo cáo chính là xe đầu.
