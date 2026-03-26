# AI Handoff Guard

AI Handoff Guard là một lớp kiểm tra chất lượng ở thời điểm công việc được chuyển từ người này sang người khác hoặc từ phase này sang phase khác. Mục tiêu không phải là "trả lời câu hỏi" như chatbot, mà là phát hiện xem một handoff đã đủ thông tin để người nhận làm tiếp chưa.

## Ví dụ các handoff quan trọng

- **BrSE -> PM/dev**: đã có business context, scope, acceptance criteria chưa
- **Dev -> QA**: đã có cách test, môi trường, impact area, known limitation chưa
- **PM -> Manager**: đã có risk, dependency, blocker, next action chưa
- **IT Ops -> Team xử lý**: đã có severity, symptom, log/link, owner, runbook chưa

## AI có thể làm gì

- Kiểm tra độ đầy đủ của handoff theo từng loại workflow
- Phát hiện thông tin thiếu, mơ hồ, mâu thuẫn, hoặc nằm rải rác ở nhiều nơi
- Gom context từ nhiều nguồn thành một "handoff package" ngắn gọn
- Đưa cảnh báo trước khi cho chuyển trạng thái ticket hoặc assign sang người khác
- Gợi ý câu hỏi cần làm rõ:
  - "thiếu acceptance criteria"
  - "chưa có link design"
  - "dependency với team A chưa được xác nhận"
- Tạo checklist động theo role và loại ticket
- Chấm "handoff quality score" để ưu tiên những ticket cần xem lại

## Input

Input có thể là một hoặc nhiều nguồn sau:

### Các nguồn dữ liệu

- **Ticket Jira**: title, description, assignee, status, comments, labels, priority
- **Slack thread liên quan**: các quyết định, câu hỏi chưa trả lời, xác nhận dependency
- **Confluence page**: spec, SOP, design note, requirement
- **Google Drive link**: file spec, test case, mockup

### Event từ workflow

- Ticket đổi trạng thái (Ready for Dev, Ready for QA, Done)
- Ticket đổi assignee
- User bấm nút "Check handoff"

### Ví dụ input thực tế

- Một ticket Jira chuẩn bị chuyển sang QA
- Slack thread có trao đổi "fix tạm", "cần test case A/B", "API này chưa cover edge case"
- Confluence có requirement nhưng chưa ghi rõ expected behavior khi lỗi

## Output

AI nên trả ra output rất hành động được, không dài dòng:

### Các thành phần output

- **Handoff score**: ví dụ 68/100
- **Missing items**: các thông tin còn thiếu
- **Risk items**: các điểm dễ gây rework hoặc misunderstand
- **Evidence**: trích nguồn nào khiến AI kết luận vậy
- **Suggested actions**: cần bổ sung gì trước khi handoff
- **Draft summary**: bản handoff ngắn gọn để gửi cho người nhận

### Ví dụ output

```
Handoff score: 68/100

Missing items:
- Chưa có acceptance criteria cho case refund partial
- Chưa có test environment / test account cho QA
- Chưa attach link mockup màn payment error

Risk:
- Slack thread có nhắc "API response changed" nhưng ticket chưa cập nhật
- Confluence spec chưa nói rõ behavior khi timeout

Suggested actions:
- Bổ sung 3 acceptance criteria
- Gắn link Figma/mockup
- Thêm note về API response mới vào Jira comment

Suggested handoff summary:
"Feature X ready for QA for normal flow, but edge case timeout/refund partial still needs explicit validation..."
```

## Technical có thể dùng

Phần này khá hợp để làm prototype hackday vì không cần mô hình quá nặng.

### Orchestration / workflow

- Backend service bằng Node.js hoặc Python
- Trigger từ Jira webhook hoặc Slack bot command
- Một job xử lý khi có event handoff

### LLM / AI layer

**Dùng LLM để:**

- Trích xuất thông tin quan trọng
- Đánh giá completeness theo checklist
- So sánh chéo giữa Jira, Slack, Confluence
- Sinh output summary + action items

**Kỹ thuật phù hợp:**

- Structured prompting
- Function calling / structured JSON output
- RAG nhẹ để lấy đúng context từ Slack/Confluence/Jira
- Rule + LLM hybrid:
  - Rule kiểm tra field bắt buộc
  - LLM xử lý phần ngữ nghĩa

### Retrieval / context building

**Lấy dữ liệu từ:**

- Jira REST API
- Slack API
- Confluence API
- Google Drive API

**Có thể index tạm bằng:**

- PostgreSQL + pgvector
- Hoặc đơn giản hơn là in-memory + embedding store nhỏ cho demo

Mục tiêu là gom đúng context liên quan tới ticket đó, không cần search toàn công ty ở MVP.

### Reasoning / evaluation engine

**Mỗi loại handoff có một checklist riêng:**

- Dev -> QA
- BrSE -> Dev
- PM -> Manager

**Engine đánh giá theo 2 lớp:**

#### Rule-based

- Có description chưa
- Có attachment chưa
- Có linked doc chưa
- Có assignee / priority / due date chưa

#### LLM-based

- Mô tả có đủ để làm tiếp không
- Acceptance criteria có cụ thể không
- Có mâu thuẫn giữa Slack và Jira không
- Có open question chưa được chốt không

## UI / platform

### Cách demo dễ nhất

- Slack bot
- Hoặc web dashboard nhỏ

### Gợi ý

- **Slack slash command**: `/handoff-check JIRA-123`
- **Bot reply**: ngay kết quả trên Slack
- **Dashboard**: list các ticket handoff-risk cao

## Công cụ nền tảng nên dùng

Cho hackday, mình nghĩ stack thực dụng nhất là:

- **Slack**: làm điểm vào chính cho người dùng
- **Jira**: nguồn workflow chính
- **Confluence**: nguồn spec/process
- **Google Drive**: nguồn file đính kèm/tài liệu bổ sung
- **Backend**: Node.js hoặc Python
- **LLM**: model hỗ trợ structured output
- **Vector store**: pgvector, Chroma, hoặc thậm chí bỏ qua ở bản MVP nếu scope hẹp

## Luồng demo đẹp nhất

1. User chạy `/handoff-check JIRA-123` trên Slack
2. Service gọi Jira lấy ticket, comments, trạng thái
3. Service gọi Slack lấy thread liên quan và Confluence lấy spec link
4. Rule engine kiểm tra field cứng
5. LLM đọc context đã gom và trả JSON:
   - `score`
   - `missing_items`
   - `risks`
   - `summary`
   - `suggested_actions`
6. Bot trả kết quả trên Slack
7. User bấm "Generate handoff note"
8. AI sinh luôn note để paste vào Jira hoặc gửi cho QA/dev

## MVP nên giới hạn scope thế nào

Để dễ thắng hackday, chỉ nên chọn 1 flow: **Dev -> QA là dễ demo nhất**

### Checklist cho flow này

- Có acceptance criteria chưa
- Có môi trường test chưa
- Có test data/account chưa
- Có known limitation chưa
- Có link design/spec chưa
- Có note impact area chưa

### Luồng demo rõ ràng

1. Một ticket "handoff xấu"
2. AI chỉ ra thiếu gì
3. User bổ sung
4. Chạy lại check
5. Score tăng và handoff pass

## Vì sao idea này mạnh

- Rất sát đau thực tế trong môi trường nhiều role
- Tận dụng đúng các nền tảng công ty đã có
- Có AI nhưng không generic
- Demo trực quan, ban giám khảo nhìn là hiểu giá trị

## Next steps

Nếu muốn, mình có thể làm tiếp 1 trong 2 thứ:

- Viết một bản solution design ngắn cho AI Handoff Guard
- Hoặc viết luôn prompt + JSON schema cho backend gọi LLM của idea này
