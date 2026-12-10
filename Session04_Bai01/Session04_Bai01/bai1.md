# Bài 1: Tìm phần còn thiếu trong một yêu cầu

Họ tên: Đặng Thanh Bình
Lớp: CNTT2

Đọc `YEU_CAU_nhap.md` rồi điền vào hai phần dưới. Bài này chủ yếu là đọc và viết.

**Trong thư mục này:** `VI_DU_KHUNG_TOT.md` (một khung tốt cho lệnh khác, xem trước khi viết), `todo.js` và `HOP_DONG.md` (app Todo hiện tại, để bạn chạy thử cho biết app in ra gì), `kiem_khung.js` (công cụ kiểm hình thức khung).

**Chạy thử app (không bắt buộc, giúp bạn viết đúng định dạng):** mở terminal trong thư mục này và gõ:
```
node todo.js add "Đặt phòng họp"
node todo.js list
node todo.js done 1
node todo.js list
```

## Phần A. Chấm bốn phần của bản nháp

Với mỗi phần, đánh dấu Đạt hoặc Chưa đạt, và viết **một câu** giải thích: nếu giao đúng bản nháp này cho agent thì agent sẽ phải đoán điều gì?

| Phần | Đạt / Chưa đạt | Agent sẽ phải đoán điều gì? |
|---|---|---|
| Mục tiêu | Chưa đạt | Agent phải đoán lệnh `count` đếm tổng số việc, số việc đã xong hay số việc chưa xong, và phải in kết quả theo mẫu câu nào. |
| Bối cảnh | Chưa đạt | Agent phải đoán tệp chạy chính tên là gì, cách gọi lệnh và phiên bản Node ra sao, app hiện có sẵn những lệnh nào và dữ liệu được lưu ở tệp nào. |
| Ràng buộc | Chưa đạt | Agent phải đoán phạm vi được phép sửa (chỉ sửa `todo.js` hay nhiều tệp), có được cài gói npm ngoài, ghi đè `todos.json` hay thay đổi ba lệnh cũ `add`, `list`, `done` hay không. |
| Tiêu chí hoàn thành | Chưa đạt | Agent phải đoán cần chạy những lệnh cụ thể nào và đầu ra mong đợi ra sao (khi còn việc chưa xong, khi chưa có việc hoặc đã xong hết, kiểm tra không ghi đè dữ liệu và giữ nguyên ba lệnh cũ) để xác nhận đạt yêu cầu. |

## Phần B. Viết lại thành bản đủ bốn phần

Dùng mục "Thông tin thêm" trong `YEU_CAU_nhap.md`. Giữ đúng bốn nhãn đầu dòng. Phần Tiêu chí hoàn thành viết từ 3 đến 5 gạch đầu dòng, mỗi gạch kiểm được bằng một lệnh cụ thể và nêu kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `count` vào app Todo, in ra số việc chưa xong theo đúng mẫu `Còn <số> việc chưa xong.` (ví dụ: `Còn 3 việc chưa xong.`).

Bối cảnh: App Todo chạy bằng Node 22 trong terminal theo cú pháp `node todo.js <lệnh>`. Tệp chính là `todo.js` ở thư mục gốc, hiện có sẵn ba lệnh `add`, `list`, `done` hoạt động theo `HOP_DONG.md`. Dữ liệu công việc được lưu trong tệp `todos.json` cùng thư mục với `todo.js` (khi chưa có tệp thì coi như chưa có việc nào).

Ràng buộc: Chỉ sửa tệp `todo.js`. Chỉ dùng mô-đun có sẵn của Node, không cài thêm gói npm. Không thay đổi định dạng lưu của `todos.json`. Lệnh `count` chỉ đọc dữ liệu, không được tạo mới hay ghi đè `todos.json`. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.

Tiêu chí hoàn thành:
- Khi chưa có việc nào (chưa có `todos.json` hoặc danh sách việc rỗng): chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.` và thoát mã 0.
- Có 3 việc chưa xong và 1 việc đã xong (sau khi thêm 4 việc bằng `node todo.js add` và hoàn thành 1 việc bằng `node todo.js done 1`): chạy `node todo.js count` in đúng `Còn 3 việc chưa xong.` và thoát mã 0.
- Khi mọi việc đều đã xong (thêm 1 việc bằng `node todo.js add "Đặt phòng họp"`, chạy `node todo.js done 1`): chạy `node todo.js count` in đúng `Còn 0 việc chưa xong.` và thoát mã 0.
- Trước và sau khi chạy `node todo.js count`, nội dung tệp `todos.json` giữ nguyên không đổi (và nếu ban đầu chưa có `todos.json` thì không tự tạo tệp mới).
- Ba lệnh cũ giữ nguyên như trước: chạy `node todo.js add "Đặt phòng họp"` in `Đã thêm #1: Đặt phòng họp`, chạy `node todo.js list` in `#1 [ ] Đặt phòng họp`, chạy `node todo.js done 1` in `Đã xong #1: Đặt phòng họp`.
```

## Tự kiểm trước khi nộp

- [x] Chạy `node kiem_khung.js bai1.md 3 5`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [x] Có đủ bốn nhãn, đúng thứ tự.
- [x] Mục tiêu chỉ nói một việc.
- [x] Ràng buộc nói rõ cái gì không được đụng tới.
- [x] Mỗi gạch ở Tiêu chí hoàn thành đọc xong biết ngay gõ lệnh gì, thấy gì thì đạt.
