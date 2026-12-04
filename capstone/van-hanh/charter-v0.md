# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Leveling

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Bảng RACI trích từ Ngày 2 (`ngay-02/lab-hoi-dong.md` và `capstone/van-hanh/raci.md` của fork Ngày 2). Mỗi dòng có đúng một chức danh nghiệp vụ ký (`A`), Data Engineering là custodian (không bao giờ là `A`).

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
|---|---|---|---|---|---|---|---|---|
| Đổi hệ số cước theo tuyến | | I | A | C | I | C | | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh | I | A | C | R | C | C | | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | | C | A | | R | C | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C | | R | C | C | C |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | I | C | I | C | C | C |
| Tắt hệ thống giám sát truy cập trong 6 tháng để giảm chi phí | I | A | C | C | | I | C | R |
| Xóa log ứng dụng quá 24 tháng theo lịch lưu trữ đã duyệt | | I | A | | | C | C | R |

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu (Trưởng văn phòng governance điều phối, các trưởng khối là owner của từng bộ dữ liệu trong mảng mình).
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 bộ dữ liệu (100%) đo ngày 2026-12-02 trong repo Ngày 3 (`capstone/catalog/README.md`, `capstone/thuat-ngu.md`).
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): Duy trì độ phủ catalog 100% trước 2027-03-02, kèm 0% bộ dữ liệu xuất hiện trong lineage tự động mà thiếu dòng trong catalog và 100% thuật ngữ dùng chung đủ 3 thành phần (sự kiện, khoảng thời gian, hệ thống nguồn).
- Quy tắc mô tả do AI viết: Mọi mô tả do AI soạn phải mở đầu bằng `[AI, chưa duyệt]`; dòng còn thẻ này chưa tính là đã có mô tả cho đến khi steward kiểm tra và gỡ thẻ.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Steward đề xuất (`Nháp`) kèm sự kiện, khoảng thời gian, nguồn và phần không tính; thuật ngữ 1 khối do trưởng khối duyệt, thuật ngữ dùng chung nhiều khối do Chủ tịch hội đồng dữ liệu ký duyệt (`Đã duyệt`) kèm phiên bản và ngày hiệu lực.
- Nhịp rà lại catalog và glossary: Hằng tháng cho bảng mới và cột CDE, hằng quý toàn diện trước kỳ họp Ban chỉ đạo.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: Tránh gán đại IT làm owner, bỏ bảng khỏi catalog hoặc xóa thẻ AI mà không duyệt bằng cách chạy kiểm tra tự động `labkit`, ghi tên steward duyệt và kiểm mẫu ngẫu nhiên 20% mỗi quý.

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Chủ tịch hội đồng dữ liệu
- CDE trọng yếu và số quy tắc của mỗi CDE: 13 quy tắc trong `capstone/chat-luong/quy-tac-cde.md` (fork Ngày 4), phủ đủ 6 chiều: `chuyen_di.gia_cuoc_vnd` (3 quy tắc: `DQ-R01`, `DQ-R02`, `DQ-R08`), `chuyen_di.trang_thai` (2 quy tắc: `DQ-R03`, `DQ-R04`), `chuyen_di.tai_xe_id` (2 quy tắc: `DQ-R05`, `DQ-R06`), `chuyen_di.kenh` (1 quy tắc: `DQ-R07`), `chuyen_di.chuyen_id` (1 quy tắc: `DQ-R09`), `chuyen_di.ghi_nhan_luc` (1 quy tắc: `DQ-R10`), `thanh_toan.don_vi` (1 quy tắc: `DQ-R11`), `thanh_toan.so_tien` (1 quy tắc đối chiếu hai bảng: `DQ-R12`), `chuyen_di.ket_thuc_luc` (1 quy tắc: `DQ-R13`).
- Mức sự cố 1/2/3 và SLA khoanh vùng: Theo `capstone/chat-luong/sla.csv` (fork Ngày 4) — Mức 1 (nghiêm trọng, làm sai trực tiếp doanh thu/thưởng/ngân sách): SLA khoanh vùng **4 giờ** (`DQ-R02`, `DQ-R08`, `DQ-R09`, `DQ-R11`); Mức 2 (thiếu/sai trường trọng yếu có thể cách ly từng dòng): SLA khoanh vùng **24 giờ** (`DQ-R01`, `DQ-R03`, `DQ-R05`, `DQ-R07`, `DQ-R12`, `DQ-R13`); Mức 3 (trễ vào kho, lệch giờ đơn lẻ, mã `-B`): SLA khoanh vùng **72 giờ** (`DQ-R04`, `DQ-R06`, `DQ-R10`).
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: Chặn pipeline (`chan`) ở 4 quy tắc mức 1 (`DQ-R02` giá âm, `DQ-R08` giá nghìn đồng, `DQ-R09` trùng `chuyen_id`, `DQ-R11` sai `don_vi != VND`) vì để lọt sẽ làm sai trực tiếp tổng doanh thu và ngân sách Marketing; cách ly từng dòng (`cach_ly`) ở 6 quy tắc mức 2 để giữ báo cáo chính sạch mà không dừng cả pipeline; chỉ cảnh báo (`canh_bao`) ở 3 quy tắc mức 3 để steward xử lý trong 72 giờ mà không làm trễ báo cáo 06:00.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: Xem `capstone/chat-luong/lineage-cot.md` (fork Ngày 4, 19 cạnh cột gồm `DIRECT` và `INDIRECT` kiểu `FILTER`, `JOIN`, `GROUP_BY`, `CONDITIONAL`). Thay đổi nguy hiểm nhất là `thanh_toan.so_tien` đổi đơn vị sang `nghin_VND` (vẫn là `INTEGER`) hoặc `chuyen_di.trang_thai` thêm giá trị mới (`'hoan thanh'`), làm sụt doanh thu kênh `doi_tac` và lệch đặc trưng `gia_tb_vnd`, `ty_le_huy` của mô hình chấm điểm tài xế.
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: **14 ngày** (theo `capstone/chat-luong/hop-dong-chat-luong.md` ở fork Ngày 4), áp dụng cho cả 6 cột trọng yếu của `chuyen_di` và `thanh_toan`.
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): Ví dụ lỗi `thanh_toan.don_vi = 'nghin_VND'` ở CaseCo — phòng ngừa ở nguồn bằng hợp đồng & kiểm tra cổng nhập tốn ~1 đơn vị (~2 giờ kỹ thuật, ~1 triệu đồng); sửa/cách ly sau khi vào kho tốn ~10 (~20 giờ đối soát & chạy lại pipeline, ~10 triệu đồng); để lọt lên dashboard làm doanh thu kênh `doi_tac` tụt ảo ~19% khiến Marketing cắt nhầm ngân sách tốn ~100 (mất hàng trăm triệu doanh thu cơ hội và uy tín đối tác).
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill `caseco-dq-rule`, `caseco-dq-incident`): Trợ lý AI chỉ nháp thẻ quy tắc (gắn nhãn `(đề xuất)` ở ngưỡng, không tự chọn owner ngoài `owners.md`) và nháp 5 lần "vì sao" (dừng khi thiếu dữ kiện, không đổ lỗi cá nhân); mọi quy tắc, ngưỡng và kết luận sự cố bắt buộc phải được owner nghiệp vụ duyệt và ghi nguồn rõ ràng.
- Nhịp rà quy tắc và ngưỡng: Rà soát báo động giả và số vi phạm hằng tuần cùng Steward, và rà soát toàn bộ ngưỡng, SLA và hợp đồng chất lượng hằng quý tại Hội đồng dữ liệu.

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): Theo [ngay-05/phan-loai-truong.csv](../../ngay-05/phan-loai-truong.csv) — (1) **Công khai (`CONG_KHAI`)**: được công bố ngoài công ty, lưu/truyền bình thường, được dán vào AI công cộng; (2) **Nội bộ (`NOI_BO`)**: chỉ dùng trong CaseCo, truyền qua kênh nội bộ xác thực, không công bố ra ngoài hoặc dán lên AI công cộng nếu chưa được duyệt; (3) **Mật (`MAT`)**: mã hóa khi lưu và truyền, chỉ chia sẻ theo đúng mục đích đã duyệt (hoặc `TOKEN`/`CHE` khi phân tích), cấm dán vào AI công cộng; (4) **Hạn chế (`HAN_CHE`)**: mã hóa mạnh kèm kiểm soát truy cập chặt (ABAC + duyệt owner), cấm xuất ra ngoài và tuyệt đối cấm dán nguyên bản vào bất kỳ công cụ AI công cộng nào.
- Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): Dữ liệu không phải dữ liệu cá nhân (`khong`) xếp `CONG_KHAI` (như `bang_gia_cong_bo`) hoặc `NOI_BO` (như `gia_cuoc_vnd`, `doanh_thu_theo_kenh_tuan`); dữ liệu cá nhân **cơ bản** theo Điều 3 Nghị định 356/2025/NĐ-CP (`co_ban`) xếp `MAT` (họ tên, SĐT, email, biển số, mã token thẻ) hoặc nâng lên `HAN_CHE` nếu rủi ro mạo danh cao (`tai_xe.so_cccd`); dữ liệu cá nhân **nhạy cảm** theo khoản 1 Điều 4 Nghị định 356/2025/NĐ-CP (`nhay_cam` như vị trí GPS, ảnh CCCD, ảnh khuôn mặt sinh trắc học, số tài khoản ngân hàng, khai báo sức khỏe, chat tự do có thể chứa thẻ/CCCD) bắt buộc xếp `HAN_CHE`. (Nhóm chưa xác định dữ liệu quan trọng/cốt lõi cấp nhà nước theo Luật Dữ liệu 60/2024/QH15; chờ Pháp chế rà soát thêm).
- Ai duyệt phân loại một trường mới, và trong bao lâu: **Owner nghiệp vụ** giữ bảng dữ liệu ký duyệt phân loại trường mới (Steward đề xuất, DPO là `C` đối với trường có dữ liệu cá nhân) trong vòng **5 ngày làm việc** trước khi đưa dữ liệu vào khai thác chính thức; trường hợp tranh chấp hoặc nhạy cảm liên khối leo lên Chủ tịch hội đồng dữ liệu.
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: Áp dụng mô hình **kết hợp RBAC + ABAC** trong [ngay-05/ma-tran-truy-cap.csv](../../ngay-05/ma-tran-truy-cap.csv), mặc định từ chối (`KHONG`). Ví dụ ABAC: vai trò `tong_dai_vien` được quyền `DAY_DU` với lớp `MAT` nhưng bắt buộc thỏa điều kiện `co_ticket;trong_ca` và mục đích `goi_lai_khach;tra_cuu_khieu_nai` — ở yêu cầu `Y09`, cùng tổng đài viên có ticket nhưng truy cập `ngoai_ca` nên hệ thống từ chối.
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: **Owner nghiệp vụ** giữ dữ liệu (Trưởng khối Vận hành, Trưởng nhóm Quản lý tài xế, Trưởng khối Tài chính) trực tiếp phê duyệt cấp quyền vào lớp `HAN_CHE` sau khi có ý kiến DPO (khi có dữ liệu cá nhân nhạy cảm); Data Engineering chỉ cấu hình quyền kỹ thuật. Toàn bộ quyền truy cập lớp `MAT` và `HAN_CHE` được rà soát định kỳ **mỗi quý** (thu hồi ngay trong 24 giờ khi nhân sự đổi vai trò hoặc nghỉ việc).
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: `CONG_KHAI` (lưu chuẩn, hiển thị đầy đủ); `NOI_BO` (kiểm soát đăng nhập nội bộ, hiển thị đầy đủ cho vai trò được cấp); `MAT` (mã hóa khi lưu và truyền; hiển thị `CHE` hoặc `DAY_DU` tùy điều kiện ABAC; đưa sang phân tích/marketing bằng `token` HMAC-SHA256 hoặc tổng hợp); `HAN_CHE` (mã hóa riêng, che tự động chat bằng [ngay-05/chinh-sach-che.json](../../ngay-05/chinh-sach-che.json) như `xoa` CCCD, `che:4` STK/thẻ, `token` SĐT; đưa sang phân tích chỉ ở dạng `TONG_HOP` hoặc `KHONG`).
- Khóa token và khóa mã hóa do ai giữ, ở đâu: **Trưởng Data Engineering** (custodian) quản lý khóa HMAC-SHA256 (`CASECO_KHOA_TOKEN`) và khóa mã hóa trong kho bí mật hệ thống (secret manager / biến môi trường tách khỏi mã nguồn và repo), tách biệt hoàn toàn khỏi người nhận dữ liệu (Nhà khoa học dữ liệu, Marketing, Tổng đài viên).
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: Theo [ngay-05/lich-luu-giu.csv](../../ngay-05/lich-luu-giu.csv), mỗi tập dữ liệu có thời hạn tính bằng tháng từ cuối năm tạo và tuân thủ sàn luật (`chung_tu_thanh_toan` 120 tháng theo NĐ 174/2016; `chuyen_di` 36 tháng theo NĐ 158/2024; `du_lieu_gsht` 12 tháng và `hinh_anh_lai_xe` 3 tháng theo TT 71/2024/TT-BCA; `log_dang_nhap` 24 tháng theo NĐ 53/2022). **Owner nghiệp vụ** ký lệnh xóa/ẩn danh khi hết hạn; Data Engineering thực thi và lưu biên bản xóa kèm nhật ký kiểm chứng tại kho lưu trữ Văn phòng Governance. **Trưởng ban Pháp chế** đặt và gỡ lệnh giữ pháp lý (`giu_phap_ly.csv`); dữ liệu đang bị giữ tuyệt đối không xóa dù quá hạn.
- Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: *"Thời hạn đề xuất 6–24 tháng cho các tập không có sàn luật riêng (`anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`, `chat_ho_tro`, `ghi_am_tong_dai`, `diem_gps_tho`) đã đáp ứng đầy đủ nghĩa vụ thông báo/xóa theo Luật 19/2023/QH15 và Luật 91/2025/QH15 chưa; đồng thời cần xác nhận số điều khoản gốc trên Thông tư 71/2024/TT-BCA và khung xóa sinh trắc học khi tài xế nghỉ việc?"*

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
