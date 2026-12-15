# Truyện Chữ Tương Tác Tiếng Việt — Xteink X4 Pro (`v1.0.0`)

Ứng dụng đọc **Truyện Chữ Tương Tác (Interactive Fiction / Text Adventure)** thuần Việt dành cho máy đọc sách **Xteink X4 Pro** (chạy firmware gốc **XTOS Licorice**, không cần can thiệp firmware), đi kèm **Kho Truyện Online** tải trực tiếp qua Wi-Fi và hỗ trợ tự thêm truyện từ thẻ nhớ SD.

> **[!IMPORTANT] TUYÊN BỐ HƯ CẤU & PHÁP LÝ**
> Dù một số truyện lấy cảm hứng không gian tại các vùng miền, tỉnh thành có thật để tăng chất văn học, **toàn bộ cốt truyện, nhân vật, công trình cụ thể (nhà riêng, biệt thự, chùa chiền, cơ sở, tàu thuyền, trạm gác), tổ chức và sự kiện đều là sản phẩm hư cấu 100%** vì mục đích giải trí phi thương mại. Mọi sự trùng hợp (nếu có) đều là ngẫu nhiên. Xem toàn văn tại **[DISCLAIMER.md](./DISCLAIMER.md)**.

---

## 1. Tải & Cài đặt Ứng dụng (`truyenviet.xtapp` — `v1.0.0`)

1. Tải bản phát hành mới nhất: **[`truyenviet.xtapp`](./truyenviet.xtapp)**.
2. *(Chỉ làm 1 lần nếu máy chưa mở menu Ink App)*: Trên Xteink X4 Pro, vào **Settings → About**, chạm liên tiếp **10 lần** vào dòng **Model**.
3. Chép `truyenviet.xtapp` vào thẻ nhớ SD bằng cách nào cũng được như USB Mode, Dùng XTEINK app trên điện thoại, Cắm SD CARD vào máy tính (chép xong cắm lại thẻ vào máy X4P),...
4. Trên máy Xteink X4 Pro mở **Tệp** → chạm vào `truyenviet.xtapp` → chọn **OK** (*Installed*).
5. Mở menu cạnh (`≡`) → **Ink App** → **Truyen Tuong Tac**.

> **Cập nhật App không dây (OTA):** Mỗi khi có bản cập nhật mới trên GitHub, mở mục **Kho Truyện Online** trên máy đọc sách sẽ tự báo nút **`★ Cập nhật ứng dụng vX.Y.Z >>`** — chạm vào để tải gói `.xtapp` mới thẳng về thư mục **`XTApps/truyenviet/files/truyenviet.xtapp`** qua Wi-Fi rồi bấm cài đè trong mục **Tệp** mà không cần máy tính!

*(Tùy chỉnh hiển thị: Chạm biểu tượng bánh răng **Cài đặt** ở góc trên bên phải để chọn Font, tinh chỉnh cỡ chữ `16–36 px` cho cả giao diện lẫn trang đọc, căn lề Trái / Đều 2 bên / Giữa, khoảng cách 2 bên lề và độ giãn dòng).*

---

## 2. Tải thêm truyện qua Wi-Fi & Tự thêm truyện trên Thẻ nhớ SD

### A. Tải trực tiếp qua Wi-Fi (Kho Truyện Online)
1. Mở ứng dụng **Truyen Tuong Tac** → chạm **`Kho Truyện Online (GitHub) >>`**.
2. Máy tự động bật Wi-Fi đọc mục lục [`catalog.txt`](./catalog.txt) từ kho này.
3. Chạm vào truyện muốn đọc → bấm **`Tải về thẻ nhớ máy >>`**. File truyện sẽ được lưu thẳng vào **`XTApps/truyenviet/files/`**. Tải xong thoát ra là máy tự ngắt Wi-Fi, đọc Offline hoàn toàn (có thể xóa khỏi thẻ nhớ bất cứ lúc nào ngay trong app).

### B. Tự chép truyện `.truyen` vào Thẻ nhớ SD & Nhờ AI sáng tác
- Chép bất kỳ file `.truyen` hoặc `.story` (UTF-8) nào vào thư mục **`XTApps/truyenviet/files/`** trên thẻ nhớ SD, mở app (hoặc vào **`+ Thẻ SD & AI`** → bấm **`Quét lại`**) là đọc được ngay!
- Xem cú pháp đầy đủ và **Prompt mẫu nhờ ChatGPT / Gemini / Claude sáng tác truyện dài nhiều hồi** tại **[`HUONG-DAN-VIET-TRUYEN.md`](./HUONG-DAN-VIET-TRUYEN.md)**.

---

## 3. Danh mục nội dung trong kho

- **[`truyenviet.xtapp`](./truyenviet.xtapp)** (`v1.0.0`): Gói cài đặt ứng dụng tích hợp sẵn 3 truyện dài nhiều hồi (*Đêm Mưa Biệt Thự Bạch Tùng*, *Bí Ẩn Cổ Tự Sương Mù*, *Trạm Hải Đăng Sao Hỏa 2094*).
- **[`catalog.txt`](./catalog.txt)** & thư mục **[`stories/`](./stories/)**: Kho truyện dài trực tuyến cập nhật thường xuyên (*Kỳ Án Đêm Sương Phố Cảng*, *Bí Mật Trạm Gác Rừng Tràm*...).
- **[`HUONG-DAN-VIET-TRUYEN.md`](./HUONG-DAN-VIET-TRUYEN.md)**: Hướng dẫn chép truyện vào `XTApps/truyenviet/files/` và Prompt AI sáng tác truyện mới.
- **[`DISCLAIMER.md`](./DISCLAIMER.md)**: Toàn văn tuyên bố pháp lý, bản quyền và miễn trừ trách nhiệm.
