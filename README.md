<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-m-light.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Hoàng Tùng, Developer. Frontend và backend tại ALOBO, từ tháng 7/2025.">
</picture>

Tôi phát triển **ALOBO**, nền tảng đặt sân và quản lý sân thể thao, từ tháng 7/2025: app chủ sân, app người chơi và app trung tâm đào tạo. Từ tháng 12/2026 tôi viết thêm API cho chính các tính năng mình làm.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stats-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/stats-m-light.svg">
  <img src="assets/stats-light.svg" width="100%" alt="527 PR đã merge, hơn 1.400 commit, 13 repo có PR, hơn 240 file test đã thêm">
</picture>

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/chart-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/chart-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/chart-m-light.svg">
  <img src="assets/chart-light.svg" width="100%" alt="Số PR đã mở mỗi tháng, từ 12 PR vào tháng 7/2025 đến 49 PR vào tháng 12/2026, tổng 557 PR">
</picture>

## ⚡ Công nghệ

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stack-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/stack-m-light.svg">
  <img src="assets/stack-light.svg" width="100%" alt="Frontend: Flutter, Dart, BLoC, Firebase, WebAssembly, Swift, Kotlin. Backend từ 12/2026: NestJS, TypeScript, MongoDB, Cloud Run, Cloudflare R2. Đo lường, kiểm thử, công cụ: Analytics 4, BigQuery, Lighthouse, Jest, GitHub, Claude Code.">
</picture>

<details>
<summary><b>Tôi dùng chúng để làm gì</b></summary>
<br>

| Mảng | Việc đã làm |
|---|---|
| **Flutter** | Một mã nguồn chạy mobile và web, BLoC, Retrofit, Dio, Hive |
| **Dữ liệu thời gian thực** | Firestore stream, SSE; gộp request trùng, chỉ đọc lại phần thay đổi |
| **Web** | Build WebAssembly, chỉ nạp thư viện khi cần, đo bằng Lighthouse |
| **Native** | Swift và Kotlin để chia sẻ mã QR sang app ngân hàng; vá plugin chọn ảnh trên iOS |
| **Đo lường** | Firebase Analytics, GA4, BigQuery |
| **Backend** (từ 12/2026) | NestJS, TypeScript, MongoDB, Firestore, Cloud Run, Cloudflare R2 |
| **Kiểm thử** | Unit, bloc và widget test cho Flutter; Jest cho backend |
| **AI hỗ trợ** | Claude Code khi viết code, viết test và rà soát |

</details>

## 🛰️ Một tính năng đi qua những đâu

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/flow-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/flow-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/flow-m-light.svg">
  <img src="assets/flow-light.svg" width="100%" alt="Màn hình Flutter, BLoC, Repository, API NestJS, rồi tới MongoDB và Firestore. Dữ liệu đẩy ngược về màn hình qua SSE và Firestore stream.">
</picture>

## 🚀 Dự án tiêu biểu

### Trang sân trên web: chuyển sang WebAssembly

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/race-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/race-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/race-m-light.svg">
  <img src="assets/race-light.svg" width="100%" alt="JavaScript so với WebAssembly. Tổng thời gian chặn: 1.431 ms còn 346 ms. Tác vụ dài nhất: 784 ms còn 189 ms. Lần chạm chậm nhất: 168 ms còn 48 ms.">
</picture>

Tôi viết module NestJS dựng HTML cho từng sân và sitemap để Google đọc được nội dung. Phía web, tôi làm lại giao diện, chỉ nạp bản đồ khi cần và chuyển sang build WebAssembly.

<sub>Thanh chạy chậm hơn thực tế 2,5 lần, giữ đúng tỉ lệ. Đo trên máy phát triển, giả lập điện thoại có CPU chậm 4 lần; hai chỉ số đầu là trung vị 3 lượt Lighthouse. Đổi lại, bản WebAssembly tải nặng hơn 3%.</sub>

### Màn Phê duyệt: từ 30 request xuống 2

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/requests-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/requests-m-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/requests-m-light.svg">
  <img src="assets/requests-light.svg" width="100%" alt="Trước: 30 request khi chủ sân có 10 chi nhánh. Sau: 2 request.">
</picture>

Trước đây app gọi 3 request cho mỗi chi nhánh, nên chủ sân có 10 chi nhánh tốn 30 request khi mở app. Tôi viết 2 API đếm cho nhiều chi nhánh trong một lần gọi và gộp các request trùng trong app. Số request không còn tăng theo số chi nhánh.

### Các tính năng khác

<table>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/i-qr-dark.svg"><img src="assets/i-qr-light.svg" width="48" alt=""></picture><br>
      <b>Thanh toán bằng QR</b><br>
      Thanh toán tự động qua BIDV và VietinBank. Nút "Thanh toán nhanh" gửi thẳng mã QR sang app ngân hàng. Trang thẻ hội viên tự cập nhật khi tiền về.
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/i-club-dark.svg"><img src="assets/i-club-light.svg" width="48" alt=""></picture><br>
      <b>Câu lạc bộ, trên cả hai app</b><br>
      Xây từ đầu. Chủ sân duyệt thành viên, tạo ưu đãi, xếp lịch. Người chơi tìm câu lạc bộ gần mình và xin tham gia.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/i-card-dark.svg"><img src="assets/i-card-light.svg" width="48" alt=""></picture><br>
      <b>Hội viên và hoá đơn điện tử</b><br>
      Hợp đồng, gia hạn, thanh toán bằng thẻ, xếp hạng thành viên. Tạo, phát hành và tự động xuất hoá đơn.
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/i-pulse-dark.svg"><img src="assets/i-pulse-light.svg" width="48" alt=""></picture><br>
      <b>Đo hành vi người dùng</b><br>
      195 điểm điều hướng và 791 điểm bấm nút, tách khỏi luồng nghiệp vụ để lỗi đo không ảnh hưởng người dùng.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/i-school-dark.svg"><img src="assets/i-school-light.svg" width="48" alt=""></picture><br>
      <b>App trung tâm đào tạo</b><br>
      Điểm danh, ghi danh, gói học phí, thống kê, hoá đơn có QR.
    </td>
    <td width="50%" valign="top">
      <picture><source media="(prefers-color-scheme: dark)" srcset="assets/i-layers-dark.svg"><img src="assets/i-layers-light.svg" width="48" alt=""></picture><br>
      <b>Design system</b><br>
      Dropdown, bộ chọn giờ, bảng cuộn, co giãn chữ theo màn hình.
    </td>
  </tr>
</table>

<sub>Số liệu lấy từ GitHub và lịch sử git ngày 30/12/2026. Mã nguồn thuộc ALOBO và không công khai. Font trong hình: JetBrains Mono (SIL OFL 1.1).</sub>
