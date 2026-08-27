# INTEGRATION.md — tlu-unimatrix-proctoring

## Event tôi publish

(v1: không — xem README để biết cách đề xuất sự kiện mới qua contracts)

## Event tôi subscribe

| Sự kiện | Routing key | Tôi làm gì |
|---|---|---|
| DefenseScheduled | defense.DefenseScheduled.v1 | Tạo phiên giám sát |
| AssignmentSubmitted | assignment.# | Bật giám sát bài thi online nếu được cấu hình |

## API tôi gọi

- `/api/core/students/{id}` — đối chiếu thí sinh
- MinIO — lưu video/snapshot/log bằng chứng

## API tôi cung cấp

- POST `/api/proctoring/sessions` — mở phiên giám sát
- POST `/api/proctoring/sessions/{id}/evidence` — client agent upload evidence
- GET `/api/proctoring/sessions/{id}/report` — báo cáo bất thường cho hội đồng
