# Checkpoint 1 · Data Governance Charter · Nhóm EA1204

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | https://github.com/Nguyenvantung04/K5-L3-Track5-DAY02-GI-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md | Đủ bảng RACI 5 quyết định trọng yếu (mỗi quyết định đúng 1 chữ A là chức danh nghiệp vụ) và 2 biên bản quyết định tách rõ tầng Owner và tầng Hội đồng. |
| Glossary và catalog (Ngày 3) | https://github.com/Nguyenvantung04/K5-L3-Track5-DAY03-GI-MetadataCatalog | Đạt baseline 11/11 đủ cả ba (owner, mô tả đã duyệt, DLCN) qua labkit, kèm 11 thuật ngữ đầy đủ sự kiện, khoảng thời gian và hệ thống nguồn. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | https://github.com/NguyenQuangDao/K5-L3-Track5-DAY04-2A202603614-NguyenQuangDao-DataQuality/tree/main/capstone/chat-luong | Đủ 15 quy tắc SQL chạy được cho các CDE, SLA 3 mức (2h/8h/24h), lineage 21 cạnh cột và hợp đồng báo trước 14 ngày dựa trên số liệu thật Ngày 4. |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | Đủ 20 trường có lớp nội bộ, loại DLCN cơ bản/nhạy cảm kèm điều khoản NĐ 356/2025/NĐ-CP và owner là chức danh nghiệp vụ khớp lịch lưu giữ. |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | Đủ 16 quy tắc (4 vai trò × 4 lớp) theo mặc định từ chối, có điều kiện ABAC (co_ticket;trong_ca) cho lớp Mật/Hạn chế, giải thích đủ Y01–Y10 và tách nhiệm vụ. |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | Đủ 10 tập dữ liệu, giữ đúng sàn luật (kế toán 120 tháng, vận tải 36 tháng, GSHT 12 tháng, camera lái xe 3 tháng, log 12 tháng), tách GPS app khỏi GSHT, tôn trọng giữ pháp lý và có câu hỏi cho Pháp chế. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành (hệ số cước) / Trưởng khối Tài chính (đơn vị tiền & doanh thu) | Giám đốc Vận hành (bảng chuyen_di) | Trưởng khối Tài chính | Trưởng khối Tài chính | Chưa khớp hoàn toàn (Ngày 3 gán theo bảng chuyen_di cho Vận hành; từ Ngày 4–5 thống nhất Trưởng khối Tài chính cho cột tiền tệ, cần cập nhật lại Catalog Ngày 3) |
| trang_thai | Trưởng khối Vận hành (dữ liệu chuyến đi) | Giám đốc Vận hành (bảng chuyen_di) | Giám đốc Vận hành | Giám đốc Vận hành (các trường bảng chuyen_di) | Khớp (Trưởng khối Vận hành và Giám đốc Vận hành là cùng một chức danh đứng đầu khối Vận hành) |
| tai_xe_id / hồ sơ tài xế | Trưởng khối Vận hành | Trưởng phòng Quản lý tài xế (tai_xe_ho_so); Giám đốc Vận hành (tai_xe_ung_dung); Giám đốc Tài chính (tai_xe_thanh_toan) | Giám đốc Vận hành | Giám đốc Vận hành (hồ sơ tài xế); Trưởng khối Tài chính (so_tai_khoan_ngan_hang) | Khớp ở cấp Khối Vận hành (cần hợp nhất chức danh Trưởng phòng Quản lý tài xế ở Ngày 3 về chuẩn Giám đốc Vận hành và tách riêng tài khoản chi trả cho Tài chính) |

## Điểm yếu nhất nhóm tự thấy

1. **Chuẩn hóa danh mục chức danh Owner xuyên suốt các ngày chưa hoàn toàn đồng nhất:** giữa Ngày 2–3 và Ngày 4–5 vẫn còn chênh lệch cách gọi (`Trưởng khối` vs `Giám đốc`) và ranh giới sở hữu cột `gia_cuoc_vnd` (Ngày 3 gắn theo bảng `chuyen_di` cho Vận hành, Ngày 4–5 chuyển về Tài chính). **Cách sửa:** Hội đồng dữ liệu ban hành một bảng danh mục chức danh Owner duy nhất và cập nhật đồng bộ lại Catalog Ngày 3 ở phiên rà soát gần nhất.
2. **Độ mịn kiểm soát truy cập & mốc tính lưu giữ ở mô hình hiện tại:** ma trận truy cập mới kiểm theo lớp dữ liệu (chưa lọc theo từng hàng/hồ sơ tài xế được giao ở `Y07`), còn lịch lưu giữ `anh_cccd_tai_xe` đang tính từ `cuoi_nam_tao` thay vì ngày tài xế nghỉ việc. **Cách sửa:** bổ sung kiểm soát mức hàng (row-level security theo ticket/hồ sơ được gán) ở tầng ứng dụng và chuyển mốc tính hạn lưu hồ sơ tài xế sang ngày chấm dứt hợp tác sau khi nhận xác nhận từ Pháp chế.
