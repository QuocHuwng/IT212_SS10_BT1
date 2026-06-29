# Bài 1 — Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

**Đáp án:** Phương án B (Antigravity index toàn bộ workspace và yêu cầu phân tích luồng /api/v1/checkout)

## Lý do chọn (gạch đầu dòng)
- Toàn cảnh liên tục: Antigravity index toàn bộ repo giúp theo dõi luồng call-chain (Controller → Service → Repository → Security Filter) xuyên file, giữ context toàn bộ luồng.
- Giữ nguyên ngữ cảnh (cross-file): tránh cắt đoạn khiến mất thông tin biến/DTO/exception được định nghĩa ở file khác.
- Trích xuất cấu trúc SRS trực tiếp: có thể generate Use Case với Pre-conditions/Main flow/Exceptions dựa trên tất cả symbol và comment trong code.
- Tự động dò dependency: phát hiện filter JWT, quyền RBAC, validate ở service hoặc filter, và nêu rõ nơi chịu trách nhiệm xử lý lỗi.
- Tiết kiệm thời gian & nhất quán: không cần copy/paste tay nhiều file, ít rủi ro human error.

## Lỗ hổng / rủi ro của 2 phương án còn lại

- **Phương án A (VSCode + Copilot Chat, bôi đen từng đoạn):**
  - Mất ngữ cảnh xuyên file: khi bôi đen từng đoạn nhỏ, Copilot chỉ thấy snippet, không biết biến/exception/DTO được khai báo ở file khác → thiếu hoặc sai kết luận.
  - Nhiều bước thủ công: tốn thời gian, khó phát hiện luồng điều kiện phụ (filters, interceptors) nằm ngoài snippet.
  - Biến thiên chất lượng: output phụ thuộc vào cách chọn đoạn. Có thể bỏ qua logic bảo mật (filter) nếu không mở đúng file.

- **Phương án C (Copy 5 file dán vào ChatGPT):**
  - Token/tối ưu: nếu có nhiều file hơn hoặc file lớn, dễ vượt token limit; phải chọn lọc thủ công.
  - Sai sót khi bỏ quên file liên quan (ví dụ DTO, config, exception handler).
  - Thiếu tra cứu tự động: ChatGPT không có code-aware index, không dễ dàng liên kết tên hàm với nơi gọi trong toàn repo.

## Kết luận
Phương án B tận dụng sức mạnh indexing và reasoning xuyên file của Antigravity — giảm nguy cơ mất ngữ cảnh và cho kết quả SRS toàn diện, tái sử dụng được trong Session 10.