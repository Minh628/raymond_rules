---
trigger: always_on
description: "Định tuyến tra cứu 3 tầng tối ưu token (git grep/repo-map -> Graphify AST có chủ đích -> impact) & Context Isolation"
---

# Graphify-First — Định Vị & Tác Động Code

1. **Tầng 1 — Định vị hằng ngày (nhanh nhất, ít token nhất):**
   - Tìm chuỗi/symbol: dùng `git grep -n` (trong git) hoặc `rg -n "<pattern>" .` (BẮT BUỘC truyền `.`/`<path>` trên Windows) → `Select-String`.
   - File `> 200 dòng`: chạy `python ~/.agents/skills/dev-core/scripts/code_outline.py <file>` lấy `Lxx-Lyy` rồi chỉ đọc lát cắt `<= 150 dòng`; cấm đọc nguyên file dài.
   - Bản đồ thư mục/module (luôn tươi 100%): chạy `python ~/.agents/skills/dev-core/scripts/dev_ops.py repo-map --path <dir> [--query <từ_khóa>]`.
2. **Tầng 2 — Dò kiến trúc / trace chéo nhiều tầng không rõ tên hàm (`graphify`):**
   - *Đã có `graphify-out/`:* Dùng `graphify explain "<Symbol>"`, `graphify path "<A>" "<B>"`, `GRAPH_REPORT.md` hoặc `graphify query "<câu hỏi>" --dfs --budget 800`; nếu báo `Ambiguous` hoặc loãng property → dùng `path::Symbol` hoặc chuyển thẳng `repo-map --query`/`git grep`. **CẤM** đọc `graphify-out/graph.json`.
   - *Chưa có `graphify-out/`:* Chỉ dựng `graphify update .` (AST 0-token) cho repo `>= 20` file code sau khi có `.graphifyignore` lọc `tests/`/`Migrations/`.
   - *Context Isolation:* Điều tra rộng `>= 5` file chưa rõ chỗ sửa → ủy thác subagent `research` trả tóm tắt gọn.
3. **Tầng 3 — Đổi chữ ký / refactor / xóa hàm chung:** Chạy `graphify affected "<Symbol>"` (nếu có `graphify-out/`) **+** `git grep -n` / `rg -n` bắt chuỗi động (HTML/CSS/URL/config).
4. **Đồng bộ:** Chỉ AST code-only; **không** chạy trong Vault `Raymond_Brain`. Chỉ chạy `graphify update .` thủ công khi thêm/xóa file hoặc đổi chữ ký chưa commit.
5. **[XÁC NHẬN RULE]:** Khi áp dụng rule này, BẮT BUỘC in cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [graphify-first] ĐẠI CA MINH`.
