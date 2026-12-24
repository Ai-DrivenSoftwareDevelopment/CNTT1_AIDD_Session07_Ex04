# Spec: Giới hạn đặt phòng trước

## Vấn đề
Có người giữ chỗ trước cả quý rồi không dùng.

## Phạm vi
Áp dụng giới hạn 14 ngày cho yêu cầu đặt phòng mới trên màn Đặt phòng và tại API.

### Không làm
- Hạn mức theo người.
- Duyệt ngoại lệ.
- Màn quản trị để đổi số ngày.

## Hành vi
- Cho phép đặt phòng từ hôm nay đến hết ngày thứ 14 kể từ hôm nay, tính cả hai ngày.
- Màn Đặt phòng chặn ngày ngoài khoảng cho phép. Máy chủ phải tự kiểm tra ngày trong mọi yêu cầu đặt phòng qua API và từ chối yêu cầu ngoài khoảng, kể cả khi gọi API trực tiếp.
- Nếu chọn ngày đã qua, báo rõ ngày đó đã qua.
- Nếu chọn ngày sau ngày thứ 14, lời báo lỗi phải ghi rõ ngày xa nhất còn đặt được, gồm cả ngày, tháng và năm.
- Giữ nguyên mọi lịch đã đặt từ trước, kể cả lịch cách hôm nay hơn 14 ngày.

## Trường hợp biên
- Hôm nay là ngày 0 và được phép đặt. Hôm qua không đặt được.
- Ngày thứ 14 là ngày cuối cùng còn đặt được. Từ ngày thứ 15 trở đi, hệ thống từ chối đặt mới.

## Tiêu chí nghiệm thu
Giả sử hôm nay là **01/06/2026**, phòng còn trống và các điều kiện đặt phòng khác đều thỏa mãn. Ngày xa nhất còn đặt được là **15/06/2026**.

| Trường hợp | Thao tác | Kết quả mong đợi |
| --- | --- | --- |
| Hôm nay | Đặt phòng cho ngày 01/06/2026. | Đặt thành công và tạo lịch cho ngày 01/06/2026. |
| Ngày thứ 14 | Đặt phòng cho ngày 15/06/2026. | Đặt thành công và tạo lịch cho ngày 15/06/2026. |
| Từ ngày thứ 15 trở đi | Lần lượt thử đặt cho ngày 16/06/2026 và 01/07/2026. | Cả hai lần đều bị từ chối, không tạo lịch. Mỗi lần, lời báo lỗi nêu rõ ngày xa nhất còn đặt được là 15/06/2026. |
| Ngày đã qua | Đặt phòng cho ngày 31/05/2026. | Hệ thống từ chối, không tạo lịch và báo rõ ngày 31/05/2026 đã qua. |
| Lịch cũ xa hơn 14 ngày | Kiểm tra lịch ngày 20/06/2026 đã được đặt trước khi áp dụng giới hạn. | Lịch vẫn tồn tại, giữ nguyên thông tin và trạng thái. |
| Gọi API trực tiếp | Bỏ qua màn Đặt phòng và gửi hai yêu cầu, một cho ngày 31/05/2026 và một cho ngày 16/06/2026. | Máy chủ từ chối cả hai yêu cầu và không tạo lịch nào. Lỗi cho ngày 31/05/2026 cho biết ngày đã qua. Lỗi cho ngày 16/06/2026 nêu ngày xa nhất còn đặt được là 15/06/2026. |
