Họ và tên: Trần Kim Đức
MSSV: N26DTCN042
# Hướng dẫn thực hành Session 04: Xây dựng trang web HTML có cấu trúc chuẩn

- **Môn học:** IT-104 - Xây dựng ứng dụng web với HTML, CSS
- **Thời lượng:** 2 giờ (90 phút lab theo tài liệu hướng dẫn + 30 phút bài tổng hợp tại lớp ở thư mục `Bai tong hop tren lop`)
- **Bối cảnh:** Xây dựng cổng đăng ký và đặt hàng trực tuyến cho cửa hàng hư cấu **Ba Lô Mây Trắng** (nội dung văn bản lấy nguyên văn từ `noi_dung.txt`, ưu tiên hiển thị tốt trên điện thoại).

## 1. Phạm vi và quy ước mã của môn
- **Được dùng:** Kiến thức HTML cơ bản (Session 01) và biểu mẫu/điều hướng/ngữ nghĩa (Session 03), cộng thuộc tính mới `minlength` ở Chặng 5.
- **Không dùng:** CSS (kể cả thuộc tính `style`), JavaScript, ARIA (`role`, `aria-...`), mã máy chủ, thẻ `div` cho phần nào của trang, và các thẻ/thuộc tính chưa học (`fieldset`, `legend`, `datalist`, `checked`, `selected`, `title`...).
- **Quy ước viết mã:**
  - Thụt lề 2 khoảng trắng; tên thẻ và thuộc tính viết thường; giá trị thuộc tính đặt trong ngoặc kép.
  - Mọi thẻ không rỗng đều phải có thẻ đóng; thẻ không rỗng không viết kiểu tự đóng (`<textarea ... />`).
  - Mỗi trang có đúng một `<h1>`, cấp tiêu đề không nhảy bậc.
  - `id` viết thường, không dấu, nối bằng dấu gạch ngang (`-`); `name` viết thường, không dấu, nối bằng dấu gạch dưới (`_`).
  - Nhãn `<label>` đứng riêng, gắn với ô qua `for` trùng `id` (không bọc `<input>` bên trong `<label>`).

## 2. Mức AI áp dụng
- **AI-0 (Chặng 1–6 và Chặng 8):** Tự làm hoàn toàn, không nhờ AI viết mã hay tìm lỗi; được xem lại tài liệu Session 01 và Session 03.
- **AI-2 (Chặng 7):** Được nhờ AI giải thích thông báo công cụ và đề xuất cách sửa, nhưng mọi đề xuất phải tự kiểm chứng bằng công cụ và ghi rõ vào nhật ký.

## 3. Tóm tắt các chặng thực hành

| Chặng | Nội dung chính | Tầng | Mức AI | Thời lượng | Cách tự kiểm |
|---|---|---|---|---|---|
| 1 | Bộ khung trang (`<!DOCTYPE html>`, `<html lang="vi">`, `head`, `meta charset="UTF-8"`, `viewport`, `<title>Đặt hàng Ba Lô Mây Trắng</title>`, `body`) | Bắt buộc | AI-0 | 8 phút | `python kiem_tra.py 1`, W3C, 390 px |
| 2 | Khung ngữ nghĩa (`header`, `nav` 3 liên kết `#san-pham`, `#dat-mua`, `#luu-y`, `main` gồm `h1`, `section#san-pham` có `article` `Ba lô Mây 20`, `section#dat-mua`, `aside#luu-y`, `footer`), dàn ý chuẩn | Bắt buộc | AI-0 | 15 phút | `python kiem_tra.py 2`, ngăn Accessibility |
| 3 | Biểu mẫu `<form action="/dat-mua" method="post">` với 6 ô (`ho_ten`, `email`, `mat_khau`, `so_dien_thoai`, `so_luong`, `ngay_nhan`) và nút `Đặt mua` | Bắt buộc | AI-0 | 12 phút | `python kiem_tra.py 3`, bấm nhãn & gửi thử |
| 4 | Nhóm radio `thanh_toan` (`tien_mat`, `chuyen_khoan`), nhóm checkbox `dich_vu` (`theu_ten`, `goi_qua`, `ao_trum`), `select` `tinh_thanh` (6 lựa chọn), `textarea` `ghi_chu`, nút `Nhập lại` (`type="reset"`) | Bắt buộc | AI-0 | 15 phút | `python kiem_tra.py 4`, chọn/nhập lại |
| 5 | Thuộc tính xác thực (`required`, `minlength`, `placeholder`, `pattern="0[0-9]{9}"`, `min="1"`, `max="3"`, `value="1"`, `maxlength="200"`) | Bắt buộc | AI-0 | 12 phút | `python kiem_tra.py 5` hoặc `python kiem_tra.py` |
| 6 | Kiểm tổng hợp (script, W3C 0 lỗi 0 cảnh báo, 4 lần gửi thử biểu mẫu, ngăn Accessibility, 390 px và 1280 px) và ghi `starter/ket_qua_kiem.md` | Bắt buộc | AI-0 | 8 phút | Phiếu `starter/ket_qua_kiem.md` |
| 7 | Phản biện trang AI sinh (`phan_bien_ma_ai/trang-ai.html`) bằng 4 nguồn bằng chứng, sửa lỗi và ghi `phan_bien_ma_ai/nhat_ky.md` | Bắt buộc | AI-2 | 20 phút | Script, W3C, gửi thử, Accessibility, `nhat_ky.md` |
| 8 | Tra cứu đơn hàng (`MT` + 6 chữ số) và bảng phí giao hàng | Nâng cao | AI-0 | ~30 phút (ngoài giờ) | `python kiem_tra.py nang-cao` |
