# Sổ chi tiêu

Ứng dụng web ghi chi tiêu hằng ngày: hạn mức an toàn mỗi ngày, ngân sách theo danh mục, hũ tiết kiệm heo đất, báo cáo tuần/tháng và lịch sử các tháng.

**Mở app:** https://khanhtamvu24-eng.github.io/so-chi-tieu/

## Dùng như một app trên điện thoại
- iPhone: mở link bằng Safari → nút Chia sẻ → **Thêm vào MH chính**.
- Android: mở link bằng Chrome → ⋮ → **Thêm vào màn hình chính**.

Luôn mở sổ bằng biểu tượng ngoài màn hình chính để dữ liệu ở một chỗ.

## Dữ liệu
- Dữ liệu lưu ngay trên máy (localStorage), không gửi lên server nào, không đồng bộ giữa các thiết bị.
- Vào **Cài đặt → Sao lưu** để tải file sao lưu (.json) và khôi phục khi đổi máy.

## Kỹ thuật
- Một file duy nhất `index.html`, không cần build, chạy được trên iOS Safari 13 trở lên.
