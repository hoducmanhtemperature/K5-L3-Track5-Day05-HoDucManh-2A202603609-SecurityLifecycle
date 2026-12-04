# TEAM · Track 5 · Day 05

- **Tên nhóm**: Leveling (1 thành viên)
- **Lớp**: K5-L3-Track5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi**: Nhóm Leveling (tự soát chéo theo phiếu Checkpoint 1 trong `docs/handouts/14-checkpoint-1.md`)

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @hoducmanhtemperature | | | Toàn bộ 3 chu trình, 4 chặng Lab 5 (`phan-loai-truong.csv`, `nhan-dien.json`, `chinh-sach-che.json`, `ma-tran-truy-cap.csv`, `lich-luu-giu.csv`, `lab-5.md`) và Checkpoint 1 (`charter-v0.md`, `checkpoint-1.md`) |

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Chu trình 2 · truy cập | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Chu trình 3 · bảo vệ và vòng đời | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |
| Lab 5 | @hoducmanhtemperature | @hoducmanhtemperature | @hoducmanhtemperature |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @hoducmanhtemperature

- Việc đã làm: Hoàn thiện phân loại 20 trường dữ liệu, xây dựng 8 bộ nhận diện PII đạt F1 = 1.00 trên tập dev và che tập kiểm bằng `chinh-sach-che.json`, thiết lập ma trận truy cập RBAC+ABAC, lập lịch lưu giữ 10 tập dữ liệu tôn trọng sàn luật và lệnh giữ pháp lý, hoàn thiện Charter v0 và phiếu tự kiểm Checkpoint 1.
- Điều học được: Mã hóa không giải quyết được bài toán quyền riêng tư hay phân quyền (ai có khóa vẫn xem được toàn bộ), vì vậy phải kết hợp phân loại theo mức độ nhạy cảm, ma trận truy cập mặc định từ chối có điều kiện ABAC (`co_ticket;trong_ca`), token hóa tất định để nối bảng an toàn và lịch lưu giữ có lệnh giữ pháp lý.
