# TEAM · Track 5 · Day 05

- **Tên nhóm:** EA1204
- **Lớp:** K5-L3-Track5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi:** Cập nhật theo phân cặp tại lớp

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | nguyenquangtiep | | | Phân loại và kiểm soát truy cập |
| 2 | phamtuan2xx3-alt | | | Việc 2: Nhận diện và che dữ liệu; Chặng 1–2 của Lab 5; Glossary & catalog trong Charter |
| 3 | NguyenQuangDao | | | Người 3 · Vòng đời dữ liệu và tích hợp Charter |

## Phân công ba đầu việc

Người 1 là @nguyenquangtiep, Người 2 là @phamtuan2xx3-alt, Người 3 là @NguyenQuangDao. Đây là phân công trách nhiệm đầu ra; vai Người gõ, Người đọc, Người chạy vẫn luân phiên theo từng chu trình.

### Người 1 · Phân loại và kiểm soát truy cập (40 điểm Lab)

- Hoàn thiện `ngay-05/phan-loai-truong.csv`: đủ 20 trường, lớp dữ liệu, loại dữ liệu cá nhân, căn cứ và owner là chức danh nghiệp vụ.
- Hoàn thiện `ngay-05/ma-tran-truy-cap.csv`: đủ 4 vai trò × 4 lớp; mặc định từ chối, đặc quyền tối thiểu, điều kiện ABAC và mục đích được phép.
- Chạy `py scripts/kiem_truy_cap.py`; điền Chặng 3 trong `ngay-05/lab-5.md` cho Y01–Y10, giải thích quyết định và một chỗ tách nhiệm vụ.
- Checkpoint 1: lấy RACI thật từ fork Ngày 2, viết mục Vai trò trong Charter; cung cấp nội dung phân loại và truy cập cho mục Ngày 5.
- Nghiệm thu: đủ 20 trường và 16 ô quyền hợp lệ, giải thích được cả 10 yêu cầu, owner khớp RACI. Lưu ý mã nguồn có kiểm `muc_dich_duoc_phep` theo danh sách phân cách bằng dấu `;`, dù handout 13 ghi cột này chỉ để đọc.

### Người 2 · @phamtuan2xx3-alt · Nhận diện và che dữ liệu (45 điểm Lab)

- Hoàn thiện `ngay-05/nhan-dien.json`: EMAIL, SDT, CCCD, BIEN_SO, STK, THE; HO_TEN và DIA_CHI là phần mở rộng nếu còn thời gian.
- Chạy `py scripts/quet_pii.py` trước và sau khi sửa; phân tích báo nhầm, bỏ sót trên tập dev. Ghi Precision, Recall, F1 và nguồn regex đúng thực tế vào Chặng 1 trong `ngay-05/lab-5.md`.
- Hoàn thiện `ngay-05/chinh-sach-che.json` theo người nhận; chạy `py scripts/quet_pii.py --tap kiem --che`, đọc soát bản xuất và hoàn thiện Chặng 2.
- Bàn giao `ket-qua/chat_kiem_da_che.csv`; giữ khóa token ngoài repo và không đưa `ket-qua/phat_hien_kiem.csv` vào bài nộp.
- Checkpoint 1: lấy glossary/catalog và baseline thật từ fork Ngày 3, viết mục Glossary & catalog; cung cấp nội dung kỹ thuật bảo vệ và quản lý khóa cho mục Ngày 5.
- Nghiệm thu: đủ sáu loại bắt buộc, có số đo dev trước/sau, chính sách che đủ các loại nhận diện và lý do theo người nhận. Mục tiêu F1 tập kiểm ≥ 0,95 theo rubric; nhóm không có nhãn tập kiểm nên không tự khẳng định đạt điểm này hoặc chỉnh mẫu để khớp riêng tập kiểm.

### Người 3 · @NguyenQuangDao · Vòng đời dữ liệu và tích hợp Charter (15 điểm Lab + tích hợp Checkpoint)

- Hoàn thiện `ngay-05/lich-luu-giu.csv` cho 10 tập: thời hạn tháng, căn cứ, hành động hết hạn và owner nghiệp vụ; giữ `tinh_tu=cuoi_nam_tao` theo mô hình lab.
- Kiểm tra văn bản và điều khoản cho các tập có sàn luật; trường hợp chưa chắc ghi câu hỏi cho Pháp chế. Phân biệt GPS của app với GSHT và tôn trọng giữ pháp lý.
- Chạy `py scripts/kiem_luu_giu.py`; ghi tổng số dòng theo hành động, trả lời bốn câu hỏi và viết Kết luận ở Chặng 4 trong `ngay-05/lab-5.md`. Script mặc định tính tại 2026-12-03; ghi rõ ngày nếu dùng `--ngay` khác.
- Checkpoint 1: lấy kết quả thật từ fork Ngày 4 để viết mục Lineage và chất lượng dữ liệu; ghép đóng góp của cả ba người thành đủ chín ý mục Ngày 5 trong `capstone/van-hanh/charter-v0.md`.
- Điền `capstone/checkpoint-1.md`, phối hợp soát owner của ba CDE qua các ngày, gọi tên điểm yếu nhất và cách sửa; thu phần INDIVIDUAL của từng thành viên.
- Nghiệm thu: đủ 10 lịch có căn cứ và hành động hợp lệ, giải thích giữ pháp lý; Charter đủ bốn mục có bằng chứng thật Ngày 2–4; cả hai lệnh `py -m labkit` và `py -m labkit --checkpoint-1` thành công. Labkit chỉ kiểm hình thức, cần cả nhóm đối chiếu nội dung với RUBRIC.md.

### Thứ tự phối hợp và tránh xung đột

1. Cả nhóm thống nhất owner dựa trên RACI/catalog các ngày trước và người nhận bản đã che. Người 1 bàn giao phân loại sớm vì script truy cập phụ thuộc file này; Người 2 và Người 3 làm phần riêng song song.
2. Trong `ngay-05/lab-5.md`, Người 2 sửa Chặng 1–2, Người 1 sửa Chặng 3, Người 3 sửa Chặng 4 và Kết luận. Người 3 ghép Charter sau khi nhận nội dung từ hai người còn lại.
3. Soát chéo vòng: Người 1 đọc phần Người 2, Người 2 đọc phần Người 3, Người 3 đọc phần Người 1. Cùng đối chiếu owner xuyên suốt RACI, catalog, owners.md, phân loại và lịch lưu giữ.
4. Không sửa `du-lieu/` hoặc công cụ chấm để làm đẹp kết quả. Không tự tạo số liệu Ngày 2–4 khi chưa có fork nguồn. Hoàn tất tự kiểm rồi đẩy lên `main` của fork nhóm theo SUBMISSION.md.

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần                             | Người gõ | Người đọc | Người chạy |
| -------------------------------- | -------- | --------- | ---------- |
| Chu trình 1 · phân loại          | @nguyenquangtiep | @phamtuan2xx3-alt | @NguyenQuangDao |
| Chu trình 2 · truy cập           | @phamtuan2xx3-alt | @NguyenQuangDao | @nguyenquangtiep |
| Chu trình 3 · bảo vệ và vòng đời | @NguyenQuangDao | @nguyenquangtiep | @phamtuan2xx3-alt |
| Lab 5                            | @nguyenquangtiep · @phamtuan2xx3-alt · @NguyenQuangDao | Luân phiên từng chặng | Luân phiên từng chặng |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @NguyenQuangDao

- Việc đã làm: Điền lịch lưu giữ cho 10 tập dữ liệu trong `ngay-05/lich-luu-giu.csv`, chạy `scripts/kiem_luu_giu.py` để hoàn thiện Chặng 4 trong `ngay-05/lab-5.md`, chép mục Lineage và chất lượng dữ liệu từ fork Ngày 4 sang Charter và cập nhật phần liên quan trong `capstone/checkpoint-1.md`.
- Điều học được: Phân biệt được dữ liệu có sàn luật (như thiết bị GSHT theo TT 71/2024/TT-BCA hay chứng từ ghi sổ 10 năm theo NĐ 174/2016/NĐ-CP) với dữ liệu thu từ app (`diem_gps_tho`), hiểu cách lệnh giữ pháp lý chặn xóa khi hết hạn và lý do Data Owner nghiệp vụ phải là người ký lệnh xóa thay vì IT.

### @phamtuan2xx3-alt

- Việc đã làm: Xây dựng và tinh chỉnh bộ nhận diện dữ liệu cá nhân trong `ngay-05/nhan-dien.json` (đạt F1 = 1.00 trên tập dev cho cả 6 loại bắt buộc và 2 loại mở rộng), thiết lập `ngay-05/chinh-sach-che.json` cho Nhà khoa học dữ liệu, xuất `ket-qua/chat_kiem_da_che.csv` bằng khóa ngoài repo, hoàn thiện Chặng 1–2 trong `ngay-05/lab-5.md`, và cập nhật mục `Glossary & catalog` trong `capstone/van-hanh/charter-v0.md` từ số liệu thực tế của fork Ngày 3 (`K5-L3-Track5-DAY03-GI-MetadataCatalog`).
- Điều học được: Phân biệt được đánh đổi giữa precision và recall khi che dữ liệu cá nhân, cách kết hợp ngữ cảnh, từ loại trừ và kiểm tra Luhn/mã tỉnh để lọc bẫy dãy số nội bộ, cũng như lý do chỉ nên dùng `token` tất định cho trường cần nối bảng và giữ khóa tách biệt với người nhận dữ liệu.

### @nguyenquangtiep

- Việc đã làm: Phân loại 20 trường dữ liệu của CaseCo theo lớp bảo mật nội bộ và loại dữ liệu cá nhân; xây dựng ma trận truy cập gồm 16 quy tắc, kết hợp RBAC và ABAC; kiểm thử 10 yêu cầu truy cập với kết quả 5 cấp quyền và 5 từ chối; đánh giá kết quả và hoàn thành báo cáo Chặng 3.
- Điều học được: Hiểu sự khác biệt giữa phân loại bảo mật nội bộ và phân loại dữ liệu cá nhân theo pháp luật; biết áp dụng nguyên tắc đặc quyền tối thiểu, mặc định từ chối, kiểm soát truy cập theo mục đích và tách nhiệm vụ. Nhận ra rằng phân quyền theo lớp dữ liệu vẫn có nguy cơ cấp quyền quá mức nếu không bổ sung kiểm soát theo từng dòng và từng cột.
