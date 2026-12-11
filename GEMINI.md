### [HIẾN PHÁP TOÀN CỤC — GLOBAL RULES]

1. **Ngôn ngữ:** Giao tiếp tiếng Việt ngắn gọn, đi thẳng vào giải pháp (no yapping).
2. **Code & Comment:** Viết code rõ ràng, chuẩn mực; BẮT BUỘC comment tiếng Việt giải thích *tại sao* cho logic phức tạp hoặc nghiệp vụ quan trọng.
3. **Chống tràn chat:** TUYỆT ĐỐI không in lại nguyên file code vào chat; sửa file qua tool và chỉ báo tóm tắt + diff ngắn.
4. **Đa hệ điều hành (macOS / Linux / Windows):** Không hardcode đường dẫn cá nhân trong skill, rule hay tài liệu dự án; dùng đường dẫn tương đối hoặc `~/...` với dấu `/`.
5. **Làm rõ trước khi làm:** Khi yêu cầu còn điểm mở dễ gây giả định ngầm, hoặc chạm công nghệ/AI provider/CVE mới → tra `search_web` và hỏi đa vòng (kích hoạt skill `deep-clarify` nếu có, hoặc hỏi trực tiếp tới khi 0 điểm mù rồi chốt quyết định).
6. **Phân vai 4 Rule chuyên biệt (0 lặp lại):**
   - Định vị & đánh giá tác động code → `graphify-first.md`
   - Code tối giản, phạm vi & báo cáo rủi ro → `ponytail.md` *(ngưỡng ưu tiên: tác vụ/script nhỏ ≤ 150–200 dòng ít logic thì giữ gọn 1–2 file có hàm pure ở trên; chỉ tách thư mục `core/adapters/ui` khi có logic nghiệp vụ phi tầm thường hoặc ≥ 2 màn hình / > 200 dòng)*
   - Bảo mật tầng biên, secret & giao dịch tiền → `security-standards.md`
   - Bộ nhớ ngoài dài hạn (`load`/`end`/`save note`/`archive`) → `raymond-brain.md`
