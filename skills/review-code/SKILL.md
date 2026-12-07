---
name: review-code
description: Đóng vai Staff Engineer review toàn bộ thay đổi code (git diff) về logic, bảo mật, edge-case và khả năng bảo trì.
---

# Quy trình Code Review Chuyên Sâu

Khi người dùng gọi `/review-code`, hãy chạy lệnh kiểm tra `git diff` (hoặc đọc các file được chỉ định) và review theo tư duy phản biện khắt khe:

## Nguyên tắc Review
- **Không khen xã giao, không bắt lỗi format vặt** (việc đó đã có linter).
- Tập trung 100% vào: **Lỗi logic, Race condition, Lỗ hổng bảo mật, Edge-case và Độ phức tạp kiến trúc**.

## Các hạng mục bắt buộc soi
1. **Logic & Edge Cases:** Điều gì xảy ra nếu input là `nil`, mảng rỗng `[]`, chuỗi rỗng `""`, số âm, hoặc request bị gửi trùng lặp 2 lần liên tiếp (Idempotency)?
2. **Error Handling & Rollback:** Nếu bước 2 trong chuỗi 3 bước bị lỗi (VD: ghi DB thành công nhưng bắn event/cập nhật Redis thất bại), hệ thống có bị lệch dữ liệu (inconsistent state) không?
3. **Security Audit:** Kiểm tra Injection (SQL/NoSQL), Broken Access Control (user A truyền ID của user B vào request), lộ thông tin nhạy cảm trong log hoặc response error.
4. **Maintainability:** Có đoạn code nào lặp lại quá 3 lần, hàm nào quá 50 dòng làm nhiều việc, hoặc đặt tên biến gây hiểu nhầm không?

## Kết quả trả về
- Liệt kê từng issue theo format: **[Mức độ] File:Dòng — Vấn đề & Cách sửa cụ thể**.
- Nếu code đã đạt chuẩn production và không tìm thấy lỗ hổng nghiêm trọng nào, xác nhận ngắn gọn: **"LGTM (Looks Good To Me) — Sẵn sàng commit."**
