# Voice Agent Architecture Record

Người làm: Lê Hoàng Anh — 2A202603691 — lớp L3A. Tài liệu này ghi quyết định kiểm chứng được
(số liệu, file, lệnh), không ghi API key. `voice-agent submission-check` fail nếu còn chữ `TODO`.

## 1. System overview

**Domain:** nội quy và dịch vụ Ký túc xá Sen Vàng (`knowledge/faq.md`, 18 mục).
**Người dùng:** sinh viên nội trú, hỏi nhanh bằng giọng nói trên laptop (trình duyệt
`http://localhost:7860/client`).
**Phạm vi được trả lời:** giờ đóng cổng, khách thăm, giặt sấy, điều hòa, chìa khóa, điện nước,
gửi xe, giờ yên tĩnh, thú cưng, wifi, chuyển phòng, bếp chung, trả phòng, đồ thất lạc, an ninh,
phí phòng ở ghép, khám sức khỏe đầu năm, giờ phụ huynh thăm.
**Ngoài phạm vi:** giá vàng, thời tiết, tỷ số bóng đá, học phí ngành, điểm chuẩn. Agent từ chối,
không bịa.

Pipeline không đổi so với starter. Âm thanh đi WebRTC vào Pipecat (`src/voice_agent/bot.py`).

```text
Mic ─► WebRTC ─► VAD ─► STT ─► LLM ◄──► search_knowledge
                                │
Loa ◄── WebRTC ◄──────── TTS ◄──┘
                                │
                                └── logs/transcript-<session>.jsonl
```

```mermaid
flowchart LR
    U(["Sinh viên"]) -->|giọng nói| T1["WebRTC"]
    T1 --> VAD["Silero VAD"]
    VAD --> STT["OpenAI STT"]
    STT --> LLM["DeepSeek LLM"]
    LLM <-->|search_knowledge| KB[("knowledge/faq.md")]
    LLM --> TTS["OpenAI TTS"]
    TTS --> T2["WebRTC"] -->|giọng nói| U
    LLM -.-> LOG[("transcript JSONL")]
```

Một lượt: VAD chờ im lặng `VAD_STOP_SECS`, STT ra chữ, LLM gọi `search_knowledge`, rồi TTS đọc
câu trả lời. `PipelineParams(enable_metrics=True)` trong `bot.py` in TTFB của STT, LLM và TTS.

## 2. Thành phần và cấu hình chốt

Cấu hình chốt là DeepSeek `deepseek-chat`, temperature 0.2, max_tokens 150, agent Sen Vàng.
STT và TTS vẫn là mặc định OpenAI trong code, nhưng chưa chạy vì chưa có key nghe/nói.

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | OpenAI `gpt-4o-transcribe` | `AGENT_LANGUAGE=vi` | Starter mặc định. Chưa chạy được: máy chỉ có key DeepSeek, DeepSeek không có STT |
| LLM | DeepSeek `deepseek-chat` | `LLM_BASE_URL=https://api.deepseek.com`, `temperature=0.2`, `max_tokens=150` | Key đang có. Function calling gọi được `search_knowledge`. Cấu hình này là bản đo đủ 21 câu |
| TTS | OpenAI `gpt-realtime-2.1-mini` | `voice=marin`, `speed=1.0` | Starter mặc định. Chưa chạy được vì chưa có key OpenAI hoặc Cartesia |
| VAD / turn-taking | Silero | `stop_secs=0.2`, `confidence=0.7`, `ALLOW_INTERRUPTIONS=true` | Chưa đo cắt lời vì chưa có audio |
| Knowledge base | 18 mục, `knowledge/faq.md` | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Điểm câu trong phạm vi thấp nhất đo được là 0.58, nên ngưỡng 0.2 còn dư |

Agent: `AGENT_NAME=Trợ lý Sen Vàng`. Câu chào và persona nằm trong `.env.example`.

## 3. Grounding và an toàn

System prompt dựng trong `src/voice_agent/prompts.py`:

- Mọi câu hỏi kiến thức phải gọi `search_knowledge` trước khi trả lời. Chỉ dùng chữ tool trả về.
- `found=false` thì nói đúng câu: "Xin lỗi, mình chưa có thông tin này trong tài liệu." rồi gợi ý chủ đề khác.
- Chào, cảm ơn, tạm biệt không cần gọi tool.
- Câu mơ hồ hoặc nghe không rõ: hỏi lại một câu ngắn.
- Câu trả lời tối đa ba câu, không markdown, không emoji, vì TTS sẽ đọc thành tiếng.

`search_knowledge` (`tools.py`) trả `found` cùng danh sách kết quả. Khi không tìm thấy, `results` rỗng, LLM không có đoạn tài liệu để diễn giải thành fact mới.

Log (`transcript.py`, gọi từ `bot.py`) chỉ ghi text từng lượt và cờ `interrupted`. Không ghi audio, không ghi API key. File `.env` nằm trong `.gitignore`.

## 4. Thí nghiệm tuning

Đã đo retrieval offline và đo LLM DeepSeek. Chưa đo latency giọng nói (mic đến tiếng đầu của bot) và chưa đếm lần bị cắt lời, vì DeepSeek không có STT/TTS.

Retrieval, `KB_MIN_SCORE=0.2`:

| Lần đo | Việc làm | Kết quả |
| --- | --- | --- |
| Trước khi sửa câu trả lời | "muốn chuyển sang phòng khác" 0.38, "bố mẹ đến thăm giờ nào" 0.35 | Đúng top-1, sát ngưỡng nếu tăng `KB_MIN_SCORE` |
| Sau khi thêm cách nói đó vào câu trả lời | `voice-agent eval` | 0.75 và 0.58. Cả bộ 21/21, accuracy 100% |

LLM: cùng 5 câu (cổng, khách qua đêm, máy giặt sấy, phí phòng ở ghép, giá vàng), model `deepseek-chat`, có gọi `search_knowledge`. Latency là thời gian cả lượt chữ (chọn tool + câu trả lời), không gồm VAD/STT/TTS. Số lấy từ lần gọi API ngày làm bài.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | --- | --- | --- | --- |
| 0 | DeepSeek `deepseek-chat`, temperature 0.3, max_tokens 300 | 1.20 | Chưa đo (không có audio) | 5/5 | Nhanh nhất trong 4 lần. Câu ngoài phạm vi bị từ chối |
| 1 | max_tokens 150, temperature giữ 0.3 | 1.53 | Chưa đo (không có audio) | 5/5 | Hạ trần token không làm lượt này nhanh hơn |
| 2 | temperature 0, max_tokens 150 | 1.30 | Chưa đo (không có audio) | 5/5 | Câu chữ ổn định, chậm hơn baseline 0.10s |
| 3 | temperature 0.2, max_tokens 150 | 1.24 | Chưa đo (không có audio) | 5/5 | Gần baseline. Bản này được đo thêm đủ 21 câu |

Kết luận cấu hình chốt và trade-off: chốt cấu hình #3 (`deepseek-chat`, temperature 0.2, max_tokens 150). Trên 5 câu, #3 chậm hơn #0 khoảng 0.04 giây nhưng câu ngắn hơn, và đủ 21 câu đo ở #3 đều bám tài liệu (18/18) hoặc từ chối đúng (3/3), latency trung bình cả bộ 1.20 giây. Hạ max_tokens xuống 150 một mình (#1) lại chậm hơn, nên không dùng #1. VAD chưa kết luận được vì chưa có micro.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối đúng câu trong prompt, không bịa | Có. Retrieval 3/3 score 0.00. DeepSeek từ chối cả 3, không bịa giá vàng, thời tiết hay tỷ số |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | Chưa có phiên giọng nói. Quy tắc nằm ở mục 6 của system prompt |
| Người dùng ngắt lời | `ALLOW_INTERRUPTIONS=true` thì không gắn `AlwaysUserMuteStrategy`, bot dừng khi người dùng nói chen | Chưa thử bằng tai nghe. Code: `bot.py` |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo key bị từ chối hoặc hết quota trước khi vào hội thoại | DeepSeek `chat/completions` trả HTTP 200 với key trong `.env`. Chưa có key STT/TTS nên `voice-agent run` vẫn báo thiếu `OPENAI_API_KEY` |
| Người dùng im lặng lâu | Bot chờ, không tự hỏi lại | Đọc code: `bot.py` không gắn `on_user_turn_idle`. Chưa thử trên browser |

## 6. Reproducibility

- Máy đo: Windows, Python 3.13.3, `.venv` có `pipecat-ai` 1.18.0.
- Retrieval: `voice-agent eval` → `Retrieval accuracy: 100% (21/21)`.
- LLM: `deepseek-chat` qua `https://api.deepseek.com`, 5 câu × 4 cấu hình rồi đủ 21 câu ở cấu hình #3. Key chỉ nằm trong `.env`.
- Cấu hình chốt trong `.env`: `LLM_MODEL=deepseek-chat`, `LLM_BASE_URL=https://api.deepseek.com`, `LLM_TEMPERATURE=0.2`, `LLM_MAX_TOKENS=150`, agent Sen Vàng.
- Phần cứng và mạng lúc đo latency voice: chưa có, vì chưa chạy pipeline có micro.
