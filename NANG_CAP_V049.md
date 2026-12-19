# XueZhongWen V0.49
## 1. Tách từ vựng thành từng file HSK
- Thay thế `assets/vocab_lessons.json` cũ bằng thư mục `assets/vocab/`.
- Các file vẫn là danh sách bài học như V0.48, xuống dòng indent 2, không thay đổi nội dung hay ID.
- HSK1: 20 bài / 300 từ; HSK2: 19 / 277; HSK3: 34 / 507; HSK4: 67 / 993; HSK5: 105 / 1.575.
- Tổng: 245 bài, 3.652 từ, 54.780 câu hỏi gốc.
- `assets/vocab_index.json` là chỉ mục nhẹ để tìm kiếm, hiện cấp độ, đếm bài, ôn tập, bảo toàn ID. Không nhập thủ công vào đây.
- Khi mở ứng dụng, chỉ đọc index nếu cập nhật; khi cần bài tập/chi tiết từ, mới đọc dữ liệu HSK tương ứng. Mặc định chỉ giữ một pack đầy đủ trong cache.
- Không mất tiến độ, yêu thích, lịch ôn hoặc điểm cũ nếu cài nâng cấp giữ nguyên dữ liệu ứng dụng. Nên sao lưu trước khi cài.

## 2. 6 câu luyện tập cho mỗi từ
1. Chọn nghĩa đúng.
2. Điền phần thiếu.
3. Xếp câu.
4. Dịch Trung sang Việt.
5. Dịch Việt sang Trung.
6. **Luyện nói: đọc lại câu tiếng Trung** (mỗi câu chọn độc lập ngẫu nhiên từ ba ví dụ có sẵn).

Câu nói được tạo khi luyện chứ không thêm bản sao câu hỏi vào các JSON HSK. Người học thấy câu chữ Hán, nghĩa, có nút Nghe mẫu, bấm micro đọc lại, xem chữ Hán nhận dạng được rồi Kiểm tra đáp án. Điểm nhận dạng chữ Hán >=80/100 được đánh giá đúng, tương tự phần phát âm trước đây. Đây không phải điểm đo âm tiết hay thanh điệu; kết quả tùy thuộc bộ nhận dạng Android, quyền micro, tiếng ồn và kết nối (dịch vụ có thể cần mạng). Nếu không có dịch vụ/micro, có nút Bỏ qua; câu bỏ qua không tính sai, không đưa điểm cao mới vào bài chưa hoàn thành, không tự động nâng mức nhớ từ do bài chưa đủ sáu câu.

Áp dụng cho luyện từng từ, luyện cả bài, từ điển chi tiết và ôn từ vựng. Bài 14–15 từ có 84–90 câu. Nút Luyện lại chọn ngẫu nhiên bộ câu khác, giữ nguyên danh sách từ.

## 3. Thêm HSK6 trở đi
Đặt các file `HSK6.json`, `HSK7.json`, `HSK8.json`, `HSK9.json` hoặc `HSK7-9.json` trong `assets/vocab/`. Dùng cấu trúc giống HSK1.json: danh sách bài có id, title, words, mỗi từ có metadata và 15 câu gốc (3 câu mỗi dạng). ID bài phải đúng cấp, ví dụ HSK6-L01; ID câu như APPVOC-hsk6-001-ex1-zh_to_vi; không trùng ID với dữ liệu hiện có.
Sau khi chỉnh sửa bất cứ pack nào ở máy tính chạy:
```bash
python vocab_repository.py
python -m unittest discover -s tests -v
```
Workflow GitHub tự tạo lại index trước khi kiểm thử/build, kể cả thay đổi nội dung không đổi kích thước file. Nếu thêm pack mới không có index, app có thể đọc pack mới để lập metadata; khi phát hành chính thức vẫn nên tạo lại index. Đề luyện HSK đòi đủ số từ/câu hỏi phù hợp (20 từ ở HSK1–2, 25 từ ở cấp sau).

## 4. Cập nhật GitHub
Giải nén bản ZIP (không tải nguyên ZIP lên thay cho mã nguồn). Thay mã nguồn V0.48 bằng nội dung V0.49. **Xóa riêng file cũ assets/vocab_lessons.json khỏi repository** nếu cập nhật bằng cách đè file; file này không còn được sử dụng và không nằm trong ZIP mới. Giữ thư mục .github/workflows. Commit và chạy Actions → Build Android APK → Run workflow.
Khi phân tách, file HSK lớn nhất hiện chỉ 12,60 MB. Tách file làm giảm kích cỡ từng file và giảm RAM khi học; tổng APK không nhất thiết giảm, vì nội dung vẫn đầy đủ và có index. Chưa xác minh nguyên nhân mọi lỗi build, APK hay micro trên thiết bị thực tại môi trường này.

## 5. Kiểm tra
- Kiểm tra đối chiếu toàn bộ các bài và từ gốc với dữ liệu sau khi tách.
- 60 bài kiểm thử Python (chứa kiểm tra nạp index, cache, HSK mới, bảo toàn ID, 6 câu, điểm nhận dạng và bỏ qua). Chưa chạy giao diện Kivy hoặc build APK Android.
