# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Cùng agent soạn `AGENTS.md` tối đa 15 dòng, mỗi dòng kiểm được; bỏ dòng code đã kể rõ. Dự án `starter-booking-app` đã có ba màn nhưng chưa có `AGENTS.md`. Lễ tân cần màn "Lịch theo phòng": chọn một phòng, xem ai đặt giờ nào. Quy tắc: chỉ hiện lịch chưa hủy, xếp theo ngày rồi giờ; phòng không có lịch thì có lời nhắn; giao diện, ngày giờ giống các màn đã có; màn này chỉ để xem, không sửa, không hủy. | Agent đọc toàn bộ `src/`, `server/`, `styles.css`, rồi trả về `AGENTS.md` dài 13 dòng (1 dòng tiêu đề + 12 quy ước). Mỗi quy ước đều kiểm được bằng cách bấm, grep hoặc diff (xem mục 3).<br>Các dòng nháp đã bỏ vì code đã kể rõ:<br>- "Dùng React 19 + Vite 7" (`package.json`)<br>- "API cổng 5191, web 5190, lệnh `npm run server`/`dev`" (`package.json`, `vite.config.js`)<br>- "DB là SQLite `node:sqlite`, dữ liệu mẫu 3 phòng" (`server/db.js`)<br>- "Không commit `node_modules`, `dist`, `data.db`" (`.gitignore`)<br>- "Server trả lỗi dạng `{error: '...'}`, đặt trùng giờ báo 409" (`server/index.js`) | Đếm dòng: `wc -l AGENTS.md` ra 13, dưới mức 15.<br>Đọc từng dòng và tự hỏi: "kiểm bằng cách nào?". Dòng nào không trả lời được thì viết lại cho cụ thể. Ví dụ: "giao diện giống màn cũ" đổi thành "chỉ dùng class và biến màu có sẵn trong `styles.css`"; "ngày giờ giống màn cũ" đổi thành mẫu cụ thể `Thứ Hai, 14/12` · `09:00–10:00`. |
| 2 | Dựng màn mới "Lịch theo phòng" cho dự án `starter-booking-app`. Đọc `AGENTS.md` ở gốc dự án trước và làm đúng từng dòng.<br><br>1. MÀN VÀ NGƯỜI DÙNG<br>Người dùng là lễ tân: chọn một phòng, xem ai đặt giờ nào để trả lời điện thoại cho nhanh.<br><br>2. PHẠM VI — chỉ dựng<br>- Ô chọn một phòng (danh sách phòng từ `GET /api/rooms`).<br>- Danh sách lịch của phòng đang chọn, mỗi lịch có: ngày, giờ, người đặt (`owner`), nội dung (`title`).<br>- Phòng không có lịch thì hiện lời nhắn.<br>Màn chỉ để xem: không đặt, không sửa, không đổi giờ, không hủy.<br>Không đổi hành vi của ba màn cũ (Phòng họp, Đặt phòng, Lịch của tôi).<br><br>3. NGUỒN DỮ LIỆU<br>- Chỉ lịch chưa hủy, xếp theo ngày rồi giờ.<br>- Dùng API đang có nếu đủ. Nếu cần lọc theo phòng ở server thì thêm tham số mới, không đổi kết quả của các cách gọi cũ.<br><br>4. KHI MÂU THUẪN<br>`AGENTS.md` và lời giao này thắng thói quen hay sở thích của bạn. Nếu `AGENTS.md` và lời giao này mâu thuẫn nhau, dừng và hỏi.<br><br>KIỂM TRƯỚC KHI BÁO XONG<br>- Xoá `server/data.db` để có dữ liệu mẫu sạch, chạy `npm run server` và `npm run dev`.<br>- Với từng phòng Sen, Trúc, Mai: so danh sách trên màn với `curl localhost:5191/api/bookings`.<br>- Hủy một lịch qua API (`PATCH /api/bookings/:id/cancel`) để có phòng không còn lịch: lịch đó phải biến mất và phòng đó phải hiện lời nhắn.<br>- Mở lại ba màn cũ, bấm thử chức năng chính của từng màn.<br><br>BÁO CÁO GỒM<br>a) File đã sửa/thêm.<br>b) Bảng: phòng \| lịch thấy trên màn \| lịch theo API \| khớp không.<br>c) Bảng: từng dòng `AGENTS.md` \| đạt hay không \| bằng chứng.<br>d) Kết quả mở lại ba màn cũ.<br>e) Những gì không làm hoặc chưa chắc.<br>Không commit. | Giao ở hội thoại mới: agent không biết gì ngoài lời giao và `AGENTS.md`. Lời giao cố ý **không** nhắc lại định dạng ngày giờ hay class CSS, để thử xem `AGENTS.md` có tự dẫn được agent không. Agent trả về:<br>a) Thêm `src/RoomSchedule.jsx`. Sửa `src/main.jsx` (thêm `TITLES.schedule` và nút `nav-btn`). Sửa `src/MyBookings.jsx` (chỉ thêm `export` cho `formatDate` để dùng chung). Không đổi server: `GET /api/bookings` đã lọc lịch hủy, đã xếp thứ tự và có `roomId`, nên màn mới lọc theo phòng ở trình duyệt.<br>b) 3 phòng đều khớp API. Phòng Trúc sau khi hủy hiện lời nhắn.<br>c) 12/12 dòng đạt. Agent tự phát hiện và sửa 2 chỗ: lỗi mạng hiện "Failed to fetch" bằng tiếng Anh (phạm dòng 1); dùng class `booking-info` không có trong `styles.css` (phạm dòng 7).<br>d) Ba màn cũ chạy bình thường.<br>e) Chưa có `?roomId=` ở server; màn không tự làm mới khi đứng yên; hai màn cũ vẫn có thể hiện "Failed to fetch" (lỗi có từ trước). | Không tin báo cáo, tự kiểm bằng script Playwright (`check.py`), mỗi lượt xoá `data.db` cho sạch:<br>- Đọc diff: chỉ 3 file đổi + 1 file mới. `package.json`, `styles.css`, `server/` không đổi.<br>- Màn mới: chọn từng phòng, so với `GET /api/bookings`. Hủy lịch id 3 (phòng Trúc) thì phòng hiện lời nhắn. Thêm 2 lịch để thử thứ tự. Làm chậm request để thấy "đang tải"; chặn request để thấy lỗi. Ghi lại mọi request của màn (chỉ có GET).<br>- Ba màn cũ: chạy **cùng một kịch bản** trên bản gốc và bản mới rồi so kết quả: giống hệt nhau (mục 4).<br>- `vite build` thành công.<br>Ảnh: `evidence/` |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:**
  - Lời giao bảo "không đổi hành vi của ba màn cũ", nhưng agent vẫn sửa file của màn cũ `src/MyBookings.jsx`: thêm `export` trước `formatDate` để màn mới import từ đó.
  - Hành vi không đổi, nhưng màn mới giờ phụ thuộc vào file của một màn khác. Sau này ai sửa `MyBookings.jsx` có thể làm hỏng "Lịch theo phòng" mà không biết.
  - Agent có ghi việc này trong báo cáo, nhưng ghi như một chi tiết nhỏ, không nêu rủi ro.
  - Agent cũng tự phạm và tự sửa 2 dòng quy ước (chữ tiếng Anh "Failed to fetch", class `booking-info` không có trong CSS). Điều này cho thấy `AGENTS.md` có tác dụng: không có dòng 1 và dòng 7 thì agent đã không biết để mà sửa.
- **Phát hiện bằng cách nào:** Đọc `diff -ru` giữa bản gốc và bản mới, thay vì chỉ đọc danh sách file trong báo cáo.
- **Đã xử lý và kiểm lại ra sao:**
  - Giữ thay đổi này: thay đổi chỉ một chữ `export` và tránh chép lại hàm định dạng ngày (chép lại thì dễ lệch với dòng 2 của `AGENTS.md`).
  - Kiểm rằng hành vi màn cũ thật sự không đổi: chạy cùng kịch bản (xem danh sách, đổi giờ, hủy) trên bản gốc và bản mới. Kết quả `truoc-cu.json` và `sau-cu.json` giống hệt nhau ở cả 10 mục so sánh.
  - Ghi lại để giao riêng sau: chuyển `formatDate` sang một file dùng chung (ví dụ `src/format.js`). Có thể thêm vào `AGENTS.md` dòng: "hàm dùng chung giữa các màn đặt trong file riêng, không import từ file màn khác".

## 3. Bảng đối chiếu từng dòng `AGENTS.md`

| Dòng | Quy ước (rút gọn) | Đạt? | Đã bấm / kiểm gì | Bằng chứng |
|---|---|---|---|---|
| 1 | Chữ tiếng Việt có dấu | Đạt | Đọc toàn bộ chữ của màn ở mọi trạng thái, kể cả khi chặn request: "Không tải được lịch của phòng" | `sau-8-loi.png`, `sau-moi.json` |
| 2 | Ngày `Thứ Hai, 14/12`, giờ `09:00–10:00` | Đạt | Chọn từng phòng; regex kiểm `Thứ …, dd/mm · hh:mm–hh:mm` cho kết quả đúng. Dùng chung `formatDate` của "Lịch của tôi" | `sau-4-lich-theo-phong-1.png`, `sau-6-sen-thu-tu.png` ("Chủ Nhật, 13/12") |
| 3 | Đủ 3 trạng thái tải / lỗi / rỗng | Đạt | Làm chậm `/api/bookings` 1,5 giây thì thấy "Đang tải lịch của phòng..."; chặn request thì thấy `.error-text`; hủy lịch của Trúc thì thấy `.empty-state` "Phòng này chưa có lịch đặt nào." | `sau-7-dang-tai.png`, `sau-8-loi.png`, `sau-5-truc-sau-huy-rong.png` |
| 4 | Không hardcode phòng, lịch | Đạt | `grep` tên phòng và tên người trong `RoomSchedule.jsx`: không có. Danh sách phòng đến từ `/api/rooms` | `sau-moi.json` (`request_cua_man`) |
| 5 | Không hiện lịch hủy | Đạt | `PATCH /api/bookings/3/cancel` (lịch "Phỏng vấn" của Trúc), chọn lại Trúc: lịch biến mất | `sau-5-truc-sau-huy-rong.png` |
| 6 | Xếp theo ngày, rồi giờ | Đạt | Thêm vào phòng Sen 2 lịch: một lịch ngày 13/12, một lịch 14/12 lúc 07:00. Màn hiện: 13/12 16:00 → 14/12 07:00 → 14/12 09:00 | `sau-6-sen-thu-tu.png` |
| 7 | Chỉ class có sẵn, không thêm dependency | Đạt | Mọi class trong `RoomSchedule.jsx` (8 class) đều có trong `styles.css`; `package.json` và `styles.css` không đổi | Kết quả lệnh `diff`/`grep` ghi ở mục 1 |
| 8 | Có `TITLES` và nút `nav-btn` | Đạt | Bấm nút "Lịch theo phòng" trên thanh điều hướng: tiêu đề h1 đổi thành "Lịch theo phòng", nút chuyển sang trạng thái active | `sau-4-lich-theo-phong-1.png` |
| 9 | API chỉ thêm mới, không đổi cái cũ | Đạt | So `GET /api/rooms`, `/api/bookings`, `/api/bookings?owner=Nam` giữa bản gốc và bản mới: giống hệt (server không đổi) | `truoc-cu.json` và `sau-cu.json` |
| 10 | Người dùng cố định `Nam`, không thêm đăng nhập | Đạt | Diff không có code đăng nhập; "Lịch của tôi" vẫn lọc theo `Nam` | `sau-3-lich-cua-toi.png` |
| 11 | Màn xem: không nút sửa/hủy/đặt, chỉ GET | Đạt | Đếm nút trong vùng màn mới ở cả 3 phòng: 0. Ghi lại mọi request khi dùng màn: chỉ `GET /api/rooms` và `GET /api/bookings` | `sau-moi.json` (`so_nut_trong_man`, `request_cua_man`) |
| 12 | Chạy server + web, bấm thử, mở lại ba màn cũ | Đạt | Agent đã làm (theo báo cáo), và mình tự chạy lại toàn bộ như các dòng trên và mục 4 | Toàn bộ `evidence/` |

## 4. Mở lại ba màn cũ

Chạy cùng một kịch bản trên bản gốc (`truoc-`) và bản mới (`sau-`), mỗi lần đều từ dữ liệu mẫu sạch:

| Màn | Đã bấm gì | Bản gốc | Bản mới | Bằng chứng |
|---|---|---|---|---|
| Phòng họp | Xem danh sách; bấm "Đặt phòng này" ở thẻ thứ 2 | 3 thẻ Sen/Trúc/Mai; form chọn sẵn Phòng Trúc | Giống hệt | `truoc-1-*.png`, `sau-1-*.png` |
| Đặt phòng | Đặt "Kiểm màn cũ" 16/12 09:00–10:00, rồi đặt lại lần nữa | "Đã đặt phòng", rồi "Phòng đã có người đặt trong giờ này" | Giống hệt | `truoc-2-*.png`, `sau-2-*.png` |
| Lịch của tôi | Xem danh sách; "Đổi giờ" lịch đầu sang 07:00–08:00; "Hủy lịch" → "Chắc chắn hủy" lịch cuối | 3 lịch → đổi giờ lưu được → còn 2 lịch | Giống hệt | `truoc-3*.png`, `sau-3*.png` |

So `truoc-cu.json` với `sau-cu.json`: cả 10 mục (3 API + 7 kết quả bấm) đều **giống hệt**. Ba màn cũ vẫn chạy như trước.

**Chưa kiểm:** giao diện trên màn hẹp (điện thoại); dữ liệu lớn (màn tải toàn bộ lịch rồi lọc ở trình duyệt).
