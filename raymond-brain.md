---
trigger: always_on
description: "Thin router kích hoạt on-demand bộ nhớ ngoài Obsidian Raymond_Brain (load, end, save note, archive)"
---

# Raymond_Brain — Thin Router Bộ Nhớ Ngoài (Obsidian)

- **Vault đa OS:** `~/Desktop/Raymond_Brain` (Windows: `%USERPROFILE%/Desktop/Raymond_Brain`).
- **Mặc định 0 quét:** Không đọc hay quét Vault ở chat thường hoặc câu hỏi lặt vặt.
- **Kích hoạt on-demand:** Chỉ khi người dùng gọi `load [<TenDuAn>]` (`load brain`), `end [<TenDuAn>]` (`end the session`), `save note` (`end note`), `archive <TenDuAn>` → mở đọc skill `raymond-brain` và tuân thủ giao thức 4 tầng (`L0 → L1 → L1.5 → L2`).
- **Chống lẫn dự án:** Không đoán mù tên dự án theo thư mục đang mở; nếu lệch tên hoặc chưa rõ, hỏi xác nhận trước khi ghi `INDEX.md` / `STATE.md`.
- **[ƯU TIÊN BẮT BUỘC - XÁC NHẬN RULE]:** Sau khi hoàn thành tác vụ có áp dụng rule này (`load`, `end`, `save note`, `archive`...), BẮT BUỘC in chính xác dòng sau ở cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [raymond-brain] ĐẠI CA MINH`.
