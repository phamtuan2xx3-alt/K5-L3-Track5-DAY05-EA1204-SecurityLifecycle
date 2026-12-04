# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | … | … | … | … |
| Sau khi sửa | … | … | … | … | … |

- Bộ nhận diện nào khó nhất, vì sao: …
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): …
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): …

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | … | … | … |
| CCCD | … | … | … |
| STK | … | … | … |
| THE | … | … | … |
| HO_TEN | … | … | … |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: …
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: …
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: …

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | … | … | … |
| Y02 | … | … | … |
| Y03 | … | … | … |
| Y04 | … | … | … |
| Y05 | … | … | … |
| Y06 | … | … | … |
| Y07 | … | … | … |
| Y08 | … | … | … |
| Y09 | … | … | … |
| Y10 | … | … | … |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: …

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 219.903.000 |
| AN_DANH | 1.798.000 |
| LUU_TRU_LANH | 1.427.000 |
| GIỮ PHÁP LÝ | 1.989.000 |

*(Tính tại ngày mặc định `2026-12-03`; còn `98.931.000` dòng đang ở trạng thái `GIỮ` vì chưa hết hạn.)*

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: `chuyen_di` (hợp đồng vận tải điện tử) tối thiểu 36 tháng theo Nghị định 158/2024/NĐ-CP, điểm c khoản 2 Điều 18; `du_lieu_gsht` tối thiểu 12 tháng và `hinh_anh_lai_xe` tối thiểu 3 tháng theo Thông tư 71/2024/TT-BCA, khoản 5 Điều 11 (trách nhiệm của đơn vị kinh doanh vận tải). `diem_gps_tho` không áp sàn GSHT vì đây là tọa độ GPS thu riêng từ app tài xế mỗi 5 giây để điều phối nội bộ, không phải dữ liệu từ thiết bị giám sát hành trình lắp trên xe; ngoài ra đây là dữ liệu vị trí định vị thuộc nhóm nhạy cảm (NĐ 356/2025/NĐ-CP, Điều 4) và dung lượng rất lớn nên nhóm đặt 6 tháng rồi xóa.
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: Các tập chưa có sàn luật chuyên ngành gồm `anh_cccd_tai_xe`, `anh_khuon_mat_tai_xe`, `diem_gps_tho`, `chat_ho_tro`, `ghi_am_tong_dai`. Câu hỏi gửi Pháp chế: với `anh_cccd_tai_xe` (nhất là tài xế đã nghỉ việc, hiện mô hình lab chỉ tính từ cuối năm tạo chứ chưa tính từ ngày chấm dứt hợp tác), CaseCo cần giữ bao lâu sau khi tài xế nghỉ để vừa đủ đối soát hợp đồng/thuế vừa đúng quy định xóa DLCN nhạy cảm theo NĐ 356/2025/NĐ-CP (điểm i khoản 1 Điều 4)? Ngoài ra, thời hạn tự đặt cho `anh_khuon_mat_tai_xe` (6 tháng, dùng đối chiếu sinh trắc học theo điểm đ khoản 1 Điều 4), `diem_gps_tho` (6 tháng), `chat_ho_tro` và `ghi_am_tong_dai` (24 tháng) cần công bố rõ ở đâu trước khi thu theo Luật 19/2023/QH15 (Điều 16, 17, 20)?
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: Dữ liệu đang bị giữ pháp lý là chứng cứ cho vụ việc tranh chấp, kiện tụng hoặc thanh tra (trong kho hiện có `chat_ho_tro`, `ghi_am_tong_dai`, `du_lieu_gsht` năm 2022 đang giữ cho vụ kiện tai nạn 8/2022). Nếu vẫn chạy lệnh xóa tự động khi hết hạn thì sẽ làm mất chứng cứ và gây rủi ro pháp lý cho CaseCo. Chỉ Trưởng ban Pháp chế (hoặc người có thẩm quyền ban hành lệnh giữ) mới được gỡ lệnh bằng văn bản khi vụ việc kết thúc; ví dụ lệnh giữ `anh_cccd_tai_xe` năm 2020 do thanh tra thuế đã hết hiệu lực ngày `2025-06-30` nên script chuyển về `XOA` bình thường.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: Data Owner phụ trách tập dữ liệu (chức danh nghiệp vụ như Trưởng khối Tài chính, Giám đốc Vận hành, Trưởng phòng Chăm sóc Khách hàng, Giám đốc An toàn thông tin) là người ký lệnh xóa/ẩn danh sau khi Pháp chế xác nhận không vướng lệnh giữ; Data Engineering/IT chỉ làm custodian chạy lệnh kỹ thuật. Bằng chứng xóa (nhật ký ghi tên tập dữ liệu, khoảng năm, số dòng, ngày xóa, người ký, người chạy, không chép lại dữ liệu gốc) được lưu ở kho nhật ký kiểm toán chỉ đọc để đối chiếu khi kiểm toán hoặc thanh tra.

**Kết luận:** …
