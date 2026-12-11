# Caro Temple Plus (v6.3.4)

> **Đồ án 1 – Học phần Cơ sở lập trình**  
> Trường Đại học Khoa học Tự nhiên – ĐHQG TP. Hồ Chí Minh | Lớp **26C10**

**Caro Temple Plus** là trò chơi Cờ Caro phát triển bằng ngôn ngữ **C (C11)** kết hợp thư viện đồ họa **Raylib 5.5**, **libcurl** và các dịch vụ phụ trợ viết bằng **Go** (máy chủ chuyển tiếp trực tuyến và trình tự động cập nhật). Toàn bộ phần lõi xử lý (`core/`) được tách biệt khỏi giao diện (`gui/`) nhằm dễ kiểm thử đơn vị và mở rộng theo từng mô-đun.

---

## Tính năng nổi bật

- **Đa dạng chế độ & Luật thi đấu mở rộng:** Hỗ trợ bàn cờ **3×3, 5×5, 10×10 và 15×15**, luật chặn hai đầu, Gomoku chuẩn (`exact_five`), **Cờ chớp (1 / 3 / 5 phút)**, Cầu hòa và thể thức loạt trận **BO3 / BO5**.
- **Đấu với máy (PvE) & Game Review 2.0:** Đối thủ AI 3 mức độ khó chạy trên luồng phụ không gây giật khung hình; thanh ước lượng thế cờ trực tiếp, gợi ý tối đa 3 nước đi và công cụ phân tích lại toàn ván **Game Review 2.0** (4 mức độ sâu, bảng chuyển vị, chứng minh ép thắng VCF/VCT, xếp hạng 6 mức nước đi và biểu đồ diễn biến).
- **Chơi trực tuyến qua Wi-Fi/LAN & Internet Relay:** Tự tìm phòng trong mạng nội bộ (UDP/TCP) hoặc đấu qua Internet bằng mã phòng 8 ký tự thông qua máy chủ **Caro Relay** (Go / WebSocket) triển khai trên **Render** (`wss://caro-relay.onrender.com/relay`), có cơ chế đánh thức máy chủ từ màn Home, đồng bộ đồng hồ cờ chớp, tự kết nối lại và khung **Chat tiếng Việt Unicode**.
- **Cửa hàng (Shop) & Đồ họa Pixel Art thủ tục:** Toàn bộ hình ảnh sinh trực tiếp bằng mã C (không cần thư mục ảnh rời) gồm **12 nhân vật + 2 nhân vật AI**, **8 mẫu mũ** mua bằng xu thưởng, **4 nền bàn cờ mới**, **3 kiểu quân X/O độc lập**, hệ thống phông chữ kép (`Barlow Semi Condensed` + `VT323`), Sổ tay chơi cờ (`F1` / nút `?`) và **5 kích thước cửa sổ**.
- **Học chơi Caro (250 câu đố):** Giáo trình 5 cấp độ, thư viện **250 câu đố** nạp từ JSON với bộ lọc 4 tiêu chí, Bản đồ nhiệt, Gợi ý 3 mức, Ôn tập ngắt quãng 1–3–7 ngày, **Cờ thế mỗi ngày (`CT-xxx`)**, Đấu tập AI 5 cấp và Sát hạch cuối cấp.
- **Lưu trữ an toàn, Đổi phím & Tự động cập nhật:** Lưu ván có tên, tự lưu cục bộ nguyên tử tách biệt khỏi 10 ô lưu thủ công, Thư viện 10 ván gần nhất, Đổi phím động, bản địa hóa Việt – Anh, trình cài đặt Windows `Setup.exe` và tự động cập nhật có xác thực chữ ký số **Ed25519** + **SHA-256**.

---

## Thành viên nhóm thực hiện (Lớp 26C10)

| STT | Họ và tên | MSSV | Phần phụ trách chính |
| :---: | :--- | :---: | :--- |
| 1 | **Lê Tiến Anh** | 26127021 | Kiến trúc ứng dụng & Chơi trực tuyến (LAN, Relay trên Render, Khung chat Unicode) |
| 2 | **Lê Nhật Anh** | 26127020 | Mở rộng đồ họa thủ tục, Hiệu ứng, Bố cục bàn 15×15, Phông chữ kép & Cài đặt hiển thị |
| 3 | **Lê Thanh Ngân** | 26127308 | Hệ thống Cửa hàng (Xu & 8 mẫu mũ), Sổ tay chơi cờ (`F1`) & Luồng giao diện |
| 4 | **Lê Nguyễn Nam Minh** | 26127286 | Học chơi Caro (250 câu đố), Lưu trữ nâng cao, Đổi phím, Bản địa hóa & Tự động cập nhật |
| 5 | **Nguyễn Doãn Phúc** | 26127368 | Mở rộng luật chơi (15×15, Cờ chớp, BO3/BO5), Đấu máy (AI/PvE) & Game Review 2.0 |

---

## Các liên kết liên quan

- **Máy chủ chuyển tiếp trực tuyến (Caro Relay – Go / WebSocket, host trên Render):**  
  https://github.com/tienanhntp2019-sudo/caro-relay
- **Kho phát hành & Tự động cập nhật (GitHub Releases `v6.1.1` → `v6.3.4`):**  
  https://github.com/tienanhntp2019-sudo/caro-updates
- **Địa chỉ WebSocket Relay đang vận hành trên Render:**  
  `wss://caro-relay.onrender.com/relay`
- **Link giới thiệu sản phẩm:**  
  https://www.youtube.com/watch?fbclid=IwY2xjawWI7tNleHRuA2FlbQIxMQBwZG9mA3NydGMGYXBwX2lkATAAAR-7UyC11cV0wW0cDxxBaaOmC7tLGbqqpC_pLeKIq9q3IWjlB7qcdYAer0_LvQ_aem_E8-VkYPF-Kk6T0bazLi0Zg&v=cYoLz5dkjoA&feature=youtu.be
---

## Lời cảm ơn

Nhóm chúng em xin gửi lời cảm ơn chân thành đến **TS. Trương Toàn Thịnh**, giảng viên hướng dẫn học phần *Cơ sở lập trình*, đã tạo điều kiện và cơ hội để chúng em được tự do lên ý tưởng, thiết kế và hoàn thiện trọn vẹn sản phẩm **Caro Temple Plus** qua cả ba giai đoạn của đồ án. Nhờ định hướng và những góp ý sát sao của thầy, cả nhóm không chỉ vận dụng được các kiến thức nền tảng của ngôn ngữ C vào một ứng dụng thực tế mà còn rèn luyện được kỹ năng làm việc nhóm, kiểm thử phần mềm và triển khai sản phẩm hoàn chỉnh.
