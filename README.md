**Nguyễn Thái Dương — DuongNT244**

# Tuần 4 — Kiểm soát AI thay đổi hàng loạt và Phân rã quy trình

- **Dự án (Đối tượng học):** [spec-test-ai](https://github.com/duognguyen/spec-test-ai)
- **Phiên bản chốt mã nguồn:** Nhánh `training-week4` (tách từ `main` · Commit gốc: `788b7d6`) · Commit chuẩn hóa: `98fd038` · Ngày đối chiếu: `30/12/2026`
- **Phạm vi trọng tâm:** Module Quản lý Dự án `Project` — 3 file (`backend/app/models/project.py`, `backend/app/schemas/project.py`, `backend/app/routers/project_router.py`), kèm tham chiếu quy trình quản lý tài liệu SRS tại `backend/app/routers/srs_router.py` và `backend/app/services/srs_parser.py`.
- **Công cụ AI & kiểm chứng:** Google Antigravity, Git, Ruff `0.17.8`, `unittest`, `python -m py_compile` & so sánh cây cú pháp AST.

## Tài liệu nộp

| Phần | File | Nội dung |
| :--- | :--- | :--- |
| **Thực hành** | [BaoCao_BaiThucHanh_Tuan4.docx](BaiThucHanh/BaoCao_BaiThucHanh_Tuan4.docx) & [reviewed_diff.patch](BaiThucHanh/reviewed_diff.patch) | Ghi chép đầy đủ 4 phần thực hành (Bước 1 → Bước 4): khảo sát chọn 3 file module `Project`, tách nhánh cô lập `training-week4`, đo trạng thái ban đầu, gửi prompt khóa phạm vi **Mức 1 — Định dạng**, kiểm tra đề xuất trước khi sửa, review chi tiết `git diff`, đối chiếu Trước – Sau kèm 4 ảnh chụp màn hình (`BaiThucHanh/images/`) và bộ 7 file bằng chứng (`before/after_format.txt`, `before/after_lint.txt`, `before/after_test.txt`, `reviewed_diff.patch`). |
| **Bắt buộc 1** | [BaoCao_Mini_BaiTap1_Tuan4.docx](BaiTapVeNha/BaiTap1/BaoCao_Mini_BaiTap1_Tuan4.docx) & [reviewed_diff.patch](BaiTapVeNha/BaiTap1/reviewed_diff.patch) | Báo cáo mini 7 mục theo mẫu Tuần 4: thông tin dự án, mục tiêu, công cụ, quy trình 7 bước, nguyên văn prompt khóa phạm vi Mức 1, bảng số liệu đối chiếu Trước – Sau thực tế (`3 → 0` file cần format, `9 → 8` cảnh báo lint, `0` test tự động ghi trung thực), nhúng 4 ảnh bằng chứng (`BaiTapVeNha/BaiTap1/images/`), trích toàn văn diff 90 dòng và kết luận nêu rõ các rủi ro chưa được kiểm chứng. |
| **Bắt buộc 2** | [BaoCao_PhanRaQuyTrinh_SRS_BaiTap2_Tuan4.docx](BaiTapVeNha/BaiTap2/BaoCao_PhanRaQuyTrinh_SRS_BaiTap2_Tuan4.docx) & [05_process_flowchart.png](BaiTapVeNha/BaiTap2/images/05_process_flowchart.png) | Phân rã **Quy trình quản lý tài liệu SRS** của dự án `spec-test-ai` (bám sát `srs_router.py` và `srs_parser.py`) thành 4 khối chuẩn (Input, 4 Điều kiện rẽ nhánh, 5 Hành động `B1 → B5`, Output), đánh dấu rõ các điểm `[NGƯỜI XỬ LÝ / QUYẾT ĐỊNH]` (rà soát `heading` và ngân sách `Global Context <= 8.000` ký tự), kèm lưu đồ dạng văn bản (ASCII) và ảnh lưu đồ trực quan. |


## Minh chứng tiêu biểu

- **Kiểm soát phạm vi & đối chiếu diff (commit `788b7d6` → `98fd038`):** Chạy `git diff --stat main..training-week4` xác nhận chỉ đúng **3 file** trong phạm vi thay đổi (`+24` dòng thêm / `-11` dòng xóa, trùng khớp tuyệt đối `90/90` dòng với `reviewed_diff.patch`), **0 file ngoài phạm vi** bị chạm vào. Rà soát từng dòng trong `backend/app/models/project.py`, `backend/app/schemas/project.py` và `backend/app/routers/project_router.py` xác nhận chỉ chuẩn hóa khoảng trắng, dòng trống, ngắt dòng dài và tách nhóm import PEP 8; `python -m py_compile` đạt exit code `0` và so sánh cây cú pháp AST logic (chuẩn hóa thứ tự tên import) giống hệt **3/3 file**.
- **Kết quả kiểm chứng Trước – Sau trung thực bằng công cụ:** `ruff format --check` giảm từ **`3` file cần format → `0`** (`3 files already formatted`, exit code `0`). `ruff check` giảm từ **`9` → `8` cảnh báo** (giảm 1 `I001` tại `schemas/project.py`); **8 cảnh báo còn lại** (`2 I001` do chưa cấu hình `known-first-party = ["app"]`, `4 UP*` gợi ý đổi `List`/`Optional`, và `2 B008` của pattern `Depends(get_db)` đặc thù FastAPI) được cố ý giữ nguyên để không vượt quá giới hạn **Mức 1**. Lệnh `python -m unittest discover` ghi nhận trung thực **`Ran 0 tests — NO TESTS RAN`** ở cả trước và sau (lưu nguyên log trong `before_test.txt` / `after_test.txt`, không tự ghi pass) và đã nêu rõ rủi ro chưa kiểm chứng runtime trong kết luận.
- **Phân rã quy trình Quản lý SRS đối chiếu trực tiếp mã nguồn:** Bám sát `backend/app/routers/srs_router.py` — dòng 19 (`GLOBAL_CONTEXT_MAX_CHARS = 8000`), dòng 24–77 (`POST /api/project/{project_id}/srs`), dòng 93–147 (`GET /api/srs/{srs_id}/sections`) và dòng 150–199 (`PATCH /api/srs/sections/{section_id}`) — để hoàn thiện lưu đồ 5 bước (`B1 → B5`) có rẽ nhánh lỗi `404`/`400`, vòng lặp kiểm tra ngưỡng `8.000` ký tự và điểm **`[NGƯỜI QUYẾT ĐỊNH]`** trước khi chuyển sang bước AI sinh Test Case.

## Lưu ý bảo mật & ẩn danh
- Toàn bộ báo cáo Word, ảnh chụp màn hình, các file log `before/after_*.txt`, `reviewed_diff.patch` và commit `98fd038` trên nhánh `training-week4` **không chứa `GEMINI_API_KEY`, `DATABASE_URL`, token, mật khẩu PostgreSQL hay file `backend/.env`** (đã được loại trừ qua `.gitignore`).
