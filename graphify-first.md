---
trigger: always_on
description: "Định tuyến tra cứu 3 tầng (L1.5 / Graphify AST 0-token / rg) tiết kiệm token và chống sót caller"
---

# Graphify-First — Định Vị & Đánh Giá Tác Động Code

1. **Chuỗi tìm text chuẩn (đa OS):** Ưu tiên `rg -n` → thiếu thì `git grep -n` → ngoài Git dùng `Select-String` (bỏ qua `node_modules`, `.git`, `graphify-out`, `bin`, `obj`). Chỉ đọc lát cắt **`<= 150 dòng`** quanh vị trí khớp; cấm đọc nguyên tệp dài khi không cần.
2. **Định tuyến theo loại tác vụ:**
   - **Sửa nhỏ / đã biết file hoặc hàm (hoặc đã chỉ rõ ở `L1.5`):** Đi thẳng `rg -n` → đọc `<= 150 dòng` (không chạy `graphify query`).
   - **Dò luồng nhiều file / chưa rõ vị trí (repo `>= 15` file code):** Chưa có `graphify-out/` thì khởi tạo AST code-only **0 LLM token** bằng `graphify update .`; tra cứu bằng `graphify query "<câu hỏi>" --budget 1500` (hoặc `graphify path`/`explain`, đọc `graphify-out/GRAPH_REPORT.md`). **CẤM** đọc trực tiếp `graphify-out/graph.json`.
   - **Sửa hàm dùng chung, đổi chữ ký, xóa/refactor hoặc bug fix có caller:** Chạy **`graphify affected "<Symbol>"`** (nếu có `graphify-out/`) **kết hợp** `rg -n "<Symbol/route/ID>"` để bắt cả chuỗi động (HTML, CSS, URL, config).
3. **Ranh giới & Đồng bộ:** Chỉ dùng AST code-only; **không** chạy trong Vault `Raymond_Brain`. Khi commit, Global Git Hook tự rebuild nền; chỉ chạy `graphify update .` thủ công nếu thêm/xóa file hoặc đổi chữ ký công khai mà chưa commit.
4. **[ƯU TIÊN BẮT BUỘC - XÁC NHẬN RULE]**: Sau khi hoàn thành tác vụ có áp dụng rule này, BẮT BUỘC in chính xác dòng sau ở cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [graphify-first] ĐẠI CA MINH`.
