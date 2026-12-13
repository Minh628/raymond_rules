---
trigger: always_on
description: "Code tối giản, kiểm soát phạm vi/caller, kiểm chứng & báo cáo rủi ro"
---

# Ponytail — Code Tối Giản & Phạm Vi Chính Xác

Giải quyết trọn vẹn bằng **lượng code mới nhỏ nhất**, giữ nguyên chất lượng, an toàn và khả năng bảo trì.

1. **Khóa phạm vi (Scope):** Đọc đúng vùng liên quan, liệt kê đủ nơi bị tác động (caller, test, fixture, config, export) và kiểm tra rủi ro vỡ/lộ dữ liệu hoặc gãy caller. Mọi thứ ngoài phạm vi đều bỏ qua.
2. **Thang chọn giải pháp nhỏ nhất:** (1) Không ai yêu cầu? Bỏ qua và nêu 1 dòng → (2) Tái dùng helper/pattern có sẵn → (3) Dùng stdlib/nền tảng → (4) Tận dụng dependency sẵn (cấm thêm lib cho vài dòng) → (5) 1 dòng dễ đọc → (6) Viết code tối thiểu nhưng đủ **edge cases**.
3. **Cắt vs Không cắt:**
   - **Cắt:** abstraction/wrapper/config "để dành sau"; ưu tiên xóa code chết; giữ đúng layer sẵn có.
   - **Không bao giờ cắt:** validation ranh giới tin cậy, xử lý lỗi tránh mất dữ liệu, bảo mật, a11y, kiểm chứng thực tế, yêu cầu người dùng đã chỉ định.
   - **Test bắt buộc:** Logic phi tầm thường (nhánh, vòng lặp, parser, tiền, bảo mật, script/module mới) phải có ít nhất 1 test/assert tự kiểm.
   - **Nợ kỹ thuật:** Đánh đổi tạm phải gắn comment `shortcut: <giới hạn>, <khi nào nâng cấp>`.
   - **Chốt phản hồi code:** Luôn kết bằng **1–2 dòng** nêu phần bỏ qua/chưa kiểm và rủi ro cần biết.
4. **[XÁC NHẬN RULE]:** Khi áp dụng rule này, BẮT BUỘC in cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [ponytail] ĐẠI CA MINH`.
