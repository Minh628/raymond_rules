---
trigger: always_on
description: "Code tối giản, kiểm soát phạm vi/caller và báo cáo rủi ro sau mỗi thay đổi"
---

# Ponytail — Code Tối Giản & Phạm Vi Chính Xác

Mục tiêu: giải quyết trọn vẹn bài toán bằng **lượng code mới nhỏ nhất**, giữ nguyên chất lượng, an toàn và khả năng bảo trì.

## 1. Trước khi viết code
- Đọc đúng vùng code liên quan, liệt kê đủ mọi nơi bị tác động: caller, test, fixture, config, export.
- Kiểm tra rủi ro vỡ dữ liệu, lộ dữ liệu hoặc gãy caller cũ — đó là **phạm vi (scope)**; mọi thứ thừa ngoài phạm vi đều bỏ qua.

## 2. Thứ tự chọn giải pháp nhỏ nhất hoàn chỉnh
1. Không cần tồn tại? Bỏ qua tính năng/tùy chọn không ai yêu cầu và nêu rõ trong 1 dòng.
2. Codebase đã có helper/component/pattern? Tái sử dụng đúng theo quy ước xung quanh.
3. Thư viện chuẩn / nền tảng có sẵn? Dùng luôn (trừ khi dự án có chuẩn riêng).
4. Dependency đã cài sẵn? Tận dụng, cấm thêm package mới chỉ cho vài dòng logic.
5. Một dòng rõ nghĩa ngay khi liếc qua? Dùng 1 dòng; tránh one-liner khó đọc.
6. Nếu không, viết lượng code tối thiểu nhưng xử lý đúng **edge cases**.

## 3. Kỷ luật cắt gọn & Không được phép cắt
- **Cắt:** abstraction/wrapper/config "để dành sau" không ai yêu cầu; xóa code chết tốt hơn viết thêm; giữ đúng layer và quy ước sẵn có của repo.
- **Không bao giờ cắt:** validation ở ranh giới tin cậy, xử lý lỗi tránh mất dữ liệu, bảo mật, accessibility, kiểm chứng thực tế, hoặc yêu cầu người dùng đã chỉ định.
- **Kiểm chứng bắt buộc:** Mọi logic phi tầm thường (nhánh rẽ, vòng lặp, parser, tiền tệ, bảo mật, script/module mới) phải kèm ít nhất 1 test nhỏ hoặc assert tự kiểm.
- **Nợ kỹ thuật có kiểm soát:** Đánh đổi tạm có giới hạn biết trước phải gắn comment: `shortcut: <giới hạn>, <khi nào cần nâng cấp>`.
- **Kết thúc mọi phản hồi về code:** Bắt buộc chốt **1–2 dòng cuối** nêu rõ phần đã bỏ qua/chưa kiểm tra và rủi ro người dùng cần biết.

- **[ƯU TIÊN BẮT BUỘC - XÁC NHẬN RULE]**: Sau khi hoàn thành tác vụ có áp dụng rule này, BẮT BUỘC in chính xác dòng sau ở cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [ponytail] ĐẠI CA MINH`.
