# ⚖️ Hệ thống Web Ôn tập Pháp luật Đại cương

Ứng dụng web tĩnh (HTML/CSS/JS thuần) hỗ trợ sinh viên ôn tập môn **Pháp luật Đại cương** theo từng chuyên đề. Dữ liệu lý thuyết và ngân hàng câu hỏi được tách thành các file độc lập giúp dễ dàng chỉnh sửa, bổ sung và mở rộng mà không làm ảnh hưởng đến giao diện hay chức năng hệ thống.

---

## 📁 Cấu trúc thư mục dự án

Đặt tất cả 4 file sau vào **cùng một thư mục** trên máy tính:

```text
on-tap-phap-luat/
├── index.html          # Giao diện chính & logic xử lý (Lý thuyết, Bài tập, Kiểm tra)
├── style.css           # Định dạng giao diện, tối ưu hiển thị trên máy tính & điện thoại
├── data-lythuyet.js    # Dữ liệu lý thuyết tóm tắt, ví dụ thực tế & câu hỏi Active Recall
├── data-cauhoi.js      # Ngân hàng câu hỏi trắc nghiệm (đã lọc trùng, hỗ trợ hàng trăm câu)
└── README.md           # Tài liệu hướng dẫn sử dụng và cập nhật dữ liệu
```

> **Lưu ý kỹ thuật:** Dữ liệu được lưu dưới dạng biến JavaScript (`.js`) thay vì `.json` để bạn có thể mở trực tiếp file `index.html` bằng trình duyệt (Chrome, Edge, Safari...) mà không gặp lỗi chặn bảo mật CORS khi chạy ngoại tuyến (offline).

---

## 🚀 Hướng dẫn sử dụng

1. Tải đầy đủ 4 file (`index.html`, `style.css`, `data-lythuyet.js`, `data-cauhoi.js`) vào cùng một thư mục.
2. Nhấp đúp chuột vào file **`index.html`** để mở bằng trình duyệt web.
3. **Tích chọn phạm vi học tập:** Sử dụng bảng checkbox phía trên để chọn một hoặc nhiều chương/phần muốn ôn tập.
4. **Chọn chế độ học:**
   * **📖 1. Lý thuyết:** Xem tóm tắt cốt lõi, ví dụ minh họa và bấm *Xem gợi ý trả lời* ở mục Active Recall để tự kiểm tra trí nhớ.
   * **✍️ 2. Bài tập:** Làm bài tập theo các phần đã chọn, hỗ trợ trộn ngẫu nhiên và hiển thị đáp án + giải thích ngay sau khi chọn.
   * **⏱️ 3. Kiểm tra:** Hệ thống tự động xáo trộn ngẫu nhiên **50 câu hỏi** (tính giờ 60 phút, thang điểm 10), chấm điểm và hiển thị chi tiết bài làm sau khi nộp bài.

---

## 🛠️ Hướng dẫn cập nhật & mở rộng dữ liệu

### 1. Thêm chủ đề / chương mới
Mở file **`index.html`**, tìm đến mảng `ALL_TOPICS` và khai báo thêm một đối tượng mới:

```javascript
const ALL_TOPICS = [
  // ... các chủ đề hiện có
  { id: "chuong-moi", title: "Tên chương mới hiển thị trên ô tích chọn" }
];
```

### 2. Cập nhật nội dung Lý thuyết (`data-lythuyet.js`)
Mở file **`data-lythuyet.js`**, thêm một đối tượng mới vào cuối mảng `DATA_LY_THUYET` (đảm bảo `topicId` khớp với `id` trong `ALL_TOPICS`):

```javascript
  {
    topicId: "phan-1",
    partName: "TÊN PHẦN / CHƯƠNG",
    title: "Tiêu đề mục lý thuyết",
    summary: "Nội dung tóm tắt cốt lõi...",
    example: "Ví dụ thực tế minh họa (có thể để trống \"\" nếu không cần)...",
    recall: [
      { q: "Câu hỏi tự kiểm tra 1?", a: "Gợi ý trả lời 1." },
      { q: "Câu hỏi tự kiểm tra 2?", a: "Gợi ý trả lời 2." }
    ]
  }
```

### 3. Thêm câu hỏi trắc nghiệm mới (`data-cauhoi.js`)
Mở file **`data-cauhoi.js`**, thêm câu hỏi mới vào cuối mảng `DATA_CAU_HOI`. File hỗ trợ lưu trữ hàng trăm câu hỏi mà vẫn đảm bảo tốc độ tải nhanh:

```javascript
  {
    "id": 164,
    "topicId": "vong-4",
    "section": "Vòng 4. Luật Hiến pháp",
    "q": "Nội dung câu hỏi mới?",
    "opts": [
      "Phương án A",
      "Phương án B",
      "Phương án C",
      "Phương án D"
    ],
    "a": 0, // Chỉ số đáp án đúng: 0 = A, 1 = B, 2 = C, 3 = D
    "exp": "Giải thích chi tiết vì sao chọn đáp án này."
  }
```

---

## ⚠️ Một số lưu ý khi chỉnh sửa file dữ liệu
* Luôn đặt dấu phẩy `,` ngăn cách giữa các khối `{ ... }` trong mảng.
* Nếu nội dung văn bản có chứa dấu ngoặc kép `"`, hãy dùng dấu nháy đơn `'` bên trong hoặc thêm ký tự thoát `\"` để tránh lỗi cú pháp JavaScript.
* Khi chỉnh sửa xong, chỉ cần lưu file (`Ctrl + S`) và tải lại trang web (`F5`) để áp dụng dữ liệu mới.
