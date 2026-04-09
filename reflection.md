# Individual reflection — Vũ Minh Khải (2A202600343)

## 1. Role
Canvas + Problem statement, demo interface, and agent system

## 2. Đóng góp cụ thể
- Thiết kế Agent system (luồng hoạt động gồm vòng lặp, các tool có chức năng gì, xử lý lỗi...)
- Thiết kế UI và UX. (giao diện mở đầu quản lý bệnh nhân, giao diện chatbot hỗ trợ và điền form)
- Sử dụng AI mô phỏng dữ liệu thật.
- Điều chỉnh system prompt

## 3. SPEC mạnh/yếu
- Mạnh nhất: Phần Correction, user có thể trực tiếp bỏ qua đề xuất của AI và điền phòng sắp xếp theo ý kiến của mình, không bị ảnh hưởng so với ban đầu, ko mất thêm thời gian.
- Yếu nhất: Phần Failure ở User Stories, phần này cần user nhận ra AI sai để thay thế lựa chọn. Với những trường hợp đơn giản thì điều này ko phải vấn đề, nhưng với những trường hợp triệu chứng hiếm gặp hoặc đặc biệt có thể cần đến kiến thức chuyên môn.

## 4. Đóng góp khác
- Rà soát và phát hiện lỗi sai trong báo cáo của nhóm. 
- Đóng góp sửa đổi prototype

## 5. Điều học được
- Thiết kế sau đó sử dụng vibe coding triển khai và debug để làm ra sản phẩm demo trong 1 buổi...
- Giảng viên góp ý: trước khi trả câu trả lời cho người dùng nên qua 1 bước xác minh như xem câu trả lời có liên quan đến câu hỏi ko -> Đưa ra hoặc chọn hướng giải quyết khác.

## 6. Nếu làm lại
Em sẽ sử dụng những công cụ thiết kế UI như figma chẳng hạn, sau đó gửi thiết kế cho claude triển khai. Thay vì mô tả và gửi bản vẽ sơ qua trên giấy

## 7. AI giúp gì / AI sai gì
- **Giúp:** dùng Claude để thiết kế UI và UX. Em nghĩ ra ý tưởng và Claude triển khai, ví dụ: Sau khi hệ thống trả lời, sẽ hiện những nút chọn dữ liệu để tự động điền vào form, Claude giúp triển khai và sắp xếp, sửa vị trí đó theo ý mình. Sử dụng AI để triển khai code theo thiết kế, em thiết kế workflow agent, ai dựa vào đó bắt đầu triển khai.
- **Sai/mislead:** Claude thiết kế UI và UX ko quá tốt, sau mỗi phiên bản phải điều chỉnh và test lại rất nhiều. Ví dụ như có 2 lựa chọn, chọn lựa chọn 1 -> form điền lựa chọn 1, sau đó chọn lựa chọn 2 -> form điền lựa chọn 2. Sau đó muốn quay lại lựa chọn 1 thì không thể, vì nút chọn lựa chọn 1 đã biến mất...