# Hướng Dẫn Tự Viết & Nhờ AI Tạo Truyện Dài Cho Thẻ Nhớ SD

Ứng dụng **Truyện Chữ Tương Tác (`truyenviet.xtapp`)** hỗ trợ đọc không giới hạn các file truyện đuôi `.truyen` hoặc `.story` (lưu chuẩn mã hóa **UTF-8**) chép trực tiếp vào thẻ nhớ SD của máy đọc sách **Xteink X4 Pro**.

---

## 1. Cách chép truyện mới vào Xteink X4 Pro

1. Mở ứng dụng **Truyen Tuong Tac** trên máy Xteink X4 Pro ít nhất 1 lần để ứng dụng tự khởi tạo thư mục dữ liệu trên thẻ nhớ.
2. Cắm cáp kết nối Xteink X4 Pro với máy tính và bật **USB Mode** trên máy đọc sách.
3. Chép các file `.truyen` vào đúng thư mục dữ liệu của ứng dụng trên thẻ nhớ SD:
   - **`XTApps/truyenviet/files/`**
   *(Nếu muốn kiểm tra đường dẫn trực tiếp trên máy, mở app -> chạm nút **`+ Thẻ SD & AI`** trên thanh tiêu đề).*
4. Mở lại app (hoặc vào **`+ Thẻ SD & AI`** -> bấm **`Quét lại thư mục thẻ nhớ ngay`**), truyện mới sẽ xuất hiện ngay trong **Tủ truyện**!

---

## 2. Cú pháp file `.truyen` (cực kỳ đơn giản)

```text
title: Tên Truyện Của Bạn
genre: Trinh thám / Phiêu lưu / Cổ trang
author: Tên tác giả
about: Tóm tắt ngắn gọn nội dung truyện hiện ở trang giới thiệu.
start: mo_dau
stat: tinh_than | Tinh thần | 5
item: chia_khoa | Chìa khóa bạc | Mô tả vật phẩm hiện trong Túi đồ.
clue: buc_thu | Bức thư mật | Mô tả manh mối hiện trong Túi đồ.

== mo_dau
Đoạn văn mở đầu câu chuyện. Dòng trống tạo khoảng cách đoạn.
Có thể chèn biến như {tinh_than} hoặc câu chữ theo điều kiện:
{chia_khoa: Bạn đang giữ chiếc chìa khóa bạc.|Bạn chưa tìm được chìa khóa.}

* [1 lần] Nhặt chìa khóa dưới thảm ~ +chia_khoa -> nhat_khoa
* {chia_khoa ? Cần vật phẩm: Chìa khóa bạc} Mở cánh cửa bí mật -> can_phong_mat
* {buc_thu} Lựa chọn ẩn chỉ xuất hiện khi đã có Bức thư mật -> giai_ma

== nhat_khoa
Bạn nhặt được chiếc chìa khóa bạc lạnh buốt!
-> mo_dau

== can_phong_mat
Bạn đã khám phá ra bí mật cuối cùng của tòa lâu đài!
@ending: ket_1 | Kho Báu Ánh Trăng (Kết thúc Đích thực)
```

### Bảng tóm tắt ký hiệu nhanh
- `== ten_doan`: Bắt đầu một phân cảnh mới (tên đoạn chỉ dùng chữ cái ASCII không dấu, chữ số và dấu `_`).
- `* Nhãn lựa chọn -> ten_doan`: Một nút lựa chọn chuyển sang phân cảnh `ten_doan`.
- `* [1 lần] Nhãn -> ten_doan`: Lựa chọn chỉ bấm được **1 lần duy nhất** (sau khi chọn sẽ tự biến mất để không nhặt trùng đồ hay lặp thao tác; đặt `[1 lần]` trước hay sau `{dieu_kien}` đều được).
- `* {dieu_kien} Nhãn -> ten_doan`: Lựa chọn **ẩn** (chỉ hiện khi `dieu_kien` đúng, hỗ trợ `and`, `or`, `not`, `>=`, `<=`, `==`).
- `* {dieu_kien ? Gợi ý mở khóa} Nhãn -> ten_doan`: Lựa chọn **khóa có gợi ý** (luôn hiện khung `[Khóa]` kèm điều kiện để kích thích người chơi đi tìm vật phẩm/manh mối!).
- `~ +id_vat_pham` / `~ -id_vat_pham`: Nhận hoặc dùng mất vật phẩm/manh mối (tự động hiện thông báo trên đầu trang và cập nhật vào nút **Túi (N)**!).
- `~ diem += 1; tinh_than = min(100, tinh_than + 10)`: Cộng/trừ hoặc giới hạn trần/sàn chỉ số (`min`, `max`).
- `-> ten_doan`: Hiện nút **Tiếp tục** (hoặc chuyển thẳng nếu đoạn không có chữ).
- `@ending: ma_ket_thuc | Tên Kết Thúc`: Đánh dấu đoạn kết thúc và lưu vào **Bộ sưu tập Kết thúc** của truyện.

---

## 3. Prompt mẫu để nhờ ChatGPT / Gemini / Claude sáng tác truyện dài nhiều hồi

Bạn chỉ cần copy đoạn Prompt dưới đây gửi cho bất kỳ AI nào (ChatGPT, Gemini, Claude...), thay đổi chủ đề bạn thích rồi lưu kết quả thành file `ten-truyen.truyen` (mã hóa **UTF-8**) chép vào `XTApps/truyenviet/files/`:

> Hãy sáng tác giúp tôi một file truyện chữ tương tác tiếng Việt **dài kỳ, nhiều hồi** theo định dạng `.truyen` với chủ đề: **[ĐIỀN CHỦ ĐỀ BẠN MUỐN, ví dụ: Phá án cổ trang vùng núi Tây Bắc / Thám hiểm hang ngầm Quảng Bình / Sinh tồn trạm nghiên cứu biển sâu]**.
>
> Yêu cầu nội dung & độ dài bắt buộc để chơi được lâu, cuốn hút:
> 1. **Cấu trúc 3–4 Hồi dài (38–50+ phân cảnh `== ten_doan`)**: Mở đầu & khám phá không gian rộng -> Điều tra sâu, giải đố đa tầng, đối chất/vượt chướng ngại -> Cao trào bước ngoặt & nhiều nhánh kết. Mỗi phân cảnh viết **2–4 đoạn văn giàu hình ảnh, không khí và chiều sâu văn học** (không viết tóm tắt sơ sài).
> 2. **Quy tắc địa danh & pháp lý**: Có thể dùng tên tỉnh thành, vùng miền rộng có thật ở Việt Nam để tạo không khí chân thực, nhưng **tất cả công trình cụ thể (tên nhà, biệt thự, chùa, đền, tàu thuyền, trạm gác, cơ sở), tổ chức và nhân vật phải hư cấu 100%**.
> 3. **Khai báo phần đầu file** (trước dòng `==` đầu tiên): `title:`, `genre:`, `author:`, `about:`, `start: mo_dau`, từ 1–2 chỉ số `stat: id | Tên chỉ số | giá trị`, ít nhất **5 vật phẩm** `item: id | Tên | Mô tả` và **5 manh mối** `clue: id | Tên | Mô tả` (`id` chỉ dùng chữ cái ASCII không dấu và `_`).
> 4. **Tương tác & Giải đố sâu**:
>    - Dùng `* Lựa chọn -> ten_doan` cho các nhánh rẽ.
>    - Bắt buộc gắn `[1 lần]` (ví dụ `* [1 lần] Lục ngăn kéo ~ +chia_khoa -> luc_ngan`) cho mọi lựa chọn nhặt đồ, tra hỏi 1 lần hoặc tăng chỉ số để người chơi không bấm lặp vô hạn.
>    - Thiết kế ít nhất **6–8 lựa chọn khóa có gợi ý** theo cú pháp `* {dieu_kien ? Cần: Tên vật phẩm/manh mối} Nhãn -> ten_doan` và một số lựa chọn ẩn `* {dk1 and dk2} Nhãn -> ten_doan`.
> 5. **Kết thúc đa dạng**: Có **5–6 kết thúc khác nhau** (Kết thúc Đích thực, kết thúc thành công một phần, kết thúc bi kịch/thất bại, kết thúc bí mật). Mỗi đoạn kết có dòng `@ending: ket_1 | Tên Kết Thúc` và không có lựa chọn đi tiếp.
> 6. **Kiểm tra kỹ thuật**: Tên mọi phân cảnh `== ten_doan` chỉ dùng ký tự ASCII không dấu và `_`; mọi đích đến sau `->` đều phải tồn tại đúng một đoạn `== ten_doan` tương ứng và không có đoạn nào bị kẹt. Xuất toàn bộ nội dung trong 1 khung code text duy nhất.
