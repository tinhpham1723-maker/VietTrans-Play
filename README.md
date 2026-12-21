# 🎮 VietTrans Play 2 — v2.0.0-beta.1

Dịch và thuyết minh phụ đề game sang tiếng Việt theo thời gian thực. Chạy **ngoại tuyến**, **miễn phí**, không cần API trả phí.

> **Nền tảng:** hiện chỉ hỗ trợ **Windows 10/11 (64-bit)**. Android, macOS và iOS **chưa phát hành**.

## 📥 Tải xuống

| File | Dung lượng | Nội dung |
|---|---|---|
| [**VietTrans-Portable.zip**](https://github.com/tinhpham1723-maker/VietTrans-Play/releases/latest/download/VietTrans-Portable.zip) | ~335 MB | Bản đầy đủ: dịch Anh/Trung → Việt, OCR, giọng Yến Nhi, 10 giọng VIVOS, giọng Windows |
| [VietTrans-VieNeu-Voices.zip](https://github.com/tinhpham1723-maker/VietTrans-Play/releases/download/v2.0.0-beta/VietTrans-VieNeu-Voices.zip) | ~566 MB | *Tùy chọn:* thêm 25 giọng VieNeu theo vùng miền Bắc/Trung/Nam |

Trang phát hành: https://github.com/tinhpham1723-maker/VietTrans-Play/releases/latest
Mã SHA-256 của bản Portable nằm trong `SHA256SUMS.txt` ở trang phát hành.

## 🔄 Cập nhật từ Beta 1

- **Dùng lần đầu hoặc đang dùng bản cũ:** tải [bản Portable mới nhất](https://github.com/tinhpham1723-maker/VietTrans-Play/releases/latest/download/VietTrans-Portable.zip) ở trên. Không cần tải lại gói giọng VieNeu nếu đã cài.
- **Từ Beta 1:** ứng dụng kiểm tra GitHub khi mở. Chọn **Có bản mới → Tải bản mới**. Sau khi kiểm tra SHA-256, ứng dụng mở thư mục chứa ZIP. Đóng VietTrans, giải nén vào cùng vị trí, chọn thay thế rồi mở lại `VietTransPlay2.exe`.
- Nhấn **Cập nhật** để kiểm tra thủ công hoặc tắt tự kiểm tra. Không có mạng vẫn dịch được.
- Nhấn logo nổi để chỉnh nhanh phụ đề, giọng đọc và Auto Việt Hóa Menu. F9 chọn vùng phụ đề, F7 chọn vùng menu thủ công.

## ✨ Có gì mới trong v2.0.0 Beta

- **Thuyết minh theo cảm xúc:** có 10 sắc thái: Bình thường, Vui vẻ, Buồn, Tức giận, Sợ hãi, Ngạc nhiên, Khẩn cấp, Thì thầm, Nghiêm túc, Hào hứng.
  - Ứng dụng tự nhận cảm xúc từ câu thoại, hoặc bạn tự chọn.
  - Chỉnh được cường độ cảm xúc.
- **Thêm giọng Việt offline:**
  - 10 giọng VIVOS (nam và nữ).
  - 25 giọng VieNeu theo vùng miền, gồm giọng kể chuyện và giọng phim (gói tùy chọn).
  - Vẫn giữ giọng Yến Nhi và giọng Windows.
- **Bảng "Chỉnh giọng" mới:**
  - Lọc giọng theo giới tính và vùng miền.
  - Chọn cảm xúc (tự động hoặc thủ công) và phong cách.
  - Hai chế độ: Nhanh và Chất lượng cao.
  - Chỉnh tốc độ, cao độ, âm lượng; nghe thử; lưu giọng yêu thích.
- **Sửa lỗi thuyết minh:**
  - Không còn bỏ chữ, đọc lặp câu cũ, đọc chồng câu, hay đọc nội dung cũ sau khi tua.
  - Đọc đủ câu, đúng thứ tự.
  - Tách các từ bị OCR dính liền.
- **Giữ nguyên:** dịch Anh→Việt, Trung→Việt, OCR, giao diện, phím tắt F6–F11.

## ✨ Tính năng chính

- Nhận dạng phụ đề trên màn hình (OCR): tiếng Anh, tiếng Trung giản thể và phồn thể, tiếng Việt.
- Dịch ngoại tuyến Anh→Việt và Trung→Việt, hiển thị phụ đề tiếng Việt ngay trên game.
- Tự đọc phụ đề tiếng Việt, có cảm xúc.
- Chế độ "Tiếng Việt · Chỉ thuyết minh" cho game đã có phụ đề tiếng Việt.
- Tự dịch menu, dịch một lần, dịch chữ trong ảnh, lưu lịch sử bản dịch.
- Tùy chỉnh vị trí và cỡ phụ đề, tốc độ đọc.

## 📖 Cài đặt và sử dụng

1. Tải **VietTrans-Portable.zip**, rồi giải nén vào thư mục có đường dẫn ngắn, ví dụ `C:\VietTrans`.
2. Mở `VietTrans Play 2\VietTransPlay2.exe`.
   - Không cần cài Python hay môi trường lập trình.
   - Máy cần .NET Framework 4.8 (có sẵn trên Windows 10 bản 1903 trở lên và Windows 11).
3. Nếu Windows SmartScreen cảnh báo, bấm **More info**, rồi **Run anyway** (ứng dụng chưa được ký số).
4. Chạy game ở chế độ **cửa sổ** hoặc **cửa sổ không viền**.
5. Chọn **Ngôn ngữ game**, bấm **F9**, kéo chọn vùng phụ đề, rồi bấm **Enter**.
6. Mở **Chỉnh giọng** để chọn giọng, cảm xúc và phong cách.

Bạn có thể bấm **Mở màn hình mẫu** để thử trước khi vào game.

### Cài thêm giọng VieNeu (tùy chọn)

1. Đóng VietTrans Play 2.
2. Chạy `Tai-giong-VieNeu.cmd` trong thư mục ứng dụng. Công cụ sẽ tự tải gói từ GitHub, kiểm tra SHA256 và cài đặt.
   - Nếu đã tải sẵn `VietTrans-VieNeu-Voices.zip`, kéo thả file đó vào `Tai-giong-VieNeu.cmd`.
3. Khi dùng, giọng VieNeu cần khoảng 1,4 GB RAM và mất khoảng 1 giây cho mỗi câu trên CPU.

Muốn gỡ gói giọng VieNeu: xóa thư mục `engine\vieneu`.

## ⌨️ Phím tắt (không cần Ctrl)

| Phím | Chức năng |
|---|---|
| **F6** | Điều chỉnh vị trí phụ đề |
| **F7** | Tự động dịch menu |
| **F8** | Dịch một lần |
| **F9** | Chọn vùng chữ gốc |
| **F10** | Tạm dừng / Tiếp tục |
| **F11** | Bật / Tắt tự đọc phụ đề |

## 📱 Nền tảng

| Nền tảng | Trạng thái |
|---|---|
| 🟢 Windows 10/11 (64-bit) | Đã phát hành Beta |
| ⚪ Android | Chưa phát hành |
| ⚪ macOS | Chưa phát hành |
| ⚪ iOS | Chưa phát hành |

## 📜 Giấy phép thành phần

Xem thư mục `licenses` trong bản tải về.

| Thành phần | Giấy phép |
|---|---|
| Model dịch Argos/OPUS-MT | CC BY 4.0 |
| CTranslate2 | MIT |
| Tesseract | Apache-2.0 |
| Piper | MIT |
| espeak-ng | GPL-3.0 (có kèm link mã nguồn) |
| Giọng Yến Nhi | MIT, cấu hình VAIS1000 CC BY 4.0 |
| VieNeu-TTS và MOSS Audio Tokenizer | Apache-2.0 |

**Giọng VIVOS dùng giấy phép CC BY-NC-SA 4.0, chỉ được dùng phi thương mại.**

## ⚠️ Lưu ý

- Đây là bản Beta, có thể còn lỗi.
- Độ chính xác của bản dịch phụ thuộc vào chất lượng chữ và hình ảnh trong game.
- Dịch và đọc chạy trên máy. Kiểm tra cập nhật chỉ kết nối GitHub, không gửi ảnh màn hình hay nội dung phụ đề. Cài đặt được lưu tại `%LOCALAPPDATA%\VietTransPlay`.
- Bản cũ v1.0.0-beta vẫn còn trong mục [Releases](https://github.com/tinhpham1723-maker/VietTrans-Play/releases).

---

**❤️ VietTrans Play — Phá bỏ rào cản ngôn ngữ, tận hưởng thế giới game theo cách của bạn.**

Miễn phí sử dụng. Mã nguồn ứng dụng không được công khai.
