---
name: chuan-hoa-test-case-spec-test-ai
description: Dùng khi cần sinh danh sách Test Case mới từ một đoạn đặc tả SRS hoặc rà soát, chuẩn hóa danh sách Test Case nháp theo đúng cấu trúc và quy ước của dự án spec-test-ai (schema GeneratedTestcaseItem, giới hạn cột DB models/test_case.py, phân loại test_type và priority). KHÔNG dùng để sửa mã nguồn Python/FastAPI, KHÔNG dùng để viết unit test pytest cho backend, KHÔNG dùng để tách section tài liệu SRS hay chạy gọi API trực tiếp.
---

# Các bước
1. **Xác định chế độ làm việc và phạm vi dữ liệu:**
   - **Chế độ sinh mới (từ đoạn đặc tả SRS):** Chỉ sinh Test Case cho phần chức năng mục tiêu (tối đa `max_cases`, mặc định `6` theo `GenerateTestcaseRequest.max_cases_per_section` ở `backend/app/schemas/test_case.py#L21` và `generate_testcases_for_section` ở `backend/app/services/ai_service.py#L80`). Nếu người dùng cung cấp thêm phần "Ngữ cảnh chung / Global Context", chỉ đọc để hiểu quy tắc và phân quyền, không sinh Test Case riêng cho phần tham chiếu (`backend/app/services/ai_service.py#L92, #L109`).
   - **Chế độ rà soát & chuẩn hóa (từ danh sách Test Case nháp):** Kiểm tra từng Test Case theo Bước 2 và Bước 3, ghi nhận cụ thể các lỗi sai/thiếu rồi xuất lại danh sách đã chuẩn hóa.

2. **Kiểm tra và chuẩn hóa đủ 8 trường bắt buộc của `GeneratedTestcaseItem`** (`backend/app/schemas/test_case.py#L5-L13`) cùng giới hạn cột DB (`backend/app/models/test_case.py#L12-L21`):
   - `module` (`str`, ≤ 150 ký tự): Tên ngắn gọn của module/chức năng.
   - `title` (`str`, ≤ 300 ký tự): Tiêu đề rõ ý, không trùng lặp sau khi chuẩn hóa `strip().lower()` (`backend/app/services/ai_service.py#L124`).
   - `test_type` (`str`, ≤ 50 ký tự): Chỉ nhận đúng 1 trong 3 giá trị `"Functional"`, `"Boundary"`, `"Negative"` (`backend/app/services/ai_service.py#L110-L113`).
   - `preconditions` (`str`): Điều kiện tiên quyết cụ thể; nếu không có thì ghi `"Không có"`, không để `null` để khớp kiểu `str` bắt buộc của `GeneratedTestcaseItem` (`backend/app/schemas/test_case.py#L9`).
   - `test_data` (`str`): Bắt buộc ghi giá trị đầu vào cụ thể (nhất là giá trị biên min, max, min-1, max+1 và giá trị sai), không viết chung chung kiểu "dữ liệu hợp lệ" (`backend/app/services/ai_service.py#L115`).
   - `steps` (`List[str]`): Mảng các bước thao tác cụ thể theo thứ tự để tester làm theo được ngay (`backend/app/services/ai_service.py#L116`, `backend/app/models/test_case.py#L18`).
   - `expected_result` (`str`): Kết quả mong đợi kiểm chứng được (mã HTTP, thông báo lỗi, trạng thái lưu DB hoặc phản hồi API).
   - `priority` (`str`, ≤ 30 ký tự): Chỉ nhận đúng 1 trong 3 giá trị `"High"`, `"Medium"`, `"Low"` (`backend/app/services/ai_service.py#L114`).

3. **Kiểm tra độ phủ và quy ước đóng gói của `spec-test-ai`:**
   - Bảo đảm danh sách phủ đủ cả 3 nhóm `Functional`, `Boundary`, `Negative`. Nếu ở chế độ rà soát phát hiện thiếu nhóm nào, báo rõ và đề xuất bổ sung Test Case cho nhóm thiếu.
   - Khối JSON đầu ra phải khớp chính xác schema `GeneratedTestcaseList` (`backend/app/schemas/test_case.py#L15-L16`): object gốc có đúng 1 khóa số ít `"test_case"` chứa mảng các object 8 trường (không tự thêm `code` hay `status` vào JSON vì router tự gán `code="TC-001..."` và `status="Draft"` khi lưu DB tại `backend/app/routers/test_case_router.py#L80, #L89`).
   - Trong bảng tóm tắt cho người đọc, có thể gắn mã tham chiếu dự kiến `TC-001`, `TC-002`... và trạng thái dự kiến `"Draft"`.

4. **Trình bày kết quả theo đúng 3 phần kiểm tra được:**
   - **Phần 1 – Bảng rà soát lỗi / Thống kê độ phủ:** Liệt kê lỗi đã phát hiện (nếu rà soát nháp) và đếm số lượng `Functional` / `Boundary` / `Negative`.
   - **Phần 2 – JSON chuẩn `GeneratedTestcaseList`:** Hợp lệ cú pháp JSON, kiểm chứng được trực tiếp bằng Pydantic.
   - **Phần 3 – Ghi chú điểm chưa rõ:** Nếu đặc tả thiếu thông tin biên hoặc mã lỗi, ghi thẳng `"chưa rõ trong đặc tả"`, tuyệt đối không tự suy đoán nghiệp vụ ngoài dữ liệu cung cấp.

# Giới hạn
- KHÔNG tự sửa file mã nguồn Python/FastAPI, không tạo hoặc chỉnh sửa file trong dự án khi chỉ được yêu cầu chuẩn hóa Test Case.
- KHÔNG tự bịa giá trị ngoài tập hợp lệ của `test_type` (`Functional`, `Boundary`, `Negative`) và `priority` (`High`, `Medium`, `Low`), không thêm trường ngoài 8 trường của `GeneratedTestcaseItem` vào khối JSON.
- KHÔNG sinh Test Case cho phần "Ngữ cảnh chung / Global Context" nếu người dùng đánh dấu đó là phần tham chiếu.
- KHÔNG đưa dữ liệu nhạy cảm thật (API key, token, mật khẩu thật, thông tin cá nhân/khách hàng) vào `test_data` — luôn dùng dữ liệu giả hoặc đã ẩn danh.
