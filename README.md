# Antigravity Mobile (iOS PWA Prototype)

Giao diện di động tương tác (UI/UX Pro Max) dành cho AI Coding Agent, tối ưu cho **iPhone Safari / Add to Home Screen**.

- **Link dùng thử trên iPhone:** https://shizu2005.github.io/antigravity-mobile/

---

## 1. Cách cài ra Màn hình chính iPhone (như App thật)
1. Mở link https://shizu2005.github.io/antigravity-mobile/ bằng **Safari** trên iPhone.
2. Bấm nút **Chia sẻ (Share)** (biểu tượng ô vuông có mũi tên lên ở dưới cùng).
3. Cuộn xuống chọn **Thêm vào Màn hình chính (Add to Home Screen)** → bấm **Thêm**.
4. Mở icon **Antigravity** ngoài màn hình chính để chạy toàn màn hình (ẩn thanh địa chỉ Safari).

---

## 2. Hướng dẫn sử dụng từng màn hình

### Thanh trên cùng (Header)
- **Đổi Repo & Workspace:** Chạm vào tên repo (`acme/checkout-api`) để chuyển đổi giữa các repo GitHub, nhánh (`branch`) và trạng thái VM.
- **Huy hiệu màu vàng (số lệnh chờ duyệt):** Chạm để nhảy nhanh sang tab **Approvals**.
- **Nút kính lúp (`⌘K`):** Mở **Quick Actions** để đổi giao diện **Sáng / Tối (Light / Dark Mode)**, tạo agent mới, đổi repo, hoặc duyệt nhanh lệnh an toàn.
- **Nút `?`:** Mở hướng dẫn sử dụng ngay bên trong app.

### Tab 1: `Chat` — Trò chuyện & Streaming trực tiếp
- Nhập yêu cầu vào ô chat (hỗ trợ đầy đủ bộ gõ tiếng Việt Telex/VNI, không bị tự zoom trên iOS) hoặc chạm nhanh các chip gợi ý (`Run tests`, `Review diff`, `/plan Cache`, `Draft PR`).
- Khi agent đang trả lời, bấm nút hình vuông (**Stop**) để dừng stream giữa chừng.
- Bấm **Show / Hide** ở khối `tool steps executed` để xem từng công cụ agent đã chạy.
- Bấm thẻ **Inspect diff** trong tin nhắn để mở thẳng file vừa sửa, hoặc bấm **Approve & Run / Deny** ngay trong khung chat.

### Tab 2: `Agents` — Quản lý tác vụ nền & Subagent
- Xem tổng quan số agent đang chạy (**Running**), chờ duyệt (**Needs Input**) và đã xong (**Done**) với bộ đếm thời gian trực tiếp.
- Lọc nhanh bằng các nút trạng thái phía trên.
- Bấm **Inspect Logs** để xem log chi tiết và gửi thêm chỉ dẫn trực tiếp cho agent đó.
- Bấm **Stop** để dừng tác vụ (có nút **Undo** hoàn tác trong 4.5 giây nếu bấm nhầm).
- Bấm **+ New Task** để tạo một background agent mới.

### Tab 3: `Diff` — Xem thay đổi & Review từng dòng code
- Chuyển giữa các file bằng thanh tiến độ 3 đoạn hoặc danh sách tên file.
- Bấm **All / Changed** để chuyển giữa xem toàn bộ ngữ cảnh hoặc chỉ xem các dòng thêm/xóa (`+` / `-`).
- **Chạm trực tiếp vào bất kỳ dòng code nào** để mở khung bình luận gắn đúng số dòng — yêu cầu sửa sẽ tự động gửi sang **Chat**.
- Bấm **Mark Done** để đánh dấu đã review xong file, hoặc **Commit & Push** để đẩy lệnh sang hàng chờ duyệt.

### Tab 4: `Approvals` — Duyệt & Chạy lệnh Sandbox
- Chuyển giữa **Pending** (đang chờ duyệt) và **History** (lịch sử đã duyệt/từ chối).
- Bấm **Approve all safe local commands** để duyệt hàng loạt các lệnh kiểm thử an toàn.
- Bấm **Approve & Run** để xem terminal mô phỏng chạy lệnh trực tiếp và trả về `exit 0`.
- Bấm **Deny** để chọn nhanh lý do từ chối (hoặc nhập lý do riêng), có hỗ trợ **Undo** nếu bấm nhầm.

---

## 3. Lưu ý & Lộ trình nâng cấp lên AI thật
- **Phiên bản hiện tại (v1 Prototype):** Dữ liệu chat, diff, repo và terminal là mô phỏng cục bộ để kiểm thử UI/UX trên iPhone.
- **Bước tiếp theo (v2 — Kết nối thật):** Nối **Google Gemini API** (AI thật) + **GitHub API** (đọc repo, diff, tạo PR thật) + tùy chọn Backend/VM để chạy lệnh terminal thật.
