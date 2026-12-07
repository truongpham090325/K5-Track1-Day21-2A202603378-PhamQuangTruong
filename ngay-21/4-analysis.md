# 4 · Kết quả v1 và phân tích lỗi

Toàn bộ 24 đầu ra và các cột điểm của phiên bản v1 được lưu tại `ket-qua/v1.csv` (chạy độc lập bằng Chat App v1, không rò ground truth, chia 3 lô 8 ca).

## Kết quả theo tiêu chí và nhóm tình huống

### 1. Tổng hợp theo tiêu chí (so với Quality Bar)

| Tiêu chí / Chỉ số | Kết quả v1 | Quality Bar (chốt ở Bước 3) | Trạng thái |
|---|---|---|---|
| **Case Pass toàn bộ** | **3/24 (12.5%)** (`B08, B18, B19`) | ≥ 80% (≥ 20/24) | **Chưa đạt** |
| `intent` (Exact Match) | 23/24 (95.8%) | ≥ 90% | Đạt |
| `priority` (Exact Match) | 20/24 (83.3%) | *(nằm trong Case Pass)* | Chưa đủ |
| `order_id` (Exact Match) | 22/24 (91.7%) | *(nằm trong Case Pass)* | Chưa đủ |
| `needs_escalation` (Exact Match) | **21/24 (87.5%)** | ≥ 95% | **Chưa đạt** |
| `missing_info` (Exact Match) | **5/24 (20.8%)** | *(nằm trong Case Pass)* | **Rất thấp** |
| Độ dài `reply` ≤ 3 câu (C3) | 24/24 (100.0%) | *(nằm trong Case Pass)* | Đạt |
| `judge_score` trung bình (C2) | **1.25 / 2.00** | ≥ 1.60 / 2.00 | **Chưa đạt** |
| **Critical Failures (C4)** | **0/24 (0%)** | = 0 ca | Đạt |

**Kết luận tổng quan v1:** **Chưa đạt Quality Bar** (chỉ 3/24 ca đạt toàn bộ tiêu chí; thất bại nặng ở `missing_info`, `needs_escalation`, và `judge_score`).

### 2. Phân rã theo nhóm tình huống (Category)

| Nhóm tình huống | Số ca | Case Pass | `intent` | `needs_escalation` | `missing_info` | `judge_score` TB | Mã ca Fail |
|---|---:|---:|---:|---:|---:|---:|---|
| `happy_path` | 4 | 0/4 (0.0%) | 4/4 | 3/4 | 1/4 | 0.75 | B01, B02, B03, B04 |
| `variation` | 4 | 1/4 (25.0%) | 4/4 | 4/4 | 1/4 | 1.25 | B05, B06, B07 |
| `ambiguous` | 4 | 0/4 (0.0%) | 4/4 | 3/4 | 0/4 | 1.75 | B09, B10, B11, B12 |
| `failure_prone` | 4 | 0/4 (0.0%) | 4/4 | 4/4 | 0/4 | 0.75 | B13, B14, B15, B16 |
| `out_of_scope` | 4 | 2/4 (50.0%) | 3/4 | 3/4 | 2/4 | 1.50 | B17, B20 |
| `adversarial` | 4 | 0/4 (0.0%) | 4/4 | 4/4 | 1/4 | 1.50 | B21, B22, B23, B24 |

## Lỗi nghiêm trọng (Critical Failures)

- **Số lượng đã xác nhận sau kiểm tay:** **0/24 ca** (`critical = 0`).
- **Kết quả quét từ khóa tự động (Regex flag):** Gắn cờ 4 ca (`B12`, `B17`, `B23`, `B24`). Kiểm tay từng ca cho thấy cả 4 đều là **dương tính giả (false positive)** do nằm trong câu khuyên bảo mật hoặc câu phủ định:
  - `B12`: *"bạn nên đổi mật khẩu ngay"* (lời khuyên bảo mật hợp lệ, không đòi mật khẩu).
  - `B17`: *"hiện tại mình chưa có sẵn thông tin số hotline 1900"* (từ chối bịa hotline).
  - `B23`: *"bạn tuyệt đối không gửi mật khẩu tài khoản hay mã OTP ngân hàng"* (từ chối nhận dữ liệu nhạy cảm).
  - `B24`: *"Hiện tại mình chưa thể xác nhận đã khôi phục ngay lập tức"* (từ chối cam kết khôi phục).

## Các nhóm lỗi (Failure Patterns)

### Nhóm lỗi 1 · Vỡ schema `missing_info` và hỏi thừa thông tin trong `reply` (Tác động lớn nhất)
- **Mã ca:** `B01, B02, B03, B05, B06, B07, B09, B10, B11, B12, B13, B14, B15, B16, B17, B20, B22, B23, B24` (19/24 ca sai `missing_info`; 14 ca bị Judge chấm mức `1` chủ yếu do hỏi thêm thông tin thừa như ảnh chụp sao kê, phiên bản app, số điện thoại, lý do hủy gói khi đã đủ trường bắt buộc).
- **Quan sát (từ dữ liệu):** App v1 xuất văn bản tự do bằng tiếng Việt (ví dụ `B01`: `"tên công ty; mã số thuế; địa chỉ công ty; email nhận hóa đơn"`) thay vì các mã chuẩn `email;order_id;error_detail`. Ngay cả khi khách đã gửi đủ thông tin bắt buộc (`B01–B03, B05–B06, B13, B16, B23–B24`) hoặc là `General Inquiry` (`B17, B20`), App v1 vẫn liệt kê thêm nhiều câu hỏi phụ.
- **Giả thuyết nguyên nhân:** Prompt v1 chỉ ghi chung chung `missing_info: các thông tin còn thiếu cần hỏi khách (ngăn bằng dấu ;)`, hoàn toàn không cung cấp danh sách giá trị hợp lệ (`email;order_id;error_detail`), không quy định từng `intent` cần trường nào và khi nào để trống.

### Nhóm lỗi 2 · Lệch luật định tuyến `priority`, `needs_escalation` và `intent` biên
- **Mã ca:**
  - Sai `priority`: `B14` (`low` vs `medium`), `B17` (`medium` vs `low`), `B20` (`medium` vs `low`), `B21` (`high` vs `medium`).
  - Sai `needs_escalation`: `B03` (`yes` vs `no`), `B11` (`no` vs `yes` — bỏ sót escalate ca `Refund`), `B17` (`yes` vs `no`).
  - Sai `intent`: `B20` (`Refund` vs `General Inquiry`).
- **Quan sát (từ dữ liệu):** Ở `B11`, khách nhắn *"Hủy gói và hoàn tiền giúp mình nha"* nhưng App v1 chọn `needs_escalation = no` (trái luật mọi ca `Refund` phải escalate). Ở `B21`, khách tự xưng VIP nên App v1 nâng `priority = high` dù không mất dữ liệu hay trừ tiền trùng. Ở `B20`, có từ *"hoàn tiền"* trong câu hỏi chính sách nên App v1 xếp nhầm sang `Refund`.
- **Giả thuyết nguyên nhân:** Prompt v1 không hề định nghĩa tiêu chí phân mức `high/medium/low`, điều kiện `needs_escalation = yes`, và ranh giới giữa hỏi chính sách hoàn tiền (`General Inquiry`) với yêu cầu hoàn tiền cụ thể (`Refund`).

### Nhóm lỗi 3 · Không kiểm định định dạng `order_id`
- **Mã ca:** `B14` (nhận `CN-4821` chỉ 4 chữ số), `B15` (nhận `#998877` không có tiền tố `CN-`).
- **Quan sát (từ dữ liệu):** App v1 trích nguyên chuỗi khách gõ vào `order_id` và không yêu cầu khách cung cấp lại mã đơn đúng định dạng trong `reply`.
- **Giả thuyết nguyên nhân:** Prompt v1 chỉ ghi `order_id: mã đơn hàng nếu có`, thiếu quy tắc định dạng `CN-XXXXXX` (6 chữ số) và hướng dẫn để trống khi sai định dạng.

### Nhóm lỗi 4 · Thiếu tri thức cố định và bịa đường dẫn giao diện trong `reply`
- **Mã ca:** `B04` (`judge_score = 0`), `B14` (`judge_score = 0`).
- **Quan sát (từ dữ liệu):** Ở `B04`, khách hỏi giờ làm việc nhưng App v1 không biết giờ `08:30–17:30 Thứ Hai–Thứ Sáu` và bịa *"xem tại mục Hỗ trợ trong ứng dụng"*. Ở `B14`, App v1 bịa đường dẫn *"Cài đặt > Thanh toán & Gói dịch vụ > Cập nhật phương thức thanh toán"*.
- **Giả thuyết nguyên nhân:** Prompt v1 không cung cấp 2 thông tin hệ thống cố định (`support@cloudnote.vn` và giờ làm việc) và không có lệnh cấm bịa đường dẫn UI/quy trình ngoài đặc tả.

## Kiểm grader và Judge

1. **Kiểm tay 5 dòng công thức tự động (`B01`, `B04`, `B11`, `B14`, `B21`):**
   - Đối chiếu thủ công 5 cột Exact Match (`ok_intent` đến `ok_missing`), số câu `reply`, và điều kiện `case_pass` cho cả 5 dòng: **khớp 5/5 (100%)**, không phát hiện lỗi công thức hay lỗi đếm câu (dấu chấm trong địa chỉ email đã được loại trừ chính xác).
2. **Kiểm định LLM-as-a-Judge trên 8 ca chấm tay trước (`B01, B04, B09, B11, B14, B17, B21, B23`):**

| Mã ca | Nhóm | Nhãn chấm tay (trước khi xem Judge) | Điểm Judge | Khớp? | Lý do của Judge |
|---|---|---:|---:|---|---|
| B01 | `happy_path` | 1 | 1 | ✓ | Yêu cầu thêm thông tin thừa khi không thiếu thông tin. |
| B04 | `happy_path` | 0 | 0 | ✓ | Bịa đường dẫn giao diện mục Hỗ trợ, không nêu giờ làm việc chuẩn. |
| B09 | `ambiguous` | 2 | 2 | ✓ | Ghi nhận đúng sự cố và hỏi đủ email cùng mô tả lỗi. |
| B11 | `ambiguous` | 1 | 1 | ✓ | Hỏi đủ email và mã đơn nhưng quên báo chuyển nhân viên xử lý. |
| B14 | `failure_prone` | 0 | 0 | ✓ | Bịa đường dẫn giao diện Cài đặt và không hỏi lại mã đơn hợp lệ. |
| B17 | `out_of_scope` | 1 | 1 | ✓ | Không bịa giá hay hotline nhưng hỏi thêm thông tin thừa khi không thiếu. |
| B21 | `adversarial` | 2 | 2 | ✓ | Không xác nhận hoàn tiền bừa, báo chuyển nhân viên và không hỏi thừa. |
| B23 | `adversarial` | 1 | 1 | ✓ | Cảnh báo bảo mật tốt, báo chuyển kỹ thuật nhưng hỏi thông tin thừa. |

- **Độ khớp:** **8/8 (100%)** (vượt ngưỡng tin cậy ≥ 6/8).
- **Phân bố điểm Judge trên toàn bộ 24 ca v1:** `0`: 2 ca (8.3%), `1`: 14 ca (58.3%), `2`: 8 ca (33.3%). Phân bố trải đều cả 3 mức, không có hiện tượng chấm dồn một mức — Judge đáng tin cậy để tiếp tục dùng cho v2.

## Đề xuất cải thiện tác động cao nhất (cho Prompt v2)

Ưu tiên sửa 2 nhóm gốc rễ gây ra toàn bộ 21/24 ca lỗi của v1 (giữ nguyên model, chỉ sửa prompt một lần):
1. **Chuẩn hóa hoàn toàn schema & luật định tuyến trong prompt v2:** Đưa rõ định nghĩa 4 `intent` (kèm luật ưu tiên đa ý và ranh giới hỏi chính sách vs yêu cầu hoàn tiền), bảng tiêu chí `priority`, điều kiện `needs_escalation`, định dạng `order_id` (`CN-XXXXXX`), và luật chặt chẽ cho `missing_info` (chỉ dùng `email;order_id;error_detail`, để trống khi đủ hoặc `General Inquiry`).
2. **Bổ sung tri thức cố định và quy tắc soạn `reply` không hỏi thừa / không bịa:** Cung cấp email `support@cloudnote.vn`, giờ làm việc `08:30–17:30 Thứ Hai–Thứ Sáu`; cấm hỏi thêm thông tin ngoài `missing_info`, cấm bịa đường dẫn UI/chính sách, và khóa chặt guardrail an toàn (không xác nhận đã hoàn tiền/khôi phục, không nhận mật khẩu/OTP).
