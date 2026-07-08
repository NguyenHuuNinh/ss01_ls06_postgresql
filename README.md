ĐỀ BÀI
Hệ thống Quản lý Bãi gửi xe Mini Parking (RFID)
I. Bối cảnh dự án (Business Context)
Hiện tại, bãi gửi xe của trường đang vận hành bằng vé giấy truyền thống. Quy trình thủ công này đang gây ra rất nhiều "nỗi đau" (pain points) cho ban quản lý:

Sinh viên thường xuyên làm nhàu nát hoặc mất vé giấy.
Tình trạng lấy nhầm xe do bảo vệ không thể đối chiếu chính xác.
Quy trình kiểm soát vào/ra chậm chạp, gây ùn tắc giờ cao điểm.
Cuối tháng, kế toán không thể thống kê chính xác doanh thu.
Giải pháp: Nhà trường quyết định chuyển đổi số bằng cách xây dựng hệ thống Mini Parking sử dụng thẻ từ RFID.

Luồng hoạt động: Xe vào (Quẹt thẻ ➔ Camera chụp biển số) ➔ Xe ra (Quẹt lại thẻ đó ➔ Camera chụp biển số ra ➔ So sánh ➔ Thu tiền).
II. Mục tiêu bài học
Thông qua dự án thiết kế này, bạn sẽ rèn luyện được:

Kỹ năng phân tích nghiệp vụ (BA): Chuyển hóa yêu cầu thực tế thành các bảng dữ liệu lưu trữ.
Kỹ năng thiết kế CSDL (Database Design): Xác định chuẩn xác Thực thể (Entity), Khóa chính (PK) và Mối quan hệ (1-1, 1-N, N-N)
III. Phân tích Yêu cầu Dữ liệu (Nghiệp vụ cốt lõi)
Hệ thống của bạn phải lưu trữ và quản lý được 4 cụm thông tin chính sau đây. Sinh viên cần đọc kỹ để xác định các cột dữ liệu sẽ vẽ trong bảng:

A. Quản lý Thẻ từ (Bảng rfid_cards) Thẻ từ là vật mang tính luân chuyển Một thẻ có thể được dùng cho sinh viên A hôm nay, và sinh viên B vào ngày mai. Hệ thống cần lưu:
Mã ID hệ thống (card_id): Mã số định danh tự động tăng, dùng làm Khóa chính (PK) để quản lý thẻ trong cơ sở dữ liệu
Mã định danh duy nhất của thẻ (rfid_code): Mã chip từ đọc được từ máy quét (Ví dụ: 1A2B3C4D). Ràng buộc không được phép trùng lặp
Trạng thái thẻ (status): Rất quan trọng để kiểm soát luồng xe. Gồm: AVAILABLE (Rảnh), IN_USE (Đang nằm trong bãi), LOCKED (Bị khóa) hoặc LOST (Báo mất)
Ngày tạo thẻ (created_at): Thời gian phôi thẻ từ được khởi tạo và nhập vào hệ thống để quản lý tài sản
B. Quản lý Chủ xe / Sinh viên (Bảng students) Dữ liệu này đóng vai trò "cứu cánh". Nếu sinh viên làm mất thẻ RFID, bảo vệ sẽ dùng thông tin này để tra cứu xem xe của sinh viên đó có đang trong bãi hay không để giải quyết cho lấy xe ra. Hệ thống cần lưu:
Mã sinh viên (student_id): Khóa chính (PK), mã số sinh viên duy nhất của trường.
Họ và tên (full_name): Tên đầy đủ của sinh viên.
Số điện thoại (phone): Thông tin liên hệ để gọi khi có sự cố khẩn cấp (cháy nổ, di dời xe).
Biển số xe (license_plate): Biển số xe đăng ký chính chủ. Đặt ràng buộc Unique để tìm kiếm nhanh khi sinh viên báo mất thẻ.
C. Quản lý Bảng giá (Bảng ticket_types) Giá vé có thể thay đổi theo từng năm học, do đó cần thiết kế bảng giá động để linh hoạt cấu hình mà không cần sửa code phần mềm. Hệ thống cần lưu:
Mã loại vé (ticket_type_id): Khóa chính (PK).
Tên loại vé (ticket_name): Tên gọi để phân loại (Ví dụ: Vé Ngày, Vé Đêm, Vé Tháng)
Đơn giá (price): Mức giá áp dụng tính bằng VNĐ (Ví dụ: 5000, 10000).
Mô tả (description): Ghi chú các quy định đi kèm (Ví dụ: "Vé đêm tính từ 18:00 đến 06:00 sáng hôm sau")
 

D. Quản lý Lượt gửi xe (Bảng parking_sessions) Đây là bảng "trái tim" của hệ thống, ghi nhận mọi lịch sử giao dịch ra vào bãi. Mỗi khi quẹt thẻ vào, một dòng dữ liệu mới sẽ được tạo ra. Hệ thống cần lưu:
Mã lượt gửi (session_id): Khóa chính (PK) định danh duy nhất cho mỗi một lần xe vào/ra bãi
Giờ vào (time_in): Dấu mốc thời gian hệ thống ghi nhận khi thẻ được quẹt ở cổng IN
Giờ ra (time_out): Dấu mốc thời gian xe quẹt thẻ ra khỏi bãi (Sẽ để trống/NULL nếu xe vẫn đang nằm trong bãi)
Biển số lúc vào (plate_in): Dữ liệu biển số xe do camera nhận diện lúc vào (Ví dụ: 29A-12345)
Biển số lúc ra (plate_out): Dữ liệu biển số xe do camera nhận diện lúc ra (Dùng để phần mềm và bảo vệ đối chiếu, chặn lỗi trộm xe)
Tổng tiền (total_fee): Số tiền khách phải trả lúc ra (Tính toán dựa trên loại vé và thời gian gửi)
Các quan hệ bắt buộc:

Làm sao để biết được lượt này đang sử dụng thẻ nào? (RFID)
Làm sao để biết được đang dùng vé loại nào? (ticket_types)
