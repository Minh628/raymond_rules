---
trigger: always_on
description: "Định tuyến tra cứu 3 tầng (L1.5 / Graphify AST 0-token / rg) tiết kiệm token & chống sót caller"
---

# Graphify-First — Định Vị & Tác Động Code

1. **Tìm text & Mục lục đa OS:** Trong git repo ưu tiên `git grep -n` (nhanh, tự theo `.gitignore`); ngoài git repo dùng `rg -n "<pattern>" .` (BẮT BUỘC truyền `.` hoặc `<path>` để tránh `rg` treo chờ stdin trên Windows) → `Select-String` (bỏ `node_modules`, `.git`, `graphify-out`, `bin`, `obj`). Với file dài `> 200 dòng` chưa rõ vị trí hàm, chạy `python ~/.agents/skills/dev-core/scripts/code_outline.py <file>` (~30ms, 0 token) lấy mục lục `Lxx-Lyy` trước rồi chỉ đọc lát cắt `<= 150 dòng`; cấm đọc cả file dài khi không cần.
2. **Định tuyến 3 tầng (ngưỡng tính theo TỔNG số file code của REPO, không tính số file sửa):**
   - **Đã rõ file/hàm & sửa cục bộ (không đổi chữ ký/contract, hoặc có ở `L1.5`):** Đi thẳng `rg -n` → đọc `<= 150 dòng` (không chạy `graphify query`).
   - **Dò luồng / giải thích kiến trúc / chưa rõ vị trí sửa:**
     - *Đã có `graphify-out/`:* Dùng luôn `graphify query "<câu hỏi>" --budget 1500` / `path` / `explain` / `GRAPH_REPORT.md` (bỏ qua số file). **CẤM** đọc `graphify-out/graph.json`.
     - *Chưa có `graphify-out/`:* Repo `>= 15` file code (hoặc `>= 10` khi chỉ giải thích) → chạy `graphify update .` (AST 0-token) **1 lần** để có bản đồ lâu dài; nhỏ hơn dùng `git grep -n`/`rg -n`.
   - **Đổi chữ ký / sửa hàm chung / xóa / refactor (kể cả sửa 1–3 file trên repo lớn):** Chạy `graphify affected "<Symbol>"` (nếu có `graphify-out/`) **+** `rg -n "<Symbol/route/ID>"` bắt chuỗi động (HTML/CSS/URL/config).
3. **Đồng bộ:** Chỉ AST code-only; **không** chạy trong Vault `Raymond_Brain`. Global Git Hook tự rebuild khi commit; chỉ chạy `graphify update .` thủ công khi thêm/xóa file hoặc đổi chữ ký chưa commit.
4. **[XÁC NHẬN RULE]:** Khi áp dụng rule này, BẮT BUỘC in cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [graphify-first] ĐẠI CA MINH`.
