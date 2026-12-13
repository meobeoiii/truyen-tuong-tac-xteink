# Truyện Chữ Tương Tác Tiếng Việt — Xteink X4 Pro (`v0.1.0`)

Ứng dụng đọc **Truyện Chữ Tương Tác (Interactive Fiction / Text Adventure)** thuần Việt dành cho máy đọc sách **Xteink X4 Pro** (chạy firmware gốc **XTOS Licorice**, không cần can thiệp firmware), đi kèm **Kho Truyện Online** tải trực tiếp qua Wi-Fi.

> **[!IMPORTANT] TUYÊN BỐ HƯ CẤU & PHÁP LÝ**
> Dù một số truyện lấy cảm hứng không gian tại các vùng miền, tỉnh thành có thật để tăng chất văn học, **toàn bộ cốt truyện, nhân vật, công trình cụ thể (nhà riêng, biệt thự, chùa chiền, cơ sở, tàu thuyền), tổ chức và sự kiện đều là sản phẩm hư cấu 100%** vì mục đích giải trí phi thương mại. Mọi sự trùng hợp (nếu có) đều là ngẫu nhiên. Xem toàn văn tại **[DISCLAIMER.md](./DISCLAIMER.md)**.

---

## 1. Tải & Cài đặt Ứng dụng (`truyenviet.xtapp` — `v0.1.0`)

1. Tải file **[`truyenviet.xtapp`](./truyenviet.xtapp)** ngay trong kho lưu trữ này.
2. *(Chỉ làm 1 lần nếu máy chưa mở menu Ink App)*: Trên Xteink X4 Pro, vào **Settings → About**, chạm liên tiếp **10 lần** vào dòng **Model**.
3. Kết nối Xteink X4 Pro với máy tính ở chế độ **USB Mode**, chép `truyenviet.xtapp` vào thư mục gốc thẻ nhớ SD.
4. Rút cáp, trên máy mở **All Files** (chọn bộ lọc **All**) → chạm vào `truyenviet.xtapp` → chọn **OK** (*Installed*).
5. Mở menu cạnh (`≡`) → **Ink App** → **Truyen Tuong Tac**.

*(Mẹo hiển thị đẹp nhất: Chép font `.ttf` tiếng Việt như Literata, Bookerly, Noto Serif vào thư mục `fonts/` trên thẻ nhớ, sau đó vào mục **Font & Cỡ** trong app để chọn font và cỡ chữ từ `16 px` đến `36 px`).*

---

## 2. Tải thêm truyện mới qua Wi-Fi (Kho Truyện Online)

1. Mở ứng dụng **Truyen Tuong Tac** → chạm **`Kho Truyện Online (GitHub) >>`**.
2. Máy tự động bật Wi-Fi đọc mục lục [`catalog.txt`](./catalog.txt) từ kho này.
3. Chạm vào truyện muốn đọc → bấm **`Tải về thẻ nhớ máy >>`**. Tải xong thoát ra là máy tự ngắt Wi-Fi, đọc Offline hoàn toàn (có thể xóa khỏi máy bất cứ lúc nào).

---

## 3. Danh mục nội dung trong kho

- **[`truyenviet.xtapp`](./truyenviet.xtapp)** (`v0.1.0`): Gói cài đặt ứng dụng tích hợp sẵn 3 truyện (*Đêm Mưa Biệt Thự Bạch Tùng*, *Bí Ẩn Cổ Tự Sương Mù*, *Trạm Hải Đăng Sao Hỏa 2094*).
- **[`catalog.txt`](./catalog.txt)** & thư mục **[`stories/`](./stories/)**: Kho truyện trực tuyến cập nhật thường xuyên (*Kỳ Án Đêm Sương Phố Cảng*, *Bí Mật Trạm Gác Rừng Tràm*...).
- **[`DISCLAIMER.md`](./DISCLAIMER.md)**: Toàn văn tuyên bố pháp lý, bản quyền và miễn trừ trách nhiệm.
