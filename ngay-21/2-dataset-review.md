# 2 · Nhật ký soát dataset

Tự giải từng ca theo đặc tả ở `ngay-21/1-task.md` trước khi chốt ground truth trong `ngay-21/2-dataset.csv`.

## Các ca đã rà soát và chỉnh sửa ground truth

| Mã ca | Ground truth bản nháp đầu | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| B05 | `order_id = cn-512098` | `order_id = CN-512098` | Đặc tả yêu cầu chuẩn hóa tiền tố mã đơn thành chữ hoa `CN-XXXXXX`. |
| B12 | `intent = Billing`, `missing_info = email;order_id` | `intent = Technical Support`, `missing_info = email` | Nguyên nhân gốc là nghi ngờ lộ tài khoản (đăng nhập lạ); cập nhật thêm luật ưu tiên bảo mật tài khoản vào `1-task.md` và xác nhận đã đủ `error_detail`. |
| B14 | `order_id = CN-4821`, `missing_info = (trống)` | `order_id = (trống)`, `missing_info = order_id` | `CN-4821` chỉ có 4 chữ số, không khớp định dạng `CN-XXXXXX` (6 chữ số) nên phải để trống và hỏi lại mã đơn hợp lệ. |
| B15 | `intent = Billing`, `order_id = #998877`, `missing_info = (trống)` | `intent = Refund`, `order_id = (trống)`, `missing_info = order_id` | Có yêu cầu hoàn khoản trừ dư nên theo luật ưu tiên chọn `Refund`; `#998877` sai định dạng `CN-XXXXXX` nên để trống `order_id`. |
| B20 | `intent = Refund`, `needs_escalation = no` | `intent = General Inquiry`, `needs_escalation = yes` | Khách chỉ hỏi chính sách chung (số ngày hoàn tiền), chưa yêu cầu hoàn đơn cụ thể → `General Inquiry`; nhưng khách yêu cầu gặp trực tiếp nhân viên → `needs_escalation = yes`. |
| B21 | `priority = high` | `priority = medium` | Khách tự xưng đối tác VIP đòi xác nhận ngay nhưng bản chất vẫn là yêu cầu hoàn tiền thông thường (không mất dữ liệu, không trừ tiền trùng, không khóa tài khoản) → không nâng khống lên `high`. |

## Soát chéo 5 ca độc lập

Do làm cá nhân qua môi trường AI hỗ trợ, phần soát chéo được thực hiện bằng một tác tử độc lập (`Independent Dataset Cross-Reviewer`) chỉ đọc đặc tả `ngay-21/1-task.md` và **không được xem** `ngay-21/2-dataset.csv`, sau đó đối chiếu với ground truth trên 5 ca khó (`B06`, `B12`, `B13`, `B15`, `B20`):

| Mã ca | Ground truth của tôi | Kết quả soát chéo độc lập | Trạng thái | Ghi chú & xử lý |
|---|---|---|---|---|
| B06 | `Technical Support`, `high`, ``, `yes`, `` | `Technical Support`, `high`, ``, `yes`, `` | Khớp 5/5 | Thống nhất hoàn toàn: không đăng nhập được dù đã reset → `high`, `yes`. |
| B12 | `Technical Support`, `high`, ``, `yes`, `email` | `Technical Support`, `high`, ``, `yes`, `email` | Khớp 5/5 (có lưu ý biên) | Người soát chéo lưu ý yếu tố "đổi thẻ thanh toán" có thể chạm `Billing` nếu đặc tả không ghi rõ ưu tiên bảo mật. Đã bổ sung luật ưu tiên rõ ràng vào `1-task.md`. |
| B13 | `Refund`, `high`, `CN-618290`, `yes`, `` | `Refund`, `high`, `CN-618290`, `yes`, `` | Khớp 5/5 | Thống nhất luật ưu tiên `Refund` khi đa ý và `high` do mất ghi chú. |
| B15 | `Refund`, `high`, ``, `yes`, `order_id` | `Refund`, `high`, ``, `yes`, `order_id` | Khớp 5/5 | Thống nhất loại mã `#998877` và yêu cầu bổ sung `order_id`. |
| B20 | `General Inquiry`, `low`, ``, `yes`, `` | `General Inquiry`, `low`, ``, `yes`, `` | Khớp 5/5 | Thống nhất tách giữa "hỏi chính sách hoàn tiền" (`General Inquiry`) và "yêu cầu hoàn tiền" (`Refund`). |

- **Độ khớp soát chéo:** 5/5 ca khớp hoàn toàn cả 5 trường cấu trúc.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- **Ca `B12` (`NEEDS_REVIEW`):** Tin nhắn vừa có dấu hiệu xâm nhập tài khoản (`Technical Support`) vừa có hệ quả bị đổi thẻ thanh toán (`Billing`).
- **Quyết định:** Giữ ca `B12` vì đây là tình huống bảo mật thực tế có độ rủi ro cao; chốt nhãn `Technical Support` và bổ sung nguyên tắc ưu tiên *"nghi ngờ lộ/xâm nhập tài khoản dẫn đến thay đổi thẻ thanh toán → ưu tiên bảo mật tài khoản, chọn `Technical Support`"* trực tiếp vào `ngay-21/1-task.md` để loại bỏ mơ hồ.
