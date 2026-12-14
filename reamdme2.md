# Tổng hợp nhanh: Góc Máy Sạch (IT-104 – Session 02)

## 1. Quy tắc & phạm vi (`AI-0`)
- **30 phút cuối buổi**, làm cá nhân trên `starter/index.html` (giữ `cong_cu` cạnh thư mục bài). Mức `AI-0`: tự làm hoàn toàn, không nhờ AI viết mã hay tìm lỗi.
- **Chỉ dùng HTML Session 01:** Không CSS (kể cả `style`), không JS, không biểu mẫu, không thẻ bố cục ngữ nghĩa, không `caption`/`scope`/`colgroup`, không thẻ/thuộc tính lỗi thời (`font`, `center`, `border`, `align`), không dùng `table` làm bố cục. Bảng không đường kẻ là đúng.
- **Quy ước mã:** Thụt lề **2 khoảng trắng**; thẻ & thuộc tính chữ thường; giá trị trong ngoặc kép; thẻ không rỗng có thẻ đóng; **1 `h1`**, không nhảy cấp tiêu đề; ảnh có đủ `alt`, `width`, `height` đúng tỷ lệ; xóa sạch chú thích mẫu của tệp khởi đầu.

---

## 2. Thứ tự nội dung cần có
1. **Đầu trang (`<head>`):** `<!DOCTYPE html>`, `lang="vi"`, `<meta charset="UTF-8">` đầu `<head>`, `<meta name="viewport" ...>`, `<title>Góc Máy Sạch</title>`.
2. **Tiêu đề chính & ảnh:** Tiêu đề cao nhất `Góc Máy Sạch` -> ngay dưới là `images/may-tinh.png` (gốc **400 x 300 px**, hiển thị rộng **240 px** -> cao **180 px** để không méo), có `alt` mô tả hình.
3. **Câu giới thiệu:** Chép nguyên văn từ `starter/noi_dung.txt`, chỉ đánh dấu nội dung quan trọng đúng cụm `"chỉ nhận máy vào tối thứ Ba và tối thứ Năm"`.
4. **Mục `"Bảng giá dịch vụ"`:** Tách rõ đầu bảng (`Dịch vụ`, `Thời gian`, `Giá`) và thân bảng (4 hàng). **Mọi hàng chiếm 3 cột:** 3 dịch vụ đầu mỗi hàng 3 ô; hàng cuối (`Kiểm tra máy và tư vấn`) có 1 ô tên dịch vụ + 1 ô gộp ngang sang phải 2 cột = **3 cột** (không viết thêm ô thừa).
5. **Mục `"Đặt lịch"`:** 2 mục con cùng cấp:
   - `"Cần chuẩn bị"`: danh sách không thứ tự (**2 mục**).
   - `"Các bước"`: danh sách có thứ tự (**3 việc** theo đúng thứ tự).
6. **Mục `"Liên hệ"`:** 1 liên kết chữ bấm `"Mở phiếu đặt lịch"` tới địa chỉ trong `noi_dung.txt`, mở ở tab mới đầy đủ quy ước môn.

---

## 3. Tự kiểm 3 lớp & nộp bài
- **Script:** Chạy `python kiem_tra.py` trong thư mục bài -> mọi mục **Đạt**.
- **Trình kiểm W3C:** Tải `index.html` lên [Nu Html Checker](https://validator.w3.org/nu/) (*file upload*) -> **0 lỗi, 0 cảnh báo**.
- **Trình duyệt (`F12`):** Chế độ thiết bị **390 px** (và đối chiếu **1280 px**): chữ đọc rõ, không bị thu nhỏ, ảnh hiện đúng tỷ lệ, **không cuộn ngang**.
- **Nộp bài:** Nén `[Tên lớp]_IT104_Session02_TaiLop.zip` (ví dụ `CNTT1_IT104_Session02_TaiLop.zip`) gồm `starter/index.html` và `starter/images/may-tinh.png`; nộp theo hướng dẫn giảng viên trên [Chi tiết môn học | LMS Portal](url?id=13) (bật quyền xem công khai nếu nộp qua link).