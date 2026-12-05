---
name: viet-sach-lap-trinh
description: Viết và kiểm chứng sách C++ dành cho kỹ sư hệ thống nhúng trong cpp_book.
---

# Biên tập sách C++ nhúng

1. Đọc chương liền kề, `prompts/system.md`, manuscript và HTML. Mở bài bằng một quyết định firmware (RAM, Flash, thời gian đáp ứng, tài nguyên), không mở bằng lời quảng cáo “zero-cost”. Cho độc giả một ví dụ ngắn có dự đoán và đầu ra trước khi đi sâu. Giải nghĩa thuật ngữ được dùng lần đầu; giữ giọng Việt tự nhiên.
2. Mã chạy được nằm trong `code/chapter-*` và chèn bằng `{{code:...}}`, `{{out:...}}`. Ghi rõ đường dẫn, command, compiler, phiên bản/flag, chạy host hay cần MCU. Phân biệt bài minh họa/compile-fail, mock host, emulator và thử trên phần cứng thật. Chạy mock không chứng minh bus timing, hiệu năng hay đúng thanh ghi.
3. Giữ baseline C++20. Với thông tin dễ đổi, tra ISO/WG21, bảng compiler và tài liệu SDK/chip ngay trước sửa, dẫn link và ghi ngày kiểm. Phân biệt chuẩn đã xuất bản với dự thảo; compiler với thư viện chuẩn; language memory model với phần cứng. Không hứa ISR an toàn nếu chưa có bảo đảm lock-free và tài liệu đích.
4. Chạy `npm ci`, `npm run check`, `npm run build:html`, `npm run verify`. Để kiểm hành vi mẫu xác định mà không ghi đè output: `npm run verify -- --run --check-output chapter-01` hoặc chương đã sửa. Test lỗi/biên phù hợp. Không commit thay đổi output ngẫu nhiên, timing hoặc khác nền tảng chỉ vì chạy lại.
5. Rà lệnh nhìn thấy trên HTML từ checkout sạch, kiểm tiêu đề/điều hướng và note nào cần SDK. Giải thích khi nào giải pháp không phù hợp, và ghi lệnh, số compile/run, platform cũng như giới hạn. Chỉ commit/push/phát hành trong phạm vi được giao.
