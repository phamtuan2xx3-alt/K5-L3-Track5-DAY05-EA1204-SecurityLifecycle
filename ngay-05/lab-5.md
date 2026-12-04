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
| Y01 | CẤP – DAY_DU | Có. Tổng đài viên cần họ tên và số điện thoại để gọi lại khách, có ticket và đang trong ca. | Không sửa. |
| Y02 | TỪ CHỐI | Có. Số CCCD tài xế không cần thiết cho mục đích gọi lại khách hàng. | Không sửa. |
| Y03 | TỪ CHỐI | Có. Không cấp trực tiếp dữ liệu vị trí và giá cước khi chưa có chính sách riêng cho mục đích huấn luyện mô hình giá. | Giữ nguyên ma trận. Đề xuất cung cấp tập dữ liệu phân tích riêng gồm khu vực đón, khoảng cách và giá cước, hạn chế khả năng nhận diện cá nhân. |
| Y04 | CẤP – TOKEN | Có, với điều kiện hai nguồn sử dụng định danh khách hàng được token hóa nhất quán để nối bảng mà không làm lộ số điện thoại. | Không sửa ma trận. Cần bảo đảm có khóa nối chung giữa hai nguồn. |
| Y05 | CẤP – CHE | Có điều kiện. Marketing không cần trực tiếp xem email đầy đủ để tạo chiến dịch. | Giữ nguyên ma trận. Bổ sung dịch vụ gửi email và kiểm tra trạng thái đồng ý tiếp thị của từng khách hàng trước khi gửi. |
| Y06 | TỪ CHỐI | Có. Marketing không cần tọa độ GPS chính xác của hành khách để gửi khuyến mãi. | Không sửa. |
| Y07 | CẤP – DAY_DU | Có điều kiện. Nhân viên vận hành cần kiểm tra số và ảnh CCCD để duyệt hồ sơ tài xế, có ticket và đang trong ca. | Giữ nguyên ma trận. Trong thực tế cần giới hạn quyền theo từng trường và từng hồ sơ tài xế được giao xử lý. |
| Y08 | TỪ CHỐI | Có. Yêu cầu truy cập thông tin sức khỏe không có ticket, ngoài ca làm việc và không thuộc mục đích được phép. | Không sửa. |
| Y09 | TỪ CHỐI | Có. Tổng đài viên có ticket nhưng không đáp ứng điều kiện trong ca làm việc. | Không sửa. |
| Y10 | CẤP – TONG_HOP | Có. Phân tích doanh thu theo kênh chỉ cần dữ liệu tổng hợp, không cần thông tin cá nhân chi tiết. | Không sửa. |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Trong quy trình cấp quyền truy cập dữ liệu Hạn chế, nhân viên nghiệp vụ gửi yêu cầu và nêu rõ mục đích; Data Owner xem xét, phê duyệt phạm vi và thời hạn truy cập; Data Custodian triển khai quyền theo nội dung đã được phê duyệt; bộ phận kiểm soát nội bộ rà soát nhật ký truy cập. Người yêu cầu không được tự phê duyệt và tự cấp quyền cho mình. Việc tách nhiệm vụ giúp hạn chế lạm dụng quyền, truy cập trái phép và bảo đảm khả năng truy vết trách nhiệm.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …
