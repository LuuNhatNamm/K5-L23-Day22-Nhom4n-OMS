# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm Nhom4n làm lab Level 2, ca chiều, với gói `class-b-student.zip`. Bộ bài gồm 20 ảnh `d22_wb01.jpg`–`d22_wb20.jpg` kích thước 960 × 640 px. Tám ảnh có yêu cầu Pose là `wb01`, `wb03`, `wb04`, `wb05`, `wb08`, `wb09`, `wb13` và `wb20`. [Manifest ca chiều](../../qc/pack_manifest.jsonl)

Camera nhìn hàng ghế sau Renault Zoe. `S3` nằm bên trái ảnh, `S4` ở giữa và `S5` bên phải. Nhóm xác định ghế theo vị trí hông trên bệ ghế. Hai ghế hàng trước `S1` và `S2` ngoài góc nhìn. Ảnh là render SVIRO của DFKI, theo giấy phép CC BY-NC-SA 4.0. Nhóm lưu JPEG và prelabel của lớp trên máy. [Seat map](../../config/seat_maps/zoe_rear.json) · [Giấy phép SVIRO](../../data/licenses/SVIRO.md)

## Before/after và ca khó

| Chỉ số | Before | After |
|---|---:|---:|
| Ảnh OMS | 20 | 20 |
| Box OMS | 41 | 40 |
| Ảnh Pose | 8 | 8 |
| Skeleton Pose | 9 | 8 |
| Lỗi schema và hình học từ checker | 0 | 0 |
| Cảnh báo review từ checker | 8 | 8 |

- `wb03` và `wb20` có lệch mã ghế giữa OMS và Pose ở bản đầu. Skeleton bên phải ở `wb03` và box trẻ bên phải ở `wb20` đã đổi `S3` sang `S5`. Các skeleton trong bản cuối đều có box `person` cùng ảnh, cùng ghế.
- `wb13` có bất đồng giữa bản Pose chính và bản gán độc lập. Khi phóng to và tăng sáng ảnh, vùng đầu trẻ ở `S3` vẫn quá tối để định vị mũi, mắt hoặc tai có căn cứ. Nhóm chốt ca ngoài phạm vi Pose và giữ box OMS của trẻ. `wb01` cũng ngoài phạm vi Pose vì vùng mặt và gối quá tối. Hai ảnh vẫn có mặt trong XML Pose theo manifest.
- `wb05` có tay xách che ngang mặt. Nhóm dùng biên trán và phần mặt còn thấy để đặt mốc mũi ở trạng thái `occluded`, giữ ID 2–5 ở `outside` và bật `occluded` cho box người ở `S3`.
- Ở `wb02`, box `item` S3 b1 khoanh phần đệm ghế cố định đang được chiếu sáng nên đã được bỏ ở bản cuối. Ở `wb15`, người lớn `S3` cúi ra mép trái, vùng trước vai–hông bị khuất nên nhãn `belt` đổi từ `not_fastened` sang `unknown`.

[OMS before](../../exports/before/oms.xml) · [Pose before](../../exports/before/pose.xml) · [OMS after](../../exports/after/oms.xml) · [Pose after](../../exports/after/pose.xml)

## QC và quyết định bàn giao

Phiếu QC hoàn tất 8/8 mục. Review log có 28 ghi chú, gồm 11 `fixed`, 15 `confirmed` và 2 `ignored`. Cả hai ghi chú `ignored` đều có lý do theo ảnh gốc. Tám cảnh báo của checker ở bản `after` là `R_PENDING` trên các box trẻ đã bật `can_review=true`. [Phiếu QC](../../qc/qc_form.csv) · [Review log](../../qc/review_log.csv)

**Đề xuất bàn giao hiện tại — Hold, chờ Coach đối chiếu.** Hồ sơ đã có đủ bốn báo cáo cá nhân khớp với `TEAM.md`. Lệnh `verify-submission` đã qua kiểm tra định dạng và schema của bản cuối. Nhóm chờ kết quả về tỷ lệ lỗi box và độ chính xác thuộc tính để đối chiếu ngưỡng Release theo rubric. [Rubric bàn giao](../../RUBRIC.md#release-hold-và-rework)

## Phân công và lệnh chạy lại

| Thành viên | Phần việc và kiểm chéo |
|---|---|
| Lưu Nhật Nam | OMS `wb16`–`wb20`. Kiểm chéo OMS `wb11`–`wb15` và Pose của Thủy. Tổng hợp XML, QC và hồ sơ nhóm. |
| Lê Hoàng Đức | OMS `wb01`–`wb05`, Pose `wb01`, `wb03`, `wb04`, `wb05`. Gán OMS độc lập trên `wb11`, `wb13`, `wb15` và kiểm chéo OMS của Thủy. |
| Trần Hữu Thủy | OMS `wb06`–`wb10`, Pose `wb08`, `wb09`, `wb13`, `wb20`. Kiểm chéo OMS của Nam và Pose của Đức. |
| Nguyễn Mạnh Quang | OMS `wb11`–`wb15`. Gán OMS độc lập trên `wb08`, `wb17` và Pose độc lập trên `wb08`, `wb13`, `wb20`. Kiểm chéo OMS của Đức. |

[Phân công chính thức](../../TEAM.md)

Chạy tại gốc repo sau khi cài môi trường Python và gói `class-b` để có `work/images.jsonl`.

```text
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```
