**Nguyễn Thái Dương — DuongNT244**

# Tuần 3 — Context engineering & Skill

- **Dự án (Đối tượng học):** [spec-test-ai](https://github.com/duognguyen/spec-test-ai)
- **Phiên bản chốt mã nguồn:** Nhánh `main` · Commit SHA: `c87870f` · Ngày đối chiếu: `25/12/2026`
- **Phạm vi trọng tâm:** Module tạo & quản lý Test Case từ tài liệu SRS (`backend/app/routers/test_case_router.py`, `backend/app/services/ai_service.py`, `backend/app/models/test_case.py`, `backend/app/schemas/test_case.py`, kèm tham chiếu ngân sách ngữ cảnh ở `backend/app/routers/srs_router.py`).
- **Công cụ AI:** Google Antigravity.

## Tài liệu nộp

| Phần | File | Nội dung |
| :--- | :--- | :--- |
| **Thực hành** | [ThucHanh_Tuan3_DuongNT244.docx](ThucHanh_Tuan3_DuongNT244.docx) | Đọc và gạch chân 4 phần skill mẫu gốc `chuan-hoa-ten-nhanh` (Tài liệu Tuần 3, Trang 3/9); tùy biến thành `chuan-hoa-ten-nhanh-spec-test-ai`; thiết kế và chạy thử 3 ca cho skill tự viết `chuan-hoa-test-case-spec-test-ai` kèm sơ đồ quyết định (có mô tả chữ các nút) và mục Suy ngẫm. |
| **Bắt buộc 1** | [BaiTap1_Tuan3_DuongNT244.docx](BaiTap1_Tuan3_DuongNT244.docx) & [SKILL.md](skills/chuan-hoa-test-case-spec-test-ai/SKILL.md) | Toàn văn skill `chuan-hoa-test-case-spec-test-ai` (bản **v2** hoàn thiện đủ 4 phần + ví dụ mẫu + dẫn chứng `file:dòng`), bảng kết quả chạy thật 3 ca thử (đạt **3/3 ca**), trích nguyên văn đầu ra Antigravity, kết quả kiểm chứng bằng Pydantic `GeneratedTestcaseList.model_validate()` và mục Suy ngẫm. |
| **Bắt buộc 2** | [BaiTap2_Tuan3_DuongNT244.docx](BaiTap2_Tuan3_DuongNT244.docx) & [SKILL_v1_truoc_khi_sua.md](skills/chuan-hoa-test-case-spec-test-ai/SKILL_v1_truoc_khi_sua.md) | Ghi nhận đầy đủ **3 phản hồi thật** từ bạn cùng lớp **Trần Quang Vinh (`vinhtq49`)** khi dùng thử bản v1 (`SKILL_v1_truoc_khi_sua.md`) trên đặc tả Điều 14 (`NovaTech_Handbook_v2.md`, repo `ai-engineering-project`), bảng đối chiếu cập nhật **v1 → v2** (`SKILL.md`), và kết quả chạy kiểm chứng lại v2 (PASS Pydantic). |
| **Mở rộng** | [MoRong_Tuan3_DuongNT244.docx](MoRong_Tuan3_DuongNT244.docx) | File quy ước **1 trang** cho dự án `spec-test-ai` (Tên gọi, Định dạng & ngân sách ngữ cảnh, Điều cần tránh & bảo mật), mọi quy ước đều có dẫn chứng `file:dòng` từ commit `c87870f`. |
| **Skill mẫu tùy biến** | [SKILL.md](skills/chuan-hoa-ten-nhanh-spec-test-ai/SKILL.md) | File skill mẫu đã tùy biến theo cấu trúc module của `spec-test-ai`. |

## Minh chứng tiêu biểu

- **Đối chiếu mã nguồn chốt commit `c87870f`:** Mở `backend/app/schemas/test_case.py` dòng 5–16 xác nhận `GeneratedTestcaseItem` có 8 trường (`preconditions` và `test_data` là `str` bắt buộc, không nhận `null`) và `GeneratedTestcaseList` dùng khóa gốc số ít `"test_case"`. Mở `backend/app/models/test_case.py` dòng 12–21 xác nhận giới hạn độ dài cột (`module` ≤ 150, `title` ≤ 300, `test_type` ≤ 50, `priority` ≤ 30). Mở `backend/app/services/ai_service.py` dòng 110–126 xác nhận tập giá trị `test_type` (`Functional` / `Boundary` / `Negative`), `priority` (`High` / `Medium` / `Low`) và lọc trùng `title.strip().lower()`.
- **Chạy thử thật 3 ca trên 3 phiên Antigravity độc lập (đạt 3/3):** Ca 1 (sinh từ đặc tả `PATCH /api/srs/sections/{section_id}`) và Ca 2 (rà soát 3 Test Case nháp có 6 lỗi cố ý) kích hoạt đúng `chuan-hoa-test-case-spec-test-ai` và **PASS** `GeneratedTestcaseList.model_validate()`. Ca 3 (đề xuất diff FastAPI + `pytest`) **không kích hoạt** skill đúng điều kiện `KHÔNG dùng`, đồng thời làm lộ phát hiện suy ngẫm thực tế (`test_type="UI"` trong fixture `pytest`) chứng minh vai trò của File quy ước 1 trang.
- **Vòng lặp cải tiến v1 → v2 từ phản hồi người dùng thử thật (`vinhtq49`):** Sau khi nhận 3 phản hồi thật từ thử nghiệm trên Điều 14 (`NovaTech_Handbook_v2.md`), đã nâng cấp `SKILL.md` lên **v2** (thêm cơ chế chạy độc lập ngoài `spec-test-ai`, chú thích khóa `"test_case"` số ít, bảng tiêu chí `priority`, và Ví dụ mẫu đầu ra khóa chặt `test_data` kiểu chuỗi phẳng) và chạy kiểm chứng lại trên đúng Điều 14 đạt **PASS Pydantic** (`5` Test Case, `100%` `test_data` là chuỗi `str` phẳng).

## Lưu ý bảo mật & ẩn danh
- Toàn bộ bài nộp, ca thử, đặc tả giả lập (`NovaTech_Handbook_v2.md`) và file quy ước đều dùng dữ liệu giả/ẩn danh; **không chứa `GEMINI_API_KEY`, `DATABASE_URL`, token, mật khẩu DB hay thông tin khách hàng thật**.
