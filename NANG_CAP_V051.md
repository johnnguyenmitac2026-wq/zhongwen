# XueZhongWen V0.51 – Luyện nghe đầy đủ và giọng A/B

## Dữ liệu
* 5.722 câu nghe tiếng Trung giản thể kèm nghĩa tiếng Việt, mỗi câu dùng được cho ba chế độ: nghe chọn nghĩa, nghe điền từ, nghe sắp xếp câu. Tổng cộng 17.166 câu hỏi với ID riêng cho từng chế độ.
* Dữ liệu gốc đã có được tái sử dụng để tránh soạn lại nghĩa và ví dụ; ưu tiên câu mẫu chính của từng từ HSK1–6, chọn câu khác nếu trùng hoặc không phù hợp. HSK4 giữ 986/993 từ có câu phù hợp, bỏ bảy trường hợp không đạt điều kiện chọn câu. HSK7–9 gồm 245 câu trích từ các kịch bản hội thoại V0.50 và 55 câu mới soạn.
* Đáp án điền là một mảnh từ/cụm từ nguyên vẹn của câu; từ đơn một chữ Hán cũng hợp lệ. Dữ liệu sắp xếp ưu tiên mảnh từ/cụm từ đã có hoặc phân tách bằng từ điển, không phải tách tất cả thành từng chữ.
* Phương án gây nhiễu của trắc nghiệm lấy từ câu cùng cấp, ưu tiên độ dài/kiểu câu tương tự, được xáo trộn mỗi lượt. Phân tách từ và phương án gây nhiễu dùng quy tắc tự động, chưa được giáo viên duyệt từng câu.
* Pinyin cả câu chỉ có khi khớp dữ liệu sẵn có; trường trống hợp lệ.
* Bảy gói đọc theo cấp, 10 câu ngẫu nhiên mỗi lượt. Không nạp cùng lúc toàn bộ gói; ôn tập chỉ nạp các gói có ID cần tìm, vẫn hỗ trợ ID ôn cũ.

| Gói | Câu mẫu | Chọn nghĩa | Điền từ | Xếp câu |
|---|---:|---:|---:|---:|
| HSK1 | 300 | 300 | 300 | 300 |
| HSK2 | 277 | 277 | 277 | 277 |
| HSK3 | 507 | 507 | 507 | 507 |
| HSK4 | 986 | 986 | 986 | 986 |
| HSK5 | 1575 | 1575 | 1575 | 1575 |
| HSK6 | 1777 | 1777 | 1777 | 1777 |
| HSK7-9 | 300 | 300 | 300 | 300 |
| Tổng | 5722 | 5722 | 5722 | 5722 |

Các file nằm trong assets/listening_sentences/. Không nhầm với assets/listening/ (800 hội thoại cũ, 3.700 câu hỏi), hay assets/vocab/ (từ vựng). Giữ nguyên dữ liệu HSK1–6 từ vựng, 18 hội thoại gốc và 800 bài V0.50.

## Giọng đọc A/B
1. Vào Luyện tập → Luyện nghe → Cài đặt giọng đọc A/B hoặc mở một hội thoại và bấm Cài đặt/nghe thử.
2. Đợi danh sách giọng tiếng Trung do engine Android cung cấp. Chọn giọng nghe giống nam cho A và giọng nghe giống nữ cho B. Bấm Nghe thử riêng để kiểm tra. Lựa chọn được lưu cùng tiến độ.
3. Tự động chọn hai tên giọng khác nhau nếu khả dụng, ưu tiên giọng không cần mạng và tên có dấu hiệu male/female khi có. **Android Voice không có trường giới tính chuẩn**; mặc định không thể bảo đảm hai giọng là nam/nữ thật.
4. Chỉ có một giọng hoặc chọn cùng một giọng: TTS dùng hai mức cao độ làm khác biệt A/B và báo rõ, không phải hai giới tính thực.
5. Chọn tốc độ 0,5–1,5x và khoảng nghỉ 250–1500 ms. Nghe toàn bộ A/B hoặc hiện lời thoại để nghe từng lượt. Câu hỏi nghe hiểu có nút nghe lại chính hội thoại A/B.
6. Dừng, phát lại, chuyển trang hoặc đưa app ra nền sẽ dừng luồng đọc. Các chế độ câu đơn vẫn dùng giọng Mandarin mặc định, không đổi cao độ.
7. Nếu giọng cần mạng, phải có kết nối. Cài gói tiếng Trung trong phần Chuyển văn bản thành giọng nói của Android để có thêm giọng; tên và số giọng tùy thiết bị/engine. Bấm tải lại sau khi cài. Không có MP3 và không gửi dữ liệu sang dịch vụ riêng của ứng dụng; TTS hệ thống có thể sử dụng mạng tùy lựa chọn engine.

## Cập nhật GitHub
Sao lưu, giải nén toàn bộ ZIP V0.51 vào kho mã nguồn, giữ .github/workflows/build-apk.yml. Nếu kho còn assets/vocab_lessons.json khổng lồ từ trước V0.49, bỏ riêng file cũ đó. Commit và chạy Actions → Build Android APK. Workflow tái tạo chỉ mục từ vựng và chạy kiểm thử. Dữ liệu đã tích hợp, không cần tự gộp. Có thể chỉnh thêm các mảng hội thoại/câu nghe, giữ id duy nhất và ổn định; kiểm thử schema không buộc số lượng câu mới phải bằng đúng số ban đầu.

## Kiểm tra
66 kiểm thử Python đạt trên môi trường hiện tại; kiểm tra cả 17.166 câu hỏi, nạp theo cấp, lựa chọn giọng và tiến độ ôn cũ. SpeechBridge được biên dịch bằng Java với lớp mô phỏng API Android; harness kiểm tra lần lượt A/B, độ trễ sau khi hoàn tất lượt, dừng/phát lại, nghe thử, cao độ dự phòng và lỗi. Đây KHÔNG phải biên dịch APK thật: chưa có Android SDK/Kivy và chưa thử giọng TTS trên điện thoại. Chưa xác nhận ứng dụng hoạt động với mọi engine/thiết bị.

Tài liệu API tham khảo: https://developer.android.com/reference/android/speech/tts/Voice
