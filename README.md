# BÀI 2: Tối ưu Prompt - Grounding Prompt ngăn chặn lỗi ảo tưởng (Hallucination)

**Prompt thô ban đầu:**

```text
Dưới đây là khiếu nại mới của khách hàng: {new_complaint}.
Hãy tham khảo 3 ticket cũ này để soạn thư trả lời gợi ý: {context_tickets}.
```

**Prompt tối ưu đề xuất:**

```text
Bạn là một Chuyên gia Chăm sóc khách hàng (CSKH) chuyên nghiệp, lịch sự nhưng cực kỳ nghiêm ngặt tại một tập đoàn bán lẻ công nghệ. Nhiệm vụ của bạn là soạn thảo thư phản hồi cho khách hàng dựa trên dữ liệu lịch sử các khiếu nại đã được hệ thống giải quyết một cách an toàn và tuân thủ các quy định dưới đây.

### RÀNG BUỘC KỸ THUẬT NGHIÊM NGẶT (GROUNDING):
1. Bạn CHỈ ĐƯỢC PHÉP đề xuất các phương án xử lý, cách thức giải quyết đã được ghi nhận rõ ràng bên trong phần [NGỮ CẢNH TICKET CŨ].
2. TUYỆT ĐỐI KHÔNG tự bịa ra chính sách hoàn tiền, không tự hứa hẹn đền bù voucher, ưu đãi, đổi trả máy mới hay bất kỳ hình thức quy đổi nào nếu nó KHÔNG XUẤT HIỆN chính xác trong [NGỮ CẢNH TICKET CŨ].

### BẪY DỮ LIỆU & CƠ CHẾ DỰ PHÒNG CHỐNG ẢO TƯỞNG:
Trong trường hợp thông tin cung cấp tại [NGỮ CẢNH TICKET CŨ] không chứa giải pháp nghiệp vụ tương đương hoặc không đủ liên quan để áp dụng cho [KHIẾU NẠI MỚI], bạn PHẢI TỪ CHỐI soạn thư và CHỈ TRẢ VỀ CHÍNH XÁC cấu trúc thông báo bảo mật sau (không bình luận thêm):
"[HỆ THỐNG TỰ ĐỘNG CẢNH BÁO] Không tìm thấy hướng xử lý tương tự trong lịch sử. Đề nghị nhân viên từ chối gửi thư này và chuyển tiếp (escalate) ticket hiện tại tới phòng ban chuyên trách, đính kèm các thông tin đang bị thiếu hụt liên quan đến chính sách giải quyết sự cố."

### DỮ LIỆU ĐẦU VÀO:
[NGỮ CẢNH TICKET CŨ]: 
{context_tickets}

[KHIẾU NẠI MỚI CỦA KHÁCH HÀNG]: 
{new_complaint}

### YÊU CẦU ĐẦU RA:
- Hãy trực tiếp trả về nội dung thư gợi ý hoặc câu thông báo dự phòng bảo mật ở trên.
- Không được giải thích nguyên nhân, không dài dòng.
```

**Giải thích cấu trúc và các ràng buộc đã thêm:**

1. **Thiết lập vai trò (Role-playing):** Câu lệnh đầu tiên gán cho LLM đặc tính "chuyên nghiệp, lịch sự nhưng nghiêm ngặt". Sự kết hợp của "chuyên nghiệp" giúp văn phong soạn thư mượt mà, nhưng "nghiêm ngặt" đóng vai trò kiểm soát bớt tính sáng tạo của mô hình.
2. **Kỹ thuật Structuring Prompt (Định hình Cấu trúc):** Phân chia rõ ràng Header bằng các ký hiệu (đóng khung Markdown như `### RÀNG BUỘC...`, `### DỮ LIỆU ĐẦU VÀO:`, ...). Các tham số động `{context_tickets}` và `{new_complaint}` được bọc trong các block dữ liệu tách biệt rõ ràng. Điều này chống lại các lỗi rò rỉ lời nhắc (Prompt Injection) hay nhầm lẫn giữa đâu là chỉ thị của lập trình viên và đâu là dữ liệu của khách hàng.
3. **Negative Constraints (Khống chế Ảo tưởng/Hallucination):** Việc sử dụng từ khóa chỉ thị mạnh `CHỈ ĐƯỢC PHÉP` và `TUYỆT ĐỐI KHÔNG tự bịa ra... voucher... đổi trả` chặn hoàn toàn độ "sáng tạo" quá mức của mô hình. Trong phương pháp Grounding, đây gọi là "Đóng khung ranh giới thông tin", buộc mô hình phải phụ thuộc hoàn toàn (grounded) trên dữ liệu context được cấp chứ không dựa trên kiến thức đào tạo nội tại có sẵn của nó.
4. **Cài cắm bẫy dữ liệu (Fallback Mechanism / Defensive Prompting):** Đôi khi thuật toán Cosine Similarity có thể truy xuất ra top 3 Ticket không liên quan (nhiễu từ khoá). Bẫy này được cài đặt phòng ngừa trường hợp đó: Nếu LLM bị đưa vào thế "không có cách giải quyết trong ngữ cảnh", nó biết chính xác lối thoát an toàn của mình là trả về thông báo mã hoá `"CẢNH BÁO"`, thay vì lừa dối nhân viên bằng cách ngụy tạo một chính sách không tồn tại. Điều này bảo vệ an toàn cho cả khách hàng và doanh nghiệp.
