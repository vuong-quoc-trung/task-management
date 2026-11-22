# Tài liệu Dự án — Smart Mobile To-Do List & Quản lý Tiến độ Dự án

> **Định hướng sản phẩm:** Ứng dụng di động (iOS & Android) giúp người dùng quản lý **To-Do List thông minh hằng ngày** và **theo dõi tiến độ dự án trực quan**, hỗ trợ **đính kèm hình ảnh và liên kết video trực tiếp vào từng công việc**, sở hữu **giao diện hiện đại** và **nghiệp vụ chuẩn** cho nhu cầu sử dụng thực tế.

---

## 1. Mục tiêu cốt lõi

Ứng dụng giải quyết khoảng trống giữa hai nhóm công cụ quen thuộc:
- **App ghi chú / To-Do đơn giản:** Dễ ghi nhanh nhưng thiếu cấu trúc dự án, không theo dõi được tiến độ tổng thể, khó lưu kèm tài liệu trực quan (ảnh chụp, video hướng dẫn/demo).
- **Phần mềm quản lý dự án cồng kềnh:** Nặng nề, nhiều bước thao tác, thiết kế thiên về máy tính nên khó dùng nhanh hằng ngày trên điện thoại.

Sản phẩm hướng tới sự cân bằng thực dụng:
1. **Ghi việc trong vài giây (Frictionless Capture):** Mở app là thêm ngay việc cần làm, hỗ trợ nhận diện nhanh thời hạn, mức ưu tiên, nhãn và dự án.
2. **Quản lý tiến độ dự án chuẩn mực:** Phân rã dự án thành cột mốc (Milestone/Section), công việc (Task) và việc con (Subtask); tự động tính phần trăm hoàn thành và cảnh báo nguy cơ trễ hạn.
3. **Đính kèm đa phương tiện giàu ngữ cảnh:** Cho phép gắn trực tiếp **hình ảnh** (chụp camera/chọn thư viện) và **link video** (YouTube, Loom, TikTok, Vimeo, Google Drive...) kèm bản xem trước (thumbnail, tiêu đề, ghi chú mốc thời gian) ngay trong Task/To-Do.
4. **Trải nghiệm di động hiện đại:** Thiết kế tối giản, thao tác một tay mượt mà, hỗ trợ Light/Dark Mode, cử chỉ vuốt thông minh và hoạt động ổn định cả khi ngoại tuyến (Offline-first).

---

## 2. Cấu trúc bộ tài liệu

| Tài liệu | Vai trò | Nội dung chính |
| :--- | :--- | :--- |
| **[README.md](./README.md)** | Cổng điều hướng | Tóm tắt định hướng sản phẩm, cấu trúc tài liệu và lộ trình phát hành. |
| **[RequirementsOfClient.md](./RequirementsOfClient.md)** | Yêu cầu sản phẩm & Nghiệp vụ (PRD) | Bối cảnh, đối tượng sử dụng, danh sách yêu cầu chức năng chi tiết, bộ quy tắc nghiệp vụ chuẩn (RBAC, trạng thái, quá hạn, tính tiến độ, media), yêu cầu phi chức năng và hành trình người dùng thực tế. |
| **[General.md](./General.md)** | Tổng quan Thiết kế & Hệ thống | Mô hình không gian làm việc thống nhất, hướng dẫn thiết kế giao diện mobile hiện đại (UI/UX, điều hướng, màn hình chi tiết), mô hình dữ liệu khái niệm (ER), sơ đồ trạng thái và cơ chế xử lý Ảnh/Link Video & Offline Sync. |

> Thư mục [`images/`](./images/) dùng để lưu trữ các hình ảnh minh họa, wireframe hoặc sơ đồ giao diện khi dự án chuyển sang giai đoạn thiết kế chi tiết.

---

## 3. Điểm nổi bật của sản phẩm

| Trụ cột | Giá trị mang lại cho người dùng thực tế |
| :--- | :--- |
| **To-Do List thông minh** | Màn hình *Hôm nay* tập trung, nhập nhanh có phân tích ngữ cảnh, nhắc nhở thông minh, công việc lặp lại và gợi ý ưu tiên việc cần xử lý trước. |
| **Quản lý tiến độ dự án** | Hỗ trợ cả dự án cá nhân lẫn dự án nhóm; tự động tính % tiến độ theo Subtask/Task, phân loại rõ *Đúng tiến độ / Sắp đến hạn / Quá hạn*. |
| **Đính kèm Ảnh & Link Video** | Lưu ảnh chụp tài liệu/lỗi/minh chứng hoàn thành và gắn link video hướng dẫn/review có thumbnail xem trước cùng ghi chú timestamp ngay tại công việc. |
| **Nghiệp vụ chuẩn & An toàn** | Phân quyền theo từng dự án, 1 người phụ trách chính rõ trách nhiệm, lịch sử hoạt động minh bạch, xóa mềm vào Thùng rác 30 ngày tránh mất dữ liệu. |
| **UI/UX Mobile hiện đại** | Giao diện sạch sẽ, ưu tiên nội dung, thao tác vuốt nhanh (hoàn thành / dời lịch), Light & Dark Mode chuẩn tương phản, phản hồi xúc giác (haptic). |

---

## 4. Lộ trình phát hành đề xuất

```mermaid
flowchart LR
    P1["Giai đoạn 1: MVP Thực chiến\nTo-Do thông minh, Dự án cơ bản,\nSubtask, Ảnh & Link Video,\nNhắc lịch, Offline-first"]
    P2["Giai đoạn 2: Cộng tác & Tiến độ Pro\nDự án nhóm & Phân quyền RBAC,\nBình luận @mention, Báo cáo tiến độ,\nLịch tuần/tháng, Task lặp lại"]
    P3["Giai đoạn 3: Thông minh nâng cao\nWidget màn hình chính, Đồng bộ lịch ngoài,\nChế độ tập trung Pomodoro,\nGợi ý lập lịch tự động"]

    P1 --> P2 --> P3
```

---

## 5. Quy ước cập nhật tài liệu

- Mọi thay đổi về phạm vi chức năng hoặc quy tắc nghiệp vụ cần được cập nhật trước tại **[RequirementsOfClient.md](./RequirementsOfClient.md)**.
- Mọi thay đổi về cấu trúc màn hình, trải nghiệm UX/UI, thực thể dữ liệu hoặc luồng xử lý kỹ thuật mức khái niệm cần được đồng bộ tại **[General.md](./General.md)**.
- Tài liệu ưu tiên sự rõ ràng, nhất quán thuật ngữ và bám sát bài toán thực tế của người dùng di động.
