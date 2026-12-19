# XueZhongWen V0.50 – Nghe hiểu theo cấp HSK

- 800 hội thoại mới (50 mẫu kịch bản có biến thể), 12.000 lượt thoại song ngữ, 3.700 câu trắc nghiệm 4 lựa chọn.
- Giữ nguyên 18 hội thoại gốc trong assets/listening_dialogues.json, mã câu hỏi và tiến độ cũ.
- Các gói mới assets/listening/HSK1.json đến HSK7-9.json được tải theo cấp độ. Danh sách hiển thị 20 bài/trang.
- Bổ sung cấp HSK7–9 riêng trong phần Nghe hiểu; ba dạng nghe câu vẫn giữ nguồn dữ liệu và cấp độ cũ.
- Giữ tính năng đọc TTS Android hiện có; chưa tách giọng nam/nữ, không đính kèm MP3.
- Đưa HSK6.json từ vựng (1.777 từ) đã tạo trước đó vào assets/vocab/, tạo lại vocab_index.json.
- Không thay nội dung HSK1–5 hay ngữ pháp.
- Độ khó phân theo nội dung và độ dài ước tính, chưa được giáo viên thẩm định toàn bộ; biến thể có thể dùng lại kết cấu.

## Cập nhật GitHub
1. Sao lưu mã nguồn hiện tại.
2. Giải nén ZIP đầy đủ và chép nội dung (bao gồm .github/workflows) vào repo.
3. Nếu repo còn chứa assets/vocab_lessons.json cũ từ trước V0.49, bỏ riêng file cũ này; V0.49 trở lên không dùng.
4. Commit và chạy Actions → Build Android APK. Workflow tự cập nhật chỉ mục từ vựng.
5. Vào Luyện nghe → Nghe hiểu → chọn cấp độ → chọn bài.

## Sửa dữ liệu
Mỗi file là mảng hội thoại. Các trường lines và translations cùng số phần tử,
các câu hỏi có id duy nhất, answer thuộc options. Giữ id ổn định khi sửa nội dung.
Không xóa file 18 bài cũ nếu muốn giữ khả năng ôn lại câu hỏi cũ.

Kiểm thử Python chạy trên môi trường hiện tại; chưa tạo APK hoặc thử TTS/micro
trên điện thoại thật.
