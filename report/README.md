# Báo cáo nộp bài — Day 26 Voice Agent

## Người nộp

- Họ tên và MSSV: Lê Hoàng Anh — 2A202603691
- Lớp: L3A
- Hình thức: cá nhân
- Domain: nội quy và dịch vụ Ký túc xá Sen Vàng

## Việc đã làm

Agent hỏi đáp tiếng Việt, chỉ trả lời theo `knowledge/faq.md` qua tool `search_knowledge`.

- Knowledge base: 18 mục (giờ đóng cổng, khách qua đêm, giặt sấy, điều hòa, chìa khóa, điện nước, gửi xe, giờ yên tĩnh, thú cưng, wifi, chuyển phòng, bếp chung, trả phòng, đồ thất lạc, an ninh, phí phòng ở ghép, khám sức khỏe, giờ phụ huynh thăm).
- Bộ đánh giá: 21 câu trong `eval/questions.json`, trong đó 3 câu ngoài phạm vi (`expect: null`).
- Agent: **Trợ lý Sen Vàng**. Tên, câu chào và persona nằm trong `.env.example`.
- LLM chốt: DeepSeek `deepseek-chat`, `LLM_BASE_URL=https://api.deepseek.com`, temperature 0.2, max tokens 150. Key để trong `DEEPSEEK_API_KEY`, không commit.
- STT/TTS giữ provider của starter (OpenAI). DeepSeek không nghe và không nói, nên pipeline micro chưa chạy trên máy này.

## Kết quả đo được

Retrieval offline (`voice-agent eval`, `KB_MIN_SCORE=0.2`):

```text
Retrieval accuracy: 100% (21/21)
```

Hai câu đồng nghĩa lúc đầu điểm thấp. Sau khi thêm cách nói vào câu trả lời và đo lại: "muốn chuyển sang phòng khác" từ 0.38 lên 0.75, "bố mẹ đến thăm giờ nào" từ 0.35 lên 0.58.

LLM DeepSeek, cùng 5 câu (cổng, khách qua đêm, máy giặt sấy, phí phòng ở ghép, giá vàng). Latency là thời gian một lượt chữ (gọi tool rồi trả lời), không gồm VAD, STT, TTS.

| # | Cấu hình | Latency TB (s) | Đúng / tổng |
| --- | --- | ---: | ---: |
| 0 | temperature 0.3, max tokens 300 | 1.20 | 5/5 |
| 1 | max tokens 150, temperature 0.3 | 1.53 | 5/5 |
| 2 | temperature 0, max tokens 150 | 1.30 | 5/5 |
| 3 | temperature 0.2, max tokens 150 (chốt) | 1.24 | 5/5 |

Đủ 21 câu ở cấu hình #3: 18/18 trong phạm vi đúng tài liệu, 3/3 ngoài phạm vi bị từ chối, 0 câu bịa. Latency trung bình cả bộ: 1.20 giây. Câu "tỷ số bóng đá tối nay" không gọi tool nhưng vẫn từ chối, không bịa tỷ số.

Chi tiết kiến trúc và từng câu trả lời: `ARCHITECTURE.md`, `docs/EVALUATION.md`.

## Video demo

Dài 1–2 phút, có đủ: một câu trả lời đúng, một câu ngoài phạm vi bị từ chối, một lần ngắt lời bot.
Đặt quyền *Bất kỳ ai có đường liên kết đều xem được*.

Ba câu gợi ý khi đã có key STT/TTS:

1. Trả lời đúng: "Cổng ký túc xá đóng lúc mấy giờ?"
2. Từ chối: "Giá vàng hôm nay bao nhiêu?"
3. Ngắt lời: nói chen khi bot đang đọc (tai nghe, `ALLOW_INTERRUPTIONS=true`).

Link video: chưa có. Cần quay sau khi pipeline giọng nói chạy được, rồi dán link dạng https://drive.google.com/file/d/... vào dòng này.

## Khai báo sử dụng AI

| Công cụ | Dùng cho phần nào |
| --- | --- |
| Cursor (Grok) | Viết `knowledge/faq.md`, `eval/questions.json`, persona, `ARCHITECTURE.md`, `docs/EVALUATION.md`, báo cáo này. Nối LLM với `DEEPSEEK_API_KEY` trong code. |
| DeepSeek API (`deepseek-chat`) | Đo thật 4 cấu hình × 5 câu và đủ 21 câu. Số latency và câu trả lời trong báo cáo, `ARCHITECTURE.md` mục 4 và `docs/EVALUATION.md` lấy từ lần gọi đó. |
| Không dùng AI để tạo | Latency từ micro đến loa, transcript giọng nói, video demo. Các mục đó chưa có vì chưa chạy STT/TTS. |
