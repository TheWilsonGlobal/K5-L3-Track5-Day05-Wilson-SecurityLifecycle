# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm Wilson (1 thành viên)

> Bài làm solo. Các con số là kết quả máy in ra từ `scripts/`, chạy trên repo này. Mẫu regex, toán tử, ma trận và lịch lưu giữ do trợ lý AI (Claude) soạn nháp và được chỉnh lại; nguồn từng phần ghi dưới đây.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản (`\b0\d{9}\b`) | 1.00 | 0.20 | 0.34 | Không có báo nhầm; bỏ sót 47 trên 6 loại bắt buộc, vì SDT có dấu cách hoặc dấu chấm không khớp |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN | 1.00 | 1.00 | 1.00 | Không có báo nhầm trên 6 loại bắt buộc (59 đúng, 0 nhầm, 0 bỏ sót) |

Số liệu "Sau khi sửa" là dòng **Tổng** của `py scripts/quet_pii.py`, gồm cả HO_TEN (20/20) và DIA_CHI (0/5, chưa làm): precision 1.00, recall 0.94, F1 0.97. Dòng F1 của 6 loại bắt buộc được tính từ bảng đó.

- Bộ nhận diện nào khó nhất, vì sao: **STK**. Một dãy 8–14 số không có dấu hiệu riêng, nên chỉ phân biệt được bằng từ đứng trước (`STK`, `tài khoản`, `chuyển tiền`). Cùng một dãy 12 số có thể là CCCD hoặc số khiếu nại; nhóm dùng `kiem_tra: ma_tinh_cccd` cho CCCD và `loai_tru: khiếu nại` cho STK để tách. Mã giao dịch 16 số tách khỏi THE nhờ thiếu từ "thẻ" đứng trước.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): SDT có điểm gốc 0,6, nên mọi dãy 10 số bắt đầu bằng 0 đều bị coi là SDT khi không có ngữ cảnh, kể cả số tài khoản 10 số. Trên tập dev không có ca nào như vậy, nhưng bị coi nhầm chỉ làm bản che dư một đoạn, còn bỏ sót làm lộ số. Khi che trước khi chuyển, nhóm chọn để báo nhầm thay vì bỏ sót.
- Ghi chú: tập dev chỉ 60 tin. Điểm 1,00 trên tập này không đảm bảo điểm trên tập kiểm. Nhóm chưa đo được tập kiểm (không có nhãn trong repo).
- Nguồn của các mẫu regex: do trợ lý AI (Claude) soạn nháp theo cách làm trong handout 13 (mẫu, điểm, ngữ cảnh, loai_tru, kiểm tra Luhn và mã tỉnh CCCD), không sao chép từ mã nguồn bên ngoài. Nhóm kiểm lại từng mẫu trên tập dev và chỉnh một lần. Mẫu HO_TEN dựa vào từ đứng trước (`Anh`, `Chị`, `Khách`, `tài xế`, `tên trên thẻ`, `chủ tài khoản`). DIA_CHI chưa làm (không tính điểm, không bắt buộc).

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu (nối chat với chuyến theo khách, Y04) | Cần nối bảng theo khách. Token HMAC-SHA256 có khóa: cùng số ra cùng token, không lộ số |
| CCCD | `xoa` | Không ai trong chuỗi xử lý chat cần số căn cước | Không có mục đích nào trong ma trận cần số này khi xử lý chat |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu, trợ lý AI nội bộ | Biết có số tài khoản là đủ; không ai cần số để nối |
| THE | `thay:<THE>` | Nhà khoa học dữ liệu, tổng đài | Tra cứu thẻ làm trong hệ thống thanh toán (4 số cuối nằm ở `thanh_toan.so_the_4_so_cuoi`), không cần trong chat |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu, trợ lý AI nội bộ | Tên không cần cho phân tích; giữ tên trong chat là cách lộ danh tính dễ nhất |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại: `token` làm được vì token là HMAC của số đã chuẩn hóa, nên `+84 90 615 9775` và `0906 159 775` cho cùng một token. `thay` không làm được vì mọi số đều thành `<SDT>` cùng nhãn, không còn cách nối từng khách.
- Ai giữ khóa `CASECO_KHOA_TOKEN`: custodian (Data Engineering hoặc IT) giữ khóa trong kho bí mật, không ghi vào repo. Người nhận dữ liệu (nhà khoa học dữ liệu) không có khóa. Nhân viên tổng đài chỉ thấy số thật khi khách mở yêu cầu hỗ trợ có ticket, trong ca (ma trận Chặng 3, dòng Y01).
- `ket-qua/chat_kiem_da_che.csv` không được dán vào trợ lý AI công cộng. Bản đã che vẫn là dữ liệu cá nhân đã giả danh (token nối được giữa các bảng), nên thuộc lớp NOI_BO, không phải lớp được phép đưa lên dịch vụ bên ngoài.
- Kết quả kiểm tra còn sót (quét `ket-qua/chat_kiem_da_che.csv` bằng grep, chưa đọc hết 180 dòng): không còn email, số điện thoại dạng `0xxx xxx xxx`, số thẻ hay số tài khoản 8–14 số. Các dãy số còn lại là mã giao dịch (16 số, bắt đầu bằng 2026) và số khiếu nại (12 số, bắt đầu bằng 0), đúng là bẫy cài sẵn của lab. Nhóm chưa rà hết tên người trong bản đã che. Bản đã che được ghi bằng khóa mẫu của lab; khóa thật không được đưa vào repo.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP (ho_ten NOI_BO DAY_DU; so_dien_thoai MAT DAY_DU) | Có | Không sửa |
| Y02 | TỪ CHỐI (so_cccd HAN_CHE KHONG) | Có: gọi lại khách không cần số căn cước | Không sửa |
| Y03 | CẤP MỘT PHẦN (gia_cuoc_vnd DAY_DU; điểm đón KHONG) | Có: giá cước đủ để huấn luyện mô hình giá, tọa độ không cần | Không sửa |
| Y04 | CẤP (số điện thoại và lịch sử chuyến đều TOKEN) | Có: nối bằng token, không thấy số | Không sửa |
| Y05 | CẤP MỘT PHẦN (email KHONG; dong_y_tiep_thi DAY_DU) | Có một phần: marketing thấy cờ đồng ý, nhưng gửi thư qua hệ thống gửi thư, không cần xem email | Không sửa |
| Y06 | TỪ CHỐI (điểm đón HAN_CHE KHONG) | Có | Không sửa |
| Y07 | CẤP (anh_cccd, so_cccd HAN_CHE DAY_DU; có ticket và trong ca; mục đích duyệt hồ sơ) | Có | Không sửa |
| Y08 | TỪ CHỐI (khai báo sức khỏe: thiếu co_ticket, trong_ca) | Có: xếp ca không cần tình trạng sức khỏe | Không sửa |
| Y09 | TỪ CHỐI (noi_dung_chat MAT: thiếu trong_ca) | Có: ngoài ca thì chờ ca sau hoặc có người trực | Không sửa |
| Y10 | CẤP (doanh thu theo kênh NOI_BO DAY_DU; mục đích phân tích kênh) | Có | Không sửa |

Ma trận chạy đúng ý nhóm ở cả 10 yêu cầu, nên nhóm không sửa sau khi chạy.

- Một chỗ cần tách nhiệm vụ trong CaseCo: người duyệt hồ sơ tài xế (`van_hanh_tai_xe`, có quyền xem ảnh và số CCCD với ticket) không được là người đổi số tài khoản nhận thu nhập của tài xế (`so_tai_khoan_ngan_hang` thuộc Trưởng khối Tài chính). Ma trận chỉ mô tả quyền xem, nên tách này phải nằm trong quy trình ghi và duyệt.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 132.433.000 |
| AN_DANH | 2.860.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

(Còn lại: GIỮ 186.766.000 dòng, chưa đến hạn. Script ngày mặc định 2026-12-03.)

- Ba tập có sàn luật vận tải:
  - `chuyen_di`: Nghị định 158/2024/NĐ-CP, Điều 18 khoản 2 điểm c, lưu dữ liệu hợp đồng điện tử tối thiểu 03 năm. Đã đối chiếu nguyên văn qua nguồn thứ cấp. Nhóm đặt 36 tháng, đúng sàn.
  - `du_lieu_gsht`: Thông tư 71/2024/TT-BCA Điều 11. Nhóm chưa đọc được nguyên văn; báo chí đưa tối thiểu 1 năm. Nhóm đặt 24 tháng và chờ Pháp chế xác nhận.
  - `hinh_anh_lai_xe`: cùng Thông tư 71/2024/TT-BCA Điều 11. Báo chí đưa tối thiểu 3 tháng. Nhóm đặt 6 tháng và chờ Pháp chế xác nhận.
  - `diem_gps_tho` không theo sàn GSHT vì lấy từ app tài xế, không phải thiết bị GSHT. Nhóm đặt 12 tháng, mục đích là tính cước và giải quyết tranh chấp chuyến.
- Tập chưa chắc căn cứ và câu hỏi gửi Pháp chế:
  - `anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`: ảnh nhạy cảm, nhóm đặt 12 tháng theo mục đích. Hỏi: có sàn nào cho ảnh căn cước của tài xế đã nghỉ việc không?
  - `chat_ho_tro`, `ghi_am_tong_dai`: không có sàn đã xác minh; nhóm đặt 24 và 12 tháng. Hỏi: có quy định nào về thời hạn lưu nội dung khiếu nại và ghi âm cuộc gọi không?
  - `log_dang_nhap`: Nghị định 53/2022/NĐ-CP Điều 27 khoản 3 (nhật ký hệ thống tối thiểu 12 tháng) lấy từ nguồn thứ cấp, chưa đối chiếu nguyên văn. Nhóm đặt 12 tháng và hỏi Pháp chế xác nhận.
  - `chung_tu_thanh_toan`: Nghị định 174/2016/NĐ-CP Điều 13 khoản 1 (chứng từ dùng trực tiếp ghi sổ, tối thiểu 10 năm), đã đối chiếu nguyên văn. Nhóm đặt 120 tháng.
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn: `chat_ho_tro` và `ghi_am_tong_dai` năm 2022 và `du_lieu_gsht` năm 2022 đang trong vụ kiện tháng 8/2022. Script in GIỮ PHÁP LÝ cho các dòng đó. Ai được gỡ lệnh giữ: Trưởng ban Pháp chế, người đã đặt lệnh trong `giu_phap_ly.csv`, khi vụ kiện kết thúc. Lệnh thuế 2020 đã hết hiệu lực 30/6/2025, nên `anh_cccd_tai_xe` 2020 đã đến hạn xóa.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: Trưởng khối Vận hành (owner trong `lich-luu-giu.csv`) ký lệnh xóa; Data Engineering hoặc IT chỉ chạy lệnh. Bằng chứng xóa là biên bản ghi tập dữ liệu, năm, số dòng, ngày và người ký, lưu trong kho tài liệu của nhóm. Nhóm chưa xác định được kho cụ thể của CaseCo, cần hỏi lớp.

**Kết luận:** Nhóm đã phân loại 20 trường, viết ma trận mặc định từ chối với 10 yêu cầu đều có quyết định nhóm đồng ý, và đặt lịch lưu giữ cho 10 tập dữ liệu có căn cứ hoặc câu hỏi gửi Pháp chế. Bộ nhận diện đạt F1 1,00 trên 6 loại bắt buộc trên tập dev. Ba căn cứ chưa đọc được nguyên văn hoặc chỉ có từ nguồn thứ cấp (TT 71/2024 Điều 11, NĐ 53/2022 Điều 27 khoản 3, và phần sàn của camera) được đánh dấu chờ Pháp chế; nhóm không đoán điều khoản.
