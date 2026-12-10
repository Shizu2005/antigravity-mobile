# Antigravity Mobile — Live Google Gemini & GitHub PWA

Ứng dụng web di động (PWA) tối ưu cho **iPhone**, kết nối trực tiếp với **Google Gemini API** (streaming thật) và **GitHub REST API** (đọc repo thật, xem commit diff thật, tạo Issue thật).

- **Link mở trên iPhone:** https://shizu2005.github.io/antigravity-mobile/

---

## 1. Cài lên Màn hình chính iPhone
1. Mở https://shizu2005.github.io/antigravity-mobile/ bằng **Safari** trên iPhone.
2. Bấm nút **Chia sẻ (Share)** → chọn **Thêm vào Màn hình chính (Add to Home Screen)** → **Thêm**.

---

## 2. Kết nối Google Gemini API (Miễn phí) & GitHub
> **Bảo mật:** API key chỉ lưu cục bộ trong `localStorage` trên chính trình duyệt iPhone của bạn và gửi thẳng tới Google (`generativelanguage.googleapis.com`) / GitHub (`api.github.com`), không qua bất kỳ máy chủ trung gian nào.

1. Lấy **Google Gemini API Key** miễn phí tại: https://aistudio.google.com/apikey
2. Mở app **Antigravity Mobile** → bấm biểu tượng **Cài đặt (bánh răng)** ở góc trên phải.
3. Dán **Gemini API Key**, chọn model (`gemini-4-hydrogen`, `gemini-4-neon`, `gemini-4-carbon`, hoặc bấm **Tải model từ key** để tự lấy danh sách model đang mở cho key của bạn).
4. *(Tùy chọn)* Nhập **GitHub Username** để đọc repo công khai, hoặc dán **GitHub Personal Access Token** (tạo tại https://github.com/settings/tokens) để đọc repo riêng tư và tạo Issue thật.
5. Bấm **Lưu & Kết nối**.

---

## 3. Tính năng thật đã kích hoạt
- **`Chat`:** Chat streaming từng chữ trực tiếp với Google Gemini, tự động nạp ngữ cảnh repo & commit diff hiện tại, có nút **Stop** dừng stream.
- **`Agents`:** Khởi chạy nhiều Gemini subagent song song (Security Auditor, Code Reviewer, Unit Test Writer).
- **`Diff`:** Tự động tải danh sách file và patch thật của commit mới nhất trên GitHub; chạm bất kỳ dòng code nào để hỏi Gemini hoặc bấm **Nhờ Gemini Review file**.
- **`Actions`:** Tạo **GitHub Issue thật** qua cơ chế duyệt (Approve / Cancel) trước khi ghi lên GitHub.
