# Báo cáo kiểm thử dữ liệu sai dạng trên API

## 1. Kết quả trước khi sửa

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? | Dòng lỗi trên máy chủ |
| --- | --- | --- | --- | --- | --- |
| 1 | Đặt lịch (`POST /api/bookings`) | `{bad` | Không trả lời (`ECONNRESET`) | Không | `SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)` |
| 2 | Đặt lịch (`POST /api/bookings`) | `""` (để trống) | Không trả lời (`ECONNRESET`) | Không | `SyntaxError: Unexpected end of JSON input` |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | Không trả lời (`ECONNRESET`) | Không | `TypeError: Cannot destructure property 'roomId' of 'body' as it is null.` |
| 4 | Đặt lịch (`POST /api/bookings`) | `{}` (thiếu trường) | `400 {"error":"Thông tin chưa hợp lệ"}` | Có | — |
| 5 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{bad` | Không trả lời (`ECONNRESET`) | Không | `SyntaxError: Expected property name or '}' in JSON at position 1 (line 1 column 2)` |
| 6 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `null` | `200 {"ok":true,"id":1,"status":"cancelled","cancelledIds":[1]}` (hủy nhầm thay vì trả 400) | Có | — |
| 7 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | `{bad` | `400 {"error":"Dữ liệu không hợp lệ"}` | Có | — |

## 2. Kết quả sau khi sửa

| STT | Đường gọi | Dữ liệu gửi | Máy chủ trả | Còn chạy? |
| --- | --- | --- | --- | --- |
| 1 | Đặt lịch (`POST /api/bookings`) | `{bad` | `400 {"error":"Dữ liệu gửi lên không đúng định dạng JSON"}` | Có |
| 2 | Đặt lịch (`POST /api/bookings`) | `""` (để trống) | `400 {"error":"Dữ liệu gửi lên không được để trống"}` | Có |
| 3 | Đặt lịch (`POST /api/bookings`) | `null` | `400 {"error":"Dữ liệu gửi lên không hợp lệ"}` | Có |
| 4 | Đặt lịch (`POST /api/bookings`) | `{}` (thiếu trường) | `400 {"error":"Thông tin chưa hợp lệ"}` | Có |
| 5 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `{bad` | `400 {"error":"Dữ liệu gửi lên không đúng định dạng JSON"}` | Có |
| 6 | Hủy lịch (`PATCH /api/bookings/1/cancel`) | `null` | `400 {"error":"Dữ liệu gửi lên không hợp lệ"}` | Có |
| 7 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | `{bad` | `400 {"error":"Dữ liệu gửi lên không đúng định dạng JSON"}` | Có |
| 8 | Đổi giờ (`PATCH /api/bookings/1/reschedule`) | `null` | `400 {"error":"Dữ liệu gửi lên không hợp lệ"}` | Có |
