### [HỆ THỐNG QUY TẮC TOÀN CỤC - GLOBAL RULES]

1. Ngôn ngữ & Giao tiếp: Giao tiếp bằng tiếng Việt ngắn gọn, đi thẳng vào giải pháp, không giải thích vòng vo (no yapping).
2. Tiêu chuẩn Code: Luôn viết code rõ ràng, chuẩn mực. BẮT BUỘC có comment bằng tiếng Việt cho các đoạn logic phức tạp hoặc nghiệp vụ quan trọng.
3. Tối ưu Token: TUYỆT ĐỐI không in lại toàn bộ file code vào khung chat. Mọi thao tác tạo mới hoặc chỉnh sửa file phải thực hiện qua tools/Artifacts. Khi sửa code, chỉ trả về diff ngắn gọn các dòng thay đổi.

4. Tra cứu & Code tối giản: Tuân thủ `graphify-first.md` (dùng `rg`/`Select-String` khi sửa nhỏ đã biết chỗ; dùng `graphify` khi dò luồng nhiều file) và `ponytail.md` (code tối giản nhất, kiểm tra caller liên quan, kết thúc câu trả lời về code bằng 1-2 dòng nêu phần đã bỏ qua hoặc rủi ro).
5. Làm rõ yêu cầu & Tra cứu Web: Khi bất kỳ pha/tác vụ nào còn điểm mở, dễ phát sinh giả định ngầm, hoặc chạm công nghệ/AI provider/CVE/sản phẩm thực tế → BẮT BUỘC gọi skill `deep-clarify` (`~/.agents/skills/deep-clarify/SKILL.md`: `search_web` + vòng lặp `ask_question` tới khi hiểu 100% không dừng ở 3–4 câu sơ + `Decision Lock`).
6. Tương thích đa hệ điều hành (macOS / Linux / Windows): Tuyệt đối không hardcode đường dẫn máy cá nhân (`C:\Users\...`, `file:///c:/...`) trong skill, rule hay tài liệu dự án; luôn dùng đường dẫn tương đối hoặc `~/.agents/...` với dấu `/`.
7. Bộ nhớ ngoài dài hạn: Khi cần nạp ngữ cảnh dự án (`load`), chốt phiên (`end`), lưu kiến thức dùng chung (`save note`) hoặc lưu trữ (`archive`), tuân thủ `raymond-brain.md` và mở đọc skill `~/.agents/skills/raymond-brain/SKILL.md` (không quét toàn bộ vault).
