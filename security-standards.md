---
trigger: always_on
description: "Bảo mật biên, 0 hardcode secret, toàn vẹn giao dịch tiền & outbound timeout"
---

# Tiêu Chuẩn Bảo Mật Cốt Lõi

1. **Secret:** Cấm hardcode API key, mật khẩu, JWT secret, connection string; nạp qua `.env`/Secret Manager, cấm in ra log.
2. **Giao dịch tiền:** Bắt buộc xác thực toàn vẹn (checksum/chữ ký), dùng kiểu số chính xác (`Decimal`/integer minor-units, cấm `float`), chống xử lý lặp (`Idempotency-Key`).
3. **Tầng biên & Outbound:** Validate + allowlist đầu vào ở Controller/API trước khi xuống Service/DB; mọi gọi mạng phải có `timeout` tường minh và **không giữ DB transaction mở** khi gọi ngoài.
4. **[XÁC NHẬN RULE]:** Khi áp dụng rule này, BẮT BUỘC in cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [security-standards] ĐẠI CA MINH`.
