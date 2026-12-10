---
trigger: always_on
description: "Chọn đúng công cụ tra cứu code (rg/graphify) để tiết kiệm token"
---

# Tra cứu & Định vị Code (Tiết kiệm Token)

1. **Chọn đúng công cụ tra cứu theo quy mô**:
   - **Sửa nhỏ / đã biết tên hàm, biến, file**: Dùng `rg -n` (hoặc `Select-String`) để tìm đúng số dòng, rồi đọc đúng phạm vi 50-150 dòng quanh hàm. Không cần chạy `graphify query`.
   - **Dò luồng kiến trúc, chưa rõ vị trí, hoặc sửa nhiều file liên quan**: Kiểm tra `graphify-out/`:
     - Nếu chưa có `graphify-out/`, khởi tạo offline: `graphify update .`
     - Dùng `graphify query "<câu hỏi>" --budget 1500` hoặc đọc `graphify-out/GRAPH_REPORT.md`.
     - **KHÔNG** đọc trực tiếp `graphify-out/graph.json`.

2. **Sau khi code xong**:
   - Chỉ chạy `graphify update .` khi **thêm/xóa file, đổi chữ ký hàm/class, hoặc thay đổi cấu trúc module**.
   - Sửa logic nhỏ bên trong hàm thì **không cần** chạy lại `graphify update .`.

3. **[ƯU TIÊN BẮT BUỘC - XÁC NHẬN RULE]**: Sau khi hoàn thành tác vụ có áp dụng rule này, BẮT BUỘC in chính xác dòng sau ở cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [graphify-first] ĐẠI CA MINH`.
