# Báo cáo cá nhân Day 22 OMS

Lưu Nhật Nam · MSSV 2A202603243 · Nhóm Nhom4n · Level 2, ca chiều (`class-b`)

## Phần việc phụ trách

Nhóm trưởng: phụ trách sửa prelabel OMS cho 5 ảnh từ `d22_wb16.jpg` đến `d22_wb20.jpg` trong CVAT job #68. Kiểm lớp, biên box, mã ghế, tuổi, dây an toàn và cờ che khuất theo guideline. Bản xuất cuối của phần này có 13 box. Checker báo 0 lỗi và ghi nhận 3 box trẻ đã bật `can_review` ở `wb17`, `wb18` và `wb20`.

## Đóng góp và kiểm chéo

- Kiểm chéo OMS của Quang trên `wb11`–`wb15`, dùng bản gán độc lập của Đức để đối chiếu thêm ở `wb11`, `wb13` và `wb15`. Ghi 5 mục cần xem lại, gồm cờ `occluded` ở `wb11` và `wb12`, cùng thuộc tính `belt` ở `wb12` và `wb14`.
- Kiểm chéo Pose của Thủy trên `wb08`, `wb09`, `wb13` và `wb20`. Ở lượt đầu của `wb13`, bản của Thủy có 0 skeleton và bản gán độc lập của Quang có 1 skeleton. Sau khi rà ảnh gốc, nhóm xếp ca này ngoài phạm vi Pose vì vùng đầu quá tối. Sáu ghi chú kiểm chéo đã chốt gồm 5 `fixed` và 1 `ignored`.
- Ca đã xử lý là `d22_wb20.jpg`. Thủy phát hiện box trẻ bên phải ảnh mang `seat=S3`. Em đối chiếu vị trí ngồi và box `child_seat` tương ứng, rồi đổi box `person` sang `seat=S5` và giữ `can_review=true`. Thay đổi này có trong XML `after`.

## Bằng chứng

- Job OMS #68, 5 ảnh `wb16`–`wb20`. Đối chiếu `d22_wb20.jpg` để thấy thuộc tính `seat` của box `person` đổi từ `S3` sang `S5`. [XML trước review](https://github.com/LuuNhatNamm/K5-L23-Day22-Nhom4n-OMS/blob/97230ab9f45c4e6e839fd3e2485585269e0fc6b0/review/before/oms-job68-wb16-wb20.xml) · [XML sau review](https://github.com/LuuNhatNamm/K5-L23-Day22-Nhom4n-OMS/blob/3171f8f25c96a8ad8c08430677578f4d99c9c7ab/review/after/oms-job68-wb16-wb20.xml)
- Các ghi chú ở CVAT job #71 và #73 có mã issue và kết luận cuối. [Review log chung](../../qc/review_log.csv)
