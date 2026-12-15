---
trigger: always_on
description: "Định tuyến tra cứu 3 tầng (L1.5 / Graphify AST 0-token / rg) tiết kiệm token & chống sót caller"
---

# Graphify-First — Định Vị & Tác Động Code

1. **Tìm text đa OS:** Trong git repo ưu tiên `git grep -n` (nhanh, tự theo `.gitignore`); ngoài git repo dùng `rg -n "<pattern>" .` (BẮT BUỘC truyền `.` hoặc `<path>` để tránh `rg` treo chờ stdin trên Windows) → `Select-String` (bỏ `node_modules`, `.git`, `graphify-out`, `bin`, `obj`). Chỉ đọc lát cắt `<= 150 dòng`; cấm đọc cả file dài khi không cần.
2. **Định tuyến 3 tầng:**
   - **Đã rõ file/hàm (hoặc có ở `L1.5`):** Đi thẳng `rg -n` → đọc `<= 150 dòng` (không chạy `graphify query`).
   - **Dò luồng nhiều file (repo `>= 15` file code):** Chưa có `graphify-out/` → `graphify update .` (AST 0-token); tra bằng `graphify query "<câu hỏi>" --budget 1500` / `path` / `explain` / `GRAPH_REPORT.md`. **CẤM** đọc `graphify-out/graph.json`.
   - **Đổi chữ ký / sửa hàm chung / xóa / refactor:** Chạy `graphify affected "<Symbol>"` (nếu có `graphify-out/`) **+** `rg -n "<Symbol/route/ID>"` bắt chuỗi động (HTML/CSS/URL/config).
3. **Đồng bộ:** Chỉ AST code-only; **không** chạy trong Vault `Raymond_Brain`. Global Git Hook tự rebuild khi commit; chỉ chạy `graphify update .` thủ công khi thêm/xóa file hoặc đổi chữ ký chưa commit.
4. **[XÁC NHẬN RULE]:** Khi áp dụng rule này, BẮT BUỘC in cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [graphify-first] ĐẠI CA MINH`.
