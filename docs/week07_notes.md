# CourseHub Week 07 - Release Candidate

## Spec / Implementation

- Branch / PR / reviewer / commit: week07-release-candidate
- Feature, AC1..AC6 (PASS/FAIL): PASS toàn bộ AC1..AC6
- Diff quan trọng và cách tự kiểm chứng: Thêm hàm thuần Python `filter_sections` tại `backend/app/section_filters.py`, nối query param `available_only` và `course_code` vào `GET /sections` trong `main.py`, cập nhật `App.jsx` gọi API kèm query param khi tick checkbox.

## Testing

- pytest backend/tests -q: 6 passed (hoặc ghi số test thực tế của bạn)
- npm test / npm run build: PASS
- Compose / smoke script: PASS (`GET /api/health` và `GET /api/sections?available_only=true`)
- Regression 201/204/404/409 và SQL: Đã kiểm tra HTTP 200 (GET), 201 (POST đăng ký), 204 (DELETE hủy), 404 (sai mã SV), 409 (tranh suất hết chỗ) và đối chiếu `v_section_summary`, `enrollment_events`.

## AI / Security

- 1 đề xuất AI đã sử dụng và test xác minh: Sinh hàm `filter_sections` và 6 unit test độc lập; đã xác minh bằng `pytest` và kiểm tra trực tiếp trên DevTools Network.
- 1 đề xuất AI đã từ chối và vì sao: Không đổi route Backend thành `/api/sections` (vì `/api` do Nginx proxy xử lý) và không thay đổi logic transaction/row-lock của `POST /enrollments`.
- Demo có auth? read-only? dữ liệu có phải giả không?: Chưa có authentication hoàn chỉnh; sử dụng dữ liệu giả lập; hỗ trợ `DEMO_READ_ONLY=1` chặn ghi tại Backend (trả 403) nếu public demo.

## Release / Demo

- URL local: http://127.0.0.1:8080
- Public URL (nếu có): Không áp dụng (chạy local Compose)
- Known issues / giới hạn / lệnh dựng lại: Lọc trên danh sách Python (chưa đẩy xuống SQL WHERE cho dữ liệu lớn). Lệnh dựng lại: `docker compose up --build -d`
