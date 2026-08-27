# tlu-unimatrix-proctoring — Giám sát Môi trường & Phát hiện bất thường

Giám sát trong kỳ thi / bảo vệ: webcam, màn hình, tab focus, phát hiện hành vi
bất thường bằng model AI, sinh báo cáo giám sát.

## Trách nhiệm

- Nhận `DefenseScheduled` / lịch thi → tạo phiên giám sát.
- Thu stream webcam + metadata trình duyệt từ client agent.
- Model phát hiện bất thường (nhiều người, rời vị trí, chuyển tab, thiết bị lạ).
- Lưu bằng chứng (video/snapshot/log) lên MinIO, xuất báo cáo cho hội đồng.

## Publish event

(không phát sự kiện nghiệp vụ v1 — báo cáo truy xuất qua API; nếu sau này cần
`ProctoringAlerted` thì đề xuất thêm vào contracts qua PR)

## Subscribe event

| Sự kiện | Routing key | Tôi làm gì |
|---|---|---|
| DefenseScheduled | defense.DefenseScheduled.v1 | Tạo phiên giám sát cho hội đồng/phòng |
| AssignmentSubmitted | assignment.# | Bật giám sát cho bài thi online (tuỳ cấu hình) |

## Chạy độc lập

```powershell
docker compose up -d
# API: http://localhost:8300
```

## Ràng buộc

- Dữ liệu sinh viên nhạy cảm: mã hoá at-rest, chỉ hội đồng xem được.
- Video lưu MinIO có lifecycle ngắn (VD 90 ngày) theo quy định bảo mật.
- KHÔNG chèn nội dung video vào payload event — chỉ object key.
