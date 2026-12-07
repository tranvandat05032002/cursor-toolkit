---
name: perf-audit
description: Phân tích chuyên sâu hiệu năng, tìm nút thắt cổ chai (bottleneck), N+1 query, memory leak và đề xuất phương án tối ưu cụ thể.
---

# Quy trình Audit Hiệu năng (Performance Audit)

Khi người dùng gọi `/perf-audit` trên một file, module hoặc toàn bộ luồng xử lý, hãy thực hiện kiểm tra theo 4 lớp sau:

## 1. Tầng Database & Search (MongoDB / SQL / Elasticsearch)
- **N+1 Queries:** Tìm mọi truy vấn nằm bên trong vòng lặp `for` / `map` / `Promise.all` không kiểm soát. Đề xuất gom batch bằng `$in`, `BulkWrite`, hoặc `msearch`.
- **Missing Index & Full Scan:** Kiểm tra các trường xuất hiện trong `filter`, `sort`, `match` nhưng chưa có Index tương ứng. Cảnh báo các câu query dùng `Skip` sâu hoặc `regex` đầu chuỗi.
- **Over-fetching:** Tìm các truy vấn thiếu `Projection` / `_source` filtering khiến hệ thống kéo cả mảng lớn hoặc vector embedding hàng nghìn chiều về RAM.

## 2. Tầng Caching & Network (Redis / HTTP Client)
- **Cache Anti-patterns:** Kiểm tra các key Redis thiếu TTL, thiếu cơ chế chống *Cache Stampede* (`singleflight` / distributed lock) ở các endpoint đọc nhiều, hoặc dùng lệnh đơn lẻ trong vòng lặp thay vì `Pipeline` / `MGET`.
- **Connection & Timeout:** Kiểm tra các HTTP client hoặc DB connection thiếu timeout, thiếu connection pooling, hoặc quên `defer resp.Body.Close()`.

## 3. Tầng Concurrency & Memory (Golang / Node.js)
- **Goroutine / Event Loop Blocking:** Tìm các goroutine không có điều kiện thoát (`ctx.Done()`), channel không buffer gây deadlock, hoặc tác vụ CPU-bound nặng chặn event loop.
- **Allocation thừa:** Chỉ ra các slice/map trong vòng lặp lớn không được pre-allocate (`make([]T, 0, cap)`).

## 4. Tầng Frontend (React / Next.js)
- **Waterfall & Re-render:** Tìm các chuỗi `await` tuần tự có thể chạy song song bằng `Promise.all`, component nặng re-render liên tục do props thay đổi tham chiếu, hoặc bundle size phình to do import cả thư viện lớn ở client component.

## Định dạng báo cáo đầu ra
Trình bày ngắn gọn theo bảng mức độ nghiêm trọng (**Critical** -> **High** -> **Medium**):
1. **Vị trí (File & Dòng):**
2. **Vấn đề & Tác động thực tế** (VD: *Tốn O(N) round-trip tới Redis, gây nghẽn khi traffic > 500 RPS*).
3. **Code sửa trực tiếp:**
