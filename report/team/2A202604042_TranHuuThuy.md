# Báo cáo cá nhân Day 22 OMS

- Họ tên **Trần Hữu Thủy**
- MSSV **2A202604042**
- **Nhóm Nhom4n, ca chiều (class-b)**

## Phần việc phụ trách

- **OMS Job 2:** Tôi vẽ box từ đầu trên năm ảnh `d22_wb06.jpg` đến `d22_wb10.jpg`, chọn đúng lớp và điền thuộc tính theo ảnh gốc.
- **Pose Job 2:** Tôi gán skeleton 17 điểm trên `d22_wb08.jpg`, `d22_wb09.jpg`, `d22_wb13.jpg` và `d22_wb20.jpg`. Tôi phân loại điểm theo mức quan sát được và đối chiếu mã ghế của skeleton với box OMS của cùng người.

## Đóng góp và kiểm chéo

- Tôi kiểm **Pose Job 1 của Đức** trên bốn ảnh `wb01`, `wb03`, `wb04` và `wb05`. Ở `wb03`, skeleton của người bên phải dùng `S3` trong khi box OMS của cùng người là `S5`. Tôi xác nhận lỗi và đề nghị sửa skeleton thành `S5`.
- Tôi kiểm **OMS Job 4 của Nam** trên `wb16`–`wb20`. Ở `wb17`, bản đối chiếu của Quang thiếu box `person` cho trẻ bên trái, nên tôi đề nghị giữ box của Nam. Ở `wb20`, tôi xác nhận box của trẻ bên phải cần đổi từ `S3` sang `S5`.
- Đức và Nam đã sửa các lỗi mã ghế được xác nhận ở `wb03` và `wb20`. Với phần OMS của tôi, Đức đối chiếu `wb08` và đồng ý giữ `age=child` và `can_review=true` cho người ở `S3`.

## Bằng chứng

- Bằng chứng lượt đầu trên nhánh của Thủy. [Bản OMS](https://github.com/LuuNhatNamm/K5-L23-Day22-Nhom4n-OMS/blob/218ff8d1814c8d4742725ba685faad51608088e5/export/before/oms_thuy.xml) · [Bản Pose](https://github.com/LuuNhatNamm/K5-L23-Day22-Nhom4n-OMS/blob/218ff8d1814c8d4742725ba685faad51608088e5/export/before/pose_thuy.xml)
- Các quyết định cuối cho `wb01`, `wb05`, `wb13` và `wb18` được ghi trong hồ sơ chung. [Review log](../../qc/review_log.csv) · [Báo cáo nhóm](group_report.md)
