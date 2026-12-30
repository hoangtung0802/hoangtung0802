# Hoàng Tùng

Lập trình viên Flutter (Android, iOS, web), đang mở rộng sang backend NestJS.

Từ tháng 7/2025 tôi phát triển **ALOBO**, nền tảng đặt sân và quản lý sân thể thao: app chủ sân, app người chơi và app trung tâm đào tạo. Từ tháng 12/2026 tôi viết thêm API cho chính các tính năng mình làm.

| PR đã merge | Commit | Repo có PR | File test đã thêm |
|:---:|:---:|:---:|:---:|
| **527** | **1.400+** | **13** | **240+** |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pr-dark.svg">
  <img src="assets/pr-light.svg" width="100%" alt="Số PR đã mở mỗi tháng, từ 12 PR vào tháng 7/2025 đến 49 PR vào tháng 12/2026, tổng 557 PR">
</picture>

## Kỹ năng

| Mảng | Tôi dùng gì, để làm gì |
|---|---|
| **Flutter** | Một mã nguồn chạy mobile và web, BLoC, Retrofit, Dio, Hive |
| **Dữ liệu thời gian thực** | Firestore stream, SSE; gộp request trùng, chỉ đọc lại phần thay đổi |
| **Web** | Build WebAssembly, chỉ nạp thư viện khi cần, đo bằng Lighthouse |
| **Native** | Swift và Kotlin để chia sẻ mã QR sang app ngân hàng; vá plugin chọn ảnh trên iOS |
| **Đo lường** | Firebase Analytics, GA4, BigQuery |
| **Backend** (từ 12/2026) | NestJS, TypeScript, MongoDB, Firestore, Cloud Run, Cloudflare R2 |
| **Kiểm thử** | Unit, bloc và widget test cho Flutter; Jest cho backend |
| **AI hỗ trợ** | Claude Code khi viết code, viết test và rà soát |

## Dự án tiêu biểu

### Trang sân trên web

*Frontend và backend, 12/2026*

Tôi viết module NestJS dựng HTML cho từng sân và sitemap để Google đọc được nội dung. Phía web, tôi làm lại giao diện, chỉ nạp bản đồ khi cần và chuyển sang build WebAssembly.

| Chỉ số | JavaScript | WebAssembly | Giảm |
|---|---:|---:|---:|
| Tổng thời gian chặn (TBT) | 1.431 ms | **346 ms** | 76% |
| Tác vụ dài nhất | 784 ms | **189 ms** | 76% |
| Lần chạm chậm nhất | 168 ms | **48 ms** | 71% |

<sub>Đo trên máy phát triển, giả lập điện thoại có CPU chậm 4 lần. Hai chỉ số đầu là trung vị 3 lượt Lighthouse. Đổi lại, bản WebAssembly tải nặng hơn 3%.</sub>

### Màn Phê duyệt: từ 30 request xuống 2

*Frontend và backend, 12/2026*

Trước đây app gọi 3 request cho mỗi chi nhánh, nên chủ sân có 10 chi nhánh tốn 30 request khi mở app. Tôi viết 2 API đếm cho nhiều chi nhánh trong một lần gọi và gộp các request trùng trong app. Số request không còn tăng theo số chi nhánh.

### Thanh toán bằng QR

*Frontend, backend và native, 12/2025 – 12/2026*

- Tích hợp thanh toán tự động qua BIDV và VietinBank cho đặt sân, vé và thẻ hội viên.
- Trang thẻ hội viên tự cập nhật khi khách chuyển khoản, nhận sự kiện qua SSE thay cho việc gọi API 5 giây một lần.
- Nút "Thanh toán nhanh" gửi thẳng mã QR sang app ngân hàng. Danh sách app do API trả về, sửa được mà không cần phát hành app mới.

### Câu lạc bộ, trên cả hai app

*Frontend, 11/2026 – 12/2026*

Tôi xây từ đầu ở cả hai phía. Chủ sân tạo câu lạc bộ, duyệt thành viên, tạo ưu đãi và xếp lịch. Người chơi tìm câu lạc bộ gần mình, xin tham gia, xem hoạt động và ưu đãi.

### Các mảng khác

- **Hội viên và hoá đơn điện tử:** hợp đồng, gia hạn, thanh toán bằng thẻ, xếp hạng thành viên; tạo, phát hành và tự động xuất hoá đơn.
- **Đo hành vi người dùng:** 195 điểm điều hướng và 791 điểm bấm nút, tách khỏi luồng nghiệp vụ để lỗi đo không ảnh hưởng người dùng.
- **App trung tâm đào tạo:** điểm danh, ghi danh, gói học phí, thống kê, hoá đơn có QR.
- **Design system:** dropdown, bộ chọn giờ, bảng cuộn, co giãn chữ theo màn hình.

---

<sub>Số liệu lấy từ GitHub và lịch sử git ngày 30/12/2026. Mã nguồn thuộc ALOBO và không công khai.</sub>
