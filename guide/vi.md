# Pung

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · [English](../guide/en.md) · [Français](../guide/fr.md) · [Español](../guide/es.md) · **Tiếng Việt** · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)

<p align="center"><img width="760" src="../docs/assets/voice-to-page.jpg" alt="Bạn nói, chữ hiện ngay tại con trỏ"></p>

## Bạn nói, chữ hiện ngay tại con trỏ

Pung biến lời nói thành văn bản có thể chỉnh sửa. Bạn tự chọn dịch vụ nhận dạng giọng nói và biên tập văn bản.

**[Hướng dẫn thiết lập ↗](https://iameteor.github.io/Pung/vi.html#setup)** · [Xem trước giao diện](https://iameteor.github.io/Pung/vi.html#features) · [MIT](../LICENSE)

> Tính năng khác nhau tùy nền tảng. Ảnh minh họa là giao diện tiếng Trung của bản macOS phát hành trực tiếp. Ảnh chụp giao diện sử dụng dữ liệu minh họa.

### Ví dụ

| Bạn nói | Sau khi biên tập |
| --- | --- |
| Ừm, thứ Tư mình họp nhé, à không, ba giờ chiều thứ Năm, nhớ mang theo tài liệu API. | Mình họp lúc 3 giờ chiều thứ Năm nhé. Nhớ mang theo tài liệu API. |

## Bắt đầu trên Mac

### 1. Lần đầu mở ứng dụng

Nếu đã cài Pung, hãy mở ứng dụng và cho phép dùng micrô khi được hỏi. Để dùng một phím duy nhất và tự động dán vào ứng dụng khác, hãy cấp quyền Trợ năng cho Pung.

### 2. Chọn dịch vụ nhận dạng giọng nói

Trong phần Nhận dạng và mô hình (识别与模型) của Cài đặt, dùng dịch vụ của hệ thống nếu không muốn nhập khóa. Nếu chọn nhận dạng thời gian thực của Alibaba Cloud Bailian, hãy nhập khóa API DashScope của bạn, cho phép gửi âm thanh rồi kiểm tra kết nối.

**ASR tùy chỉnh** — ASR tùy chỉnh hỗ trợ dịch vụ chuyển giọng nói thành văn bản tương thích với OpenAI và không yêu cầu xác thực. Nhập URL và tên mô hình, rồi thử bằng đoạn âm thanh mẫu. Dùng HTTPS khi kết nối qua Internet.

### 3. Kết nối mô hình ngôn ngữ

Bật «整理与翻译», chọn nhà cung cấp rồi mở «连接设置». Nhập tên mô hình và khóa API của bạn. Kiểm tra bên nhận, cho phép gửi văn bản và từ vựng, sau đó lưu và kiểm tra kết nối. Có thể bỏ qua nếu chỉ cần chuyển lời nói thành văn bản.

<p align="center"><img width="680" src="../docs/assets/connect.png" alt="Cần nhập gì cho từng dịch vụ?"></p>

### 4. Nói thử một câu

<kbd>Ctrl</kbd> → <img src="../docs/assets/listening.png" height="24" alt="Nhập liệu bằng giọng nói"> → <kbd>Ctrl</kbd>

Đặt con trỏ vào ô nhập trống, nhấn Ctrl bên trái, nói một câu rồi nhấn lại và kiểm tra kết quả. Nếu ứng dụng nhập giọng nói khác dùng cùng phím tắt, hãy thoát ứng dụng đó trước.

<p align="center"><img width="680" src="../docs/assets/shortcuts.png" alt="Phím tắt"></p>

## Tính năng chính

### Nhập liệu bằng giọng nói

Trên Mac, nhấn phím Ctrl bên trái để bắt đầu, nhấn lại để kết thúc. Pung tự dán văn bản đã biên tập vào ô đang nhập. Nếu không dán được, bạn có thể sao chép.

<p align="center"><img width="700" src="../docs/assets/result.png" alt="Sau khi biên tập"></p>

### Dịch

Trên Mac, bấm vào nút Dịch để chọn một trong 16 ngôn ngữ đích. Để dịch riêng lần này, dùng phím tắt mặc định Option + Shift + E.

<p align="center"><img width="680" src="../docs/assets/translate.png" alt="Dịch"></p>

<details><summary>Ngôn ngữ đầu ra</summary>

<p align="center"><img width="680" src="../docs/assets/preferences.png" alt="Ngôn ngữ đầu ra"></p>

</details>

### Đặt câu hỏi bằng giọng nói

Chọn «百科问答» để đọc câu trả lời trong cửa sổ chính. Nếu dùng phím tắt hỏi đáp, câu trả lời sẽ hiện trong cửa sổ nổi. Bạn có thể sao chép câu trả lời. Pung không tự dán hoặc tìm kiếm trên web.

<p align="center"><img width="420" src="../docs/assets/ask.png" alt="Đặt câu hỏi bằng giọng nói"></p>

## Quyền riêng tư và dữ liệu

Pung chỉ ghi âm khi bạn chủ động bắt đầu. Âm thanh hoặc văn bản được gửi đến dịch vụ bạn chọn theo cấu hình. Nhà cung cấp có thể tính phí hoặc lưu dữ liệu. Hãy giữ bí mật khóa API. Sau khi xử lý thành công, bản phát hành chỉ giữ văn bản. Nếu xử lý thất bại, bản ghi âm được giữ trên máy để bạn thử lại.

## Khi gặp sự cố

Nếu Pung không tự dán được, hãy kiểm tra quyền Trợ năng và giữ nguyên cửa sổ đang nhập. Khi cần, bạn có thể sao chép văn bản từ lịch sử. Kiểm tra ô nhập trước khi dán để tránh dán hai lần.

Khi gửi phản hồi, hãy nêu hệ điều hành, phiên bản ứng dụng và các bước tái hiện sự cố. Không gửi khóa API, bản ghi âm riêng tư, địa chỉ đầy đủ của dịch vụ hay ảnh chụp màn hình chứa thông tin cá nhân.

---

Kho này chỉ có phần giới thiệu và hướng dẫn sử dụng, không cung cấp ứng dụng Pung hoặc mã nguồn của ứng dụng. Giấy phép MIT chỉ áp dụng cho tài liệu công khai, không áp dụng cho ứng dụng.

[简体中文](../README.md) · [繁體中文](../guide/zh-Hant.md) · [English](../guide/en.md) · [Français](../guide/fr.md) · [Español](../guide/es.md) · **Tiếng Việt** · [Bahasa Indonesia](../guide/id.md) · [ภาษาไทย](../guide/th.md)
