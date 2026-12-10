---
trigger: always_on
description: "Router siêu mỏng cho bộ nhớ ngoài Raymond_Brain (Obsidian): kích hoạt skill on-demand cho load, end, save note, archive để tiết kiệm token."
---

# Raymond_Brain — Bộ Nhớ Ngoài Obsidian (Thin Router)

- **Vault đa OS:** `~/Desktop/Raymond_Brain` (trên Windows tương đương `%USERPROFILE%/Desktop/Raymond_Brain`).
- **Tiết kiệm token mặc định:** KHÔNG đọc hay quét Vault khi mới mở chat hoặc trả lời câu hỏi lặt vặt.
- **Kích hoạt on-demand:** Khi người dùng gọi **`load [<TenDuAn>]`** (hoặc `load brain`), **`end [<TenDuAn>]`** (hoặc `end the session`), **`save note`** (`end note`), **`archive <TenDuAn>`**, hoặc cần đồng bộ/đọc bộ nhớ dự án → **BẮT BUỘC đọc và tuân thủ đầy đủ** `~/.agents/skills/raymond-brain/SKILL.md` trước khi thao tác.
- **Chống lẫn dự án:** Không đoán mù tên dự án theo thư mục workspace đang mở; nếu tên khác hoặc chưa rõ, hỏi xác nhận trước khi ghi `INDEX.md` / `STATE.md`.
- **[ƯU TIÊN BẮT BUỘC - XÁC NHẬN RULE]:** Sau khi hoàn thành tác vụ có áp dụng rule này (`load`, `end`, `save note`, `archive`...), BẮT BUỘC in chính xác dòng sau ở cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [raymond-brain] ĐẠI CA MINH`.
