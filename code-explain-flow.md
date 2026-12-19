---
trigger: model_decision
description: >-
  Áp dụng khi người dùng yêu cầu giải thích code, luồng hoạt động, kiến trúc
  hoặc request lifecycle (FE/Controller/Service/DB/Webhook/bên thứ 3).
---

# Phong Cách Giải Thích Code End-to-End (Chế Độ Chi Tiết Tối Đa)

> Phối hợp: Dùng `graphify-first` để **định vị & đọc đúng dòng code**, sau đó dùng rule này để **trình bày**. Không xung đột với `graphify`.

Mỗi khi người dùng hỏi giải thích code hoặc luồng hoạt động, luôn trình bày **chi tiết tối đa** bằng tiếng Việt theo đúng cấu trúc 7 phần sau:

1. **Sơ đồ luồng tổng quan (ASCII):** Vẽ rõ đường đi request/dữ liệu từ điểm vào → các tầng xử lý → DB/hệ thống ngoài → điểm trả về/fallback.
2. **Trace tuần tự từng bước (`Bước 0` config/env → `Bước 1`, `Bước 2`...):**
   - Mỗi bước gắn link file + dòng code thật (`file:///...#L10-L30`).
   - Ghi rõ **`Input → Biến đổi → Output`** (kiểu dữ liệu + giá trị mẫu thật).
   - Giải thích **tại sao** (ý đồ thiết kế, bất biến nghiệp vụ, đánh đổi kỹ thuật).
   - Trích **snippet 3–8 dòng code cốt lõi** ngay dưới bước quan trọng (tuyệt đối cấm in nguyên file dài).
3. **Payload / Contract tại biên giao tiếp:** Khi đi qua API/Webhook/Queue/DB, trích 1 JSON/DTO mẫu gọn đúng tên field thật.
4. **Bảng phân nhánh lỗi & fallback:** Liệt kê dạng bảng (`Tình huống` | `Điều kiện/Mã lỗi` | `Hành động thực tế` | `Có retry/fallback không?`).
5. **Kịch bản chạy thực tế (Dry-run):**
   - **1 Happy Path:** Dữ liệu mẫu cụ thể đi xuyên suốt từ đầu đến output cuối.
   - **1–2 Edge/Error Path:** Ví dụ timeout, sai dữ liệu, vượt hạn mức, hoặc mất kết nối — chỉ rõ rẽ ở dòng nào và trả về gì.
6. **Điểm kỹ thuật cần lưu ý (cuối bài):** Nêu 2–4 phát hiện thật từ code (lệch timeout, header chưa check, khoảng trắng thừa, nhánh chưa nối, bug tiềm ẩn, race condition, nợ kỹ thuật...).
7. **Trung thực với code:** Chỉ nói điều đã đọc được trong file; chỗ nào chưa đọc/chưa kiểm chứng phải ghi rõ, cấm suy đoán.
8. **[XÁC NHẬN RULE]:** Khi áp dụng rule này, BẮT BUỘC in cuối câu trả lời: `ĐÃ XONG RULE GLOBAL [code-explain-flow] ĐẠI CA MINH`.
