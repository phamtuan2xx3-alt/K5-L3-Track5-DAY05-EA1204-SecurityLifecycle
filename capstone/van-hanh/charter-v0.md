# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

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

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng khối Tài chính
- CDE trọng yếu và số quy tắc của mỗi CDE: 15 quy tắc chạy được trong [quy-tac-cde.md](https://github.com/NguyenQuangDao/K5-L3-Track5-DAY04-2A202603614-NguyenQuangDao-DataQuality/blob/main/capstone/chat-luong/quy-tac-cde.md) và [dq_rules.sql](https://github.com/NguyenQuangDao/K5-L3-Track5-DAY04-2A202603614-NguyenQuangDao-DataQuality/blob/main/capstone/chat-luong/dq_rules.sql), gồm `chuyen_di.gia_cuoc_vnd` (3 quy tắc: DQ-R01–R03), `chuyen_di.trang_thai` (2 quy tắc: DQ-R04–R05), `chuyen_di.tai_xe_id` (2 quy tắc: DQ-R06–R07), `chuyen_di.kenh` (1 quy tắc: DQ-R09), `thanh_toan.don_vi` & `thanh_toan.so_tien` (2 quy tắc: DQ-R12–R13), cùng 5 quy tắc bảo vệ khóa/thời gian (`chuyen_id`, `ghi_nhan_luc`, `ket_thuc_luc`, `thoi_diem`).
- Mức sự cố 1/2/3 và SLA khoanh vùng: Định nghĩa thống nhất ở [sla.csv](https://github.com/NguyenQuangDao/K5-L3-Track5-DAY04-2A202603614-NguyenQuangDao-DataQuality/blob/main/capstone/chat-luong/sla.csv) và skill `caseco-dq-incident` — Mức 1 (sai lệch doanh thu/tiền bạc trực tiếp): SLA **2 giờ**; Mức 2 (sai đặc trưng mô hình/kênh/vận hành): SLA **8 giờ**; Mức 3 (trễ đồng bộ/cảnh báo sớm): SLA **24 giờ**.
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: Chặn pipeline (`chan`) với 4 quy tắc ảnh hưởng trực tiếp tiền bạc và nhân đôi doanh thu (`DQ-R02` giá âm, `DQ-R08` trùng `chuyen_id`, `DQ-R12` sai đơn vị `nghin_VND`, `DQ-R13` lệch số tiền thanh toán); cách ly (`cach_ly`) với 7 quy tắc lỗi cục bộ theo dòng (`DQ-R01`, `DQ-R03`–`DQ-R06`, `DQ-R11`, `DQ-R15`) để dòng sạch vẫn chạy; chỉ cảnh báo (`canh_bao`) với 4 quy tắc chưa làm sai ngay báo cáo tổng (`DQ-R07`, `DQ-R09`, `DQ-R10`, `DQ-R14`) tránh dừng pipeline mỗi ngày gây "chai lỳ cảnh báo".
- Lineage cột và thay đổi nguồn nguy hiểm nhất: Xem chi tiết 21 cạnh cột (gồm `FILTER`, `JOIN`, `GROUP_BY`, `CONDITIONAL`) tại [lineage-cot.md](https://github.com/NguyenQuangDao/K5-L3-Track5-DAY04-2A202603614-NguyenQuangDao-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md). Thay đổi nguy hiểm nhất là hệ thống thanh toán đổi `so_tien` sang đơn vị `nghin_VND` (làm tụt 1.000 lần `doanh_thu_theo_kenh.doanh_thu_vnd` dù kiểm kiểu dữ liệu vẫn xanh) và ứng dụng đổi chuỗi `trang_thai` (làm rơi chuyến qua cạnh `FILTER` ở bước 1 và gây train-serve skew ở bước 4).
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: Quy định tại [hop-dong-chat-luong.md](https://github.com/NguyenQuangDao/K5-L3-Track5-DAY04-2A202603614-NguyenQuangDao-DataQuality/blob/main/capstone/chat-luong/hop-dong-chat-luong.md) — bên cung cấp phải báo trước **14 ngày** trước khi thay đổi kiểu, danh mục hoặc đơn vị; Trưởng khối Tài chính là người quyết định chặn pipeline khi vi phạm.
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): Ví dụ lỗi 15 giao dịch ghi `nghin_VND` trong `thanh_toan_tuan48.csv` của CaseCo — (1) **Phòng ngừa (~1 triệu VND):** thêm validation cố định `don_vi = 'VND'` tại cổng thanh toán (2 giờ kỹ sư); (10) **Sửa sau khi vào kho (~10 triệu VND):** chạy `DQ-R12` chặn pipeline, khoanh vùng trong 2 giờ, đối soát 15 giao dịch với Kế toán và chạy lại backfill (~15 giờ công liên phòng ban); (100) **Để lọt tới quyết định (~100 triệu VND):** dashboard doanh thu kênh đối tác tụt giả, lãnh đạo cắt nhầm ngân sách marketing kênh đang sinh lời và mất uy tín đối soát với đối tác.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): Trợ lý AI chỉ đóng vai trò lập hồ sơ (qua script `profile.py`), nháp thẻ quy tắc gắn nhãn `(đề xuất)` và nháp 5-Why từ dữ kiện có thật; mọi ngưỡng số, mức sự cố, hành động chặn/cách ly và phân công Owner bắt buộc do con người và Owner nghiệp vụ trong [owners.md](https://github.com/NguyenQuangDao/K5-L3-Track5-DAY04-2A202603614-NguyenQuangDao-DataQuality/blob/main/capstone/skills/caseco-dq-rule/references/owners.md) duyệt trước khi áp dụng.
- Nhịp rà quy tắc và ngưỡng: Rà soát hằng tuần sau mỗi sự cố mới (bổ sung quy tắc phòng ngừa từ mục `Quy tắc mới` trong `nhat-ky-su-co.md`) và rà soát định kỳ hằng quý giữa Owner nghiệp vụ, Steward và Data Engineering để điều chỉnh ngưỡng theo biến động kinh doanh (như chiến dịch khuyến mãi mới).

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
- Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
- Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
- Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
- Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
- Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
- Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
- Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: Lịch lưu giữ cho 10 tập dữ liệu nằm tại [`ngay-05/lich-luu-giu.csv`](../../ngay-05/lich-luu-giu.csv). Các tập có sàn luật không đặt ngắn hơn sàn (chứng từ kế toán ghi sổ 120 tháng theo NĐ 174/2016/NĐ-CP Điều 13; hợp đồng chuyến đi điện tử 36 tháng theo NĐ 158/2024/NĐ-CP điểm c khoản 2 Điều 18; GSHT 12 tháng và camera người lái xe 3 tháng theo TT 71/2024/TT-BCA khoản 5 Điều 11; nhật ký đăng nhập 12 tháng theo NĐ 53/2022/NĐ-CP khoản 3 Điều 27); tập không có sàn luật đặt theo mục đích sử dụng và công bố trước khi thu theo Luật 19/2023/QH15 Điều 16, 17, 20. Data Owner nghiệp vụ ký lệnh xóa hoặc ẩn danh sau khi kiểm tra không vướng lệnh giữ; Data Engineering/IT thực thi và ghi biên bản/nhật ký xóa (chỉ lưu tên tập, năm, số dòng, thời gian, người duyệt, người chạy, không giữ lại dữ liệu gốc) vào kho nhật ký kiểm toán chỉ đọc. Trưởng ban Pháp chế có quyền đặt và gỡ lệnh giữ pháp lý bằng văn bản; dữ liệu đang giữ pháp lý không được xóa dù đã quá hạn.
- Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: Với `anh_cccd_tai_xe` (DLCN nhạy cảm theo NĐ 356/2025/NĐ-CP điểm i khoản 1 Điều 4), CaseCo cần lưu tối đa bao lâu sau khi tài xế ngừng hợp tác (tính từ ngày nghỉ việc thay vì cuối năm tạo) để đáp ứng kiểm tra hợp đồng/thuế mà không giữ quá mục đích; đồng thời đề nghị xác nhận hạn lưu công bố cho `anh_khuon_mat_tai_xe` (6 tháng), `diem_gps_tho` (6 tháng), `chat_ho_tro` và `ghi_am_tong_dai` (24 tháng).

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
