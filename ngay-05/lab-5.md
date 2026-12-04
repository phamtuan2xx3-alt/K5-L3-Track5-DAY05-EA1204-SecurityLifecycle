# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | 0 báo nhầm nhưng bỏ sót 72/84 thực thể (toàn bộ CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI và 13/16 SDT có dấu chấm, khoảng trắng hoặc +84) |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1.00 | 1.00 | 1.00 | Không có báo nhầm trên tập dev (0 báo nhầm, 0 bỏ sót trên 84 thực thể) |

- Bộ nhận diện nào khó nhất, vì sao: Trong 6 loại bắt buộc, `STK` và `CCCD` khó nhất vì dễ trùng với các dãy số nội bộ không phải dữ liệu cá nhân (như đơn khiếu nại 12 chữ số bắt đầu bằng `0` có mã tỉnh hợp lệ `001–096`, hoặc mã giao dịch và mã đơn 9–15 chữ số). Vì vậy phải đặt điểm nền thấp hơn ngưỡng `0.5`, đồng thời kết hợp từ khóa ngữ cảnh (`ngu_canh`), từ khóa loại trừ (`loai_tru`) và kiểm tra mã tỉnh (`ma_tinh_cccd`). Ngoài 6 loại bắt buộc, `HO_TEN` và `DIA_CHI` khó bao phủ tuyệt đối chỉ bằng regex vì tên đường dễ trùng tên người (như `Trần Hưng Đạo`), cần mô hình ngôn ngữ/NER trong thực tế.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Khi che dữ liệu trước lúc chia sẻ, bỏ sót đắt hơn báo nhầm vì để lọt dữ liệu cá nhân ra ngoài gây rủi ro pháp lý và quyền riêng tư. Nhóm đặt điểm nền `SDT` là `0.85` (cao hơn ngưỡng `0.5`) để không bỏ sót các tin nhắn chỉ viết `"và 0889.666.374"` không có từ `"gọi"` hay `"sđt"` đứng trước, chấp nhận rủi ro có thể báo nhầm một dãy 10 số bắt đầu bằng `03/05/07/08/09` đứng riêng lẻ nếu không trùng ngữ cảnh loại trừ.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): Nhóm tự thiết kế theo hướng dẫn Handout 13 (mẫu chuẩn kiểu Presidio cho `EMAIL`, `SDT`, `CCCD`, `BIEN_SO`, `STK`, `THE` và mở rộng `HO_TEN`, `DIA_CHI`), sau đó kiểm chứng và tinh chỉnh điểm nền, cửa sổ ngữ cảnh, từ loại trừ trên tập dev.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu | Cần nối bảng chat với bảng chuyến đi/hành khách và đếm tần suất khiếu nại theo khách mà không thấy số điện thoại thật; HMAC-SHA256 sau chuẩn hóa (`+84`/`0`) tạo mã ổn định cho cùng một số. |
| CCCD | `xoa` | Nhà khoa học dữ liệu | Dữ liệu định danh lớp Hạn chế, không phục vụ phân tích nội dung hỗ trợ hay nối bảng nên xóa bỏ hoàn toàn giá trị. |
| STK | `xoa` | Nhà khoa học dữ liệu | Số tài khoản ngân hàng là dữ liệu tài chính nhạy cảm, không cần cho phân tích dịch vụ hỗ trợ nên xóa bỏ hoàn toàn. |
| THE | `che:4` | Nhà khoa học dữ liệu | Chỉ giữ 4 số cuối của thẻ (khớp trường `thanh_toan.so_the_4_so_cuoi` theo thông lệ PCI-DSS) để phân loại sự cố trừ tiền hai lần mà không lộ số thẻ đầy đủ. |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Thay bằng nhãn giữ chỗ giúp bảo toàn cấu trúc câu tiếng Việt cho phân tích chủ đề mà không lộ danh tính hành khách hoặc tài xế (tương tự `EMAIL` dùng `thay:<EMAIL>`, `BIEN_SO` dùng `thay:<BIEN_SO>`, `DIA_CHI` dùng `thay:<DIA_CHI>`). |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: Toán tử `token` (HMAC-SHA256 tất định sau chuẩn hóa `SDT`) làm được vì cùng một số điện thoại luôn sinh ra cùng một mã `TK_SDT_...`, cho phép nối bảng giữa chat và chuyến đi; còn `thay` đổi mọi số điện thoại thành cùng một nhãn `<SDT>` nên không phân biệt được từng khách và không thể nối bảng. Vì token tất định có thể liên kết nhiều tập dữ liệu với nhau, chỉ dùng `token` cho đúng loại thật sự cần nối (`SDT`), không dùng cho `CCCD`, `STK` hay `EMAIL`.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Khóa `CASECO_KHOA_TOKEN` được lưu trong kho bí mật (KMS / Secrets Manager) ngoài repo do bộ phận Bảo mật / Data Custodian quản lý, tách biệt hoàn toàn với người nhận dữ liệu là Nhà khoa học dữ liệu để tránh dò ngược giá trị gốc. Nhân viên tổng đài mặc định làm việc trên bản che và chỉ được thấy số điện thoại thật khi đang trong ca trực (`trong_ca`) và có phiếu yêu cầu hỗ trợ đang mở từ khách hàng (`co_ticket`) cần liên hệ xử lý, kèm ghi nhật ký truy cập.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không được dán vào trợ lý AI công cộng. Dữ liệu đã token hóa vẫn là dữ liệu cá nhân đã giả danh (pseudonymized), chưa phải ẩn danh hoàn toàn vì vẫn có thể liên kết hành vi hoặc tái định danh khi kết hợp nguồn dữ liệu bổ sung; ngoài ra tệp còn chứa 4 số cuối thẻ và ngữ cảnh vận hành nội bộ, nên bản đã che vẫn thuộc lớp Nội bộ / Mật chứ không thuộc lớp Công khai.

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
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …
