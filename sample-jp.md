## 6\. Ví dụ chuẩn tiếng Nhật

Create >> 作成


**Ví dụ 1:** 1 xe 4253, thêm 2 địa điểm A và B, có thông báo coordinator -> 7 đoạn. Phần trong ngoặc đơn () là tiếng anh tương đương

```
4253
日常点検開始（Inspection started）

4253
日常点検完了
Aへ向かいます

4253
Aに到着
待機する
ハンドリング者に報告済み

4253
お客様乗車（Passengers on board）
Bへ向かいます（Departing for B）
ハンドリング者に報告済み（Connected to the coordinator）

4253
Bに到着（Arrived at B）
お客様下車（Passengers dropped off）
忘れ物なし（Nothing was forgotten）
営業所に戻ります（Returning to DJ office）
ハンドリング者に報告済み（Connected to the coordinator）

4253
帰庫（At DJ office）
ガス：　２／４（Gasoline: 2/4）
（不）要洗車（Car wash needed）
メンテナンス入ります（Maintenance started）

4253
（車内）メンテナンス完了（Maintenance completed）
```

**Ví dụ 2:** 2 xe 4253 và 4079, thêm A, chọn B từ danh sách cũ, không thông báo coordinator -> 7 đoạn. Hai đoạn cuối chỉ ra cho 4253.

```
4253, 4079
日常点検開始（Inspection started）

4253, 4079
日常点検完了（Inspection completed）
Aへ向かいます（Departing for A）

4253, 4079
Aに到着（Arrived at A）
待機する（Standing by）


4253, 4079
お客様乗車（Passengers on board）
Bへ向かいます（Departing for B）

4253, 4079
Bに到着（Arrived at B）
お客様下車（Passengers dropped off）
忘れ物なし（Nothing was forgotten）
営業所に戻ります（Returning to DJ office）

4253
帰庫（At DJ office）
ガス：　３／４（Gasoline: 3/4）
不要洗車（Car wash not needed）
メンテナンス入ります（Maintenance started）

4253
車内メンテナンス完了（Maintenance interior completed）
```



