# Đặc tả tính năng Tuần 7: Lọc danh sách lớp học phần qua API (`GET /sections`)

## 1. Mục tiêu nghiệp vụ

Người dùng trên giao diện CourseHub muốn tick vào ô **"Chỉ hiện lớp còn chỗ"** để tải danh sách lớp còn chỗ (`remaining > 0`) trực tiếp từ Backend API thông qua query parameter, thay vì tải toàn bộ về trình duyệt rồi mới lọc bằng JavaScript. Khi không truyền tham số, API phải giữ nguyên 100% hành vi cũ để tương thích với Frontend và các bài kiểm thử của Buổi 5–6.

## 2. Hợp đồng API (API Contract)

| Request HTTP & Query Parameters                         | Kết quả mong đợi & HTTP Status Code                                                                                                    |
| :------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /sections`                                         | Trả về toàn bộ danh sách và giữ nguyên thứ tự như trước khi sửa; **HTTP 200**.                                                         |
| `GET /sections?available_only=true`                     | Chỉ trả về các lớp có `remaining > 0`; **HTTP 200** (có thể trả `[]` nếu mọi lớp đều hết chỗ).                                         |
| `GET /sections?course_code=INT2204`                     | Chỉ trả về các lớp thuộc mã học phần `INT2204`; không phân biệt chữ hoa/thường và tự động bỏ khoảng trắng thừa đầu/cuối; **HTTP 200**. |
| `GET /sections?course_code=INT2204&available_only=true` | Thỏa mãn đồng thời cả hai điều kiện lọc; không làm thay đổi tên các trường JSON trả về; **HTTP 200**.                                  |
| `GET /sections?course_code=INT9999`                     | Khi không có lớp nào khớp điều kiện: trả về mảng rỗng `[]` và **HTTP 200** (tuyệt đối không trả về lỗi 404).                           |

## 3. Tiêu chí chấp nhận (Acceptance Criteria)

- **AC1 – Không tham số:** Khi gọi `GET /sections` không kèm tham số, dữ liệu và thứ tự hiển thị ban đầu phải được giữ nguyên.
- **AC2 – `available_only=true`:** Kết quả trả về không được chứa bất kỳ lớp nào có `remaining = 0` hoặc số âm.
- **AC3 – `course_code`:** Lọc chính xác theo mã học phần, không phân biệt hoa/thường (`int2204` khớp `INT2204`), loại bỏ khoảng trắng thừa ở hai đầu chuỗi.
- **AC4 – Kết quả rỗng hợp lệ:** Khi không có lớp thỏa mãn điều kiện lọc, API trả về `[]` kèm status `200`, không báo lỗi không tìm thấy dữ liệu.
- **AC5 – Không ảnh hưởng nghiệp vụ cũ:** Không thay đổi cấu trúc bảng/view trong PostgreSQL, không reset dữ liệu demo, không sửa đổi các route `POST /enrollments`, `DELETE /enrollments`, cơ chế khóa dòng (`FOR UPDATE`) hay mã lỗi xung đột `409`.
- **AC6 – Kết nối React Client:** Khi tick/bỏ tick checkbox _"Chỉ hiện lớp còn chỗ"_ trên giao diện React, trình duyệt phải gửi request HTTP kèm query parameter lên server và cập nhật bảng theo response mới, không chỉ lọc mảng state cục bộ.

## 4. Ví dụ kiểm thử (Input → Expected Output)

Giả sử dữ liệu đầu vào gồm 3 lớp học phần theo đúng thứ tự:

- `WEB-01`: `course_code = "INT2204"`, `remaining = 0`
- `WEB-02`: `course_code = "INT2204"`, `remaining = 2`
- `DM-01`: `course_code = "INT2205"`, `remaining = 1`

Các trường hợp kiểm thử kỳ vọng:

1. **Không truyền tham số (Default):**
   `filter_sections(ROWS)` → `["WEB-01", "WEB-02", "DM-01"]`
2. **Chỉ lọc lớp còn chỗ:**
   `filter_sections(ROWS, available_only=True)` → `["WEB-02", "DM-01"]`
3. **Lọc theo mã học phần (chữ thường + khoảng trắng):**
   `filter_sections(ROWS, course_code=" int2204 ")` → `["WEB-01", "WEB-02"]`
4. **Kết hợp cả hai bộ lọc:**
   `filter_sections(ROWS, course_code="INT2204", available_only=True)` → `["WEB-02"]`
5. **Không có lớp phù hợp (trả về rỗng):**
   `filter_sections(ROWS, course_code="INT9999")` → `[]`

## 5. Phạm vi giới hạn (Scope Boundaries)

- Không đổi đường dẫn `/sections` thành `/api/sections` trong FastAPI (tiền tố `/api` do Nginx reverse proxy đảm nhận).
- Không tự tính lại số chỗ `remaining` ở Frontend; lấy nguyên giá trị từ Backend.
- Lọc trên danh sách Python ở bước này để luyện đặc tả và unit test; nếu dữ liệu thực tế lớn cần đẩy điều kiện `WHERE` và phân trang xuống SQL bằng parameterized query.
