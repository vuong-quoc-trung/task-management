# TỔNG QUAN THIẾT KẾ HỆ THỐNG, GIAO DIỆN HIỆN ĐẠI & MÔ HÌNH NGHIỆP VỤ

> Tài liệu này cụ thể hóa **[RequirementsOfClient.md](./RequirementsOfClient.md)** thành kiến trúc không gian làm việc, tiêu chuẩn thiết kế giao diện di động hiện đại (UI/UX), mô hình dữ liệu khái niệm, vòng đời trạng thái và cơ chế xử lý Ảnh/Link Video & Offline-first.

---

## 1. MÔ HÌNH KHÔNG GIAN LÀM VIỆC THỐNG NHẤT

Để vừa đơn giản như một **App To-Do List hằng ngày** vừa chặt chẽ như một **công cụ quản lý tiến độ dự án**, ứng dụng áp dụng mô hình hợp nhất **Personal ↔ Project**:

- **Hộp thư đến (`Inbox`):** Nơi chứa mọi To-Do ghi nhanh chưa phân loại dự án. Luôn riêng tư của cá nhân.
- **Dự án cá nhân (`Personal Project`):** Tổ chức các mục tiêu dài hạn của bản thân (VD: *Học IELTS*, *Xây kênh YouTube*, *Sửa nhà*), có tiến độ % và mốc giai đoạn nhưng không phức tạp hóa bằng các trường phân công nhóm.
- **Dự án nhóm (`Team Project`):** Mở khóa đầy đủ cộng tác: thành viên, phân quyền RBAC, người phụ trách (`Assignee`), bình luận `@mention` và lịch sử hoạt động.
- **Lớp tổng hợp thông minh (`Smart Views`):** Các màn hình *Hôm nay*, *Sắp tới*, *Lịch* và *Báo cáo* tự động hợp nhất công việc của người dùng từ Inbox, Dự án cá nhân và các Dự án nhóm vào một góc nhìn duy nhất.

> **Lợi ích thực tế:** Người dùng mới có thể sử dụng ngay như một To-Do List tinh gọn trong 10 giây đầu tiên mà không bị choáng ngợp; khi công việc lớn dần, họ chỉ cần nhóm task vào Dự án và mời thêm thành viên.

---

## 2. THIẾT KẾ GIAO DIỆN DI ĐỘNG HIỆN ĐẠI (MODERN MOBILE UI/UX)

### 2.1. Nguyên tắc thiết kế (Design Principles)
1. **Nội dung là trung tâm (Content-first & Minimalist):** Giảm khung viền thừa, dùng khoảng trắng và phân cấp chữ rõ ràng để người dùng quét danh sách việc trong 1 ánh nhìn.
2. **Tối ưu thao tác một tay (Thumb-friendly):** Điều hướng chính, nút thêm nhanh (`FAB`) và các bảng thao tác (Bottom Sheet) đặt ở nửa dưới màn hình.
3. **Ít chạm, phản hồi tức thì:**
   - Vuốt phải: Hoàn thành task (kèm rung phản hồi nhẹ — Haptic Feedback + nút *Hoàn tác / Undo* trong 4 giây).
   - Vuốt trái: Dời lịch nhanh (*Hôm nay / Ngày mai / Tuần sau*) hoặc gán mức ưu tiên.
4. **Trực quan hóa tiến độ & Media:** Thanh tiến độ (Progress Bar / Progress Ring) gọn gàng; task có ảnh hoặc link video hiển thị huy hiệu nhỏ (`📷 2`, `▶ 1`) hoặc dải thumbnail thu gọn giúp nhận diện tức thì.
5. **Thân thiện với mọi trạng thái:** Thiết kế rõ ràng cho trạng thái tải dữ liệu (Skeleton Loading), trạng thái rỗng (Empty State có hướng dẫn hành động) và trạng thái mất mạng (Banner offline tinh tế, không chặn thao tác).

### 2.2. Hệ thống thị giác (Visual System)
- **Chế độ màu:** Hỗ trợ chuẩn **Light Mode** (nền sáng sạch, độ chói dịu) và **Dark Mode** (nền tối sâu dễ chịu ban đêm, tối ưu màn hình OLED).
- **Ngữ nghĩa màu sắc (Color Semantics):**
  - *Màu chủ đạo (Primary Accent):* Xanh Indigo / Blue hiện đại cho hành động chính và trạng thái đang chọn.
  - *Mức độ ưu tiên (Priority):* `P1 Khẩn cấp` (Đỏ san hô) · `P2 Cao` (Cam hổ phách) · `P3 Trung bình` (Xanh lam) · `P4 Thấp` (Xám trung tính).
  - *Tiến độ & Trạng thái:* `Hoàn thành` (Xanh lá) · `Đang làm` (Xanh dương) · `Sắp hạn` (Vàng cam) · `Quá hạn` (Đỏ cảnh báo).
- **Typography:** Bộ chữ không chân hiện đại (System Font: SF Pro trên iOS / Roboto-Inter trên Android) giúp tốc độ hiển thị tối ưu, hỗ trợ phóng to chữ theo cài đặt hệ thống và hiển thị sắc nét chữ số dạng bảng (`tabular-nums`) cho % tiến độ và giờ hạn.

### 2.3. Kiến trúc điều hướng (Navigation Architecture)

Ứng dụng sử dụng **Thanh điều hướng dưới cùng 4 tab + Nút Tạo nhanh (`+`) trung tâm**, kết hợp thanh tiêu đề gọn cho *Tìm kiếm*, *Thông báo* và *Hồ sơ*:

```text
+-------------------------------------------------------+
|  [Avatar]   Hôm nay · Th 4, 22/11    [Tìm] [Chuông]   |
+-------------------------------------------------------+
|                                                       |
|   [Thẻ tóm tắt ngày]  Tiến độ hôm nay: 60% (6/10)     |
|   -------------------------------------------------   |
|   (!) Quá hạn (1)  [Dời tất cả sang hôm nay]          |
|   [ ] Gửi bản thiết kế trang chủ       P1 · 📷2 ▶1   |
|                                                       |
|   Hôm nay                                             |
|   [ ] Quay demo luồng đính kèm video   P2 · Dự án A   |
|       └─ Subtask 2/4 · 16:00 · ▶ Loom (02:15)         |
|   [x] Tổng hợp ghi chú họp tuần        Inbox          |
|                                                       |
+-------------------------------------------------------+
|  Hôm nay  |  Dự án  |   (+)   |   Lịch   |  Tiến độ   |
+-------------------------------------------------------+
```

| Tab / Thành phần | Chức năng chính |
| :--- | :--- |
| **1. Hôm nay (`Today`)** | Màn hình mặc định khi mở app. Hiển thị tiến độ trong ngày, khối *Quá hạn* có nút dời lịch nhanh và danh sách việc hôm nay sắp theo ưu tiên/giờ hạn. |
| **2. Dự án (`Projects`)** | Truy cập nhanh `Inbox`, `Dự án cá nhân`, `Dự án nhóm`, `Nhãn (Tags)` và `Thùng rác`. Mỗi thẻ dự án hiển thị màu nhận diện, % tiến độ và số task quá hạn. |
| **Nút nổi (`+`)** | Mở **Quick Add Bottom Sheet** hỗ trợ nhập tiêu đề, chọn nhanh Hạn / Ưu tiên / Dự án / Đính kèm Ảnh / Dán Link Video chỉ trong một bảng duy nhất. |
| **3. Lịch (`Calendar`)** | Xem dòng thời gian theo Ngày / Tuần / Tháng, dễ dàng nhìn mật độ công việc và kéo/chạm để sắp lịch lại. |
| **4. Tiến độ (`Insights`)** | Bảng tổng quan hiệu suất cá nhân, sức khỏe các dự án đang chạy, tỷ lệ hoàn thành đúng hạn và chuỗi ngày duy trì. |

### 2.4. Thiết kế màn hình Chi tiết Task (Nổi bật Ảnh & Link Video)

Màn hình chi tiết Task được tổ chức theo bố cục từ trên xuống rõ ràng, dễ cuộn và chỉnh sửa trực tiếp (inline editing):

1. **Thanh tiêu đề & Trạng thái:** Nút tích hoàn thành, badge Trạng thái (`To Do` / `In Progress` / `Done`), Mức ưu tiên (`P1–P4`) và menu tùy chọn (`Sao chép`, `Lưu trữ`, `Xóa`).
2. **Thông tin chính:** Tiêu đề task, khu vực mô tả chi tiết và các chip thuộc tính gọn gàng (`Dự án / Section`, `Người phụ trách`, `Hạn chót & Nhắc nhở`, `Lặp lại`, `Nhãn`).
3. **Khối Việc con (`Subtasks`):** Hiển thị thanh tiến độ nhỏ (`3/5`), danh sách checkbox hoàn thành nhanh và ô `+ Thêm việc con` trực tiếp.
4. **Khối Đính kèm Media (`Ảnh & Link Video`):**
   - **Hình ảnh:** Lưới ảnh xem trước (2–3 cột), nhấn mở trình xem toàn màn hình có zoom & chú thích; nút `+ Thêm ảnh` (Chụp ảnh / Chọn từ thư viện).
   - **Link Video:** Danh sách **Thẻ Video hiện đại** gồm:
     - Ảnh thu nhỏ (thumbnail) có biểu tượng Play.
     - Tiêu đề video + badge nền tảng (`YouTube`, `Loom`, `Drive`, `TikTok`, `Link`).
     - Ghi chú mốc thời gian nổi bật (VD: `⏱ 02:35 — Sửa hiệu ứng nút tạo nhanh`).
     - Chạm để mở xem ngay, nút menu để *Sao chép link / Sửa ghi chú / Gỡ link*.
   - Nút `+ Gắn link video` tự động nhận diện URL đang có trong bộ nhớ tạm (Clipboard) để dán chỉ bằng 1 chạm.
5. **Khối Cộng tác (cho dự án nhóm):** Hai tab con gọn gàng: `Bình luận` (hỗ trợ `@mention`, ảnh, link video) và `Lịch sử hoạt động`.

---

## 3. MÔ HÌNH DỮ LIỆU KHÁI NIỆM (CONCEPTUAL DATA MODEL)

Sơ đồ dưới đây mô tả các thực thể nghiệp vụ cốt lõi và mối quan hệ của hệ thống:

```mermaid
erDiagram
    USER ||--o{ PROJECT_MEMBER : "tham gia"
    PROJECT ||--o{ PROJECT_MEMBER : "co thanh vien"
    PROJECT ||--o{ SECTION : "chia nhom"
    PROJECT ||--o{ TASK : "chua"
    SECTION ||--o{ TASK : "phan loai"
    USER ||--o{ TASK : "tao / phu trach"
    TASK ||--o{ SUBTASK : "gom viec con"
    TASK ||--o{ ATTACHMENT : "dinh kem anh / link video"
    TASK ||--o{ REMINDER : "co nhac nho"
    TASK ||--o{ COMMENT : "co binh luan"
    TASK ||--o{ ACTIVITY_LOG : "ghi lich su"
    TASK }o--o{ TAG : "gan nhan"
    COMMENT ||--o{ ATTACHMENT : "dinh kem media"
    USER ||--o{ COMMENT : "viet"
    USER ||--o{ ACTIVITY_LOG : "thuc hien"

    USER {
        uuid id
        string email
        string full_name
        string avatar_url
        string timezone
        json preferences
    }

    PROJECT {
        uuid id
        string name
        string description
        string type "personal | team"
        string status "active | on_hold | completed | archived"
        string color_hex
        string icon
        datetime start_date
        datetime target_date
        datetime deleted_at
    }

    PROJECT_MEMBER {
        uuid id
        uuid project_id
        uuid user_id
        string role "owner | manager | member | viewer"
        datetime joined_at
    }

    SECTION {
        uuid id
        uuid project_id
        string name
        int sort_order
    }

    TASK {
        uuid id
        uuid project_id "nullable -> Inbox"
        uuid section_id
        uuid creator_id
        uuid assignee_id
        string title
        text description
        string status "todo | in_progress | in_review | done | cancelled"
        int priority "1..4"
        datetime start_at
        datetime due_at
        string recurrence_rule "RRULE"
        float progress_percent
        datetime completed_at
        datetime deleted_at
    }

    SUBTASK {
        uuid id
        uuid task_id
        string title
        boolean is_done
        int sort_order
    }

    ATTACHMENT {
        uuid id
        uuid task_id
        uuid comment_id
        uuid uploader_id
        string kind "image | video_link"
        string url
        string thumbnail_url
        string title
        string provider "youtube | loom | tiktok | vimeo | drive | generic"
        string timestamp_note
        string caption
        int file_size_bytes
        boolean is_cover
        datetime created_at
    }

    REMINDER {
        uuid id
        uuid task_id
        datetime remind_at
        string status "pending | sent | snoozed | dismissed"
    }

    COMMENT {
        uuid id
        uuid task_id
        uuid author_id
        text content
        datetime edited_at
        datetime deleted_at
    }

    TAG {
        uuid id
        uuid owner_id
        string name
        string color_hex
    }

    ACTIVITY_LOG {
        uuid id
        uuid project_id
        uuid task_id
        uuid actor_id
        string action_type
        json metadata
        datetime created_at
    }
```

---

## 4. VÒNG ĐỜI TRẠNG THÁI & LOGIC TÍNH TIẾN ĐỘ

### 4.1. Vòng đời Task
```mermaid
stateDiagram-v2
    [*] --> ToDo: Tao task moi
    ToDo --> InProgress: Bat dau thuc hien
    ToDo --> Done: Hoan thanh nhanh (To-Do)
    InProgress --> InReview: Gui duyet (neu du an bat)
    InProgress --> Done: Hoan thanh
    InReview --> InProgress: Yeu cau chinh sua
    InReview --> Done: Phe duyet hoan thanh
    ToDo --> Cancelled: Huy bo
    InProgress --> Cancelled: Huy bo
    Done --> InProgress: Mo lai task
    Cancelled --> ToDo: Khoi phuc task
```

> **Lưu ý nghiệp vụ:** Trạng thái `In Review` là tùy chọn cấu hình theo từng dự án nhóm; đối với To-Do cá nhân, luồng được tối giản thành `To Do` ↔ `In Progress` ↔ `Done` để giảm thao tác thừa.

### 4.2. Vòng đời Dự án
```mermaid
stateDiagram-v2
    [*] --> Active: Tao du an
    Active --> OnHold: Tam dung
    OnHold --> Active: Tiep tuc
    Active --> Completed: Hoan thanh du an
    Completed --> Active: Mo lai
    Active --> Archived: Luu tru (Chi doc)
    Completed --> Archived: Luu tru (Chi doc)
    OnHold --> Archived: Luu tru (Chi doc)
    Archived --> Active: Khoi phuc hoat dong
```

### 4.3. Chỉ báo sức khỏe dự án (Project Health)
Hệ thống đánh giá sức khỏe dự án tự động để hiển thị nhanh trên màn hình *Dự án* và *Tiến độ*:
- **Đúng tiến độ (On Track):** Không có task quá hạn và tỷ lệ hoàn thành phù hợp với mốc thời gian còn lại.
- **Cần chú ý (At Risk):** Có task sắp đến hạn trong 24–48 giờ chưa bắt đầu hoặc có ít task quá hạn mức ưu tiên thấp/trung bình.
- **Chậm tiến độ (Delayed):** Có task ưu tiên cao/khẩn cấp bị quá hạn, hoặc đã vượt ngày mục tiêu dự án nhưng tiến độ dưới 100%.

---

## 5. CƠ CHẾ XỬ LÝ MEDIA (ẢNH & LINK VIDEO) VÀ OFFLINE-FIRST

### 5.1. Luồng xử lý Hình ảnh
1. **Tại thiết bị (Client-side):** Khi người dùng chụp hoặc chọn ảnh, ứng dụng nén ảnh tối ưu độ phân giải (VD: cạnh dài tối đa 1920px, định dạng WebP/JPEG), tạo bản thumbnail cục bộ và hiển thị ngay trên giao diện.
2. **Lưu trữ & Tải lên:** Ảnh được đưa vào hàng đợi đồng bộ nền (background upload) lên dịch vụ lưu trữ đối tượng (Object Storage); khi có mạng, thiết bị tự động tải lên và cập nhật đường dẫn phân quyền (Signed URL).
3. **Dọn dẹp vòng đời:** Ảnh chỉ bị xóa vĩnh viễn trên lưu trữ khi người dùng xóa hẳn đính kèm hoặc task/dự án hết hạn 30 ngày trong Thùng rác.

### 5.2. Luồng xử lý Link Video thông minh
```mermaid
flowchart LR
    U["Người dùng dán URL video"] --> V["Kiểm tra định dạng URL\n(http/https hợp lệ)"]
    V --> P["Phân tích nguồn video\n(YouTube, Loom, Vimeo, Drive, TikTok...)"]
    P --> M{"Có mạng & lấy được\nmetadata (oEmbed/OG)?"}
    M -- "Có" --> C1["Hiển thị Video Card đầy đủ:\nThumbnail, Tiêu đề, Nguồn, Ghi chú timestamp"]
    M -- "Không / Riêng tư / Offline" --> C2["Lưu URL an toàn + Thẻ dự phòng;\nTự động cập nhật preview khi có mạng"]
```

- **An toàn & Ổn định:**
  - Việc truy vấn metadata (thumbnail, tiêu đề) thực hiện qua dịch vụ phân tích an toàn ở phía máy chủ, áp dụng giới hạn thời gian chờ (timeout ngắn) và chặn các địa chỉ mạng nội bộ/nguy hiểm (chống SSRF).
  - Người dùng luôn có thể tự sửa **Tiêu đề hiển thị** và **Ghi chú mốc thời gian** để dễ nhớ nội dung video ngay cả khi video ở chế độ riêng tư.

### 5.3. Chiến lược Offline-first & Đồng bộ Mobile
- **Cơ sở dữ liệu cục bộ:** Toàn bộ To-Do, Dự án, Subtask và metadata đính kèm được lưu đệm tại thiết bị (Local DB) để mở app tức thì và thao tác không cần mạng.
- **Hàng đợi đồng bộ (Sync Queue):** Mọi thao tác tạo/sửa/xóa/tải ảnh khi ngoại tuyến được xếp hàng theo thứ tự thời gian và tự động đồng bộ lại khi thiết bị có kết nối (hỗ trợ retry có giãn cách).
- **Giải quyết xung đột (Conflict Resolution):** Khi nhiều thành viên cùng sửa một task trong dự án nhóm, hệ thống hợp nhất theo từng trường (field-level merge) dựa trên dấu thời gian cập nhật mới nhất để hạn chế ghi đè dữ liệu của nhau.

---

## 6. TIÊU CHÍ NGHIỆM THU CHẤT LƯỢNG SẢN PHẨM

Một phiên bản phát hành đạt chuẩn phục vụ người dùng thực tế khi đáp ứng đầy đủ các tiêu chí sau:
1. **Nhanh gọn:** Tạo xong một To-Do cơ bản trong dưới 5 giây; gắn thêm ảnh hoặc link video không quá 3 thao tác chạm.
2. **Chính xác nghiệp vụ:** Tiến độ Task và Dự án tính toán nhất quán theo đúng công thức `BR-03` và `BR-04`; phân quyền RBAC ngăn chặn tuyệt đối truy cập trái phép giữa các dự án.
3. **Đính kèm tin cậy:** Ảnh hiển thị sắc nét, tải nhanh bằng thumbnail; link video hiển thị bản xem trước đúng hoặc có thẻ dự phòng gọn gàng, mở xem mượt mà.
4. **Ổn định trên di động:** Thao tác bình thường khi bật chế độ máy bay và đồng bộ không mất dữ liệu khi kết nối lại; hoạt động chuẩn trên cả Light Mode và Dark Mode.
