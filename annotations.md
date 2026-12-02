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

