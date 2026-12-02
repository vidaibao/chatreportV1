\# Spec-ChatReport-V1.md



\## 1. Tổng quan \& người dùng

\- \*\*Ứng dụng:\*\* Web App tạo văn bản báo cáo hành trình để copy nhanh và dán vào Google Chat, chạy trực tiếp trên trình duyệt web (Safari, Chrome trên điện thoại) mà không cần backend hay cài qua cửa hàng ứng dụng.

\- \*\*Người dùng chính:\*\* Tài xế hoặc nhân viên điều phối cần gửi cập nhật trạng thái hành trình liên tục và nhanh chóng.

\- \*\*Luồng thao tác cốt lõi:\*\* Chọn biển số xe (4 chữ số) + chọn địa điểm (tên đầy đủ hoặc tên rút gọn) + chọn mẫu câu báo cáo -> xem trước kết quả -> bấm \*\*Copy\*\* để dán vào Google Chat.



\## 2. Phạm vi phiên bản v1 vs. Giai đoạn sau

\- \*\*Phạm vi v1 (ưu tiên triển khai trước):\*\*

&#x20; - Chọn hay thêm  biển số xe (4 chữ số).

&#x20; - Chọn hay thêm n địa điểm.

&#x20; - Xuất ra n đoạn text, mỗi đoạn text theo mẫu {plate}\\n{place}\\n{action1}\\n{action2}\\n{action3}.

&#x20; - Chọn các actions tương ứng, ghép văn bản chuẩn và nút Copy 1 chạm (kèm thông báo phản hồi) cho từng đoạn text.

&#x20; - Thêm/xóa địa điểm nhanh ngay trên giao diện (hỗ trợ lưu tên rút gọn khi tên dài hơn 8 ký tự). Tên rút gọn có thể tự đặt.

&#x20; - Cho phép người dùng tự chỉnh sửa câu chữ của từng mẫu template theo nhu cầu cá nhân và lưu ngay.

&#x20; - Quản lý danh sách biển số xe (thêm/xóa khi cần).

&#x20; - Lưu dữ liệu tự động ngay trên trình duyệt bằng `localStorage` (kèm tùy chọn xuất/nhập cấu hình JSON nếu cần sao lưu hoặc chuyển thiết bị).

\- \*\*Để dành cho giai đoạn sau (chưa làm ở v1):\*\*

&#x20; - Đồng bộ dữ liệu thời gian thực giữa nhiều người dùng qua máy chủ hoặc cơ sở dữ liệu riêng.

&#x20; - Tự động gửi tin nhắn thẳng vào Google Chat qua webhook/API.

&#x20; - Phân quyền phức tạp hoặc quản lý lịch trình tour nhiều chặng tự động.



\## 3. Mô hình dữ liệu

\- \*\*Biển số xe (`vehicles`):\*\* Danh sách chuỗi 4 chữ số (ví dụ: `"2345"`, `"8812"`), ít khi thay đổi.

\- \*\*Địa điểm (`locations`):\*\* Danh sách địa điểm trong hành trình, thường xuyên thêm/xóa. Mỗi mục gồm:

&#x20; - `full\_name`: Tên địa điểm đầy đủ .

&#x20; - `short\_name`: Tên rút gọn để dùng trong câu báo cáo (khuyến nghị tối đa 8 ký tự cho tên dài hơn 8 ký tự) để hiển thị gọn trên nút chọn hoặc danh sách nhanh. Có thể tự đặt tên rút gọn.

\- \*\*Hành động (`actions`):\*\* Danh sách các hành động tùy theo địa điểm trong hành trình, có thể sửa/thêm/xóa. ví dụ: `"Arrived at pick up location"`, `"Standing by"`, `"Arrived"`.

\- \*\*Mẫu câu báo cáo (`templates`):\*\* Danh sách mẫu câu cho phép người dùng tự sửa câu chữ, dùng biến giữ chỗ như `{plate}`, `{place}` và `{action}`. Ví dụ:

&#x20; - `{plate}\\n{place} \\n{action} `

&#x20; - `{plate}\\n{place} \\nArrived

&#x20; - `{plate}\\nPassenger on board, depart to {place}`

&#x20; - `{plate}\\n{place} arrived, passengers dropped off, forgot nothing, back to the office.`

&#x20; - `{plate}\\nDepart to {place}`



\## 4. Định dạng đầu ra, chỉnh sửa và lưu trữ

\- \*\*Định dạng đầu ra:\*\* Ghép `{plate}` và nội dung mẫu đã thay `{place}` (xuống dòng rõ ràng giữa biển số và trạng thái), cho phép xem trước và sửa nhanh trước khi copy nếu cần.

\- \*\*Thao tác chỉnh sửa thuận tiện:\*\*

&#x20; - Địa điểm: ô nhập thêm nhanh + nút xóa từng mục; có thể hỗ trợ dán danh sách nhiều dòng để thêm nhanh.

&#x20; - Mẫu câu: ô chỉnh sửa trực tiếp từng câu template và bấm Lưu để áp dụng ngay.

&#x20; - Biển số: đặt gọn trong khu vực cài đặt/quản lý để không làm rối màn hình chính.

\- \*\*Lưu trữ:\*\* Lưu tự động vào `localStorage` của trình duyệt trên thiết bị; có thể xuất/nhập file `.json` để chia sẻ mẫu cấu hình chuẩn hoặc chuyển sang máy khác.



\## 5. Tiêu chí kiểm tra bản v1

\- Chọn được biển số, địa điểm, mẫu câu và ra đúng văn bản ghép chuẩn để dán vào Google Chat.

\- Nút Copy hoạt động ổn định trên Safari (iPhone/iPad) và Chrome, có báo trạng thái đã copy.

\- Thêm/xóa địa điểm và sửa câu template lưu lại được sau khi tải lại trang (`reload`).

\- Giao diện dễ bấm trên màn hình điện thoại và có thể thêm ra Màn hình chính (Add to Home Screen).



