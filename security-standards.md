---
trigger: always_on
description: "Bảo mật tầng biên, không hardcode secret, toàn vẹn giao dịch tài chính và outbound timeout"
---

# Tiêu Chuẩn Bảo Mật Cốt Lõi

1. **Secret & Credentials:** Không bao giờ hardcode API Key, mật khẩu, JWT secret hay connection string thật vào mã nguồn; luôn nạp từ biến môi trường (`.env`) / Secret Manager và không in ra log.
2. **Toàn vẹn giao dịch tài chính:** Mọi giao dịch tiền/thanh toán bắt buộc kiểm tra tính toàn vẹn (checksum/chữ ký điện tử), dùng kiểu số chính xác (`Decimal`/integer minor-units, cấm `float`) và chống xử lý lặp (`Idempotency-Key`).
3. **Phòng thủ tầng biên & Outbound:** Luôn validate + allowlist dữ liệu đầu vào ở Controller/API trước khi xuống Service/DB; mọi gọi API ngoài phải có `timeout` tường minh và **không giữ DB transaction mở** khi gọi mạng.
4. **[ƯU TIÊN BẮT BUỘC - XÁC NHẬN RULE]**: Sau khi hoàn thành tác vụ có áp dụng rule này, BẮT BUỘC in chính xác dòng sau ở cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [security-standards] ĐẠI CA MINH`.
