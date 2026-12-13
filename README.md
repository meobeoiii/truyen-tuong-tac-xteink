# Truyện Chữ Tương Tác Tiếng Việt — Xteink X4 Pro (`v0.1.0`)

Ứng dụng đọc **Truyện Chữ Tương Tác (Interactive Fiction / Text Adventure)** thuần Việt dành cho máy đọc sách **Xteink X4 Pro** (chạy firmware gốc **XTOS Licorice**, không cần can thiệp firmware), đi kèm **Kho Truyện Online** tải trực tiếp qua Wi-Fi và hỗ trợ tự thêm truyện từ thẻ nhớ SD.

> **[!IMPORTANT] TUYÊN BỐ HƯ CẤU & PHÁP LÝ**
> Dù một số truyện lấy cảm hứng không gian tại các vùng miền, tỉnh thành có thật để tăng chất văn học, **toàn bộ cốt truyện, nhân vật, công trình cụ thể (nhà riêng, biệt thự, chùa chiền, cơ sở, tàu thuyền, trạm gác), tổ chức và sự kiện đều là sản phẩm hư cấu 100%** vì mục đích giải trí phi thương mại. Mọi sự trùng hợp (nếu có) đều là ngẫu nhiên. Xem toàn văn tại **[DISCLAIMER.md](./DISCLAIMER.md)**.

---

## 1. Tải & Cài đặt Ứng dụng (`truyenviet.xtapp` — `v0.1.0`)

1. Tải bản phát hành mới nhất tại mục **[Releases](https://github.com/meobeoiii/truyen-tuong-tac-xteink/releases/latest)** (hoặc tải trực tiếp file **[`truyenviet.xtapp`](./truyenviet.xtapp)**).
2. *(Chỉ làm 1 lần nếu máy chưa mở menu Ink App)*: Trên Xteink X4 Pro, vào **Settings → About**, chạm liên tiếp **10 lần** vào dòng **Model**.
3. Kết nối Xteink X4 Pro với máy tính ở chế độ **USB Mode**, chép `truyenviet.xtapp` vào thẻ nhớ SD.
4. Rút cáp, trên máy mở **All Files** (chọn bộ lọc **All**) → chạm vào `truyenviet.xtapp` → chọn **OK** (*Installed*).
5. Mở menu cạnh (`≡`) → **Ink App** → **Truyen Tuong Tac**.

> **Cập nhật App không dây (từ bản v0.1.0 trở đi):** Mỗi khi có bản cập nhật mới trên GitHub, mở mục **Kho Truyện Online** trên máy đọc sách sẽ tự báo nút **`★ Cập nhật vX.Y.Z`** — chạm vào để tải gói `.xtapp` mới thẳng về thư mục **`XTApps/truyenviet/files/truyenviet.xtapp`** qua Wi-Fi rồi bấm cài đè trong **All Files** mà không cần máy tính!

*(Tùy chỉnh hiển thị: Vào mục **Bố cục & Font** trong app để chọn bất kỳ font `.ttf` tiếng Việt nào có trên máy của bạn và tinh chỉnh cỡ chữ `16–36 px`, căn lề Trái / Đều 2 bên / Giữa, khoảng cách 2 bên lề và độ giãn dòng thoáng mắt).*

---

## 2. Tải thêm truyện qua Wi-Fi & Tự thêm truyện trên Thẻ nhớ SD

### A. Tải trực tiếp qua Wi-Fi (Kho Truyện Online)
1. Mở ứng dụng **Truyen Tuong Tac** → chạm **`Kho Truyện Online (GitHub) >>`**.
2. Máy tự động bật Wi-Fi đọc mục lục [`catalog.txt`](./catalog.txt) từ kho này.
3. Chạm vào truyện muốn đọc → bấm **`Tải về thẻ nhớ máy >>`**. File truyện sẽ được lưu thẳng vào **`XTApps/truyenviet/files/`**. Tải xong thoát ra là máy tự ngắt Wi-Fi, đọc Offline hoàn toàn (có thể xóa khỏi thẻ nhớ bất cứ lúc nào ngay trong app).

### B. Tự chép truyện `.truyen` vào Thẻ nhớ SD & Nhờ AI sáng tác
- Cắm cáp USB và chép bất kỳ file `.truyen` hoặc `.story` (UTF-8) nào vào thư mục **`XTApps/truyenviet/files/`** trên thẻ nhớ SD, mở app (hoặc bấm **`+ Thẻ SD & AI`** → **`Quét lại thư mục thẻ nhớ ngay`**) là đọc được ngay!
- Xem cú pháp đầy đủ và **Prompt mẫu nhờ ChatGPT / Gemini / Claude sáng tác truyện dài nhiều hồi** tại **[`HUONG-DAN-VIET-TRUYEN.md`](./HUONG-DAN-VIET-TRUYEN.md)**.

---

## 3. Danh mục nội dung trong kho

- **[`truyenviet.xtapp`](./truyenviet.xtapp)** (`v0.1.0`): Gói cài đặt ứng dụng tích hợp sẵn 3 truyện dài nhiều hồi (*Đêm Mưa Biệt Thự Bạch Tùng*, *Bí Ẩn Cổ Tự Sương Mù*, *Trạm Hải Đăng Sao Hỏa 2094*).
- **[`catalog.txt`](./catalog.txt)** & thư mục **[`stories/`](./stories/)**: Kho truyện dài trực tuyến cập nhật thường xuyên (*Kỳ Án Đêm Sương Phố Cảng*, *Bí Mật Trạm Gác Rừng Tràm*...).
- **[`HUONG-DAN-VIET-TRUYEN.md`](./HUONG-DAN-VIET-TRUYEN.md)**: Hướng dẫn chép truyện vào `XTApps/truyenviet/files/` và Prompt AI sáng tác truyện mới.
- **[`DISCLAIMER.md`](./DISCLAIMER.md)**: Toàn văn tuyên bố pháp lý, bản quyền và miễn trừ trách nhiệm.
