# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm Leveling

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | Không có báo nhầm (0), nhưng bỏ sót 72/84 thực thể (SDT có dấu chấm/`+84`, toàn bộ CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI). |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1.00 | 1.00 | 1.00 | Không có báo nhầm trên tập dev (đã loại trừ mã chuyến `CX48xxx`, hotline `1900 6868`, đơn khiếu nại 12 số và mã giao dịch 16 số bằng ngữ cảnh + Luhn/mã tỉnh). |

- Bộ nhận diện nào khó nhất, vì sao: `HO_TEN` và `STK`/`CCCD` khó nhất. `STK` (9–14 số) và `CCCD` (12 số) dễ trùng với số đơn khiếu nại 12 số bắt đầu bằng `0` (`017030760046`) hoặc mã giao dịch 16 số nên phải hạ `diem` khởi đầu xuống `0.2` rồi dùng từ ngữ cảnh kéo lên kết hợp kiểm tra `ma_tinh_cccd`/`luhn`. `HO_TEN` tiếng Việt không có cấu trúc cố định và dễ nhầm với cụm viết hoa khác nên phải bám cụm dẫn trước (`Khách`, `Anh`, `chị`, `tài xế`, `tôi là`, `tên trên thẻ`, `chủ tài khoản`).
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Chấp nhận giữ `diem` khởi đầu của `SDT` ở `0.7` (cao hơn ngưỡng `0.5`) dù có thể báo nhầm một số chuỗi 10 chữ số bắt đầu bằng `0` nếu không có từ loại trừ `khiếu nại`/`stk`, vì khi che trước lúc chuyển dữ liệu đi, bỏ sót số điện thoại lọt ra ngoài đắt hơn nhiều so với che nhầm một mã số nội bộ.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Nhóm tự viết và hiệu chỉnh trên `du-lieu/chat_dev.csv`; Antigravity CLI gợi ý cấu trúc lookbehind/lookahead và danh sách từ ngữ cảnh, nhóm kiểm thử và tinh chỉnh ngưỡng điểm, từ loại trừ trên 60 tin nhắn dev.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Tổng đài viên và Nhà khoa học dữ liệu | Cần nối lịch sử chat hỗ trợ với bảng chuyến đi theo từng khách hàng mà không lộ số điện thoại gốc. |
| CCCD | `xoa` | Tổng đài viên và Nhà khoa học dữ liệu | Căn cước là dữ liệu định danh rủi ro cao; cả tổng đài viên đọc log chat lẫn nhà khoa học dữ liệu đều không cần thấy hay nối theo CCCD trong chat. |
| STK | `che:4` | Tổng đài viên | Giữ 4 số cuối giúp tổng đài viên đối chiếu nhanh với tài xế khi xử lý khiếu nại chi trả thưởng mà vẫn ẩn phần số tài khoản đầy đủ. |
| THE | `che:4` | Tổng đài viên | Giữ 4 số cuối để đối chiếu giao dịch thẻ bị trừ hai lần theo chuẩn bảo mật thẻ, ẩn 12 số đầu. |
| HO_TEN | `thay:<HO_TEN>` | Tổng đài viên và Nhà khoa học dữ liệu | Chỉ cần giữ dấu vết ngữ cảnh rằng vị trí đó có tên người, không cần tên thật để phân tích hay đối chiếu. |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: Toán tử `token` làm được vì nó băm HMAC-SHA256 tất định (cùng số điện thoại chuẩn hóa ra cùng một mã dạng `TK_SDT_3f9a0c12be`), cho phép `JOIN` hoặc đếm theo từng khách. Toán tử `thay` đổi mọi số điện thoại thành cùng một chuỗi `<SDT>` nên mất khả năng phân biệt và nối bản ghi giữa các bảng.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Khóa `CASECO_KHOA_TOKEN` do **Trưởng Data Engineering** (custodian) giữ trong kho bí mật hệ thống (biến môi trường), tách biệt hoàn toàn khỏi người nhận dữ liệu (Nhà khoa học dữ liệu, Marketing) để tránh người nhận tự dò ngược giá trị gốc. Nhân viên tổng đài chỉ được thấy số điện thoại thật (`DAY_DU`) khi thỏa đủ điều kiện ABAC trong ma trận truy cập: **đang trong ca làm việc (`trong_ca`)**, **có mã ticket hỗ trợ (`co_ticket`)** và đúng mục đích `goi_lai_khach` hoặc `tra_cuu_khieu_nai`.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không. Dù đã thay tên/email/địa chỉ/CCCD và che 4 số cuối thẻ/STK, bản đã che vẫn chứa `token` tất định của số điện thoại (dữ liệu cá nhân đã giả danh, vẫn liên kết được cá nhân theo Nghị định 356/2025/NĐ-CP) và nội dung tự do phản ánh chuyến đi (`BIEN_SO` đã thay nhưng vẫn thuộc môi trường `NOI_BO`/`MAT` của CaseCo), nên chỉ dùng trong nội bộ theo quy định, không dán lên trợ lý AI công cộng.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP | Đồng ý | Không sửa: tổng đài viên có ticket, trong ca, mục đích `goi_lai_khach` khớp quyền `DAY_DU` trên lớp `MAT`. |
| Y02 | TỪ CHỐI | Đồng ý | Không sửa: tổng đài viên không được xem `tai_xe.so_cccd` (`HAN_CHE`) cho mục đích gọi lại khách. |
| Y03 | CẤP | Đồng ý | Không sửa: nhà khoa học dữ liệu huấn luyện mô hình giá chỉ nhận `TONG_HOP` cho tọa độ GPS (`HAN_CHE`) và `DAY_DU` cho `gia_cuoc_vnd` (`NOI_BO`). |
| Y04 | CẤP MỘT PHẦN | Đồng ý | Không sửa: cấp `TOKEN` cho `so_dien_thoai` để nối bảng, nhưng từ chối (`KHONG`) `chuyen_di.lich_su_chuyen` (`HAN_CHE`) vì không nằm trong mục đích được phép của lớp Hạn chế. |
| Y05 | CẤP | Đồng ý | Không sửa: marketing nhận `TOKEN` cho `email` (`MAT`) và `DAY_DU` cho cờ `dong_y_tiep_thi` (`NOI_BO`) để gửi khuyến mãi. |
| Y06 | TỪ CHỐI | Đồng ý | Không sửa: marketing bị mặc định từ chối (`KHONG`) trên dữ liệu vị trí `HAN_CHE`. |
| Y07 | CẤP | Đồng ý | Không sửa: vận hành tài xế có ticket, trong ca, đúng mục đích `duyet_ho_so_tai_xe` được xem `DAY_DU` hồ sơ CCCD. |
| Y08 | TỪ CHỐI | Đồng ý | Không sửa: xem `khai_bao_suc_khoe` ngoài ca và không có ticket bị chặn bởi điều kiện ABAC (`co_ticket;trong_ca`) và sai mục đích. |
| Y09 | TỪ CHỐI | Đồng ý | Không sửa: tổng đài viên tra cứu `ho_tro.noi_dung_chat` ngoài ca bị chặn bởi điều kiện `trong_ca`. |
| Y10 | CẤP | Đồng ý | Không sửa: dữ liệu tổng hợp `bao_cao.doanh_thu_theo_kenh_tuan` thuộc lớp `NOI_BO` được cấp `DAY_DU` để phân tích kênh. |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Tách giữa **người phê duyệt quyền truy cập dữ liệu Hạn chế** (Owner nghiệp vụ như Trưởng khối Vận hành / Trưởng nhóm Quản lý tài xế) với **người giữ khóa token/cấu hình phân quyền kỹ thuật** (Trưởng Data Engineering - custodian), và tách giữa **nhân sự duyệt hồ sơ tài xế (`van_hanh_tai_xe`)** với **nhân sự chi trả tài khoản ngân hàng tài xế (Khối Tài chính)** để một người không thể vừa tạo tài xế giả vừa tự duyệt giải ngân.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 221.047.000 |
| AN_DANH | 2.902.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: `chuyen_di` theo Nghị định 158/2024/NĐ-CP khoản 2 Điều 18 điểm c (lưu dữ liệu hợp đồng vận tải điện tử tối thiểu **36 tháng** / 3 năm); `du_lieu_gsht` theo Thông tư 71/2024/TT-BCA (lưu dữ liệu thiết bị GSHT tối thiểu **12 tháng** / 1 năm); `hinh_anh_lai_xe` theo Thông tư 71/2024/TT-BCA (lưu hình ảnh người lái xe từ camera tối thiểu **3 tháng**). Tập `diem_gps_tho` phát sinh từ ứng dụng điện thoại của tài xế chứ không phải thiết bị GSHT lắp trên xe theo quy chuẩn nên không chịu sàn 12 tháng của Thông tư 71/2024/TT-BCA; nhóm đặt **6 tháng** rồi xóa để giảm thiểu lưu giữ dữ liệu vị trí nhạy cảm.
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: Các tập không có sàn luật riêng như `anh_cccd_tai_xe` (24 tháng), `anh_khuon_mat_tai_xe` (12 tháng), `chat_ho_tro` (12 tháng), `ghi_am_tong_dai` (6 tháng) và `diem_gps_tho` (6 tháng), cùng việc xác nhận chính xác số điều/khoản trên văn bản gốc của Thông tư 71/2024/TT-BCA cho `du_lieu_gsht` và `hinh_anh_lai_xe`. Câu hỏi gửi Pháp chế: *"Thời hạn đề xuất 6–24 tháng cho các tập dữ liệu nhạy cảm/hỗ trợ không có sàn luật riêng đã đáp ứng nghĩa vụ công khai trước khi thu theo Luật 19/2023/QH15 và nguyên tắc giới hạn lưu trữ của Luật 91/2025/QH15 chưa; đồng thời dữ liệu ảnh CCCD và sinh trắc học của tài xế nghỉ việc phải xóa trong tối đa bao nhiêu ngày sau khi chấm dứt hợp tác?"*
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: Vì dữ liệu đang là chứng cứ phục vụ vụ kiện hoặc thanh tra đang diễn ra (ví dụ vụ kiện tai nạn tháng 8/2022 đối với `chat_ho_tro`, `ghi_am_tong_dai`, `du_lieu_gsht` năm 2022); xóa đi sẽ vi phạm nghĩa vụ bảo toàn chứng cứ và cản trở tố tụng. Chỉ **Trưởng ban Pháp chế** (người đặt lệnh giữ hoặc cấp có thẩm quyền tương đương sau khi có quyết định/bản án kết thúc vụ việc) mới được gỡ lệnh giữ pháp lý.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: **Owner nghiệp vụ** của từng tập dữ liệu (ví dụ Trưởng khối Vận hành, Trưởng nhóm Quản lý tài xế, Trưởng khối Tài chính) là người ký duyệt lệnh xóa/ẩn danh định kỳ sau khi kiểm tra không có lệnh giữ pháp lý; Data Engineering thực thi và lưu biên bản xóa/nhật ký hàm băm kiểm chứng trong sổ quyết định và thư mục lưu trữ của Văn phòng Governance (`capstone/van-hanh/`).

**Kết luận:** Phân loại 20 trường theo 4 lớp, áp ma trận truy cập RBAC+ABAC mặc định từ chối, che/token hóa PII đạt F1 1.00 trên tập dev (đã xuất bản che tập kiểm an toàn) và vận hành lịch lưu giữ tôn trọng sàn luật cùng 1.989.000 dòng đang giữ pháp lý.
