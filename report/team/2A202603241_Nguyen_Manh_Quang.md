# Báo cáo cá nhân Day 22 OMS

## Phần việc phụ trách

Theo phân công trong hướng dẫn lab, Thành viên 4 phụ trách OMS job 3 trên `wb11`–`wb15`, sửa box prelabel; gán OMS độc lập trên `wb08` và `wb17`; và gán pose độc lập trên `wb08`, `wb13` và `wb20`. Hai lượt gán độc lập được thực hiện từ JPEG gốc trong task riêng trước khi đối chiếu với bản của người gán thứ nhất.

## Đóng góp và kiểm chéo

Review log ghi nhận 13 lượt kiểm tra chéo trên sáu ảnh: `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg`, `d22_wb05.jpg`, `d22_wb13.jpg` và `d22_wb15.jpg`.

- Xác nhận nhãn `age=child` và `can_review=true` phù hợp với người nhỏ ngồi ghế trẻ trong `d22_wb04.jpg`, `d22_wb05.jpg`, `d22_wb13.jpg` và `d22_wb15.jpg`.
- Kiểm tra bằng chứng dây an toàn trong bốn ảnh trên; do không thấy rõ dây vai hoặc dây hông đã cài trong vùng quan sát, xác nhận nhãn `belt=not_fastened` theo bằng chứng ảnh.
- Với `d22_wb13.jpg`, xác nhận `child_seat` ở ghế S3 và giữ vật rời phía phải ở lớp `item` tại S5, không gộp bộ phận cố định của xe vào box.
- Kiểm tra phạm vi pose ở `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg` và `d22_wb05.jpg`; xác nhận skeleton person và ghế tương ứng phù hợp, checker không báo lỗi pose.

Các mục kiểm tra trong review log đều có trạng thái `confirmed`; log không ghi nhận bất đồng cần xử lý thêm.

## Bằng chứng

- `qc/review_log.csv`: lý do và trạng thái cho từng lượt kiểm tra của Thành viên 4.
- Ảnh đã kiểm: `d22_wb01.jpg`, `d22_wb03.jpg`, `d22_wb04.jpg`, `d22_wb05.jpg`, `d22_wb13.jpg`, `d22_wb15.jpg`.
