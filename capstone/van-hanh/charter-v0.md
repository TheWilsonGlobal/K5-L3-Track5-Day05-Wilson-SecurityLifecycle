# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Wilson

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

- **Bốn lớp và quy tắc tối thiểu.** CONG_KHAI (bảng giá công bố): lưu và chia sẻ tự do, dán được vào công cụ AI. NOI_BO (doanh thu theo kênh, biển số, tên khi đã che): lưu trong hệ thống nội bộ, truyền bằng kênh mã hóa, chia sẻ theo vai trò, không dán vào công cụ AI công cộng. MAT (số điện thoại, email, lịch sử chuyến, số định danh): mã hóa khi lưu, hiển thị theo ma trận, đưa sang phân tích dưới dạng token. HAN_CHE (ảnh căn cước, ảnh khuôn mặt, khai báo sức khỏe, thông tin thẻ, vị trí điểm đón): chỉ xem khi có ticket và trong ca, không đưa vào phân tích hay công cụ AI.
- **Khớp với phân loại pháp lý.** Dữ liệu cá nhân cơ bản theo NĐ 356/2025/NĐ-CP Điều 3 (ví dụ số điện thoại khoản 7, số định danh cá nhân khoản 7, số biển số xe khoản 7) nằm ở NOI_BO hoặc MAT. Dữ liệu nhạy cảm theo Điều 4 khoản 1 (sinh trắc học điểm đ, sức khỏe điểm d, hình ảnh thẻ căn cước điểm i, thông tin thẻ ngân hàng điểm k, vị trí định vị điểm h) bắt buộc nằm ở HAN_CHE; repo kiểm điều này. Dữ liệu quan trọng và cốt lõi theo Luật Dữ liệu 60/2024/QH15 chưa được đối chiếu trong Ngày 5.
- **Duyệt phân loại trường mới (đề xuất của nhóm, chưa có quy định của CaseCo).** Trưởng khối là owner của trường đề xuất lớp và căn cứ; Trưởng ban Pháp chế duyệt phần dữ liệu cá nhân trong 5 ngày làm việc.
- **Mô hình truy cập: kết hợp RBAC và ABAC, mặc định từ chối.** Vai trò (tổng đài, nhà khoa học dữ liệu, marketing, vận hành tài xế) quyết định lớp được xem; điều kiện `co_ticket` và `trong_ca` thu hẹp thêm. Ví dụ ABAC: tổng đài chỉ thấy số điện thoại khách (lớp MAT) khi khách có ticket và trong ca (yêu cầu Y01 được cấp, Y09 bị từ chối vì ngoài ca). Ma trận: [ngay-05/ma-tran-truy-cap.csv](../../ngay-05/ma-tran-truy-cap.csv).
- **Duyệt cấp quyền HAN_CHE và nhịp rà quyền (đề xuất).** Trưởng khối Vận hành duyệt từng yêu cầu có ticket; rà danh sách quyền HAN_CHE mỗi quý.
- **Kỹ thuật bảo vệ theo lớp.** Lưu: mã hóa cho MAT và HAN_CHE; ảnh và sinh trắc học mã hóa và không đưa ra ngoài. Hiển thị: che theo vai trò, số thẻ và số tài khoản thay bằng nhãn. Phân tích: MAT dùng token, HAN_CHE chỉ dùng số liệu tổng hợp. Mã hóa không giải quyết quyền riêng tư; quyền xem vẫn do ma trận quyết định.
- **Khóa token và khóa mã hóa.** Custodian (Data Engineering) giữ khóa trong kho bí mật, không ghi vào repo; đọc qua biến môi trường `CASECO_KHOA_TOKEN`. Người nhận dữ liệu không có khóa.
- **Lịch lưu giữ, lệnh xóa và giữ pháp lý.** Lịch: [ngay-05/lich-luu-giu.csv](../../ngay-05/lich-luu-giu.csv). Trưởng khối Vận hành (owner) ký lệnh xóa; custodian chạy lệnh. Bằng chứng xóa là biên bản ghi tập, năm, số dòng, ngày và người ký. Trưởng ban Pháp chế đặt và gỡ lệnh giữ pháp lý, như lệnh vụ kiện 8/2022 trong `du-lieu/giu_phap_ly.csv`.
- **Câu hỏi đã gửi Pháp chế, đang chờ trả lời.** Thông tư 71/2024/TT-BCA Điều 11: thời hạn tối thiểu lưu dữ liệu thiết bị giám sát hành trình và ảnh camera trong cabin là bao nhiêu? Nhóm chưa đọc được nguyên văn; báo chí đưa 1 năm và 3 tháng; lịch lưu đang đặt 24 và 6 tháng, chờ xác nhận.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
