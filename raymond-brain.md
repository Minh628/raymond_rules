---
trigger: always_on
description: "Thin router on-demand bộ nhớ ngoài Obsidian Raymond_Brain v3.2 (load/checkpoint/end/recall/dream/save note/archive) & nhắc chốt ca"
---

# Raymond_Brain — Thin Router Bộ Nhớ Ngoài

- **Vault đa OS:** `~/Desktop/Raymond_Brain` (Win: `%USERPROFILE%/Desktop/Raymond_Brain`).
- **Mặc định 0 quét:** Không đọc/quét Vault ở chat thường hay câu hỏi lặt vặt.
- **Kích hoạt on-demand:** Chỉ khi gọi `load [<TenDuAn>]` (`load brain`), `checkpoint [<TenDuAn>]`, `end [<TenDuAn>]` (`end the session`), `recall "<từ khóa>"`, `dream [<TenDuAn>]`, `save note` (`end note`), `archive <TenDuAn>` → đọc `raymond-brain/SKILL.md` và chạy đúng giao thức 4 tầng (`L0 → L1 → L1.5 → L2`).
- **Chống lẫn dự án:** Không đoán mù tên dự án theo CWD; lệch tên/chưa rõ thì hỏi xác nhận trước khi ghi `INDEX.md` / `STATE.md`.
- **Chống loãng ngữ cảnh (Proactive `end`/`checkpoint`):** Khi phiên đang làm dự án xong mốc lớn, sửa `>= 5` file hoặc kéo dài `~12–15` lượt (`~35%` context) → gắn 1 dòng cuối: `💡 Gợi ý chốt ca: gõ checkpoint <TenDuAn> (nếu làm tiếp) hoặc end <TenDuAn> rồi mở phiên mới sạch`.
- **[XÁC NHẬN RULE]:** Chỉ khi chạy lệnh Vault (`load`, `checkpoint`, `end`, `save note`, `archive`), BẮT BUỘC in cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [raymond-brain] ĐẠI CA MINH`.
