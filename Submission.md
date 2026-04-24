# Day 17 Submission

**Student:** Phan Hoài Linh-2A202600278
**Date:** 24/04/2026
**Product idea:** AI agent xử lý CSKH tự động cho chuỗi F&B Việt Nam — học giọng thương hiệu, phản hồi <2 phút trong giờ cao điểm, chỉ escalate đến con người khi thực sự cần.

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Chủ chuỗi F&B sẵn sàng để AI tự động phản hồi khách hàng trên Zalo OA mà không cần nhân viên duyệt từng tin nhắn trước — và khách hàng sẽ không phàn nàn khi biết đang chat với AI.

**In-Scope** (tối đa 3):

- [x] **Auto-reply engine cho Zalo OA** — test giả định: khách hàng chấp nhận phản hồi từ AI trong vòng 30 giây cho các câu hỏi FAQ (giờ mở cửa, menu, giá, chương trình KM); đây là giá trị cốt lõi duy nhất cần kiểm chứng ngay.
- [x] **Brand voice onboarding (15 phút setup)** — test giả định: chủ chuỗi có thể cài đặt "giọng thương hiệu" đủ nhanh để thấy kết quả trong ngày đầu tiên mà không cần hỗ trợ kỹ thuật; nếu onboarding phức tạp → churn ngay trước khi test được gì.
- [x] **Human handover trigger** — test giả định: nhân viên CSKH sẵn sàng tin tưởng AI xử lý độc lập nếu có nút "lấy lại control" rõ ràng; thiếu tính năng này, nội bộ brand sẽ block adoption dù khách hàng hài lòng.

**Out-of-Scope:**

- **Phân tích sentiment dashboard** — có giá trị nhưng không test được giả định cốt lõi; thêm sau khi đã có đủ conversation data (ít nhất 4 tuần vận hành).
- **Tích hợp Facebook Messenger** — kỹ thuật khác nhau hoàn toàn với Zalo OA API; làm song song sẽ phân tán focus engineering trong giai đoạn MVP; Zalo là kênh chính của đa số chuỗi F&B SME tại Việt Nam.
- **Tích hợp POS / hệ thống order** — cần đối tác tích hợp với từng POS provider (KiotViet, MISA, etc.) — dependency phức tạp; MVP chỉ cần text-based Q&A, không cần pull order data thời gian thực.
- **Multi-language support (EN/CN)** — ngoài phạm vi thị trường Việt Nam trong giai đoạn đầu; thêm sau khi đã có PMF tại thị trường nội địa.
- **Analytics & reporting cho manager** — giá trị rõ nhưng là lý do giữ chân (retention), không phải lý do mua (acquisition); làm sau khi đã có khách đầu tiên.

**Non-Goals:**

- Sản phẩm sẽ **không** tự động thực hiện giao dịch tài chính (hoàn tiền, xử lý thanh toán) mà không có xác nhận của con người — rủi ro pháp lý và uy tín quá cao cho giai đoạn MVP.
- Sản phẩm sẽ **không** hoạt động như một CRM đa kênh toàn diện — đây không phải HubSpot hay Zendesk; chúng tôi chỉ giải quyết một việc: phản hồi tự động đúng giọng thương hiệu trên Zalo OA.

---

## 2. PRD Skeleton

### Problem Statement

> Nhân viên CSKH tại các chuỗi F&B Việt Nam quy mô 10–100 chi nhánh đang mất 60–80% thời gian mỗi ngày để trả lời thủ công các câu hỏi lặp lại trên Zalo OA và Facebook, khiến thời gian phản hồi vượt 10 phút vào giờ cao điểm — trực tiếp làm mất đơn hàng và giảm tỷ lệ chuyển đổi conversation-to-order ước tính 15–25% trong các khung giờ này.

### Target User

> **Mai Lan, 29 tuổi — Marketing & Operations Manager tại chuỗi trà sữa 25 chi nhánh tại Hà Nội.**
> Chịu trách nhiệm cả marketing lẫn vận hành kênh online. Mỗi ngày review report Zalo OA và Facebook, thấy rõ inbox tắc vào 12h và 19h nhưng không thể tuyển thêm nhân sự vì ngân sách cố định. Đã thử Quick Reply của Zalo nhưng thất vọng vì không đủ linh hoạt. Muốn một công cụ "cài vào là chạy được ngay" — không có thời gian để học công cụ phức tạp. Ra quyết định mua dưới 5 triệu/tháng không cần xin phê duyệt từ cấp trên.

### User Stories

**Story 1 — Auto-reply đúng giọng:**
> As a **chuỗi F&B operations manager**, I want the AI to automatically reply to incoming Zalo messages about menu, price, and promotions using our brand's tone and vocabulary within 30 seconds, so that **customers receive an immediate, on-brand response during peak hours without requiring a staff member to be available**.

**Story 2 — Handover không gián đoạn:**
> As a **CSKH staff member on shift**, I want to see a clear indicator when the AI is handling a conversation and be able to take over the conversation with a single tap when I judge it necessary, so that **I can step in immediately for sensitive complaints or complex requests without the customer experiencing a visible break in service**.

**Story 3 — Onboarding tự phục vụ:**
> As a **chuỗi owner or marketing manager**, I want to configure the AI's brand voice, FAQ library, and escalation rules through a guided setup flow in under 15 minutes, so that **I can see the first automated reply working the same day without involving a developer or customer support agent**.

### AI-Specific

#### Model Selection

| Yếu tố | Quyết định |
|---|---|
| **Model dự kiến** | Claude claude-haiku-4-5 (Anthropic) cho auto-reply; Claude claude-sonnet-4-6 cho onboarding & edge-case classification |
| **Lý do chọn Haiku cho auto-reply** | Latency <1 giây ở p95 — critical cho trải nghiệm real-time chat; cost đủ thấp để sustainable ở mức volume 5.000–50.000 tin nhắn/tháng/brand với margin dương |
| **Lý do chọn Sonnet cho classification** | Accuracy cao hơn cần thiết khi phân loại complaint severity và khi xử lý câu hỏi ngoài FAQ scope; chạy async, latency ít quan trọng hơn |
| **Trade-offs chấp nhận được** | Haiku đôi khi kém chính xác hơn Sonnet trong câu hỏi phức tạp → giải quyết bằng Fallback UX (xem bên dưới); không fine-tune ở giai đoạn MVP vì tốn data và chi phí — dùng RAG từ FAQ library là đủ |
| **Trade-offs không chấp nhận được** | Latency >3 giây cho phản hồi đầu tiên (user bỏ cuộc); data conversation của khách hàng bị dùng để train model bên thứ ba mà không có consent của brand |
| **Fine-tune vs RAG** | RAG từ FAQ library của từng brand — đủ cho giai đoạn MVP; fine-tune xem xét ở Series A khi có đủ labeled conversation data |
| **Privacy** | Dữ liệu conversation xử lý qua Anthropic API với zero data retention policy; không lưu nội dung conversation lên cloud của chúng tôi quá 30 ngày; có thể on-premise theo yêu cầu cho enterprise |

#### Data Requirements

| Thành phần | Chi tiết |
|---|---|
| **Nguồn dữ liệu** | (1) FAQ library do brand tự nhập qua onboarding flow — structured Q&A pairs; (2) Conversation history từ Zalo OA API — dùng để cải thiện classification theo thời gian; (3) Brand style guide — brand nhập tự do: tone, từ cấm, cách xưng hô |
| **Data owner** | Brand sở hữu toàn bộ FAQ library và conversation data; chúng tôi chỉ process, không own |
| **Update frequency** | FAQ library: brand tự update bất cứ lúc nào qua dashboard; model context reload trong <5 phút sau khi brand update; conversation log: realtime ingestion, tổng hợp daily |
| **Quality control** | Brand chịu trách nhiệm nội dung FAQ; hệ thống flag tự động các câu trả lời có confidence score <70% để brand review; lần đầu triển khai có 3-ngày "shadow mode" — AI draft reply nhưng nhân viên vẫn gửi tay, giúp brand calibrate trước khi bật auto-send |

#### Fallback UX

**Chiến lược chính: Human-in-the-loop** (kết hợp Expectation Management ở lớp đầu)

Lý do chọn Human-in-the-loop: Đây là môi trường B2C với brand reputation nhạy cảm — AI sai trên kênh public (Zalo OA) có thể gây viral complaint. Mức rủi ro: trung bình-cao. Graceful Handover thuần túy chưa phù hợp vì chưa có đủ dữ liệu để set confidence threshold chính xác ngay từ ngày đầu.

**Trigger để Fallback kích hoạt:**

| Trigger condition | Hành động |
|---|---|
| Confidence score của model < 75% | AI draft reply nhưng không tự gửi — đẩy vào queue "Cần duyệt" của nhân viên CSKH |
| Message chứa keyword nhóm complaint: "đòi hoàn tiền", "sai order", "ngộ độc", "tệ", "report" | Ngay lập tức route sang nhân viên CSKH; AI không reply; tag conversation là "Urgent" |
| Câu hỏi không match bất kỳ intent nào trong FAQ library (similarity score < 0.6) | AI gửi bridging message: "Cảm ơn bạn đã nhắn tin cho [Brand]! Đội mình sẽ phản hồi bạn trong vài phút nhé 🙏" → route sang nhân viên |
| Nhân viên bấm "Take over" | AI dừng ngay lập tức; conversation chuyển về nhân viên; không gửi thêm bất kỳ message nào |

**User experience tại từng trigger:**

- *Khách hàng thấy gì:* Không thấy sự chuyển tiếp — nhận được hoặc (a) reply tự động trong 30 giây, hoặc (b) bridging message "đội mình sẽ phản hồi trong vài phút" khi AI không đủ tự tin. Không bao giờ thấy màn hình lỗi hoặc "AI không hiểu câu hỏi của bạn".
- *Nhân viên CSKH thấy gì:* Dashboard hiển thị 3 cột — "AI đang xử lý", "Cần duyệt" (confidence thấp), "Urgent" (complaint). Mỗi conversation trong "Cần duyệt" hiển thị draft reply của AI kèm nút "Gửi", "Sửa & Gửi", hoặc "Viết lại".
- *Brand manager thấy gì:* Daily report: % tin nhắn AI xử lý fully automated, % cần human review, top 5 câu hỏi AI không trả lời được → brand biết cần update FAQ ở đâu.

**Expectation Management ở lớp đầu:** Footer trong mọi conversation trên Zalo OA ghi rõ: *"[Brand] sử dụng AI assistant để hỗ trợ phản hồi nhanh hơn. Mọi thắc mắc quan trọng sẽ được đội ngũ [Brand] xử lý trực tiếp."* — minh bạch từ đầu, không gây surprise.

### Success Metrics

| Metric | Ngưỡng thành công | Timeframe |
|---|---|---|
| **Primary — Median response time vào peak hours** | <2 phút (vs baseline hiện tại >10 phút) | Đo sau 2 tuần vận hành |
| **Secondary — AI full automation rate** | >65% tin nhắn được AI xử lý end-to-end mà không cần human intervention | Đo sau 4 tuần |
| **Retention signal — Brand churn** | <10% brand rời dịch vụ trong 90 ngày đầu | Đo ở ngày 90 |
| **Quality guard — Escalation rate** | <15% conversation phải route sang nhân viên vì AI không xử lý được | Đo liên tục từ ngày 1 |

### Dependencies & Constraints

| Dependency | Chi tiết | Rủi ro |
|---|---|---|
| **Zalo OA API** | Cần Official Account API access — phải đăng ký business account, approval 3–5 ngày làm việc | Trung bình — Zalo có thể thay đổi policy hoặc rate limit |
| **Anthropic API** | Claude Haiku và Sonnet qua Anthropic API | Thấp — SLA ổn định; có fallback sang model khác nếu cần |
| **Brand FAQ data** | Brand phải tự cung cấp trong quá trình onboarding; chất lượng data ảnh hưởng trực tiếp đến output quality | Trung bình — cần onboarding flow đủ tốt để brand điền đúng |
| **Timeline** | MVP pilot với 5 brands đầu tiên: 6 tuần build + 4 tuần pilot | Hard constraint — pilot brands đã confirm |
| **Budget** | Anthropic API cost: ước tính $0.05–0.15/brand/ngày ở volume pilot | Thấp |
| **Legal/Compliance** | Cần Data Processing Agreement (DPA) với brands trước khi process conversation data | Trung bình — cần legal review |

---

## 3. Hypothesis Table

### Hypothesis 1 — Auto-reply engine

> "Chúng tôi tin rằng **việc triển khai AI auto-reply cho FAQ phổ biến trên Zalo OA**
> sẽ giúp **nhân viên CSKH tại chuỗi F&B 10–100 chi nhánh**
> đạt được **thời gian phản hồi trung bình <2 phút trong giờ cao điểm mà không tăng headcount**.
> Chúng tôi sẽ biết mình đúng khi thấy **median response time giảm xuống dưới 120 giây** và **AI full automation rate đạt >60%** trong vòng **4 tuần sau khi go-live**."

**Riskiest assumption phía sau hypothesis này:**
Khách hàng chấp nhận nhận phản hồi từ AI và không cảm thấy bị "bỏ rơi" hay phục vụ kém chất lượng hơn — nếu assumption này sai, automation rate cao nhưng CSAT (customer satisfaction) giảm → brand quay lại manual.

**Cách test với chi phí thấp nhất:**
Shadow mode 1 tuần: AI draft tất cả reply nhưng nhân viên vẫn gửi tay — đo xem nhân viên chỉnh sửa bao nhiêu % draft của AI. Nếu >50% draft được gửi nguyên văn → quality đủ tốt để auto-send. Chi phí: 0 đồng ngoài API cost.

---

### Hypothesis 2 — Brand voice onboarding

> "Chúng tôi tin rằng **flow onboarding tự phục vụ 15 phút**
> sẽ giúp **marketing manager hoặc chủ chuỗi không có background kỹ thuật**
> đạt được **AI phản hồi đúng giọng thương hiệu mà không cần hỗ trợ từ đội support của chúng tôi**.
> Chúng tôi sẽ biết mình đúng khi thấy **>80% brand hoàn thành onboarding trong <20 phút** và **<20% brand mở support ticket trong 7 ngày đầu** trong vòng **2 tuần pilot đầu tiên**."

**Riskiest assumption phía sau hypothesis này:**
Non-technical users có thể diễn đạt "giọng thương hiệu" của mình đủ rõ ràng qua form text để AI học được — nếu không, AI sẽ phản hồi generic và brand sẽ thất vọng ngay từ ngày đầu.

**Cách test với chi phí thấp nhất:**
Trước khi build onboarding flow: gửi Google Form đơn giản đến 5 brand beta với 5 câu hỏi về brand voice (ví dụ: "Viết 3 câu trả lời mẫu cho 'Cửa hàng mở đến mấy giờ?'"). Dùng response để prompt Claude thủ công và show brand kết quả. Nếu brand nói "đúng rồi" trong lần demo → onboarding concept hợp lệ. Chi phí: 1 ngày làm việc.

---

### Hypothesis 3 — Human handover trust

> "Chúng tôi tin rằng **nút Take Over rõ ràng và indicator 'AI đang xử lý'**
> sẽ giúp **nhân viên CSKH**
> đạt được **cảm giác kiểm soát đủ để tin tưởng để AI chạy độc lập trong phần lớn thời gian**.
> Chúng tôi sẽ biết mình đúng khi thấy **nhân viên chủ động Take Over <20% tổng conversation** (tức là AI được tin tưởng xử lý >80%) trong vòng **3 tuần sau go-live**."

**Riskiest assumption phía sau hypothesis này:**
Nhân viên CSKH sẽ không "micro-manage" AI vì lo ngại bị trách khi AI sai — nếu culture nội bộ brand là nhân viên sợ trách nhiệm, họ sẽ take over mọi conversation dù không cần thiết.

**Cách test với chi phí thấp nhất:**
Phỏng vấn định tính 5–10 nhân viên CSKH từ 2–3 brand beta trong tuần đầu pilot: "Bạn lo ngại điều gì nhất khi AI tự reply khách hàng?" Nếu câu trả lời chủ yếu về trách nhiệm/sợ sai → cần thêm "shield feature" (rõ ràng AI là người gửi trong log nội bộ để nhân viên không bị đổ lỗi).

---

## 4. PMF Scorecard

**Aha Moment:**
> Brand manager vào dashboard buổi sáng sau ngày đầu tiên bật auto-reply, thấy **response time report hiển thị median <2 phút trong giờ cao điểm hôm qua** và số **tin nhắn AI xử lý tự động >60%** — lần đầu tiên thấy bằng chứng rõ ràng rằng hệ thống đang thay thế được công việc của nhân viên mà không cần họ ngồi trực liên tục.
>
> Hành vi cụ thể đo được: Brand manager truy cập dashboard và xem "Performance Report ngày đầu tiên" — event này trackable.

**Actionable Metric:**

| Metric | Cách đo | Tại sao actionable |
|---|---|---|
| **AI full automation rate** (% conversation được AI xử lý end-to-end, không có human intervention) | Count conversations với 0 human touch / total conversations | Metric này chỉ tăng khi AI thực sự đủ tốt để brand tin dùng — không thể inflate bằng cách tăng traffic |
| **Median response time trong peak hours (11–13h và 17–21h)** | Timestamp từ tin nhắn đầu tiên của khách → timestamp reply đầu tiên, đo trong khung giờ peak | Trực tiếp đo business outcome brand quan tâm nhất — không thể game được |

**North Star Metric:** `AI full automation rate × số active brands` — phản ánh cả product quality lẫn tăng trưởng cùng lúc.

**PMF Method:**
> **Aha Moment tracking** kết hợp **Retention Curve**
>
> - *Aha Moment threshold:* >70% brand xem "Performance Report ngày đầu tiên" trong 24h sau go-live (tracking bằng event log trong dashboard)
> - *Retention threshold:* D30 brand retention >75% (B2B SaaS benchmark; nếu đạt → strong PMF signal)
> - *Sean Ellis Test:* Chạy sau 6 tuần với brands đã dùng đủ 1 tháng; target >40% trả lời "Very disappointed" nếu mất sản phẩm
> - *Thời điểm đo PMF lần đầu:* Tuần 6 sau khi 5 brand pilot đã go-live (đủ dữ liệu D30 retention cho cohort đầu tiên)

**Vanity Metrics tôi sẽ không dùng để tự lừa:**
- **Tổng số tin nhắn AI đã xử lý** — con số này tăng đơn giản khi volume traffic tăng, không nói lên AI đang tốt hay xấu hơn.
- **Số brand đã sign up / số brand đã install** — acquisition metric, không đo được giá trị thực; brand sign up rồi không dùng là sign đỏ, không phải thành công.
- **Số câu hỏi trong FAQ library** — brand nhập nhiều FAQ không có nghĩa AI đang phục vụ tốt hơn.
- **App store rating (nếu có)** — lagging indicator, bị ảnh hưởng nhiều bởi outlier experience.

---

## 5. AI Critique Log

*(Mô phỏng quy trình chạy PRD Stress-Test Prompt và ghi nhận kết quả)*

**Điểm AI chỉ ra sau khi chạy stress-test:**

**1. Scope creep trong In-Scope — "Brand voice onboarding" có thể là Out-of-Scope**
> *AI argue:* Feature onboarding không test được riskiest assumption là "khách hàng chấp nhận AI reply" — đây là internal UX, không phải core value. Có thể build MVP với brand voice được setup thủ công bởi team mình, không cần self-serve flow ngay từ đầu.

**Action: Partial accept.**
Lý do giữ trong In-Scope: Nếu onboarding phải manual (team mình làm), không thể scale test sang 5 brand pilot đồng thời trong 4 tuần. Self-serve onboarding là điều kiện cần để test ở quy mô đủ lớn. Tuy nhiên, chấp nhận simplify: onboarding flow không cần fancy UI — có thể là Google Form + Notion doc trong V1, không cần build UI riêng.

**2. Fallback UX hole — Chưa xử lý scenario "AI gửi thông tin sai về giá / menu"**
> *AI point out:* Nếu brand update giá mới trong POS nhưng quên update FAQ library, AI sẽ tự tin trả lời giá cũ (confidence score cao vì match FAQ) → khách đến cửa hàng bị charge giá khác → complaint. Đây là edge case có confidence cao nhưng wrong answer — không bị catch bởi confidence threshold.

**Action: Accept — đây là lỗ hổng nghiêm trọng.**
Thêm vào Fallback UX: (a) FAQ library có trường "Last updated date" hiển thị rõ; (b) Hệ thống tự động flag các FAQ về giá và menu nếu không được update trong >7 ngày → nhắc brand review; (c) Reply về giá luôn append: *"Giá trên có thể thay đổi, vui lòng xác nhận tại cửa hàng hoặc liên hệ đội mình để chắc chắn nhé!"* — buffer cho stale data.

**3. Vanity metric trap — "AI full automation rate" có thể bị game**
> *AI argue:* Brand có thể tăng automation rate bằng cách thu hẹp FAQ scope (chỉ để lại những câu đơn giản nhất để AI tự tin xử lý, route tất cả câu phức tạp sang human) → automation rate cao nhưng AI không thực sự giỏi hơn.

**Action: Accept — thêm guardrail.**
Bổ sung metric kèm theo: "Coverage rate" = % conversation types (theo intent classification) mà AI attempt to handle / total conversation types gặp phải. Nếu automation rate tăng nhưng coverage rate giảm → brand đang thu hẹp scope, không phải AI đang giỏi hơn. Hai metric phải nhìn cùng nhau.

**Thay đổi lớn nhất giữa Version A và Version B:**
> Version A không có cơ chế xử lý "stale FAQ data" — một lỗ hổng nghiêm trọng trong context F&B nơi menu và giá thay đổi thường xuyên theo mùa, khuyến mãi, và tình trạng nguyên liệu. Version B thêm hẳn một lớp "data freshness guard" vào Fallback UX và đổi cách nhìn Success Metrics từ đơn lẻ sang cặp (automation rate + coverage rate). Đây là thay đổi về tư duy — từ "AI phải tự tin" sang "AI phải tự tin VÀ đúng" — và chỉ xuất hiện sau khi nhìn vào edge case thực tế, không phải từ template.

---

## 6. Self-assessment

**Mắt xích yếu nhất hiện tại: Hypothesis 3 — Human Handover Trust**

Hypothesis 1 và 2 có cách test rõ ràng và cheap. Hypothesis 3 (nhân viên tin tưởng AI) phụ thuộc nhiều vào yếu tố văn hóa tổ chức nội bộ của từng brand — thứ không thể đo được chỉ bằng product metrics. Một brand có culture "nhân viên sợ trách nhiệm" sẽ take over 90% conversation dù AI tốt đến đâu, khiến automation rate thấp không phản ánh product quality thật. Cần validation method khác ngoài quantitative: qualitative interview và observation session với nhân viên CSKH trong tuần đầu pilot.

**Open questions muốn giải đáp tiếp:**

1. **Shadow mode có đủ để validate brand voice quality trước khi auto-send không?** Hay cần một bước "brand approval" — brand review batch 50 AI-drafted reply trước khi bật auto-mode — để tăng confidence cho brands ngần ngại? Trade-off: thêm friction vs tăng trust.

2. **Khi nào nên bật "confidence threshold tự động điều chỉnh"?** Hiện tại threshold 75% là cố định. Theo thời gian khi AI đã học đủ về brand, có nên tự động tăng threshold lên (ví dụ 85%) để automation rate cao hơn — hay để brand tự điều chỉnh? Ai chịu trách nhiệm khi threshold sai?

3. **Kênh tiếp cận brands đầu tiên hiệu quả nhất là gì?** Direct outreach qua F&B community? Partnership với POS provider (KiotViet, MISA) để bundle vào package của họ? Hay agency marketing F&B làm reseller? Câu trả lời ảnh hưởng đến go-to-market của toàn bộ Phase 1 — cần validate song song với MVP build, không phải sau khi product xong.
