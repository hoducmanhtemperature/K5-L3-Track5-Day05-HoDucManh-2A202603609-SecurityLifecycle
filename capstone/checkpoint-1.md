# Checkpoint 1 · Data Governance Charter · Nhóm Leveling

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | `capstone/van-hanh/raci.md`, `ngay-02/lab-hoi-dong.md` (fork Ngày 2) và mục Vai trò trong `capstone/van-hanh/charter-v0.md` | Mỗi quyết định trong RACI có đúng một A là chức danh nghiệp vụ và nhất quán với bốn tầng quyết định. |
| Glossary và catalog (Ngày 3) | `capstone/thuat-ngu.md`, `capstone/catalog/README.md`, `capstone/catalog/hop-dong-chuyen-di.md` (fork Ngày 3) | Đủ 10 thuật ngữ có sự kiện, khoảng thời gian, nguồn và 11/11 bộ dữ liệu có owner nghiệp vụ cùng phân loại dữ liệu cá nhân. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | `capstone/chat-luong/dq_rules.sql`, `capstone/chat-luong/sla.csv`, `capstone/chat-luong/lineage-cot.md`, `capstone/chat-luong/hop-dong-chat-luong.md` (fork Ngày 4) | 13 quy tắc SQL phủ 6 chiều chạy bắt lỗi thật trên tuần 48 kèm SLA 3 mức, 19 cạnh lineage cột và hợp đồng 6 cột. |
| Phân loại trường (Ngày 5) | `ngay-05/phan-loai-truong.csv` | Đủ 20 trường được xếp 4 lớp bảo mật, gắn loại dữ liệu cá nhân cơ bản/nhạy cảm theo Nghị định 356/2025/NĐ-CP và owner nghiệp vụ. |
| Ma trận truy cập (Ngày 5) | `ngay-05/ma-tran-truy-cap.csv` | Áp dụng mặc định từ chối cùng điều kiện ABAC (`co_ticket;trong_ca`) và kiểm chứng hợp lý qua 10 yêu cầu thực tế. |
| Lịch lưu giữ (Ngày 5) | `ngay-05/lich-luu-giu.csv` | Đủ 10 tập dữ liệu có thời hạn không ngắn hơn sàn luật vận tải/kế toán/an ninh mạng và tôn trọng 1.989.000 dòng đang giữ pháp lý. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành | Trưởng khối Vận hành | Trưởng khối Vận hành | Trưởng khối Vận hành | Khớp 100% |
| trang_thai | Trưởng khối Vận hành | Trưởng khối Vận hành | Trưởng khối Vận hành | Trưởng khối Vận hành | Khớp 100% |
| tai_xe_id / hồ sơ tài xế | Trưởng nhóm Quản lý tài xế | Trưởng nhóm Quản lý tài xế | Trưởng nhóm Quản lý tài xế | Trưởng nhóm Quản lý tài xế | Khớp 100% |

## Điểm yếu nhất nhóm tự thấy

- **Điểm yếu nhất:** Một số tập dữ liệu không có sàn luật riêng trong lịch lưu giữ (`anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`, `chat_ho_tro`, `diem_gps_tho`, `ghi_am_tong_dai`) và phân loại nhóm dữ liệu nhạy cảm cho `lich_su_chuyen` vẫn đang dựa trên giả định thận trọng của nhóm, chưa có văn bản xác nhận chính thức từ Pháp chế; ngoài ra quy trình tự động hóa xóa/ẩn danh và kiểm tra chất lượng 06:00 hằng ngày vẫn cần tích hợp chạy định kỳ thay vì chạy tay từng script.
- **Cách sửa trước Ngày 6–8:** Gửi danh sách câu hỏi căn cứ pháp lý đã ghi trong Charter cho Pháp chế xác nhận trước Ngày 6 (buổi Bảo vệ dữ liệu cá nhân), đồng thời thiết kế quy trình tự động hóa lịch xóa có ký duyệt của Owner và lưu biên bản xóa tại Văn phòng Governance ở Ngày 8.
