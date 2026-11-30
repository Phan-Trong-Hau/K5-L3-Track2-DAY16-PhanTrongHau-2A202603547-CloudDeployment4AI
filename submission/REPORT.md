# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Phan Trọng Hậu · 2A202603547 |
| Cloud và cách triển khai | AWS CLI + CloudFormation, ECS Fargate |
| Tên lab và Region | `day16-phantronghau-2a202603547` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openrouter` · `openrouter/free` |
| Image digest | `sha256:00c9141f4a43c000e83936c6201521102b5b59a547e33f0543f90c0f9f284fd4` |

## Deploy và kiểm chứng API

Docker Buildx đẩy image Linux amd64 lên ECR. CloudFormation cập nhật stack và ECS chạy đủ 1 task Fargate. Lệnh `./aws/lab.sh verify` kiểm tra `/healthz`, `/version` và `/chat`.

```text
Deployed v1 (sha256:00c9141f4a43c000e83936c6201521102b5b59a547e33f0543f90c0f9f284fd4). Run aws/lab.sh endpoint to get the task URL.
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openrouter/free", "provider": "openrouter", "request_id": "b407bc0ae4474a7f89b628f2ac7e1ceb", "reply": "Theo ghi chú Day 16, các bước triển khai chatbot trên cloud như sau:\n\n**AWS:**\n1. Lưu ảnh container vào **ECR** (Elastic Container Registry).\n2. **ECS** lên lịch dịch vụ (schedule service).\n3. **Fargate** cung cấp tài nguyên compute.\n4. **CloudWatch** nhận log.\n\n**Google Cloud (GCP):**\n1. Lưu ảnh container vào **Artifact Registry**.\n2. **Cloud Run** phục vụ container.\n3. **Cloud Logging** nhận log."}
```

## Đối chiếu log

CloudWatch ghi cùng `request_id` với phản hồi của release `v1`. Request mất 10085 ms và gọi tool 2 lần.

```text
2026-11-30T13:24:00.376000+00:00 chat_ok request_id=b407bc0ae4474a7f89b628f2ac7e1ceb version=v1 latency_ms=10085 tool_calls=2
```

## Danh tính, đường request và secret

Phiên AWS CLI của người triển khai dùng role `AccountFullAccessRole` để gọi CloudFormation và các API cần cho lab. ECS dùng task execution role riêng để kéo image từ ECR, ghi log vào CloudWatch và đọc đúng secret trong Secrets Manager.

Client gửi HTTP đến IPv4 công khai của task qua cổng `8080`. Task chạy trong subnet có đường qua Internet Gateway. Security group giới hạn inbound theo IPv4 `/32` của máy thử. Container gọi OpenRouter qua HTTPS.

Mình tạo secret cho OpenRouter bằng `./aws/lab.sh create-secret` rồi truyền ARN vào lệnh deploy. Khi task khởi động, ECS đọc secret và đưa giá trị vào biến `LLM_API_KEY` của container.

## Dọn tài nguyên

Chạy `./aws/lab.sh destroy` với cùng tên lab và Region. CloudFormation đã thu hồi stack, gồm ECS service, ECR repo và hạ tầng mạng của lab.

```text
cleanup_ok lab=day16-phantronghau-2a202603547
```

Dùng `aws secretsmanager delete-secret` để lên lịch xóa secret OpenRouter đã tạo. Đầu ra dưới đây chỉ giữ trường `DeletionDate`.

```json
{
  "DeletionDate": "2026-12-30T20:26:39.341000+07:00"
}
```
