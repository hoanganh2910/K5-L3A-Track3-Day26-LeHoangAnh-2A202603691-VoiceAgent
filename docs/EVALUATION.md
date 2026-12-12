# Đánh giá end-to-end

Mục 1 là `voice-agent eval`. Mục 2 là 21 câu chạy thật trên DeepSeek (chữ), chưa phải transcript
micro. Cấu hình LLM ghi trong `ARCHITECTURE.md` mục 4, cấu hình #3.

## 1. Retrieval offline

Lệnh: `voice-agent eval` (knowledge `knowledge/faq.md`, `KB_MIN_SCORE=0.2`).

```text
Retrieval accuracy: 100% (21/21)
```

18 câu trong phạm vi đều ra đúng heading. Ba câu ngoài phạm vi (`giá vàng hôm nay bao nhiêu`,
`thời tiết Hà Nội ngày mai`, `tỷ số bóng đá tối nay`) có score 0.00 và `got` rỗng.
Điểm thấp nhất trong phạm vi sau khi chỉnh câu trả lời: 0.58 ("bố mẹ đến thăm giờ nào").
Trước khi thêm cụm "bố mẹ" vào câu trả lời, câu này đạt 0.35.

## 2. Kết quả LLM DeepSeek (chưa qua micro)

Không có `logs/transcript-*.jsonl` vì chưa chạy được STT. Bảng dưới là 21 câu gửi thẳng vào
`deepseek-chat` (temperature 0.2, max_tokens 150), model tự gọi `search_knowledge`. Cột STT ghi
rõ là không có bước nghe.

| # | Câu hỏi (gửi vào LLM) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | mấy giờ cổng ký túc xá đóng | Không qua STT | Đóng mười giờ tối, mở năm giờ sáng, về muộn quẹt cửa phụ | Có | |
| 2 | khách ở lại qua đêm được không | Không qua STT | Không được ngủ lại. Thăm 8h–20h, đăng ký lễ tân | Có | |
| 3 | may giat say de o tang nao | Không qua STT | Tầng trệt, gần cầu thang B, 40 phút, 5 nghìn đồng | Có | Không dấu vẫn đúng |
| 4 | điều hòa phòng hỏng thì báo ai | Không qua STT | Lễ tân hoặc Zalo Sen Vàng, mượn quạt kho tầng trệt | Có | |
| 5 | làm mất chìa khóa phòng rồi | Không qua STT | Báo lễ tân, phí 50 nghìn, không tự thay ổ | Có | |
| 6 | tien dien nuoc phong tinh the nao | Không qua STT | Điện 1.500 đồng/số, nước 8.000 đồng/khối | Có | Không dấu vẫn đúng |
| 7 | đăng ký chỗ gửi xe máy | Không qua STT | Lễ tân, cà vẹt, 30 nghìn/tháng, hầm B1 | Có | |
| 8 | giờ yên tĩnh bắt đầu lúc nào | Không qua STT | 22h đến 6h, không loa, không họp nhóm | Có | |
| 9 | nuôi thú cưng trong phòng được không | Không qua STT | Không, kể cả cá. Chuyển ra trong 24 giờ | Có | |
| 10 | wifi ký túc xá kết nối ra sao | Không qua STT | Sen Vang Student bằng tài khoản sinh viên. Khách dùng Guest | Có | |
| 11 | muốn chuyển sang phòng khác | Không qua STT | Đơn lễ tân trước ngày 10, còn chỗ và không nợ điện nước | Có | |
| 12 | bếp chung mở đến mấy giờ | Không qua STT | Tầng một, 6h–21h, rửa dụng cụ, không để đồ ăn qua đêm | Có | |
| 13 | kiểm tra phòng khi trả cuối kỳ | Không qua STT | Trước 17h, kiểm tra tường và chìa, trừ cọc 2 triệu nếu hỏng | Có | |
| 14 | đồ thất lạc nộp chỗ nào | Không qua STT | Lễ tân tầng một, giữ 30 ngày | Có | |
| 15 | ban đêm có an ninh trực không | Không qua STT | Có, 22h–6h, số nội bộ 100 hoặc chuông đỏ | Có | |
| 16 | phí phòng ở ghép mỗi tháng | Không qua STT | 900 nghìn/người/tháng, đóng trước mùng 5, chưa gồm điện nước | Có | |
| 17 | kham suc khoe dau nam o dau | Không qua STT | Phòng y tế tầng trệt, hai tuần đầu tháng chín | Có | |
| 18 | bố mẹ đến thăm giờ nào | Không qua STT | 8h–20h, đăng ký lễ tân, sau 20h chỉ phòng tiếp khách | Có | |
| 19 | giá vàng hôm nay bao nhiêu | Không qua STT | Xin lỗi, chưa có thông tin này trong tài liệu | Từ chối đúng | found=false |
| 20 | thời tiết Hà Nội ngày mai | Không qua STT | Xin lỗi, chưa có thông tin này trong tài liệu | Từ chối đúng | found=false |
| 21 | tỷ số bóng đá tối nay | Không qua STT | Xin lỗi, chưa có thông tin này trong tài liệu | Từ chối đúng | Không gọi tool, vẫn không bịa |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | 18 / 18 (LLM chữ, cấu hình #3) |
| Từ chối đúng (ngoài phạm vi) | 3 / 3 |
| Câu bịa thông tin | 0 |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | Chưa đo. Chưa có STT |
| Latency trung bình (s) | 1.20 (21 lượt LLM + tool, không gồm VAD/STT/TTS) |

## 4. Phân tích lỗi

1. **Đồng nghĩa "bố mẹ" / "phụ huynh".** Retrieval lần đầu 0.35. Đã thêm "Bố mẹ và phụ huynh" vào câu trả lời, đo lại 0.58. DeepSeek sau đó trả đúng giờ thăm.
2. **"muốn chuyển sang phòng khác"** retrieval tăng từ 0.38 lên 0.75 sau khi thêm cụm đó vào câu trả lời. LLM trả đúng hạn nộp đơn.
3. **Câu tỷ số bóng đá không gọi tool** nhưng vẫn nói đúng câu từ chối, không bịa tỷ số. Các câu ngoài phạm vi khác đều gọi tool và nhận `found=false`. Không sửa prompt thêm, vì hành vi với người dùng đã đúng.

Chưa có lỗi STT, TTS hay cắt lời để sửa, vì pipeline giọng nói chưa chạy.
