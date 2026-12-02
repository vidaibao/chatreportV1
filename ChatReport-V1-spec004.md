# ChatReport-V1-spec004.md

Bản hiện hành. Thay thế `ChatReportV1.md`, `ChatReportV1-spec01.md`, `ChatReport-V1-spec002.md` và `ChatReport-V1-spec003.md` (các file cũ chỉ để tham khảo, không dùng để code).
Mục ghi **\[Đề xuất]** là đề xuất kỹ thuật chưa được chủ dự án xác nhận riêng. Các quyết định đã chốt nằm ở mục 11.

## 1\. Tổng quan và người dùng

* **Ứng dụng:** Web app một file HTML (`dj-ope-report.html`) tạo văn bản báo cáo hành trình để copy và dán vào Google Chat. Chạy trên trình duyệt (Safari, Chrome trên điện thoại), không backend, không cần cài qua cửa hàng ứng dụng.
* **Người dùng chính:** Tài xế hoặc nhân viên điều phối cần gửi cập nhật trạng thái hành trình liên tục và nhanh.
* **Luồng cốt lõi:** Chọn xe (1 hoặc nhiều) + chọn/thêm địa điểm + chọn có/không thông báo coordinator -> xem tóm tắt xác nhận -> bấm **Create** -> app sinh các đoạn text theo thứ tự hành trình -> mỗi lần copy 1 đoạn (bắt đầu bằng số xe) và dán vào Google Chat.
* **Ngôn ngữ:** giao diện app và văn bản báo cáo đều **tiếng Anh**. Không làm đa ngôn ngữ (mục 9).

## 2\. Phạm vi

**Làm trong v1**

* Quản lý biển số xe (4 chữ số): thêm, xóa.
* Chọn 1 hoặc nhiều xe trong một chuyến (đoàn xe).
* Địa điểm: ưu tiên thêm mới nhanh; chọn lại từ danh sách cũ; thêm/xóa; dán nhiều dòng; tên rút gọn. Chọn n ≥ 1 địa điểm bất kỳ.
* Sinh chuỗi đoạn text theo các bước cố định của hành trình (mục 4).
* Nút Copy 1 chạm cho từng đoạn, có thông báo đã copy.
* Template của từng đoạn sửa được, lưu ngay, có nút khôi phục mặc định.
* Lưu tự động bằng `localStorage`; xuất/nhập cấu hình JSON.

**Để giai đoạn sau (không làm ở v1)**

* Dùng offline (service worker, file `sw.js`).
* Giao diện hoặc báo cáo tiếng Nhật (nếu cần thì tạo app mới tương tự, xem mục 9).
* Đồng bộ thời gian thực nhiều người dùng qua máy chủ/CSDL.
* Tự gửi vào Google Chat qua webhook/API.
* Phân quyền phức tạp, quản lý tour nhiều chặng tự động.
* Xe trong đoàn tách ra giữa chuyến.
* Điểm dừng giữa hành trình do app sinh (v1 người dùng tự thêm bằng tay vào đoạn text).
* Sửa lộ trình sau khi đã bấm Create.
* Giờ (`{time}`) trong báo cáo.

## 3\. Mô hình dữ liệu

* **`schemaVersion`:** số phiên bản cấu trúc dữ liệu lưu trong `localStorage`, để lần sau đổi biến/template còn chuyển đổi được dữ liệu cũ. **\[Đề xuất]**
* **`vehicles`:** danh sách chuỗi đúng 4 chữ số (ví dụ `"4253"`, `"4079"`). Không trùng.
* **`locations`:** danh sách địa điểm, thêm/xóa thường xuyên. Mỗi mục:

  * `full\_name`: tên đầy đủ.
  * `short\_name`: tên rút gọn dùng trong câu báo cáo. Khuyến nghị tối đa 8 ký tự khi tên đầy đủ dài hơn 8 ký tự. Tên Nhật đếm theo ký tự, không theo byte.
  * Câu báo cáo dùng `short\_name` nếu có, không thì `full\_name`.
* **`templates`:** **7 template theo đoạn** (mục 5), mỗi template nhiều dòng, kèm 1 chuỗi `coordinator\_line` dùng chung. Biến giữ chỗ:

|Biến|Giá trị|
|-|-|
|`{plate}`|Biển số: cả đoàn (đoạn 1 đến đoạn đến điểm trả) hoặc chỉ xe báo cáo chính (2 đoạn cuối)|
|`{place}`|Địa điểm của đoạn|
|`{next\_place}`|Địa điểm kế tiếp|
|`{fuel}`|`1/4`, `2/4`, `3/4`, `Full`; thêm `almost ` phía trước nếu bật công tắc (ví dụ `almost 2/4`, `almost full`)|
|`{carwash}`|`Car wash needed` hoặc `Car wash not needed`|
|`{maintenance}`|`Maintenance` hoặc `Interior maintenance`; dùng chung cho đoạn "started" và "completed"|

  Giá trị của `{fuel}`, `{carwash}`, `{maintenance}` là hằng số trong code, không sửa được qua template. Muốn đổi chữ các giá trị này phải sửa code.

* **`trip` (chuyến đang chạy):** xe đã chọn (thứ tự quan trọng, xe đầu là xe báo cáo chính), lộ trình địa điểm theo thứ tự (cố định sau khi Create; mỗi mục có cờ `isPlaceholder` cho điểm `B` giữ chỗ), cờ thông báo coordinator, các lựa chọn xăng/rửa xe/bảo dưỡng, danh sách đoạn đã sinh, bản sửa tay của từng đoạn (nếu có) và đoạn nào đã copy. **\[Đề xuất]**
* **`lastSelection`:** lựa chọn lần trước (xe, địa điểm, cờ coordinator).

## 4\. Quy tắc sinh chuỗi đoạn text

Chọn nhiều xe thì nối biển số bằng `, ` (ví dụ `4253, 4079`). **Xe đầu tiên là xe báo cáo chính** (đổi thứ tự bằng nút ↑↓ trước khi Create); chỉ cần 1 xe báo cáo cho cả đoàn.

Với n ≥ 2 địa điểm, số đoạn = **2n + 3** (n=2 ra 7 đoạn, khớp ví dụ 1 và 2). Chọn 1 địa điểm thì app coi như n=2 với điểm cuối là `B` giữ chỗ, vẫn ra 7 đoạn.

|#|Đoạn (template)|Biển số|Dòng coordinator (nếu bật)|
|-|-|-|-|
|1|`inspection\_start`|cả đoàn|không|
|2|`inspection\_done` + Departing for L1|cả đoàn|không|
|lặp|`arrive\_pickup`: Arrived at Li + Standing by|cả đoàn|có|
|lặp|`onboard\_depart`: Passengers on board + Departing for L(i+1)|cả đoàn|có|
|cuối|`arrive\_dropoff`: Arrived at Ln + Passengers dropped off + Nothing was forgotten + Returning to DJ office|cả đoàn|có|
|+1|`at\_office`: At DJ office + Gasoline + Car wash + Maintenance started|chỉ xe báo cáo chính|không|
|+2|`maintenance\_done`: Maintenance completed|chỉ xe báo cáo chính|không|

Quy ước đã chốt:

* **Điểm cuối là điểm trả khách.** Các điểm trước điểm cuối là điểm đón (Arrived + Standing by).
* **Không có tùy chọn "thêm địa điểm giữa hành trình".** Cần điểm dừng giữa chuyến thì người dùng tự thêm bằng tay: sửa trong ô xem trước trước khi copy (sửa chỉ áp dụng cho lần copy đó).
* **Chỉ chọn 1 địa điểm A:** sinh như có thêm điểm B; người dùng sửa `B` bằng tay trong ô xem trước (ví dụ 3).
* **Nhiều xe:** đến DJ office các xe không bắt buộc về cùng nhau, nên mỗi xe tự thông báo. App chỉ sinh đoạn +1 và +2 cho xe báo cáo chính; các xe còn lại tự tạo chuyến riêng trên máy của mình (chỉ chọn biển số của mình).
* **Dòng coordinator:** bật thì thêm `coordinator\_line` (mặc định `Connected to the coordinator`) ở cuối đoạn thuộc 3 loại `arrive\_pickup`, `onboard\_depart`, `arrive\_dropoff`; tắt thì không thêm gì.
* **Không sửa lộ trình giữa chuyến.** Sau khi Create, danh sách xe, thứ tự xe và địa điểm bị khóa. Muốn đổi thì tạo chuyến mới (có xác nhận, vì các đoạn đã copy sẽ mất).
* **Không có giờ** trong báo cáo, không có biến `{time}`.

Hành vi trên màn hình đoạn text **\[Đề xuất]**:

* **Xác nhận trước khi Create:** hiện màn tóm tắt gồm xe (xe báo cáo chính ghi rõ), lộ trình, có/không coordinator. Có nút quay lại sửa.
* **Điểm `B` giữ chỗ:** đoạn nào còn chữ giữ chỗ chưa sửa thì viền vàng và hiện cảnh báo khi bấm Copy (cảnh báo, không chặn). Nhận biết bằng cờ `isPlaceholder` và việc đoạn chưa bị sửa tay, không quét chữ `B` trong text.
* **Copy tùy ý thứ tự:** không khóa thứ tự; chỉ tô sáng đoạn kế tiếp chưa copy, đoạn đã copy đổi màu.
* **Bản sửa tay được lưu** trong `trip` cho tới khi đoạn được copy; reload không làm mất. Template gốc không đổi.
* **Đổi tùy chọn (xăng, rửa xe, bảo dưỡng) sau khi đã sửa tay** đoạn đó: hỏi xác nhận bỏ bản sửa tay rồi sinh lại.
* **Kết thúc chuyến:** copy xong đoạn cuối thì hiện nút "New trip". Luôn có nút "Cancel trip" (có xác nhận) để không bị kẹt chuyến cũ trong `localStorage`.

Phần chọn nhanh trên đoạn `at\_office` (text đổi theo trước khi copy):

* Gasoline: `1/4`, `2/4` (mặc định), `3/4`, `Full`; có công tắc `almost`.
* Car wash: `Car wash needed` (mặc định) hoặc `Car wash not needed`.
* Maintenance: mặc định `Maintenance`; tùy chọn `Interior maintenance` (áp dụng cho cả `at\_office` và `maintenance\_done`).

## 5\. Câu chữ chuẩn và template mặc định (tiếng Anh đúng ngữ pháp)

Template vẫn sửa được và có nút khôi phục mặc định. Mỗi đoạn bắt đầu bằng `{plate}` rồi xuống dòng.

|Template|Nội dung mặc định|
|-|-|
|`inspection\_start`|`{plate}` / `Inspection started`|
|`inspection\_done`|`{plate}` / `Inspection completed` / `Departing for {place}`|
|`arrive\_pickup`|`{plate}` / `Arrived at {place}` / `Standing by`|
|`onboard\_depart`|`{plate}` / `Passengers on board` / `Departing for {next\_place}`|
|`arrive\_dropoff`|`{plate}` / `Arrived at {place}` / `Passengers dropped off` / `Nothing was forgotten` / `Returning to DJ office`|
|`at\_office`|`{plate}` / `At DJ office` / `Gasoline: {fuel}` / `{carwash}` / `{maintenance} started`|
|`maintenance\_done`|`{plate}` / `{maintenance} completed`|
|`coordinator\_line`|`Connected to the coordinator`|

## 6\. Ví dụ chuẩn

**Ví dụ 1:** 1 xe 4253, thêm 2 địa điểm A và B, có thông báo coordinator -> 7 đoạn.

```
4253
Inspection started

4253
Inspection completed
Departing for A

4253
Arrived at A
Standing by
Connected to the coordinator

4253
Passengers on board
Departing for B
Connected to the coordinator

4253
Arrived at B
Passengers dropped off
Nothing was forgotten
Returning to DJ office
Connected to the coordinator

4253
At DJ office
Gasoline: 2/4
Car wash needed
Maintenance started

4253
Maintenance completed
```

**Ví dụ 2:** 2 xe 4253 và 4079, thêm A, chọn B từ danh sách cũ, không thông báo coordinator -> 7 đoạn. Hai đoạn cuối chỉ ra cho 4253.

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

**Ví dụ 3:** 1 xe 4253, thêm 1 địa điểm A, không thông báo coordinator -> vẫn 7 đoạn, giống ví dụ 2 nhưng chỉ có 1 xe và điểm cuối là `B` giữ chỗ (người dùng sửa tay).

## 7\. Giao diện và thao tác

* **Địa điểm:** ô thêm mới đặt trên cùng. Danh sách cũ phải dễ tìm, dễ chọn (có ô tìm kiếm, mục dùng gần nhất lên đầu). Thêm nhanh, xóa từng mục, dán nhiều dòng theo dạng 1 dòng 1 địa điểm, có thể dùng `Tên đầy đủ | Tên rút gọn`. Cho phép địa điểm lặp lại trong một lộ trình (ví dụ A -> B -> A). **\[Đề xuất]**
* **Biển số:** đặt gọn trong khu vực cài đặt/quản lý để không rối màn hình chính; bàn phím số (`inputmode="numeric"`), đúng 4 chữ số, chặn trùng.
* **Template:** ô chỉnh sửa trực tiếp từng template, bấm Lưu để áp dụng ngay. Dùng textarea xuống dòng thật; khi nhập từ JSON cũ có `\\n` thì tự đổi thành xuống dòng. Cảnh báo khi lưu nếu template thiếu `{plate}` hoặc có biến lạ (ví dụ `{plce}`). **\[Đề xuất]**
* **Xem trước:** cho sửa nhanh trước khi copy; sửa chỉ áp dụng cho lần copy đó, không ghi đè template.
* **Tên rút gọn:** nhắc (không chặn cứng) khi quá 8 ký tự.

## 8\. Tính năng tiết kiệm thao tác (đưa vào v1)

1. Nhớ lựa chọn lần trước (xe, địa điểm, cờ coordinator).
2. Xóa có xác nhận (xe, địa điểm, hủy chuyến). **\[Đề xuất: chọn xác nhận, không làm Hoàn tác để giữ đơn giản]**
3. Nút "Khôi phục mặc định" cho template.
4. Đánh dấu đoạn đã copy (đổi màu nút), tô sáng đoạn kế tiếp.
5. Sửa xem trước chỉ áp dụng cho lần copy đó.
6. Biển số: bàn phím số, đúng 4 chữ số, chặn trùng.
7. Dán nhiều dòng để thêm địa điểm.
8. Nhắc khi tên rút gọn quá 8 ký tự.
9. Nút bấm cao tối thiểu 44px.

## 9\. Ngôn ngữ

* Giao diện app và văn bản báo cáo đều tiếng Anh. Chữ giao diện viết trực tiếp trong HTML, không có cơ chế đa ngôn ngữ.
* Template báo cáo sửa được trong app (mục 7), nên đổi câu chữ báo cáo thông thường không cần sửa code. Riêng giá trị `{fuel}`, `{carwash}`, `{maintenance}` và chữ giao diện là hằng số trong code.
* Nếu cần bản tiếng Nhật và việc đổi chữ quá lớn, sẽ **tạo một app mới tương tự** bằng tiếng Nhật, không thêm công tắc ngôn ngữ vào app này.

## 10\. Lưu trữ, triển khai và tiêu chí kiểm tra

**Lưu trữ**

* `localStorage` tự động: danh sách xe, địa điểm, template, lựa chọn lần trước, chuyến đang chạy (đoạn nào đã copy, bản sửa tay), `schemaVersion`. **\[Đề xuất: bắt buộc, vì chuyến kéo dài nhiều giờ]**
* Xuất/nhập `.json`. Nhập phải kiểm tra cấu trúc và hỏi "Ghi đè hay gộp". Có nút Xuất nổi bật vì Safari có thể xóa dữ liệu web nếu lâu không dùng. File xuất gồm cấu hình (xe, địa điểm, template, lựa chọn lần trước), không gồm chuyến đang chạy. **\[Đề xuất]**
* Lưu ý iOS: bản mở trong Safari và bản Add to Home Screen dùng vùng lưu trữ riêng, dữ liệu nhập ở bên này không thấy ở bên kia. Cách làm: Add to Home Screen trước rồi mới nhập dữ liệu, hoặc chuyển bằng xuất/nhập JSON. **\[Đề xuất: ghi vào hướng dẫn trong app]**

**Triển khai**

* `file://` trên iPhone hầu như không dùng được ổn định (clipboard, localStorage).
* **\[Đề xuất]** Một file HTML duy nhất, không thư viện, host miễn phí qua GitHub Pages hoặc Cloudflare Pages (HTTPS). Giữ tên `dj-ope-report.html`. Không nhúng dữ liệu thật (biển số, địa điểm) vào file.
* Nút Copy: dùng `navigator.clipboard`, dự phòng `execCommand('copy')` qua textarea ẩn. **\[Đề xuất]**
* Thêm meta `apple-mobile-web-app-capable`, `viewport-fit=cover` và icon nhúng sẵn. **\[Đề xuất]**
* **Không offline ở v1:** không có service worker. Giữ ràng buộc không tải tài nguyên ngoài (font, thư viện, ảnh) để sau này thêm `sw.js` không phải sửa app.

**Tiêu chí kiểm tra v1**

* Chọn xe, địa điểm, tùy chọn coordinator; bấm Create ra đúng chuỗi như các ví dụ ở mục 6.
* Nút Copy chạy ổn trên Safari (iPhone/iPad) và Chrome, có báo trạng thái đã copy.
* Thêm/xóa địa điểm, sửa template, chuyến đang chạy (kể cả bản sửa tay) vẫn còn sau khi reload.
* Đoạn còn điểm `B` giữ chỗ chưa sửa có cảnh báo khi Copy.
* Giao diện dễ bấm trên điện thoại, thêm được vào Màn hình chính.

## 11\. Các quyết định đã chốt

|#|Vấn đề|Quyết định|
|-|-|-|
|1|Thêm địa điểm giữa hành trình|Không có tùy chọn; người dùng tự thêm bằng tay. Điểm cuối là điểm trả khách|
|2|Chỉ 1 địa điểm|Sinh 7 đoạn như có điểm `B` giữ chỗ, sửa tay. Công thức 2n + 3 áp dụng cho n ≥ 2|
|3|Câu chữ báo cáo|Tiếng Anh đúng ngữ pháp (mục 5)|
|4|Thứ tự xe|Xe đầu là xe báo cáo chính; đổi thứ tự bằng nút ↑↓|
|5|Giờ `{time}`|Không thêm|
|6|Sửa lộ trình giữa chuyến|Không hỗ trợ; muốn đổi thì tạo chuyến mới|
|7|Câu có lỗi ngữ pháp|Sửa theo mục 5|
|8|Biến cho đoạn về bãi|Thêm `{fuel}`, `{carwash}`, `{maintenance}`; `Interior maintenance` áp dụng cho cả "started" và "completed"|
|9|Template theo câu hay theo đoạn|7 template theo đoạn, mỗi template nhiều dòng; dòng coordinator là chuỗi riêng|
|10|Rủi ro khi dùng thật|Xử lý như mục 4: xác nhận trước Create, cảnh báo `B` giữ chỗ, nút New trip/Cancel trip, lưu bản sửa tay, copy tùy ý thứ tự|
|11|Số địa điểm|Chọn n ≥ 1 bất kỳ; mọi điểm trừ điểm cuối là điểm đón|
|12|Ngôn ngữ|Chỉ tiếng Anh (giao diện và báo cáo). Cần tiếng Nhật thì tạo app mới, không thêm đa ngôn ngữ|
|13|Offline|Không làm ở v1|
|14|Chữ `dispatcher`|Đổi thành `coordinator` (dòng báo cáo `Connected to the coordinator`, tên `coordinator\_line`)|

## 12\. Điểm chưa chốt

Không còn điểm mở trước khi code.

## 13\. Lịch sử

* spec002: gộp `ChatReportV1.md` + `ChatReportV1-spec01.md`; chốt 7 quyết định (bỏ tùy chọn điểm giữa, khóa lộ trình, bỏ giờ, chuẩn hóa tiếng Anh, xe báo cáo chính là xe đầu).
* spec003: thêm biến `{fuel}`, `{carwash}`, `{maintenance}`; 7 template theo đoạn; sửa công thức n=1; thêm hành vi màn hình đoạn text; thêm `schemaVersion`; thêm mục i18n; ghi chú lưu trữ iOS.
* spec004: bỏ i18n (chỉ tiếng Anh, cần tiếng Nhật thì tạo app mới); chốt không offline ở v1; đổi `dispatcher` thành `coordinator`; bỏ mục điểm chưa chốt.

