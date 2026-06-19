# Day 17 - Main Studio v4

## Thông tin học viên

| Trường | Điền |
| :--- | :--- |
| **Mã học viên** | 2A202600955 |
| **Họ tên** | Nguyễn Đức Thành |
| **Dự án đang làm** | AI Trợ Lý Học Ngoại Ngữ Qua Hội Thoại Cho Học Sinh (G06-062) |
| **Vai trò của bạn trong dự án** | Phụ trách AI pipeline (ASR → LLM → TTS) |

### Build-up Chain

| Hạng mục | Link / ghi chú |
| :--- | :--- |
| **Day 16 artifact 02** | https://github.com/kazutaka7158/Day16-2A202600955-Nguyen-Duc-Thanh/blob/main/worksheet/02-jtbd-project-analysis.md |
| **Present board / frame / file của bạn** | `present-board.html` (cùng repo) |
| **Nếu bạn dùng chung board với dự án, phần của bạn nằm ở đâu?** | Board cá nhân, không dùng chung — toàn bộ frame là phần của tôi |

- **Công cụ bạn dùng để làm studio này:** HTML (dựng present board) + ChatGPT/Claude (đóng vai AI) + Google Meet (buổi WoZ) + Figma (storyboard)
- **Link present board / frame / file:** `present-board.html` (cùng repo)

---

## Bước 0 – JTBD Checkpoint

Trước khi chọn hypothesis, bạn phải checkpoint rất nhanh: mình đang nói về đúng user nào, job nào, pain step nào và AI đang chen vào bước nào.

| Câu hỏi | Điền |
| :--- | :--- |
| **Core JTBD hiện tại là gì?** | "Giúp tôi luyện nói tiếng Anh thường xuyên mà không sợ bị chê, để tôi tự tin giao tiếp thật." — học sinh 8–18 tuổi muốn có "người nói cùng" ngoài giờ lớp. |
| **Current workflow hiện tại là gì?** | Học sinh chỉ được nói trong lớp (rất ít lượt nói/người); ngoài lớp không có ai luyện cùng. App tự học hiện có chủ yếu là gõ chữ / chọn đáp án, hiếm khi phải mở miệng nói. |
| **Pain step đau nhất là gì?** | Bước **"mở miệng nói ra"**: ngại sai phát âm / sai ngữ pháp trước người khác nên không dám nói → không luyện được → không tiến bộ. |
| **AI leverage point nằm ở bước nào?** | Ở chính bước hội thoại nói: AI đóng vai bạn luyện nói **không phán xét** + **feedback tức thì** (phát âm, từ vựng, ngữ pháp) ngay trong lúc nói. |
| **Điểm nào còn mơ hồ nhất trước khi vào phần hypothesis?** | Học sinh có **thực sự chịu nói bằng giọng** với AI không, và feedback tức thì làm các em **tự tin hơn hay làm các em nản**? |

---

## Bước 1 – Chọn 1 Hypothesis Quan Trọng

Hypothesis ở đây là: một điều bạn đang tin là đúng, và nếu nó sai thì hướng làm hiện tại sẽ yếu đi rõ rệt.

| Câu hỏi | Điền |
| :--- | :--- |
| **Hypothesis bạn chọn là gì?** | **Học sinh sẽ chịu mở miệng nói tiếng Anh với một AI không phán xét, và feedback tức thì làm các em tự tin hơn (chứ không làm nản).** |
| **Hypothesis này thuộc phần nào của dự án?** | Core loop "hội thoại nói + feedback" — đúng USP #1 *Không phán xét* và #2 *Phản hồi tức thì*. Đây là phần LLM tạo phản hồi/sửa lỗi trong pipeline. |
| **Nếu nó sai thì chuyện gì sập / yếu đi?** | Nếu học sinh không chịu nói, hoặc feedback làm các em nản → toàn bộ giá trị "luyện nói qua hội thoại" sụp. Pipeline ASR → LLM → TTS dù chạy mượt cũng vô nghĩa vì không ai dùng. |
| **Vì sao bạn chọn hypothesis này để làm bài hôm nay?** | Đây là giả định **nền tảng và rủi ro nhất**: mọi tính năng khác (cá nhân hóa, dashboard tiến bộ, guardrail) chỉ có giá trị nếu giả định này đúng. Và nó **test được rẻ** trước khi đầu tư build full voice pipeline. |

---

## Bước 2 – Ghi Lại Current Approach Hiện Tại Của Dự Án

Phần này để bạn nhìn lại dự án đã từng làm gì hoặc đang định làm gì, và vì sao cách đó đang có thể quá đắt / chậm / to.

| Câu hỏi | Điền |
| :--- | :--- |
| **Dự án đã từng làm / đang định làm gì để test hypothesis này?** | Định build full prototype web/mobile với **pipeline giọng nói đầy đủ: Input → ASR → LLM → TTS → Output** (học sinh nói → ASR chuyển thành text → LLM trả lời + sửa lỗi → TTS đọc lại). |
| **Cách đó có cần build gì tương đối lớn không?** | Có. Phải tích hợp ASR (nhận giọng tiếng Anh accent Việt của trẻ em), LLM với prompt feedback, TTS, xử lý realtime/độ trễ, UI hội thoại và guardrail an toàn cho trẻ. |
| **Cách đó tốn gì?** *(time / scope / dependency / design / code / data / people)* | **Time:** tích hợp + đồng bộ 3 model realtime. **Dependency:** API ASR/TTS (chi phí, giới hạn). **Code:** audio streaming, xử lý độ trễ. **Data:** mẫu giọng trẻ em để kiểm thử ASR. **Design + people:** nhiều. |
| **Vì sao cách hiện tại đang đắt hoặc chậm?** | Vì phải làm cả 3 mắt xích kỹ thuật chạy mượt realtime **trước khi biết** học sinh có chịu nói và có thấy feedback hữu ích hay không — đầu tư lớn trước khi có bất kỳ tín hiệu hành vi nào. |
| **Câu hỏi bạn muốn tự ép mình hỏi lại là gì?** | Mình có **thật sự cần ASR/TTS hoạt động** để biết học sinh chịu nói và feedback có hữu ích không? |

> 🔴 **Câu hỏi bắt buộc phải ghi ra:** Còn cách nào rẻ hơn để test hypothesis này không? → **Có — 3 cách ở Bước 3, tất cả đều bỏ bớt hoặc giả lập các mắt xích đắt nhất (ASR/TTS) của pipeline.**

---

## Bước 3 – Nghĩ Ra Ít Nhất 3 Cách Rẻ Hơn Để Test Cùng Hypothesis Đó

Ở bước này, bạn cần nghĩ ra ít nhất 3 cách khác nhau để kiểm tra cùng một hypothesis.

### Cách test A

| Câu hỏi | Điền |
| :--- | :--- |
| **Tên hướng test A** | Wizard-of-Oz voice — "AI giả" qua voice call |
| **Loại artifact** | Wizard-of-Oz flow + script vận hành |
| **Người dùng sẽ thấy gì?** | Học sinh nói chuyện với "bạn AI luyện nói" qua Google Meet/Zalo voice theo 1 chủ đề (vd: gọi món, giới thiệu bản thân), nghe phản hồi và lời sửa lỗi nhẹ nhàng. |
| **Phía sau bạn sẽ làm gì?** | Người vận hành nghe học sinh nói, dùng ChatGPT/Claude soạn câu trả lời + feedback, rồi đọc lại (hoặc dùng TTS có sẵn) — **đóng giả toàn bộ pipeline ASR→LLM→TTS bằng con người + tool có sẵn.** |
| **Vì sao cách này rẻ hơn current approach?** | Không phải build/integrate ASR–LLM–TTS realtime; chỉ cần 1 người + công cụ sẵn có. Loại bỏ hoàn toàn rủi ro kỹ thuật. |
| **Nó giúp học được gì?** | Học sinh có thực sự chịu nói không, nói được bao lâu, feedback tức thì làm tự tin hay nản, kiểu sửa lỗi nào phù hợp với trẻ. |
| **Nó chưa giúp học được gì?** | Độ chính xác / độ trễ thật của ASR–TTS, khả năng tự động hóa và scale. |
| **Artifact A sẽ nằm ở đâu?** | Khối ③ trong `present-board.html`; script WoZ + log/clip buổi test chèn vào ô artifact của khối đó. |

### Cách test B

| Câu hỏi | Điền |
| :--- | :--- |
| **Tên hướng test B** | Chatbot luyện hội thoại bản text-only (giữ LLM, bỏ ASR/TTS) |
| **Loại artifact** | Click-through prototype / custom GPT với system prompt |
| **Người dùng sẽ thấy gì?** | Học sinh **gõ chữ** trò chuyện theo 1–2 kịch bản; AI trả lời + sửa lỗi nhẹ + gợi ý câu (sentence starter) khi bí. |
| **Phía sau bạn sẽ làm gì?** | Dùng ChatGPT/Claude với system prompt đóng vai bạn luyện nói không phán xét, feedback nhẹ theo trình độ; có thể đóng gói thành custom GPT. |
| **Vì sao cách này rẻ hơn current approach?** | Bỏ hẳn **ASR + TTS** — đúng 2 mắt xích đắt và rủi ro kỹ thuật nhất; chỉ test chất lượng hội thoại + feedback của LLM. |
| **Nó giúp học được gì?** | Feedback có nhẹ nhàng/hữu ích/đúng trình độ không, gợi ý "khi bí" có giúp không, học sinh có muốn tiếp tục không. |
| **Nó chưa giúp học được gì?** | Hành vi **nói bằng giọng** (vì đây là gõ chữ) và trải nghiệm phát âm. |
| **Artifact B sẽ nằm ở đâu?** | Khối ④ trong `present-board.html`; link custom GPT + ảnh hội thoại text mẫu chèn vào ô artifact của khối đó. |

### Cách test C

| Câu hỏi | Điền |
| :--- | :--- |
| **Tên hướng test C** | Storyboard + clickable mock + phỏng vấn (test desirability/trust) |
| **Loại artifact** | Storyboard + Figma clickable + 2 output feedback mẫu |
| **Người dùng sẽ thấy gì?** | 4–6 khung kể trải nghiệm 1 buổi luyện nói; màn hình mock + 2 ví dụ feedback (1 nhẹ nhàng động viên, 1 sửa lỗi cụ thể). |
| **Phía sau bạn sẽ làm gì?** | Không có hệ thống thật; phỏng vấn phản ứng của học sinh **và phụ huynh** sau khi xem. |
| **Vì sao cách này rẻ hơn current approach?** | Không code gì cả — chỉ vẽ storyboard/mockup + phỏng vấn. |
| **Nó giúp học được gì?** | Học sinh/phụ huynh có thấy "đáng dùng" không, có tin AI sửa lỗi không, lo ngại gì (an toàn cho trẻ, sợ bị phán xét). |
| **Nó chưa giúp học được gì?** | Hành vi thật khi nói và chất lượng feedback động trong hội thoại thật. |
| **Artifact C sẽ nằm ở đâu?** | Khối ⑤ trong `present-board.html`; storyboard + 2 feedback mẫu chèn vào ô artifact của khối đó. |

---

## Bước 4 – Làm Artifact Cho Cả 3 Cách

Đây là phần bắt buộc. Không dừng ở ý tưởng. Phải có artifact cho cả 3 cách.

### Checklist Artifact

| Cách | Đã có artifact chưa? | Artifact là gì? | Link / ảnh / frame |
| :---: | :--- | :--- | :--- |
| **A** | Khung sẵn trên board, chờ log buổi test thật | Script WoZ + log/clip buổi voice call | `present-board.html` (khối ③) |
| **B** | Khung sẵn trên board, chờ link GPT thật | Custom GPT / ảnh hội thoại text mẫu | `present-board.html` (khối ④) |
| **C** | Khung sẵn trên board, chờ storyboard thật | Storyboard + 2 feedback mẫu | `present-board.html` (khối ⑤) |

---

## Bước 5 – So Sánh Nhanh 3 Cách

Nhìn rõ: 3 cách này khác nhau ở đâu, mỗi cách đổi lấy điều gì, và mỗi cách hy sinh điều gì.

| Tiêu chí | Cách A (WoZ voice) | Cách B (Text LLM) | Cách C (Storyboard) |
| :--- | :--- | :--- | :--- |
| **Nhanh hơn current approach ở đâu?** | Không build pipeline, chạy test trong 1 buổi | Chỉ cần 1 system prompt, dựng trong vài giờ | Chỉ vẽ + phỏng vấn, nhanh nhất |
| **Rẻ hơn current approach ở đâu?** | Bỏ toàn bộ tích hợp ASR/LLM/TTS realtime | Bỏ ASR + TTS (2 phần đắt nhất) | Không tốn code, chỉ tốn thời gian vẽ |
| **Gần với hành vi thật tới đâu?** | Gần nhất — học sinh nói thật bằng giọng | Trung bình — đúng nội dung, sai kênh (gõ chữ) | Xa nhất — chỉ là phản ứng với mockup |
| **Học được điều gì rõ nhất?** | Có chịu nói + feedback làm tự tin hay nản | Chất lượng & độ phù hợp của feedback LLM | Mức độ desirability + trust + lo ngại |
| **Giới hạn lớn nhất là gì?** | Tốn người vận hành, khó scale số mẫu | Không test được hành vi nói bằng giọng | Không phải hành vi thật, dễ "nói cho hay" |

**Chốt nhanh:**

- Trong 3 cách này, cách nào nhìn thuyết phục nhất khi present? → **Cách A (WoZ)** vì cho thấy hành vi nói thật, sát hypothesis nhất.
- Trong 3 cách này, cách nào dễ bị lớp phản biện nhất? → **Cách C (Storyboard)** vì chỉ là phản ứng với mockup, người ta dễ "nói cho hay" mà không phản ánh hành vi thật.

---

## Bước 6 – Gom Lại Thành Present Board Cá Nhân

Board present (`present-board.html`) gồm 5 khối: (1) Hypothesis, (2) Current approach, (3) Cheaper test A, (4) Cheaper test B, (5) Cheaper test C — cộng bảng so sánh trade-off.

| Câu hỏi | Điền |
| :--- | :--- |
| **Bạn đã gom đủ 5 khối lên board chưa?** *(Rồi / Chưa)* | Rồi — `present-board.html` có đủ 6 khối (hypothesis, current approach, test A/B/C, bảng so sánh). |
| **Ảnh / screen / artifact nào quan trọng nhất khi present?** | Log/clip buổi WoZ (Cách A) — bằng chứng hành vi nói thật. |
| **Chỗ nào trên board đang bị dài chữ quá?** | Khối ② (current approach) đang gói nhiều lý do đắt/chậm — khi present nói gọn còn 1 ý chính. |

---

## Bước 7 – Present Cá Nhân

Mỗi học viên present khoảng 3-4 phút.

### Luồng present gợi ý

| Phần | Thời lượng gợi ý | Nội dung |
| :---: | :---: | :--- |
| **1** | 20-30s | JTBD checkpoint rất ngắn: bạn đang nói về lát cắt nào |
| **2** | 20-30s | Hypothesis là gì và vì sao bạn chọn nó |
| **3** | 30-45s | Current approach hiện tại của dự án là gì, vì sao đang đắt / chậm |
| **4** | 90s | Đi qua 3 cách test và cho xem artifact tương ứng |
| **5** | 30-45s | So sánh trade-off giữa 3 cách |
| **6** | 20-30s | Bạn muốn lớp phản biện vào đâu |

### Chuẩn bị trước khi present

| Câu hỏi | Điền |
| :--- | :--- |
| **Bạn sẽ mở link / frame nào khi present?** | Board present + log buổi WoZ + custom GPT bản text. |
| **Bạn muốn lớp phản biện mạnh nhất vào chỗ nào?** | Liệu kết quả WoZ (có người đứng sau) có còn đúng khi thay bằng ASR/TTS thật không. |
| **Nếu chỉ có 30 giây để mở đầu, bạn sẽ nói câu gì?** | "Trước khi build full pipeline nói ASR→LLM→TTS, mình cần biết: học sinh có thật sự chịu mở miệng nói với AI không? Mình test điều đó bằng 3 cách rẻ hơn." |

**Câu hỏi bạn muốn lớp phản biện:**

1. Kết quả từ buổi WoZ (có người đứng sau) liệu có còn đúng khi thay bằng ASR/TTS thật, với độ trễ và lỗi nhận giọng?
2. Feedback tức thì tới mức nào thì giúp tự tin, tới mức nào thì làm học sinh nản?

---

## Bước 8 – Ghi Lại Sau Present

Sau khi present xong, bạn ghi lại thật ngắn gọn:

| Câu hỏi | Điền |
| :--- | :--- |
| **Phản biện quan trọng nhất bạn vừa nhận là gì?** | _(điền sau khi present)_ |
| **Trong 3 cách test, cách nào bị hỏi nhiều nhất?** | _(điền sau khi present)_ |
| **Bạn nhận ra cần chỉnh gì trên board / artifact?** | _(điền sau khi present)_ |
| **Điều gì bạn muốn giữ nguyên sau phản biện?** | _(điền sau khi present)_ |

---

## Chốt Trước Khi Nộp

- [x] Tôi đã checkpoint lại JTBD
- [x] Tôi đã chọn đúng 1 hypothesis
- [x] Tôi đã ghi lại current approach hiện tại của dự án
- [x] Tôi đã nghĩ ra ít nhất 3 cách rẻ hơn để test cùng hypothesis đó
- [ ] Tôi đã làm artifact cho cả 3 cách _(khung đã có trên board; cần chèn bằng chứng test thật)_
- [x] Tôi đã gom thành present board
- [ ] Tôi đã present hoặc chuẩn bị xong phần present cá nhân _(đã chuẩn bị; chưa present)_
