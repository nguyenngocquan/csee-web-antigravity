# CSee - Hệ thống giải quyết vấn đề cho tổ chức

Dự án Website doanh nghiệp cao cấp (B2B Corporate Website) dành cho CSee, được thiết kế theo tiêu chuẩn tư vấn chiến lược Executive. Dự án được xây dựng hoàn toàn bằng Vanilla HTML, CSS, và JavaScript thuần để đảm bảo hiệu năng tối đa và tải trang chớp nhoáng.

## 🚀 Cách chạy dự án (Khởi chạy Local)

Do dự án chỉ tĩnh (HTML/CSS/JS), bạn **không cần** phải chạy `npm install` hay `npm run build` phức tạp. 

Tuy nhiên, để trải nghiệm tốt nhất (đặc biệt các CORS rule nếu có thay đổi), vui lòng chạy bằng một Local Web Server. Dưới đây là 3 cách đơn giản:

**Cách 1: Sử dụng npx (Nếu máy bạn có cài Node.js):**
Mở terminal tại thư mục của dự án và chạy lệnh:
```bash
npx serve .
```

**Cách 2: Sử dụng Python (có sẵn trên Windows/Mac):**
```bash
python -m http.server 8080
```

**Cách 3: Dùng Extension "Live Server" trên VSCode:**
- Mở thư mục bằng VSCode.
- Cài đặt extension *Live Server*.
- Click chuột phải vào file `index.html` > Chọn **Open with Live Server**.

👉 *Sau khi chạy lệnh, truy cập `http://localhost:8080` hoặc `http://localhost:3000` trên trình duyệt để sử dụng.*

## ✨ Cấu trúc hệ thống
- `index.html`: Mã nguồn giao diện chính, hệ thống HTML5 Semantics chuấn SEO.
- `style.css`: File định dạng giao diện cao cấp (Sử dụng CSS Custom Variables mạnh mẽ, hiệu ứng Glassmorphism & Micro-animations).
- `main.js`: Mã nguồn tương tác (Scroll animations, Sticky Header, FAQ Accordion).
- `assets/`: Thư mục chứa hình ảnh AI Executive do hệ thống tự sinh định dạng chất lượng cao.

## 📱 Khả năng tương thích
Responsive hoàn hảo cho: **Thiết bị di động (Mobile)**, **Máy tính bảng (Tablet)** và **Màn hình rộng (Desktop)**.
