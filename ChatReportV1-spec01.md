Mở dj-ope-report.html trong web browser

* Chọn số xe, đoàn xe có thể là 1 hay nhiều xe, khi nhiều xe thì chỉ cần 1 xe báo cáo nên dùng dấu ', ' giữa các số xe.
* Chọn địa điểm, ưu tiên thêm địa điểm vì mỗi chuyến xe thường đến địa điểm mới, nếu chọn trên danh sách các địa điểm cũ thì phải bố trí sao cho dễ chọn và dễ tìm.
* Chọn có hay không thông báo cho người điều phối.
* Chọn có hay không thêm địa điểm đến giữa hành trình
* Ấn nút Create sẽ tạo ra nhiều đoạn text.
* Vì mỗi lần thông báo chỉ cần copy-paste 1 đoạn text (bắt đầu bằng số xe)
* 1\. Nhớ lựa chọn lần trước (xe, địa điểm, mẫu cuối cùng). Tài xế gửi báo cáo liên tục nên đây là tính năng tiết kiệm thao tác nhất.
* 2\. Xóa có xác nhận hoặc nút Hoàn tác, vì bấm nhầm trên điện thoại rất dễ.
* 3\. Nút "Khôi phục mặc định" cho template và action.
* 4\. Đánh dấu đoạn đã copy (đổi màu nút) khi có nhiều đoạn, tránh dán trùng hoặc sót.
* 5\. Sửa xem trước chỉ áp dụng cho lần copy đó, không ghi đè template.
* 6\. Biển số: bàn phím số (inputmode="numeric"), đúng 4 chữ số, chặn trùng.
* 7\. Dán nhiều dòng thêm địa điểm: định dạng 1 dòng 1 địa điểm, có thể dùng Tên đầy đủ | Tên rút gọn.
* 8\. Tên rút gọn: nhắc (không chặn cứng) khi quá 8 ký tự. Tên tiếng Nhật đếm theo ký tự, không theo byte.
* 9\. Nút bấm cao tối thiểu 44px.
* 



\#Ví dụ 1

* Chọn 1 xe 4253
* Chọn thêm 2 địa điểm A và B
* Chọn có thông báo cho người điều phối.
* Nút Create sẽ tạo ra các đoạn text như sau (ví dụ 1 này sẽ tạo ra 7 đoạn text)



4253
Inspection started



4253
Inspection completed
Depart to A



4253
Arrived at A
Standing by
Connected to the dispatcher



4253
Passengers on board
Depart to B
Connected to the dispatcher



4253
Arrived at B
Passengers drop off
Forgotten nothing
Backing to DJ office
Connected to the dispatcher



4253
At DJ office
Gasoline (optional almost) 2/4 (optional 1/4 2/4  3/4 full)
Need (optional No need) car washing
Maintenance (optional Interior maintenance) started



4253
Maintenance (optional Interior maintenance) completed



\#Ví dụ 2

* Chọn 2 xe 4253 và 4079
* Chọn thêm 1 địa điểm A và chọn 1 địa điểm B từ danh sách cũ
* Chọn không có thông báo cho người điều phối.
* Lái xe 4253 sẽ là người thông báo chính cho tất cả các xe còn lại cho đến khi kết thúc nhiệm vụ tại điểm B (do các xe phải đi cùng nhau thành 1 đoàn). Sau đó khi trở về bãi xe (DJ office) các xe không bắt buộc phải đi về cùng nhau nên mỗi xe sẽ phải tự thông báo. Do đó bỏ qua các thông báo của các xe khác.
* Sau khi Create sẽ tạo ra các đoạn text như sau

4253, 4079
Inspection started

4253, 4079
Inspection completed
Depart to A

4253, 4079
Arrived at A
Standing by


4253, 4079
Passengers on board
Depart to B


4253, 4079
Arrived at B
Passengers drop off
Forgotten nothing
Backing to DJ office


4253
At DJ office
Gasoline (optional almost) 2/4 (optional 1/4 2/4  3/4 full)
Need (optional No need) car washing
Maintenance (optional Interior maintenance) started



4253
Maintenance (optional Interior maintenance) completed



\#Ví dụ 3

* Chọn 1 xe 4253
* Chọn thêm 1 địa điểm A
* Chọn không có thông báo cho người điều phối.
* Nút Create sẽ tạo ra các đoạn text như sau (ví dụ 3 này vẫn sẽ tạo ra 7 đoạn text, tạm coi như có thêm điểm B, sẽ sửa B bằng tay sau đó)



4253
Inspection started



4253
Inspection completed
Depart to A



4253
Arrived at A
Standing by or At the pick-up location


4253
Passengers on board
Depart to B


4253
Arrived at B
Passenger drop-off
Nothing forgotten 
Heading back to DJ office


4253
At DJ office
Gasoline (optional almost) 2/4 (optional 1/4 2/4  3/4 full)
Need (optional No need) car washing
Maintenance (optional Interior maintenance) started



4253
Maintenance (optional Interior maintenance) completed



