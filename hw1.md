# Bài tập 1: Thiết kế tài nguyên theo Naming Convention

**Bối cảnh:** Xây dựng hệ thống quản lý bệnh viện. Thiết kế danh sách URL cho tài nguyên "Bác sĩ" (doctors).

**Danh sách RESTful API:**

* **Lấy danh sách toàn bộ bác sĩ**
  `GET /api/v1/doctors`

* **Lấy thông tin chi tiết một bác sĩ theo ID**
  `GET /api/v1/doctors/{id}`

* **Thêm mới một bác sĩ**
  `POST /api/v1/doctors`

* **Cập nhật thông tin bác sĩ**
  `PUT /api/v1/doctors/{id}`

* **Xóa bác sĩ khỏi hệ thống**
  `DELETE /api/v1/doctors/{id}`