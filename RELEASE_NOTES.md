# v1.0.1

Bản cập nhật **v1.0.1**: Thiết kế mới biểu tượng Cuộn thư & Ngòi bút, sửa lỗi chuyển trang giới thiệu truyện Online và chuẩn hóa logic nhân quả & plot twist toàn bộ 19 bộ truyện.
- Thiết kế mới biểu tượng ứng dụng độc quyền (Cuộn thư cổ kết hợp sơ đồ rẽ nhánh & ngòi bút mực).
- Sửa lỗi chuyển trang (`turn_page`) khi xem phần giới thiệu truyện dài trong Kho Truyện Online.
- Rà soát toàn diện logic trình tự nhân quả (không tiết lộ tình tiết/lời khai chưa xảy ra) và nâng cấp kịch tính plot twist cho toàn bộ kho truyện tích hợp & trực tuyến.

# v1.0.0

Bản phát hành chính thức **v1.0.0** của ứng dụng **Truyện Chữ Tương Tác Tiếng Việt (`truyenviet.xtapp`)** dành cho máy đọc sách **Xteink X4 Pro** (chạy firmware gốc **XTOS Licorice**, không cần can thiệp firmware).

## Tính năng chính
- **Đọc truyện chữ phân nhánh nhiều hồi thuần Việt**: Hỗ trợ Hành trang vật phẩm, Manh mối phá án (`Túi (N)`), Chỉ số sinh tồn, Lựa chọn 1 lần (`[1 lần]`), Lựa chọn ẩn, Lựa chọn khóa có gợi ý (`[Khóa]`) và Bộ sưu tập Kết thúc cho từng truyện.
- **Tích hợp sẵn 3 truyện dài nhiều hồi**:
  1. *Đêm Mưa Biệt Thự Bạch Tùng* (Trinh thám – Phá án phòng kín tại Đà Lạt)
  2. *Bí Ẩn Cổ Tự Sương Mù* (Kỳ bí – Cổ phong tại Ninh Bình)
  3. *Trạm Hải Đăng Sao Hỏa 2094* (Sinh tồn – Khoa học viễn tưởng)
- **Tùy biến Font `.ttf` & Bố cục đọc chuyên sâu (nút bánh răng `Cài đặt`)**:
  - Hỗ trợ chọn tùy thích bất kỳ font `.ttf` tiếng Việt nào có sẵn trên máy của bạn (kèm chế độ chữ Không dấu dự phòng).
  - Tùy chỉnh **Cỡ chữ** (`16 px` – `36 px`, áp dụng đồng bộ cho cả giao diện và trang đọc), **Căn lề** (`Trái`, `Đều 2 bên`, `Giữa`), **Khoảng cách 2 bên lề** (`Hẹp`, `Vừa`, `Rộng`, `R.Rộng`) và **Giãn dòng thoáng mắt** (`Gọn`, `Thoáng`, `Rộng`, `R.Rộng`) cùng khung xem trước 1:1 trực tiếp.
- **Kho Truyện Online qua Wi-Fi (`meobeoiii/truyen-tuong-tac-xteink`) & Cập nhật không dây (OTA)**:
  - Tải truyện dài `.truyen` mới trực tiếp từ GitHub qua Wi-Fi, tự động ngắt Wi-Fi khi thoát kho để tiết kiệm pin.
  - Kiểm tra bản cập nhật mới ngay trong *Kho Truyện Online* và tải gói `truyenviet.xtapp` mới không dây thẳng về máy.
- **Thư mục dữ liệu thống nhất (`XTApps/truyenviet/files/`) & Hỗ trợ Thẻ nhớ SD + AI**:
  - Gom gọn toàn bộ cấu hình, tiến trình lưu, truyện tải Online và truyện tự chép trên thẻ nhớ vào duy nhất thư mục `XTApps/truyenviet/files/`.
  - Tích hợp trang hướng dẫn **`+ Thẻ SD & AI`** ngay trong ứng dụng (kèm tài liệu `HUONG-DAN-VIET-TRUYEN.md`) để bạn tự tạo truyện dài mới bằng ChatGPT / Gemini / Claude.
- **Quản lý, Xóa truyện & Pháp lý rõ ràng**: Xóa trực tiếp truyện đã tải khỏi thẻ nhớ hoặc ẩn/khôi phục truyện tích hợp; tích hợp trang tuyên bố hư cấu và bản quyền phi thương mại.

## Cài đặt & Nâng cấp
1. Tải file **`truyenviet.xtapp`** bên dưới và chép vào thẻ nhớ SD của Xteink X4 Pro (hoặc tải không dây vào `XTApps/truyenviet/files/truyenviet.xtapp` ngay trong mục *Kho Truyện Online* nếu nâng cấp từ bản cũ).
2. Trên máy Xteink X4 Pro mở **Tệp** → chạm vào `truyenviet.xtapp` → chọn **OK** (*Installed*).
3. Mở từ menu cạnh (`≡`) → **Ink App** → **Truyen Tuong Tac**.
