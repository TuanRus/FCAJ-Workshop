---
title : "Giới thiệu"
date : 2024-01-01 
weight : 1
chapter : false
pre : " <b> 5.1. </b> "
---

TODO: điền nội dung

#### Trước khi bắt đầu: mở case AWS Support

{{% notice warning %}}
**Token Bedrock.** Tài khoản AWS mới bắt đầu với quota Bedrock **0** request và **0** token mỗi phút cho mọi mô hình, nên tính năng AI đọc đồng hồ sẽ lỗi `ThrottlingException: Too many tokens per day`. Việc duyệt có thể mất từ vài giờ đến vài ngày, vì vậy hãy gửi yêu cầu **trước khi** làm workshop:

1. Mở **AWS Support Center → Create case → Service limit increase**.
2. Chọn dịch vụ **Amazon Bedrock**, region **Asia Pacific (Sydney) ap-southeast-2**.
3. Xin tăng **Cross-region model inference requests per minute for Anthropic Claude Haiku 4.5** (`L-CCA5DF70`) và **Cross-region model inference tokens per minute for Anthropic Claude Haiku 4.5** (`L-58BE175A`), ghi rõ mục đích sử dụng (đọc ảnh đồng hồ điện, nước cho ứng dụng quản lý nhà trọ).

**Amazon SES production access.** Tài khoản mới nằm trong **SES sandbox**: chỉ gửi được email tới các địa chỉ đã xác minh trong SES. Để gửi email thông báo tới mọi người thuê và chủ nhà, mở **Amazon SES console → Account dashboard → Request production access** (thao tác này mở một case AWS Support), chọn region **ap-southeast-2**, loại thư **Transactional**, và mô tả cách RoomLedger gửi email (thông báo chỉ số đồng hồ và hoá đơn cho người dùng đã đăng ký).
{{% /notice %}}
