# Bài 04: Duyệt spec `booking-window.md`

## 1. Bảng chỗ hở tự lập trước khi hỏi agent

| STT | Câu trong spec | Loại (bỏ ngỏ / tự thêm / đổi điều đã chốt / thiếu) | Chốt lại thế nào |
|---|---|---|---|
| 1 | `Làm: chỉ cho đặt trong khoảng một tháng tới; hiện lời báo khi vượt.` | Đổi điều đã chốt + Thiếu | Chỉ cho đặt tối đa **14 ngày** kể từ hôm nay (tính cả ngày thứ 14); lời báo khi vượt phải ghi rõ **ngày xa nhất còn đặt được**. |
| 2 | `Nếu muốn, thêm màn quản trị để đổi số ngày.` | Đổi điều đã chốt + Bỏ ngỏ | Chuyển sang mục **Không làm**: không làm màn quản trị để đổi số ngày. |
| 3 | `Khi đặt phòng với ngày quá xa hoặc ngày đã qua, web từ chối và báo lỗi phù hợp.` | Thiếu | Nêu rõ **hôm nay đặt được**, ngày đã qua và ngày quá 14 ngày bị từ chối; lời báo lỗi phải ghi rõ **ngày xa nhất còn đặt được**. |
| 4 | `Lịch đã đặt từ trước mà vượt giới hạn sẽ bị hủy hoặc giữ nguyên.` | Bỏ ngỏ | Chốt theo `team-answers.md`: lịch đã đặt từ trước **giữ nguyên**, kể cả khi xa hơn 14 ngày. |
| 5 | `Ngày cuối cùng của khoảng cho phép có thể được tính hoặc không.` | Bỏ ngỏ | Chốt theo `team-answers.md`: **tính cả** ngày thứ 14 (đặt được). |
| 6 | `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | Tự thêm | `team-answers.md` không chốt ngoại lệ này; bỏ quy tắc tự thêm này khỏi spec. |
| 7 | `Giới hạn được kiểm ở màn Đặt phòng.` | Đổi điều đã chốt / Thiếu | Máy chủ (API) **bắt buộc phải kiểm tra và từ chối**, không chỉ chặn trên màn hình Đặt phòng. |
| 8 | `2. Đặt một ngày quá xa thì hệ thống xử lý hợp lý.` | Bỏ ngỏ + Thiếu | Viết thành tiêu chí kiểm được: đặt ngày quá 14 ngày thì API từ chối và giao diện hiện thông báo có ngày xa nhất còn đặt được; bổ sung tiêu chí cho ngày hôm nay, ngày thứ 14, ngày đã qua, và lịch cũ quá 14 ngày vẫn giữ nguyên. |

## 2. Kết quả nhờ agent duyệt ở hội thoại mới (Codex CLI)

- **Chỗ agent tìm thêm được so với bảng tự lập:**
  - Phát hiện thêm 2 mục **tự thêm** ở dòng 8 (`Không làm: hạn mức theo người; duyệt ngoại lệ`) vì `team-answers.md` không đề cập hai nội dung này.
  - Tách riêng phần **Tiêu chí nghiệm thu còn thiếu** thành 5 trường hợp kiểm chứng cụ thể: hôm nay & ngày thứ 14, từ ngày thứ 15 trở đi, ngày đã qua, lịch cũ xa hơn 14 ngày, và gọi API trực tiếp bỏ qua giao diện.
- **Chỗ agent bỏ sót hoặc cần lưu ý thêm:**
  - Agent liệt kê đầy đủ 15 mục và không bỏ sót lỗi nào trong spec gốc.
  - Tuy nhiên, ở 2 mục "tự thêm" (`hạn mức theo người`, `duyệt ngoại lệ`), việc đặt chúng vào mục **Không làm** thực tế giúp giới hạn phạm vi rõ ràng hơn nếu nhóm chủ động chốt giữ lại, chứ không phải mâu thuẫn với `team-answers.md`.

## 3. Chỗ chưa có câu trả lời trong `team-answers.md` — Tự chốt & Lý do

| Nội dung chưa có trong `team-answers.md` | Quyết định tự chốt | Lý do |
|---|---|---|
| `Không làm: hạn mức theo người; duyệt ngoại lệ.` | **Giữ lại** trong mục Không làm. | Giúp chặn trước việc mở rộng phạm vi ngoài yêu cầu giới hạn 14 ngày, không mâu thuẫn với các điều đã chốt. |
| `Đổi giờ một lịch không cần kiểm giới hạn vì ngày không đổi.` | **Bỏ** khỏi spec. | Ứng dụng hiện chưa có chức năng đổi giờ lịch đã đặt và nhóm chưa chốt ngoại lệ nào cho việc bỏ qua kiểm tra. |
| Nội dung lời báo lỗi khi chọn ngày đã qua (`team-answers.md` chỉ nêu "Ngày đã qua thì không"). | **Chốt**: báo rõ ngày đã chọn đã qua (kèm không tạo lịch ở cả màn hình và API). | Giúp người dùng phân biệt lỗi ngày trong quá khứ với lỗi vượt quá 14 ngày (vốn phải ghi rõ ngày xa nhất còn đặt được). |

## 4. Kiểm tra lại `docs/specs/booking-window.md` sau khi agent sửa

Đã đọc lại toàn bộ `docs/specs/booking-window.md` sau lần sửa của Codex:
- Spec giữ đúng cả 6 quyết định trong `docs/team-answers.md` (tối đa 14 ngày tính cả ngày thứ 14, hôm nay được đặt, ngày đã qua bị từ chối, giữ nguyên lịch cũ, máy chủ phải từ chối, lời báo ghi rõ ngày xa nhất còn đặt được, không làm màn quản trị).
- Đã loại bỏ các câu nói hai đường ("bị hủy hoặc giữ nguyên", "có thể được tính hoặc không", "nếu muốn, thêm màn quản trị") và câu tự thêm về đổi giờ.
- Phần **Tiêu chí nghiệm thu** có đủ 6 tình huống cụ thể, kiểm được bằng ngày mẫu (`01/06/2026` – `15/06/2026`), không viết code.
