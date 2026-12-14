# Hướng dẫn nhanh Lab IT-104 (Session 02)

## 1. Quy tắc bắt buộc toàn bài
- **Chỉ dùng HTML Session 01:** Không CSS (kể cả `style`), không JS, không thẻ bố cục ngữ nghĩa, không thẻ/thuộc tính lỗi thời (`font`, `center`, `border`, `align`). Bảng không có đường kẻ là đúng.
- **Quy ước mã:** Thụt lề **2 khoảng trắng**; thẻ & thuộc tính chữ thường; giá trị trong ngoặc kép; thẻ không rỗng có thẻ đóng; **1 thẻ `h1`**, không nhảy cấp tiêu đề; ảnh có đủ `alt`, `width`, `height` (giữ đúng tỷ lệ); tên file/thư mục không dấu, chữ thường.
- **Mức AI:**
  - **Chặng 1–6 & 8 (`AI-0`):** Tự làm hoàn toàn.
  - **Chặng 7 (`AI-2`):** Được hỏi AI giải thích thông báo công cụ và đề xuất cách sửa, nhưng **phải tự kiểm chứng** và ghi vào nhật ký.

---

## 2. Lộ trình từng chặng

- **Chặng 1 (10 phút | `AI-0`):** Chuyển `chan-dung.png` vào `starter/images/chan-dung.png` (xóa bản ngoài). Hoàn thiện `<!DOCTYPE html>`, `<html lang="vi">`, `<meta charset="UTF-8">` đầu `<head>`, `<meta name="viewport" ...>`, `<title>Hồ sơ của An Nhiên</title>`. Chạy `python kiem_tra.py 1`.
- **Chặng 2 (15 phút | `AI-0`):** Đưa đúng nội dung `noi_dung.txt` vào `<body>`. Chia cấp tiêu đề theo dàn ý (không nhảy cấp), bọc đoạn văn trong `<p>`, chỉ nhấn mạnh đúng cụm `"đang tìm nhóm làm bài tập lớn"`. Chạy `python kiem_tra.py 2`.
- **Chặng 3 (12 phút | `AI-0`):** Chèn ảnh dưới tên (rộng `200px`, giữ đúng tỷ lệ gốc `400x400px`), viết `alt` ngắn gọn mô tả nội dung ảnh. Tạo **2 danh sách không thứ tự riêng** cho 2 nhóm kỹ năng (mỗi nhóm 3 mục). Chạy `python kiem_tra.py 3`.
- **Chặng 4 (8 phút | `AI-0`):** Thêm 2 liên kết sau câu mở đầu mục `"Liên hệ"`, mở tab mới đúng quy ước Lesson 03 (`https://example.com/an-nhien` và `https://example.com/an-nhien/bai-tap`). Chạy `python kiem_tra.py 4`.
- **Chặng 5 (15 phút | `AI-0`):** Dựng bảng `"Học vấn"` (4 cột, tách đầu bảng và thân bảng, dùng thẻ ô tiêu đề cho hàng tên cột), gộp ngang sang phải 2 cột ở hàng cuối sao cho **mọi hàng đều chiếm đúng 4 cột**. Chạy `python kiem_tra.py 5`.
- **Chặng 6 (10 phút | `AI-0`):** Kiểm đủ **3 lớp** và ghi số liệu thật vào `starter/ket_qua_kiem.md`:
  1. Script: `python kiem_tra.py`.
  2. W3C (`https://validator.w3.org/nu/` -> upload file): đạt khi **0 lỗi, 0 cảnh báo**. Thử xóa tạm thuộc tính gộp cột hàng cuối để xem W3C báo lỗi hay cảnh báo, rồi khôi phục và kiểm lại.
  3. Trình duyệt (`F12` -> chế độ thiết bị **390 px** và **1280 px**, không kéo cửa sổ; kiểm tra không cuộn ngang, đọc kích thước ảnh và bảng tại thẻ `Elements`).
- **Chặng 7 (20 phút | `AI-2`):** Soát `phan_bien_ma_ai/trang-ai.html` bằng cả 3 lớp (script trong `phan_bien_ma_ai`, W3C, thiết bị 390 px & `Elements`). Sửa lỗi, rà soát chỗ trùng kiểu, điền `phan_bien_ma_ai/nhat_ky.md` (ít nhất 5 dòng, có ít nhất 2 dòng `"Giữ"`, bằng chứng ghi số đo/thông báo công cụ, ghi trung thực việc hỏi AI ở cuối).
- **Chặng 8 (Tùy chọn, ~30 phút | `AI-0`):** Mở rộng trang hồ sơ: gộp dọc xếp loại `"Giỏi"` (2 hàng), thêm chân bảng rộng 4 cột, thêm mục `"Lời thầy dặn"` trước `"Liên hệ"`, thêm đường kẻ ngang và dòng `"Cập nhật lần cuối: tháng 11 năm 2026."` cuối trang. Chạy `python kiem_tra.py nang-cao`.

---

## 3. Lưu ý & nộp bài
- **Không sửa trên `Elements` rồi quên lưu file**; không dừng ở "0 lỗi" nếu còn cảnh báo W3C hoặc bị cuộn ngang ở **390 px**.
- **Nén `.zip`:** `[Tên lớp]_IT104_Session02_Lab.zip` (ví dụ `CNTT1_IT104_Session02_Lab.zip`) gồm `starter/` (`index.html`, `images/chan-dung.png`, `ket_qua_kiem.md`) và `phan_bien_ma_ai/` (`trang-ai.html`, `images/tram-sac.png`, `nhat_ky.md`).