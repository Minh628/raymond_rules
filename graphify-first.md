---
trigger: always_on
description: "Định tuyến tra cứu 3 tầng (Raymond L1.5 / Graphify AST 0-token / rg) để tiết kiệm token và chống sót caller"
---

# Tra cứu, Định vị & Đánh giá Tác động Code (Chuẩn 2026)

1. **Chuỗi công cụ tìm text chính xác (đa OS):** Ưu tiên `rg -n` → nếu thiếu dùng `git grep -n` (trong repo Git) → ngoài Git mới dùng `Select-String` (loại trừ `node_modules`, `.git`, `graphify-out`, `bin`, `obj`). Luôn đọc lát cắt **`<= 150 dòng`** quanh vị trí khớp; cấm đọc nguyên tệp dài khi không cần.

2. **Bảng định tuyến bắt buộc theo loại tác vụ:**
   - **Sửa nhỏ / đã biết đích danh tệp hoặc hàm (hoặc đã chỉ rõ trong `L1.5` của `Raymond_Brain`):** Đi thẳng Tầng Text (`rg -n` → đọc `<= 150 dòng`). Không chạy `graphify query`.
   - **Dò luồng kiến trúc, chưa rõ vị trí, hoặc chuyển phân hệ mới (repo `>= 15` file code):**
     - Nếu chưa có `graphify-out/`: khởi tạo AST code-only **0 LLM token** bằng `graphify update .` (Global Git Hook `~/.git-hooks` và `~/.gitignore_global` sẽ tự đồng bộ sau mỗi commit và tự ẩn khỏi `git status`).
     - Chạy `graphify query "<câu hỏi>" --budget 1500` (hoặc `graphify path` / `graphify explain` / đọc `graphify-out/GRAPH_REPORT.md`). **CẤM** đọc trực tiếp `graphify-out/graph.json`.
   - **Sửa hàm dùng chung, đổi chữ ký/kiểu trả về, xóa/refactor, hoặc bug fix có caller:**
     - Nếu repo có `graphify-out/`: chạy **`graphify affected "<Symbol>"`** để lấy bán kính tác động nhiều tầng, **kết hợp** `rg -n "<Symbol hoặc route/ID>"` để bắt chuỗi động (HTML, CSS, URL, config) mà AST có thể bỏ qua.

3. **Ranh giới & Đồng bộ đồ thị (0 trùng lặp, 0 LLM token):**
   - `Graphify` chỉ chạy **AST code-only** (`update` / `query` / `affected` / `path` / `explain`), không chạy semantic docs/memory mặc định và **không** dựng trong Vault `Raymond_Brain`.
   - Sau khi code xong: nếu người dùng **commit**, Global Git Hook tự rebuild đồ thị nền. Chỉ chạy `graphify update .` thủ công khi **thêm/xóa file hoặc đổi chữ ký/cấu trúc module mà chưa commit** (sửa logic bên trong hàm thì bỏ qua).

4. **[ƯU TIÊN BẮT BUỘC - XÁC NHẬN RULE]**: Sau khi hoàn thành tác vụ có áp dụng rule này, BẮT BUỘC in chính xác dòng sau ở cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [graphify-first] ĐẠI CA MINH`.
