# Checkpoint 1 · Data Governance Charter · Nhóm Wilson

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | … | … |
| Glossary và catalog (Ngày 3) | … | … |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | … | … |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | 20 trường đều có lớp, dữ liệu cá nhân và căn cứ điều khoản; owner là chức danh, nhưng căn cứ cho email, điểm đánh giá và nội dung chat còn là suy luận chờ Pháp chế |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | Mặc định từ chối, có điều kiện ticket và trong ca cho vùng HAN_CHE, 10 yêu cầu có quyết định đúng ý nhóm; chưa tách nhiệm vụ bằng quy trình, chỉ ghi trong lab-5.md |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | 10 tập đều có thời hạn, căn cứ, việc khi hết hạn; ba căn cứ vận tải (TT 71/2024, NĐ 53/2022 khoản 3) chưa đối chiếu nguyên văn |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | … | … | Trưởng khối Vận hành | Trưởng khối Vận hành (chuyen_di.gia_cuoc_vnd) | Chưa đủ: cột RACI và catalog cần chép từ Ngày 2 và 3 |
| trang_thai | … | … | Trưởng khối Vận hành | không có trong danh mục 20 trường | Chưa đủ: không có ở Ngày 5, cần chép RACI và catalog |
| tai_xe_id / hồ sơ tài xế | … | … | Trưởng khối Vận hành (chuyen_di.tai_xe_id) | Trưởng khối Vận hành (tai_xe.anh_cccd, tai_xe.so_cccd) | Chưa đủ: cột RACI và catalog cần chép từ Ngày 2 và 3 |

## Điểm yếu nhất nhóm tự thấy

Bộ nhận diện chỉnh trên tập dev 60 tin nên có nguy cơ quá khớp: F1 1,00 trên 6 loại chưa được kiểm trên tập kiểm. Ba căn cứ pháp lý (TT 71/2024 Điều 11 cho GSHT và camera, NĐ 53/2022 Điều 27 khoản 3 cho nhật ký) lấy từ nguồn không đọc được nguyên văn. Cách sửa: gửi ba câu hỏi cho Pháp chế, rồi điều chỉnh `lich-luu-giu.csv` nếu sàn khác với số tháng đã đặt.
