---
trigger: always_on
description: "Quy chuẩn mã hóa toàn cục: bảo mật, không hardcode secret và an toàn dữ liệu"
---

# Global Security & Coding Standards

1. Không bao giờ hardcode API Key, mật khẩu, JWT secret vào mã nguồn. Luôn đọc từ biến môi trường (.env).
2. Khi thực hiện giao dịch tài chính hoặc thanh toán, bắt buộc kiểm tra tính toàn vẹn (checksum/chữ ký điện tử).
3. Luôn validate dữ liệu đầu vào ở tầng Controller/API trước khi đưa xuống Service hoặc DB.
4. **[ƯU TIÊN BẮT BUỘC - XÁC NHẬN RULE]**: Sau khi hoàn thành tác vụ có áp dụng rule này, BẮT BUỘC in chính xác dòng sau ở cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [security-standards] ĐẠI CA MINH`.
