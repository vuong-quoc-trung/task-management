# TÀI LIỆU YÊU CẦU SẢN PHẨM & NGHIỆP VỤ CHUẨN (PRD)

> **Sản phẩm:** Ứng dụng Di động To-Do List Thông Minh & Quản Lý Tiến Độ Dự Án  
> **Nền tảng mục tiêu:** Mobile App (iOS & Android)  
> **Trạng thái tài liệu:** Phiên bản chuẩn hóa nghiệp vụ v1.0

---

## 1. BỐI CẢNH & VẤN ĐỀ THỰC TẾ

Trong cuộc sống và công việc hằng ngày, người dùng hiện đại (cá nhân đi làm, sinh viên, freelancer, trưởng nhóm dự án nhỏ) thường xuyên phải xử lý song song:
- **Các đầu việc ngắn hạn (To-Do hằng ngày):** Ghi chú việc cần làm, nhắc hẹn cá nhân, việc lặp lại định kỳ.
- **Các dự án có lộ trình và tiến độ:** Đồ án, dự án sản phẩm, chiến dịch nội dung, dự án nhóm cần chia nhỏ đầu việc, theo dõi phần trăm hoàn thành và kiểm soát thời hạn.
- **Tài nguyên trực quan đi kèm công việc:** Ảnh chụp màn hình lỗi, ảnh chụp bảng họp, ảnh hóa đơn/minh chứng hoàn thành, hoặc **link video** (video hướng dẫn trên YouTube, video quay màn hình Loom, video tư liệu TikTok/Drive/Vimeo...).

Hiện nay, người dùng thường phải chắp vá nhiều ứng dụng khác nhau (app ghi chú, app chat, bảng tính, trình duyệt lưu bookmark), dẫn đến:
- Bỏ sót công việc quan trọng hoặc không kịp nhận ra dự án đang chậm tiến độ.
- Tốn thời gian tìm lại ảnh hoặc link video liên quan khi bắt tay vào làm việc.
- Thiếu quy trình nghiệp vụ thống nhất khi chuyển từ quản lý cá nhân sang phối hợp nhóm.

**Mục tiêu xây dựng:** Tạo ra một ứng dụng **Mobile To-Do List thông minh tích hợp quản lý tiến độ dự án** với giao diện hiện đại, thao tác nhanh trên điện thoại, cho phép gắn ảnh và link video trực tiếp vào từng task/to-do, đồng thời tuân thủ các quy tắc nghiệp vụ chuẩn mực để phục vụ tốt người dùng thực tế.

---

## 2. MỤC TIÊU SẢN PHẨM

1. **Quản lý To-Do hằng ngày nhanh và thông minh:** Ghi việc tức thì vào *Hộp thư đến (Inbox)*, lọc gọn theo *Hôm nay / Sắp tới / Quá hạn*, gợi ý ưu tiên và nhắc nhở đúng thời điểm.
2. **Quản lý tiến độ dự án trực quan:** Tổ chức công việc theo dự án, phân nhóm/cột mốc và việc con (Subtask); tự động tính toán tiến độ (%) và hiển thị tình trạng sức khỏe dự án.
3. **Đính kèm trực quan (Ảnh & Link Video):** Gắn nhiều ảnh và link video vào task/to-do hoặc bình luận, tự động hiển thị bản xem trước (thumbnail, tiêu đề, nguồn) và cho phép ghi chú mốc thời gian cần xem.
4. **Cộng tác nhóm gọn nhẹ, rõ trách nhiệm:** Hỗ trợ dự án cá nhân và dự án nhóm với phân quyền rõ ràng theo từng dự án, phân công 1 người phụ trách chính, bình luận trao đổi và theo dõi lịch sử hoạt động.
5. **Trải nghiệm di động hiện đại & tin cậy:** Giao diện tối giản, dễ thao tác một tay, hỗ trợ Light/Dark Mode, hoạt động mượt mà ngay cả khi mất kết nối mạng (Offline-first).

---

## 3. ĐỐI TƯỢNG SỬ DỤNG & PHÂN QUYỀN CHUẨN

### 3.1. Nhóm người dùng thực tế

| Nhóm người dùng | Nhu cầu cốt lõi |
| :--- | :--- |
| **Người dùng cá nhân** *(nhân viên, sinh viên, freelancer)* | Lập To-Do hằng ngày, quản lý dự án cá nhân, lưu ảnh & link video tham khảo ngay trong task, nhận nhắc nhở và xem thống kê hoàn thành. |
| **Người quản lý dự án / Trưởng nhóm** | Tạo dự án nhóm, chia giai đoạn và đầu việc, phân công thành viên, theo dõi tiến độ tổng thể, phát hiện task sắp/quá hạn và kiểm tra lịch sử thay đổi. |
| **Thành viên dự án** | Xem các việc được giao trong màn hình *Hôm nay*, cập nhật trạng thái, đánh dấu việc con, đính kèm ảnh/link video báo cáo kết quả và trao đổi qua bình luận. |

### 3.2. Mô hình phân quyền chuẩn (Project-level RBAC)

Quyền hạn được tách biệt theo **Không gian cá nhân** và **Từng dự án cụ thể**. Một người dùng tham gia nhiều dự án có thể giữ vai trò khác nhau ở mỗi dự án.

- **Không gian cá nhân (Personal Space / Inbox / Personal Project):** Người dùng mặc định là `Owner` với toàn quyền.
- **Dự án chia sẻ (Team Project):** Áp dụng 4 vai trò chuẩn:

| Hành động | Owner *(Chủ dự án)* | Manager *(Quản lý)* | Member *(Thành viên)* | Viewer *(Người xem)* |
| :--- | :---: | :---: | :---: | :---: |
| Xem dự án, task, tiến độ, bình luận, lịch sử | Có | Có | Có | Có |
| Cập nhật thông tin dự án, quản lý Section/Milestone | Có | Có | Không | Không |
| Lưu trữ (Archive), xóa dự án, chuyển quyền Owner | Có | Không | Không | Không |
| Thêm / gỡ thành viên và đổi vai trò (`Member`, `Viewer`) | Có | Có | Không | Không |
| Bổ nhiệm / hạ quyền `Manager` | Có | Không | Không | Không |
| Tạo task mới trong dự án | Có | Có | Có | Không |
| Sửa / đổi trạng thái / xóa **mọi task** trong dự án | Có | Có | Không | Không |
| Sửa / đổi trạng thái **task do mình tạo hoặc được giao** | Có | Có | Có | Không |
| Đính kèm ảnh, link video vào task được phép thao tác | Có | Có | Có | Không |
| Đăng bình luận, sửa/xóa bình luận của chính mình | Có | Có | Có | Tùy cấu hình* |
| Xóa bình luận của người khác (kiểm duyệt) | Có | Có | Không | Không |
| Tự rời khỏi dự án | Cần chuyển quyền trước | Có | Có | Có |

> *Ghi chú:* Mặc định `Viewer` chỉ có quyền xem (Read-only); chủ dự án có thể bật tùy chọn cho phép `Viewer` bình luận khi cần khách hàng/giảng viên góp ý.

---

## 4. YÊU CẦU CHỨC NĂNG CHI TIẾT

### 4.1. Tài khoản & Cá nhân hóa
- Đăng ký / đăng nhập bằng Email & mật khẩu hoặc đăng nhập nhanh (Google / Apple).
- Cho phép **dùng thử nhanh ở chế độ cục bộ** và nâng cấp/đồng bộ tài khoản không làm mất dữ liệu đã tạo.
- Cập nhật hồ sơ cá nhân (ảnh đại diện, tên hiển thị, múi giờ, ngôn ngữ).
- Tùy chỉnh trải nghiệm: Giao diện Sáng / Tối / Theo hệ thống, ngày bắt đầu tuần (Thứ 2 / Chủ nhật), giờ nhận tóm tắt ngày (Morning Brief / Daily Review), cài đặt thông báo.

### 4.2. To-Do List Thông Minh & Ghi nhanh (Quick Capture)
- **Tạo nhanh (Quick Add):** Tạo To-Do từ bất kỳ màn hình nào với tối đa 1–2 chạm; nếu chưa chọn dự án, công việc tự động lưu vào **Hộp thư đến (Inbox)**.
- **Phân tích nhập liệu thông minh (Smart Input):** Nhận diện nhanh các từ khóa cơ bản khi gõ (ví dụ: ngày/giờ như `"hôm nay 18:00"`, `"ngày mai"`, mức ưu tiên `!1..4`, nhãn `#tag`, dự án `@project`) và cho phép người dùng xác nhận/chỉnh sửa trực tiếp bằng chip tương tác.
- **Chế độ xem thông minh (Smart Views):**
  - **Hôm nay (Today):** Gom toàn bộ task đến hạn hôm nay + task quá hạn cần xử lý (từ cả To-Do cá nhân lẫn các dự án đang tham gia).
  - **Sắp tới (Upcoming):** Nhóm theo ngày/tuần tới, hỗ trợ dời lịch nhanh.
  - **Quan trọng / Ưu tiên cao:** Lọc nhanh task mức ưu tiên khẩn cấp/cao.
  - **Việc của tôi (Assigned to Me):** Tập trung các task được phân công trong các dự án nhóm.
  - **Có đính kèm Media:** Lọc nhanh các task có gắn ảnh hoặc link video để tra cứu lại tài nguyên.
- **Công việc lặp lại (Recurring To-Do):** Hỗ trợ chu kỳ Hằng ngày, Hằng tuần (chọn thứ), Hằng tháng, Tùy chỉnh (VD: mỗi 2 tuần). Khi hoàn thành kỳ hiện tại, hệ thống tự sinh hoặc cập nhật kỳ kế tiếp theo đúng lịch.

### 4.3. Quản lý Dự án & Tiến độ
- Tạo và quản lý nhiều dự án, phân loại rõ **Dự án cá nhân** và **Dự án nhóm**.
- Thông tin dự án gồm: Tên, biểu tượng (icon) & màu nhận diện, mô tả mục tiêu, ngày bắt đầu, hạn hoàn thành dự kiến, trạng thái dự án và danh sách thành viên.
- **Cấu trúc tổ chức bên trong dự án:**
  - Phân nhóm công việc theo **Giai đoạn / Cột mốc (Section / Milestone)** (VD: *Khởi tạo*, *Thiết kế*, *Phát triển*, *Kiểm thử*).
  - Hỗ trợ chuyển đổi góc nhìn linh hoạt trên mobile: **Danh sách (List)** và **Bảng trạng thái (Kanban gọn)** theo vuốt ngang.
- **Theo dõi tiến độ dự án (Project Progress Dashboard):**
  - Tự động tính và hiển thị **% hoàn thành tổng thể** của dự án và từng Section/Milestone.
  - Thống kê trực quan số lượng task theo trạng thái: *Chưa bắt đầu*, *Đang thực hiện*, *Chờ duyệt (nếu bật)*, *Hoàn thành*, *Quá hạn*.
  - Đánh dấu chỉ báo sức khỏe dự án: **Đúng tiến độ**, **Cần chú ý** (nhiều task sát hạn), **Chậm tiến độ** (có task quá hạn hoặc vượt mốc dự kiến).
  - Quản lý trạng thái dự án: *Đang hoạt động*, *Tạm dừng*, *Hoàn thành*, *Lưu trữ*.

### 4.4. Quản lý Công việc (Task) & Việc con (Subtask)
- Thông tin chuẩn của một Task:
  - Tiêu đề (bắt buộc), mô tả chi tiết (hỗ trợ định dạng cơ bản: danh sách, in đậm, liên kết).
  - Dự án & Section/Milestone (tùy chọn — mặc định thuộc `Inbox`).
  - Trạng thái (`To Do`, `In Progress`, `In Review` *(tùy chọn)*, `Done`, `Cancelled`).
  - Mức độ ưu tiên 4 cấp chuẩn: `P1 - Khẩn cấp`, `P2 - Cao`, `P3 - Trung bình` *(mặc định)*, `P4 - Thấp`.
  - Thời gian: Ngày bắt đầu (tùy chọn), Hạn chót (ngày & giờ — tùy chọn), Lịch nhắc nhở, Quy tắc lặp lại.
  - Phân công: 1 **Người phụ trách chính (Assignee)** và danh sách **Người theo dõi (Watchers)** đối với dự án nhóm.
  - Nhãn phân loại (Tags) dùng chung xuyên suốt các dự án.
  - **Danh sách Việc con (Subtasks / Checklist):** Thêm, sắp xếp thứ tự, đánh dấu hoàn thành trực tiếp ngay trong chi tiết task; hiển thị tỷ lệ hoàn thành (VD: `3/5`).
- Thao tác nhanh trên danh sách mobile: Vuốt để hoàn thành, vuốt để dời lịch, nhấn giữ để kéo thả sắp xếp hoặc chọn nhiều task thao tác hàng loạt.

### 4.5. Đính kèm Hình ảnh & Link Video (Tính năng trọng tâm)
Mỗi Task/To-Do (và cả Bình luận) hỗ trợ đính kèm tài nguyên trực quan để phục vụ công việc thực tế:

#### a) Đính kèm Hình ảnh (Image Attachments)
- Cho phép **chụp ảnh mới bằng camera** hoặc **chọn nhiều ảnh từ thư viện** thiết bị.
- Tự động tối ưu dung lượng ảnh trước khi lưu/tải lên (nén giữ độ nét tốt, hỗ trợ chuẩn phổ biến JPEG, PNG, WebP, chuyển đổi HEIC tương thích đa nền tảng).
- Hiển thị dạng lưới thumbnail gọn gàng ngay trong thẻ/chi tiết task; nhấn để xem toàn màn hình (phóng to, vuốt qua lại, tải về/chia sẻ).
- Cho phép thêm **chú thích ngắn (caption)** cho từng ảnh và tùy chọn **đặt làm ảnh bìa** hiển thị thu gọn trên thẻ task.

#### b) Gắn Link Video (Video Link Attachments)
- Cho phép dán URL video từ các nền tảng phổ biến (YouTube, YouTube Shorts, Loom, Vimeo, TikTok, Google Drive, Facebook/Instagram video...) hoặc đường dẫn video trực tiếp hợp lệ.
- **Tự động tạo thẻ xem trước thông minh (Smart Video Preview Card):**
  - Tự động trích xuất thông tin hiển thị: Ảnh thu nhỏ (thumbnail), tiêu đề video, tên nền tảng/biểu tượng nguồn và thời lượng (khi nền tảng hỗ trợ).
  - Trường hợp video riêng tư hoặc không lấy được metadata tự động: vẫn lưu link an toàn, hiển thị thẻ dự phòng kèm nút mở và cho phép người dùng tự đặt tiêu đề hiển thị.
- **Ghi chú ngữ cảnh & mốc thời gian (Timestamp Note):** Người dùng có thể ghi kèm ghi chú ngắn cho video (VD: `"Xem từ 03:15 — hướng dẫn sửa layout"`).
- **Trải nghiệm mở xem:** Hỗ trợ phát nhanh ngay trong trình xem tích hợp an toàn (in-app player/WebView) hoặc mở trực tiếp bằng ứng dụng gốc (YouTube, Drive...) chỉ với 1 chạm.
- Cho phép sao chép link, chỉnh sửa tiêu đề/ghi chú hoặc gỡ liên kết bất cứ lúc nào.

### 4.6. Lịch (Calendar) & Nhắc nhở Thông minh
- **Lịch trực quan:** Xem công việc theo chế độ *Ngày*, *Tuần* hoặc *Tháng*; chấm màu hiển thị mật độ công việc và trạng thái quá hạn theo từng ngày.
- **Nhắc nhở linh hoạt:**
  - Đặt một hoặc nhiều mốc nhắc cho mỗi task (đúng giờ hạn, trước 15 phút, 1 giờ, 1 ngày hoặc giờ tùy chỉnh).
  - Hỗ trợ **Báo lại (Snooze)** trực tiếp từ thanh thông báo (15 phút, 1 giờ, sáng mai) và **Đánh dấu hoàn thành nhanh** ngay từ thông báo.
- **Tóm tắt thông minh (Daily Digest):**
  - *Bản tin sáng:* Thông báo số việc cần làm hôm nay và việc quá hạn cần ưu tiên.
  - *Tổng kết cuối ngày:* Nhắc các việc còn dang dở để người dùng hoàn tất hoặc dời sang ngày mai trong 1 chạm.

### 4.7. Bình luận & Theo dõi Hoạt động
- **Bình luận trên Task:** Thành viên trong dự án có thể trao đổi trực tiếp, nhắc tên `@thành_viên` để gửi thông báo, và đính kèm ảnh hoặc link video ngay trong bình luận (VD: đính kèm ảnh chụp nghiệm thu hoặc link video demo).
- **Lịch sử hoạt động (Activity Log):** Tự động ghi nhận các thay đổi quan trọng theo mốc thời gian ở cấp dự án và cấp task:
  - Tạo task, thay đổi trạng thái, hoàn thành task, thay đổi hạn chót hoặc mức ưu tiên.
  - Phân công / thay đổi người phụ trách.
  - Thêm / xóa ảnh đính kèm hoặc link video.
  - Thêm / gỡ thành viên hoặc thay đổi vai trò trong dự án.
  - Đóng / mở lại / lưu trữ dự án.

### 4.8. Tìm kiếm, Bộ lọc & Thống kê Tiến độ
- **Tìm kiếm toàn cục:** Tìm nhanh theo tiêu đề/mô tả task, tên dự án, nhãn, tên file ảnh, tiêu đề/ghi chú link video.
- **Bộ lọc kết hợp:** Lọc theo Dự án, Trạng thái, Mức ưu tiên, Người phụ trách, Khoảng thời gian hạn, Nhãn và Loại đính kèm (Có ảnh / Có link video).
- **Báo cáo & Thống kê cá nhân / dự án:**
  - Biểu đồ số lượng công việc hoàn thành theo ngày / tuần / tháng.
  - Tỷ lệ hoàn thành đúng hạn vs. trễ hạn.
  - Chuỗi ngày hoàn thành mục tiêu (Productivity Streak) tạo động lực sử dụng hằng ngày.
  - Bảng phân bổ khối lượng công việc theo thành viên trong dự án nhóm.

---

## 5. QUY TẮC NGHIỆP VỤ CHUẨN (BUSINESS RULES)

Phần này chuẩn hóa toàn bộ các tình huống nghiệp vụ quan trọng nhằm tránh mâu thuẫn khi thiết kế và phát triển:

| Mã | Vấn đề nghiệp vụ | Quy tắc chuẩn hóa |
| :--- | :--- | :--- |
| **BR-01** | **Phân công người phụ trách** | Mỗi task chỉ có **tối đa 1 Người phụ trách chính (`Assignee`)** để đảm bảo rõ trách nhiệm, và có thể có nhiều **Người theo dõi (`Watchers`)** nhận thông báo cập nhật. Task trong không gian cá nhân tự động gán chủ sở hữu. |
| **BR-02** | **Xử lý Task quá hạn** | Quá hạn là thuộc tính tính toán động (`Hạn chót < Thời điểm hiện tại` và trạng thái không phải `Done` hoặc `Cancelled`), **không** ghi đè trạng thái xử lý gốc của task. Hệ thống làm nổi bật bằng màu cảnh báo và cung cấp thao tác *Dời lịch nhanh*. |
| **BR-03** | **Công thức tính tiến độ Task** | Nếu task có Subtask: `Tiến độ = (Số subtask hoàn thành / Tổng subtask) × 100%`. Khi tất cả subtask đều hoàn thành, hệ thống gợi ý (hoặc tự động theo cài đặt) chuyển task cha sang `Done`. Nếu không có Subtask: `To Do = 0%`, `In Progress = 50%`, `In Review = 80%`, `Done = 100%`. |
| **BR-04** | **Công thức tính tiến độ Dự án** | `Tiến độ dự án = (Số task trạng thái Done / Tổng số task hợp lệ) × 100%`, trong đó *task hợp lệ* **không tính** các task đã bị `Cancelled` hoặc nằm trong Thùng rác. |
| **BR-05** | **Dự án đã Lưu trữ / Đóng** | Khi dự án chuyển sang trạng thái `Archived` (Lưu trữ), toàn bộ task, bình luận và đính kèm bên trong chuyển sang chế độ **Chỉ đọc (Read-only)**. Muốn chỉnh sửa tiếp, `Owner` phải thực hiện *Khôi phục / Mở lại dự án*. |
| **BR-06** | **Xóa dữ liệu an toàn (Soft Delete)** | Xóa Task hoặc Dự án không xóa cứng ngay lập tức mà chuyển vào **Thùng rác trong 30 ngày** (giữ nguyên toàn bộ subtask, bình luận, ảnh và link video để có thể khôi phục). Sau 30 ngày hoặc khi người dùng chọn *Xóa vĩnh viễn*, hệ thống mới xóa dữ liệu và dọn tệp lưu trữ. |
| **BR-07** | **Rời dự án & Gỡ thành viên** | Thành viên (`Member`, `Manager`, `Viewer`) có thể tự rời dự án bất kỳ lúc nào. `Owner` duy nhất phải chuyển quyền `Owner` cho thành viên khác trước khi rời. Khi một người rời hoặc bị gỡ khỏi dự án, các task chưa hoàn thành họ phụ trách sẽ chuyển thành **Chưa phân công (`Unassigned`)** và gửi thông báo cho `Owner`/`Manager`. |
| **BR-08** | **Quyền sửa/xóa bình luận** | Chỉ tác giả được sửa bình luận của mình (hệ thống hiển thị nhãn *Đã chỉnh sửa*) hoặc tự xóa. `Owner` và `Manager` được phép xóa bình luận không phù hợp; thao tác xóa được lưu dấu vết trong lịch sử hoạt động. |
| **BR-09** | **Quy chuẩn Đính kèm Media** | - **Ảnh:** Tối đa `10 ảnh/task` và `5 ảnh/bình luận`; dung lượng sau nén tối đa `5 MB/ảnh`.<br>- **Link Video:** Tối đa `20 link/task`; chỉ chấp nhận URL hợp lệ (`http://` hoặc `https://`), lọc chặn URL độc hại/không hợp lệ.<br>- Cho phép gắn ảnh và link video ngay cả khi đang offline (ảnh lưu hàng đợi tải lên khi có mạng; link video lưu ngay URL và tự tải thumbnail xem trước khi có mạng). |
| **BR-10** | **Phạm vi ghi Lịch sử hoạt động** | Chỉ ghi nhận các thay đổi có ý nghĩa nghiệp vụ (trạng thái, hạn chót, mức ưu tiên, người phụ trách, đính kèm media, thành viên, trạng thái dự án). Không ghi log cho từng lần gõ sửa nội dung mô tả nhỏ lẻ liên tiếp trong thời gian ngắn để đảm bảo lịch sử gọn và dễ tra cứu. |
| **BR-11** | **Tách biệt dữ liệu & Bảo mật** | Người dùng tuyệt đối không được xem, tìm kiếm hoặc truy cập API dữ liệu (task, ảnh đính kèm, link video, bình luận) thuộc các dự án mà mình không phải là thành viên hợp lệ. |

---

## 6. YÊU CẦU PHI CHỨC NĂNG (MOBILE-FIRST)

- **Hiệu năng & Độ mượt:**
  - Thời gian mở ứng dụng đến màn hình *Hôm nay* dưới 2 giây (trên thiết bị tầm trung).
  - Các thao tác tạo task, tick hoàn thành, chuyển tab phản hồi tức thì (< 100ms nhờ cơ chế cập nhật lạc quan — Optimistic UI).
  - Tải ảnh mượt mà với ảnh thu nhỏ (thumbnail) tối ưu băng thông và bộ nhớ đệm (caching).
- **Hoạt động ngoại tuyến (Offline-first):**
  - Người dùng vẫn xem được danh sách công việc, dự án, tạo task mới, hoàn thành task, chọn ảnh đính kèm và dán link video khi mất mạng.
  - Dữ liệu tự động đồng bộ nền ngay khi thiết bị kết nối internet trở lại, có cơ chế xử lý xung đột an toàn (ưu tiên dữ liệu cập nhật mới nhất theo từng trường).
- **Trải nghiệm & Khả năng tiếp cận (UX & Accessibility):**
  - Thiết kế thân thiện cho thao tác một tay trên màn hình điện thoại hiện đại.
  - Hỗ trợ Light Mode & Dark Mode đạt độ tương phản văn bản tiêu chuẩn (WCAG AA).
  - Hỗ trợ cỡ chữ hệ thống (Dynamic Type / Font Scaling) không vỡ bố cục.
- **Bảo mật & Quyền riêng tư:**
  - Mã hóa dữ liệu truyền tải (HTTPS/TLS) và lưu trữ an toàn phiên đăng nhập trên thiết bị.
  - Liên kết truy cập ảnh đính kèm được phân quyền truy cập có thời hạn (Signed URL / Access Control), không công khai đường dẫn trực tiếp cho người ngoài dự án.
  - Chống tấn công liên kết độc hại khi hiển thị bản xem trước video (chỉ trích xuất metadata an toàn qua máy chủ trung gian hoặc bộ phân tích chuẩn hóa).

---

## 7. PHẠM VI PHÁT HÀNH THEO GIAI ĐOẠN

### Giai đoạn 1 — MVP (Phục vụ người dùng thực tế ngay lập tức)
- Đăng nhập / Tài khoản & Chế độ dùng nhanh cục bộ.
- Không gian cá nhân: Inbox, Hôm nay, Sắp tới, Bộ lọc ưu tiên & Quá hạn.
- Quản lý Dự án cơ bản (Cá nhân), Section/Milestone, theo dõi % tiến độ tự động.
- Quản lý Task đầy đủ: Trạng thái, Ưu tiên, Hạn chót, Nhãn, Subtask.
- **Đính kèm Hình ảnh (Camera/Thư viện) & Gắn Link Video (tự nhận thumbnail, tiêu đề, ghi chú timestamp).**
- Nhắc nhở cục bộ (Push/Local Notification) và công việc lặp lại cơ bản.
- Giao diện hiện đại (Light/Dark Mode), cử chỉ vuốt nhanh và chế độ Offline-first.

### Giai đoạn 2 — Cộng tác Nhóm & Tiến độ Chuyên sâu
- Dự án nhóm: Mời thành viên, phân quyền RBAC 4 vai trò (`Owner`, `Manager`, `Member`, `Viewer`).
- Phân công `Assignee` & `Watchers`, thông báo đẩy thời gian thực (Real-time Push Notification).
- Bình luận có `@mention` và đính kèm ảnh/link video; Lịch sử hoạt động chi tiết.
- Màn hình Lịch (Tuần/Tháng), chế độ xem bảng Kanban gọn cho dự án.
- Màn hình Báo cáo & Thống kê tiến độ (cá nhân và dự án nhóm).

### Giai đoạn 3 — Mở rộng Thông minh
- Widget màn hình chính (iOS/Android) để tick nhanh To-Do và xem tiến độ dự án.
- Đồng bộ hai chiều với Google Calendar / Apple Calendar.
- Chế độ Tập trung (Focus Timer / Pomodoro) tích hợp theo từng task.
- Gợi ý sắp xếp lịch làm việc thông minh dựa trên hạn chót và mức độ ưu tiên.

---

## 8. HÀNH TRÌNH NGƯỜI DÙNG THỰC TẾ (USER JOURNEYS)

### 8.1. Hành trình quản lý To-Do cá nhân hằng ngày
```text
Mở app (Màn hình Hôm nay)
   ↓
Xem nhanh tiến độ ngày & các việc ưu tiên / quá hạn
   ↓
Nhấn (+) Ghi nhanh việc mới (nhập tiêu đề, hạn, ưu tiên)
   ↓
Chụp ảnh tài liệu / Dán link video hướng dẫn kèm ghi chú mốc thời gian vào task
   ↓
Nhận nhắc nhở đúng giờ → Mở xem nhanh video/ảnh tham khảo ngay trong task
   ↓
Vuốt hoàn thành từng việc con / task → Xem tiến độ cập nhật tức thì
```

### 8.2. Hành trình quản lý tiến độ dự án nhóm
```text
Tạo dự án mới & chia các mốc giai đoạn (Section / Milestone)
   ↓
Mời thành viên & phân vai trò (Manager / Member / Viewer)
   ↓
Tạo task, chia subtask, gắn ảnh thiết kế / link video mô tả yêu cầu & giao người phụ trách
   ↓
Thành viên cập nhật trạng thái, hoàn thành subtask, bình luận kèm ảnh/video demo kết quả
   ↓
Quản lý theo dõi % tiến độ dự án, phát hiện task sắp/quá hạn & kiểm tra lịch sử hoạt động
   ↓
Hoàn tất dự án → Lưu trữ (Archive) để tra cứu về sau
```
