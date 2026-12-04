# Checkpoint 1 · Data Governance Charter · Nhóm …

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | … | … |
| Glossary và catalog (Ngày 3) | … | … |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | https://github.com/NguyenQuangDao/K5-L3-Track5-DAY04-2A202603614-NguyenQuangDao-DataQuality/tree/main/capstone/chat-luong | Đủ 15 quy tắc SQL chạy được cho các CDE, SLA 3 mức (2h/8h/24h), lineage 21 cạnh cột và hợp đồng báo trước 14 ngày dựa trên số liệu thật Ngày 4. |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | Đã phân loại đủ 20 trường theo hai trục bảo mật nội bộ và phân loại pháp lý, các giá trị hợp lệ theo labkit. |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | Đủ 16 quy tắc cho 4 vai trò và 4 lớp dữ liệu, kiểm thử Y01–Y10, xử lý Y09 đúng mục đích, điều kiện truy cập và bảo đảm trách nhiệm bàn giao. |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | Đủ 10 tập dữ liệu, giữ đúng sàn luật (kế toán 120 tháng, vận tải 36 tháng, GSHT 12 tháng, camera lái xe 3 tháng, log 12 tháng), tách GPS app khỏi GSHT, tôn trọng giữ pháp lý và có câu hỏi cho Pháp chế. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | … | … | Trưởng khối Tài chính | Trưởng khối Tài chính | … |
| trang_thai | … | … | Giám đốc Vận hành | Giám đốc Vận hành | … |
| tai_xe_id / hồ sơ tài xế | … | … | Giám đốc Vận hành | Giám đốc Vận hành | … |

## Điểm yếu nhất nhóm tự thấy

…
