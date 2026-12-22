# Nhật ký thay đổi — VietTrans Play

## v2.0.0-beta.3 — 22/12/2026

**Sửa lỗi đọc thuyết minh tiếng Việt.** Tải một tệp `VietTrans-Portable.zip`, đã có sẵn 36 giọng.

### Sửa lỗi
- **Chế độ "Tiếng Việt · Chỉ thuyết minh" bớt hẳn bỏ chữ và đọc sai.** Trên bộ phụ đề mẫu, chữ bị bỏ giảm từ 18,9% xuống 1,1%, chữ sai từ 7,9% xuống 4,6%.
  - Lọc nền tốt hơn khi phụ đề nằm trên cảnh phim sáng.
  - Không còn bỏ câu chỉ khác câu trước một chữ.
  - Không còn mất câu ngắn khi thoại đổi nhanh.
- **Đọc tiếp khi bạn chuyển sang cửa sổ khác,** miễn vùng phụ đề vẫn nhìn thấy trọn vẹn. Khi vùng này bị che hoặc cửa sổ phim thu nhỏ, ứng dụng tự dừng rồi tự tiếp tục.

### Thay đổi
- **Bản dịch gần đây** chỉ giữ 10 câu mới nhất.

### Còn hạn chế
- Vẫn có lúc đọc sai dấu, nhất là phụ đề chữ nhỏ trên nền sáng. Nên bật **Lọc nền cho phụ đề sáng** và kéo khung sát phụ đề.
- Nếu xem phim trên trình duyệt, hãy để phim ở một cửa sổ riêng. Mở tab khác trong cùng cửa sổ sẽ làm ẩn phim nên ứng dụng không đọc được.

### Cập nhật
- Từ Beta 1 hoặc Beta 2: chọn **Cập nhật → Tải bản mới**. Tải xong, đóng ứng dụng, giải nén vào cùng vị trí và chọn thay thế tệp. Cài đặt được giữ nguyên.
- Dùng lần đầu: giải nén vào đường dẫn ngắn, ví dụ `C:\VietTrans`, rồi mở `VietTrans Play 2\VietTransPlay2.exe`. Không chạy trực tiếp trong ZIP.

## v2.0.0-beta.2 — 22/12/2026

**Chỉ cần tải một tệp `VietTrans-Portable.zip`.** Đã tích hợp 25 giọng VieNeu (15 Bắc, 2 Trung, 8 Nam), 10 giọng VIVOS và Yến Nhi. Tổng cộng 36 giọng đi kèm; giọng Windows tùy máy.

- Giải nén vào đường dẫn ngắn, ví dụ `C:\VietTrans`, rồi mở `VietTrans Play 2\VietTransPlay2.exe`. Không chạy trực tiếp trong ZIP.
- Vào **Chỉnh giọng** → **Giới tính: Tất cả** → **Tất cả vùng miền** để xem đầy đủ. VieNeu cần khoảng 1,4 GB RAM khi dùng.
- Từ Beta 1: chọn **Cập nhật → Tải bản mới**. Khi tải xong, đóng ứng dụng, giải nén vào cùng vị trí và chọn thay thế tệp. Không cần cài riêng gói VieNeu.

## v2.0.0-beta.1 — 22/12/2026

- **Cập nhật** trên thanh tiêu đề: mặc định kiểm tra GitHub lúc mở ứng dụng. Khi có phiên bản mới, nút đổi thành **Có bản mới**. Bạn có thể tắt kiểm tra tự động và kiểm tra thủ công bất cứ lúc nào.
- Chỉ tải khi bạn đồng ý. Kiểm tra SHA-256 trước khi mở thư mục chứa ZIP. Nếu mất mạng, phần dịch ngoại tuyến vẫn hoạt động.
- Bao gồm bảng điều khiển nổi, tùy chỉnh phụ đề và Auto Việt Hóa Menu. Tách vùng OCR phụ đề khỏi menu khi dùng đồng thời.

**Nâng cấp lần đầu từ bản cũ:** tải `VietTrans-Portable.zip` bên dưới. Từ Beta 1 trở đi, chọn **Cập nhật → Tải bản mới** khi có thông báo. Sau khi tải xong, đóng VietTrans, giải nén vào cùng vị trí để thay thế các tệp cũ rồi mở lại `VietTrans Play 2\VietTransPlay2.exe`. Không xóa thư mục `engine` nếu đã cài thêm giọng.

**Gói giọng tùy chọn:** [25 giọng VieNeu](https://github.com/tinhpham1723-maker/VietTrans-Play/releases/download/v2.0.0-beta/VietTrans-VieNeu-Voices.zip) không đổi, không cần tải lại.

## v2.0.0-beta — 22/12/2026

### Mới
- **Giọng thuyết minh theo cảm xúc:** 10 sắc thái: Bình thường, Vui vẻ, Buồn, Tức giận, Sợ hãi, Ngạc nhiên, Khẩn cấp, Thì thầm, Nghiêm túc, Hào hứng.
  - Tự nhận cảm xúc từ câu thoại, hoặc chọn tay.
  - Chỉnh được cường độ.
  - Mỗi sắc thái đổi nhịp, cao độ, ngữ điệu cuối câu, nhấn giọng, hơi thở và khoảng nghỉ, không chỉ đổi tốc độ.
- **Thêm giọng Việt offline:**
  - VIVOS: 10 giọng nam/nữ khác nhau.
  - VieNeu-TTS: 25 giọng Bắc, Trung, Nam, có cả giọng kể chuyện và giọng phim. Là gói tải riêng, tùy chọn.
  - Giữ nguyên Yến Nhi và giọng Windows.
- **Bảng "Chỉnh giọng" mới:**
  - Lọc theo giới tính và vùng miền.
  - Chọn cảm xúc tự động hoặc thủ công, chọn phong cách (thường, kể chuyện, phim).
  - Chế độ Nhanh hoặc Chất lượng cao.
  - Chỉnh tốc độ, cao độ, âm lượng; nghe thử; lưu giọng yêu thích.

### Sửa lỗi thuyết minh
- Không còn bỏ chữ, đọc lặp câu cũ, đọc chồng câu, hay đọc nội dung cũ sau khi tua.
- Hàng đợi đọc đủ câu, đúng thứ tự, dừng ngay khi tua.
- Tách các từ bị OCR dính liền, và lọc rác OCR trước khi đọc.

### Giữ nguyên
- Dịch Anh→Việt và Trung (giản thể/phồn thể)→Việt: cùng model, cùng kết quả dịch.
- OCR, giao diện, phím tắt F6–F11 (không cần Ctrl).
