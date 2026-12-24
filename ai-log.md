# Nhật ký giao việc

Công cụ thực hành agent đã dùng: **Codex CLI (`codex exec`)** trong các hội thoại độc lập tại `d:\AI Driven Software Development\S07\ex04`.

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Chỉ đọc docs/specs/booking-window.md và docs/team-answers.md. Lập bảng liệt kê mọi chỗ bỏ ngỏ, tự thêm, đổi điều đã chốt hoặc còn thiếu trong spec so với team-answers.md. Không sửa file, không viết code.` | Bảng 15 dòng phân loại 4 mục bỏ ngỏ, 3 mục tự thêm, 2 mục đổi điều đã chốt và 6 mục còn thiếu, kèm số dòng trong spec. | Đối chiếu từng dòng với bảng tự lập trước đó trong `answers.md` và `docs/team-answers.md`; kiểm tra `git status` xác nhận chưa sửa file nào. |
| 2 | `Sửa docs/specs/booking-window.md theo đúng docs/team-answers.md và các quyết định đã chốt sau, KHÔNG viết code: 1. Chỉ cho đặt phòng từ hôm nay đến tối đa 14 ngày kể từ hôm nay (tính cả ngày thứ 14). Ngày đã qua không đặt được. 2. Lịch đã đặt từ trước giữ nguyên, kể cả khi xa hơn 14 ngày. 3. Máy chủ (API) bắt buộc phải kiểm tra và từ chối yêu cầu ngoài khoảng cho phép, không chỉ chặn trên màn hình. 4. Lời báo lỗi khi vượt giới hạn phải ghi rõ ngày xa nhất còn đặt được (và báo rõ khi chọn ngày đã qua). 5. Không làm màn quản trị để đổi số ngày; giữ trong mục Không làm: hạn mức theo người, duyệt ngoại lệ, màn quản trị. 6. Bỏ câu tự thêm "Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi." khỏi Trường hợp biên. 7. Viết mục Tiêu chí nghiệm thu cụ thể, kiểm được cho từng trường hợp: hôm nay (thành công), ngày thứ 14 (thành công), ngày thứ 15 trở đi (từ chối + lời báo có ngày xa nhất), ngày đã qua (từ chối), lịch cũ >14 ngày (giữ nguyên), và gọi API trực tiếp ngày không hợp lệ (máy chủ từ chối).` | Cập nhật `docs/specs/booking-window.md` với phạm vi 14 ngày, mục Không làm 3 ý, Hành vi và Trường hợp biên rõ ràng, cùng bảng 6 tiêu chí nghiệm thu dùng ngày mẫu `01/06/2026`–`15/06/2026`. | Đọc lại toàn bộ `docs/specs/booking-window.md`, đối chiếu từng ý với `docs/team-answers.md` và danh sách file trong `ex04` để chắc chắn không viết code. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Mục `Không làm: hạn mức theo người; duyệt ngoại lệ` (tự thêm trong spec gốc) | Giữ lại trong mục Không làm. | Chặn trước việc mở rộng tính năng ngoài phạm vi giới hạn 14 ngày, không mâu thuẫn với `team-answers.md`. |
| Mục `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi` | Bỏ khỏi spec. | Chưa có tính năng đổi giờ trong app và nhóm chưa chốt ngoại lệ này. |
| Thông báo lỗi khi chọn ngày đã qua | Báo rõ ngày đã chọn đã qua (cả UI và API). | Giúp người dùng hiểu rõ lý do từ chối, phân biệt với lỗi vượt quá ngày thứ 14. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì: Ở lần 1 (duyệt spec), agent xếp 2 ý trong mục `Không làm` (`hạn mức theo người`, `duyệt ngoại lệ`) vào nhóm "tự thêm" ngang hàng với câu tự thêm về đổi giờ, nhưng thực chất hai ý này giúp khóa phạm vi rõ ràng hơn. Ở lần 2 (sửa spec), agent thực hiện đúng toàn bộ 7 yêu cầu đã giao, không tự thêm hay bỏ sót.
- Phát hiện bằng cách nào: So sánh bảng 15 mục của agent với bảng tự lập trước đó và đọc lại toàn bộ `docs/specs/booking-window.md` sau khi sửa.
- Đã xử lý và kiểm lại ra sao: Chủ động phân tách rõ trong `answers.md` mục nào tự thêm nhưng có ích (giữ lại), mục nào tự thêm vô căn cứ (bỏ), rồi rà lại toàn bộ `booking-window.md` để xác nhận đủ 6 điều đã chốt trong `team-answers.md`.
